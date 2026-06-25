# How to start

```bash
$ pip install thedus
$ docker run -p "9000:9000" --name=thedus_clickhouse -d clickhouse/clickhouse-server:23.4.2.11-alpine
$ thedus --help
```
[![help](https://i.postimg.cc/DzYdctSc/Screenshot-2026-06-25-18-20-59.png)](https://postimg.cc/wtLmq4ct)

### Create migrations

```bash
# how to create a migration file
$ thedus create-migration {MIGRATION_NAME}

# example:
# thedus create-migration hello_world
# 2025-04-10 12:33:02,837 [INFO]: ../20250410103302_hello_world.py created
```

**Thedus** will search migration files in current directory using [RegEx](https://github.com/d-ganchar/thedus/pull/3). So you can put any additional files in the migrations directory. 
To change migrations directory use `THEDUS_DIR` variable:

```bash
$ export THEDUS_DIR={FULL_PATH_TO_MIGRATIONS_DIR}
```

Let's create the demo files:

<details>
  <summary>cat ./20250101000000_create_tbl_game_logs.py</summary>

```python
import logging
from thedus.base_migration import BaseMigration

class Migration(BaseMigration):
    def up(self):
        # SQL here: self._clickhouse.exec('...')
        logging.info('CREATE TABLE game_logs')

    def down(self):
        # SQL here: self._clickhouse.exec('...')
        logging.info('DROP TABLE IF EXISTS game_logs')
```
</details>

<details>
  <summary>cat ./20250101000001_insert_game_logs.py</summary>

```python
import logging
from thedus.base_migration import BaseMigration


class Migration(BaseMigration):
    @classmethod
    def get_env_to_skip(cls) -> list:
        """
        By default the 'dev' environment is used. You can change the name of the environment using THEDUS_ENV variable

        Let's say we need to skip migration when 'dev' mode.
        """
        return ['dev']

    def up(self):
        logging.info('INSERT INTO game_logs SELECT FROM s3(...)')

    def down(self):
        logging.info('down INSERT INTO game_logs')
```
</details>

<details>
  <summary>cat ./20250101000002_create_tbl_game_events.py</summary>

```python
import logging
from thedus.base_migration import BaseMigration


class Migration(BaseMigration):
    def up(self):
        logging.info('CREATE TABLE game_events')

    def down(self):
        logging.info('DROP TABLE IF EXISTS game_events')
```
</details>

<details>
  <summary>cat ./20250101000003_create_mv_to_game_report.py</summary>

```python
import logging
from thedus.base_migration import BaseMigration


class Migration(BaseMigration):
    def up(self):
        logging.info('CREATE MATERIALIZED VIEW...')

    def down(self):
        logging.info('DROP MATERIALIZED VIEW...')
```
</details>

To check state:

![init state](https://img001.prntscr.com/file/img001/ZUlzUjhLSj-OhYVOgQodWw.png)

### Apply / Rollback

To apply all migrations use `thedus upgrade`. To apply migrations till specific revision use `thedus upgrade {NAME}`

```bash
# 💡 thedus will validate revision name before upgrade / downgrade 💡
$ thedus upgrade 20250101000000_unknown
# 2025-01-14 01:25:39,236 [ERROR]: revision 20250101000000_unknown not found
```

Let's jump to the latest revision and roll back to the beginning:

```bash
$ thedus upgrade
# 2025-01-15 01:50:32,724 [INFO]: upgrade to 20250101000000_create_tbl_game_logs
# 2025-01-15 01:50:32,724 [INFO]: CREATE TABLE game_logs
# 2025-01-15 01:50:32,730 [WARNING]: SKIP 20250101000001_insert_game_logs
# 2025-01-15 01:50:32,735 [INFO]: upgrade to 20250101000002_create_tbl_game_events
# 2025-01-15 01:50:32,735 [INFO]: CREATE TABLE game_events
# 2025-01-15 01:50:32,740 [INFO]: upgrade to 20250101000003_create_mv_to_game_report
# 2025-01-15 01:50:32,740 [INFO]: CREATE MATERIALIZED VIEW...
# 2025-01-15 01:50:32,745 [INFO]: done
$ thedus downgrade 20250101000000_unknown
# 2025-01-15 01:51:56,875 [ERROR]: revision 20250101000000_unknown not found
$ thedus downgrade 20250101000000_create_tbl_game_logs
# 2025-01-15 01:52:26,753 [INFO]: rollback 20250101000003_create_mv_to_game_report
# 2025-01-15 01:52:26,753 [INFO]: DROP MATERIALIZED VIEW...
# 2025-01-15 01:52:26,758 [INFO]: rollback 20250101000002_create_tbl_game_events
# 2025-01-15 01:52:26,758 [INFO]: DROP TABLE IF EXISTS game_events
# 2025-01-15 01:52:26,763 [WARNING]: SKIP 20250101000001_insert_game_logs
# 2025-01-15 01:52:26,767 [INFO]: rollback 20250101000000_create_tbl_game_logs
# 2025-01-15 01:52:26,768 [INFO]: DROP TABLE IF EXISTS game_logs
# 2025-01-15 01:52:26,774 [INFO]: done
```

Skipped migrations by _environment name_ will be highlighted in dark color. see: `Migration.get_env_to_skip()`

 _gray_ lines without _Run date_ - next revisions from current state, example:

[![state](https://i.postimg.cc/x1nQ3Zmm/Screenshot-2026-06-25-18-02-24.png)](https://postimg.cc/zVt4J00D)

### Notes
- `state` shows only 20 records from the log
- use `--help`
- see available [ENV VARIABLES](https://github.com/d-ganchar/thedus/blob/main/thedus/env_manager.py)
- you can export schema structures to a file using `thedus save-db-structure`
- `self._clickhouse` property of `Migration instance` is [Ripley](https://github.com/d-ganchar/ripley/blob/main/ripley/_protocols/clickhouse.py#L15) protocol so you can work with _partitions_ and _S3_ without _SQL_. Enable [ripley logger](https://github.com/d-ganchar/ripley/wiki/Clickhouse-Examples#ripley-init) if you need

💡 You can use [david8](https://github.com/d-ganchar/david8_clickhouse/wiki) to generate queries dynamically 