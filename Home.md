# How to start

```bash
$ pip install thedus
$ docker run -p "9000:9000" --name=thedus_clickhouse -d clickhouse/clickhouse-server:23.4.2.11-alpine
$ thedus --help
```
![help](https://img001.prntscr.com/file/img001/L55VFRqWRPSQQ_OcVm2bQA.png)

_Thedus_ will search migration files in current directory by default but you can set path using `THEDUS_DIR` variable. See all [ENV VARIABLES](https://github.com/d-ganchar/thedus/blob/main/thedus/env_manager.py). 

Most likely you'll use the command `thedus create-migration` to create a migration file. But let's create 4 files for demo:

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

        Let's say we don't need to run this migration in 'dev' mode.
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

Let's check state:

![init state](https://img001.prntscr.com/file/img001/ZUlzUjhLSj-OhYVOgQodWw.png)

To apply all migrations use `thedus upgrade`. To apply migrations till specific revision use `thedus upgrade {NAME}`

```bash
# 💡 thedus will validate revision name before upgrade / downgrade 💡
$ thedus upgrade 20250101000000_unknown
# 2025-01-14 01:25:39,236 [ERROR]: revision 20250101000000_unknown not found
```

Let's jump to the latest revision and roll back to the beginning:

```bash
$ thedus upgrade
# 2025-01-14 01:26:30,554 [INFO]: upgrade to 20250101000000_create_tbl_game_logs
# 2025-01-14 01:26:30,554 [INFO]: CREATE TABLE game_logs
# 2025-01-14 01:26:30,558 [WARNING]: SKIP 20250101000001_insert_game_logs
# 2025-01-14 01:26:30,562 [INFO]: upgrade to 20250101000002_create_tbl_game_events
# 2025-01-14 01:26:30,562 [INFO]: CREATE TABLE game_events
# 2025-01-14 01:26:30,565 [INFO]: upgrade to 20250101000003_create_mv_to_game_report
# 2025-01-14 01:26:30,566 [INFO]: CREATE MATERIALIZED VIEW...
# 2025-01-14 01:26:30,569 [INFO]: done
$ thedus downgrade 20250101000000_unknown
# 2025-01-14 01:58:56,357 [ERROR]: revision 20250101000000_unknown not found
$ thedus downgrade 20250101000000_create_tbl_game_logs
# 2025-01-14 01:28:05,910 [INFO]: rollback 20250101000003_create_mv_to_game_report
# 2025-01-14 01:28:05,910 [INFO]: DROP MATERIALIZED VIEW...
# 2025-01-14 01:28:05,914 [INFO]: rollback 20250101000002_create_tbl_game_events
# 2025-01-14 01:28:05,914 [INFO]: DROP TABLE IF EXISTS game_events
# 2025-01-14 01:28:05,918 [WARNING]: SKIP 20250101000001_insert_game_logs
# 2025-01-14 01:28:05,922 [INFO]: rollback 20250101000000_create_tbl_game_logs
# 2025-01-14 01:28:05,922 [INFO]: DROP TABLE IF EXISTS game_logs
# 2025-01-14 01:28:05,927 [INFO]: done
```

Skipped migrations by _environment name_ will be highlighted in dark color:

![final state](https://img001.prntscr.com/file/img001/BXHV3CE2SrSCXANUBeSRfg.png)

Note! `state` shows only 20 records from log

### JFYI

`self._clickhouse` property is [Ripley](https://github.com/d-ganchar/ripley/blob/main/ripley/_protocols/clickhouse.py#L15) protocol so you can work with partitions and S3 without SQL. Enable `ripley` logger if you need


