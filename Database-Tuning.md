# Database tuning and maintenance

> Reviewed against [`b10532027a5f`](https://github.com/NNTmux/newznab-tmux/commit/b10532027a5f6e9a38e1cb56c004d706f6f94b96) on 11 October 2026. This documents merged code at that revision; check your installed revision before copying commands.

NNTmux stores authoritative release and processing records in MariaDB/MySQL with InnoDB. Search indexes are separate derived data. Tune the database for measured workload and the other services sharing the machine, rather than copying a fixed 16/32/64 GB server template.

## Before changing server configuration

- Record the server version, active configuration, baseline throughput and memory/disk usage.
- Use a supported MariaDB or MySQL version with the features required by the application, including `FOR UPDATE SKIP LOCKED` for concurrent claims.
- Budget memory for the search engine, Redis, PHP workers and media tools before choosing `innodb_buffer_pool_size`.
- Connection-local join/sort/read buffers and temporary tables multiply with concurrency. Large values plus hundreds of connections can exhaust RAM.
- Use settings supported by your exact server version. MariaDB and MySQL options are not interchangeable; older presets can include removed settings.
- Preserve durability and replication settings unless you have explicitly evaluated their trade-offs. Do not use reduced durability as a default tuning shortcut.
- Back up and plan restarts/reconnections. Check vendor guidance for validating the loaded server configuration before restarting.

Do not add SQL FULLTEXT indexes as a search-engine repair. See [Search Engines](Search-Engines) for Manticore/Elasticsearch schemas and rebuilds. NNTmux's configured database character set is `utf8mb4`, collation `utf8mb4_unicode_ci`, with `InnoDB ROW_FORMAT=DYNAMIC`; changes to an existing large table need a migration and capacity plan.

## Measure contention and query performance

Use a privileged diagnostic connection appropriate for your installation; avoid putting passwords on the command line.

```sql
SELECT VERSION();
SHOW FULL PROCESSLIST;
SHOW ENGINE INNODB STATUS;
SHOW VARIABLES LIKE 'innodb_buffer_pool_size';
SHOW VARIABLES LIKE 'max_connections';
SHOW GLOBAL STATUS LIKE 'Threads_connected';
SHOW VARIABLES LIKE 'slow_query_log%';
SHOW VARIABLES LIKE 'long_query_time';
```

The slow-query destination depends on `log_output`. Do not assume `mysql.slow_log` contains records when the server logs to a file. Logs can include user/search data; restrict access and configure rotation.

Large tables and free space:

```sql
SELECT table_name,
       ROUND(data_length / 1024 / 1024, 2) AS data_mb,
       ROUND(index_length / 1024 / 1024, 2) AS index_mb,
       ROUND(data_free / 1024 / 1024, 2) AS free_mb
FROM information_schema.tables
WHERE table_schema = DATABASE()
ORDER BY data_length + index_length DESC
LIMIT 20;
```

Select the NNTmux database first. `data_free` is an estimate, not proof that rebuilding a table is necessary or will reclaim that amount of filesystem space.

## Table maintenance

The current `nntmux:optimize-tables` command runs `CHECK TABLE` and only calls `OPTIMIZE TABLE` when the first check result is not `OK`. It is not a guaranteed compaction command. Its all-tables path expects the schema name `nntmux`; if you use a different database name, inspect the command and select individual tables rather than relying on that path.

```bash
php artisan help nntmux:optimize-tables
php artisan nntmux:optimize-tables --table=releases
```

Even checks and optimizer-statistics refreshes can be expensive. Do not schedule blanket `OPTIMIZE TABLE`, conversion or compression operations as a default cure for slow queries. Plan table rebuilds for your database version, data size, available disk and allowed downtime. A corruption message needs a backup/recovery diagnosis, not blind repeated optimization.

### Table Locks During Processing

For MariaDB-backed NNTmux installations running binary ingestion, backfill, and release processing concurrently, **test `READ-COMMITTED` as a contention-reduction setting**. It can reduce gap-lock contention compared with the default `REPEATABLE-READ`; it is not a guarantee that all lock waits or deadlocks disappear.

[Issue #1874](https://github.com/NNTmux/newznab-tmux/issues/1874) reports fewer header-storage rollbacks on MariaDB 11.4.13 after this change, but the longer retries in [PR #1872](https://github.com/NNTmux/newznab-tmux/pull/1872) were applied at the same time. Treat that result as a workload-specific observation, not an isolated benchmark or a promised error rate.

#### Understand the trade-offs

- `READ-COMMITTED` takes a new snapshot for each consistent read. Successive reads within a transaction can therefore see newly committed changes or rows. Review any other applications sharing the database server before changing its global default. See [MariaDB transaction isolation](https://mariadb.com/docs/server/reference/sql-statements/administrative-sql-statements/set-commands/set-transaction).
- Gap locks still apply to foreign-key and duplicate-key checks. NNTmux's header tables have these constraints and its ingestion code uses upserts, so contention remains possible. The report does not include a deadlock trace proving which locks caused the failures. See [MySQL's InnoDB isolation and locking behavior](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html).
- **If binary logging is enabled, use row-based logging (`binlog_format=ROW`)** and check replication/backup compatibility before changing formats. Do not disable binary logging to avoid this requirement. See [MariaDB's logging requirement for READ COMMITTED](https://mariadb.com/docs/server/reference/sql-statements/administrative-sql-statements/set-commands/set-transaction#read-committed).
- Keep durability settings separate from isolation tuning. `READ-COMMITTED` does not require changing `innodb_flush_log_at_trx_commit` or `sync_binlog`. In particular, setting `innodb_flush_log_at_trx_commit=2` trades crash durability for throughput and can lose recent committed transactions on an OS/power failure. See [MariaDB's flush-at-commit documentation](https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-system-variables#innodb_flush_log_at_trx_commit).

#### Configure and verify

For a database server dedicated to NNTmux, add this to its loaded server option file (for example, `/etc/mysql/mariadb.conf.d/99-nntmux.cnf` on Debian/Ubuntu):

```ini
[mysqld]
transaction-isolation = READ-COMMITTED

# Include this when binary logging is enabled:
# binlog_format = ROW
```

This is a database-server setting, not an NNTmux `.env` setting. In Docker, persist the option file in the database container's configuration mount. Record the previous settings, schedule the database restart, then restart/reconnect NNTmux's long-running workers. A runtime `SET GLOBAL` change alone is not persistent and does not alter existing sessions.

Verify using a **new connection to the same database server NNTmux uses**:

```sql
SELECT VERSION();
SHOW GLOBAL VARIABLES
    WHERE Variable_name IN ('transaction_isolation', 'tx_isolation');
SHOW SESSION VARIABLES
    WHERE Variable_name IN ('transaction_isolation', 'tx_isolation');
SHOW GLOBAL VARIABLES
    WHERE Variable_name IN ('log_bin', 'binlog_format');
```

The isolation value should be `READ-COMMITTED`. MariaDB 10.6/10.11 expose `tx_isolation`; MariaDB 11.1.1+ adds `transaction_isolation` and deprecates the old name. MySQL 8 uses `transaction_isolation`. These `SHOW` queries tolerate an unavailable variable name. A session override can differ from the global default, so check the effective NNTmux connection too if you customize connection initialization. See [MariaDB variable names](https://mariadb.com/docs/server/server-management/variables-and-modes/server-system-variables#transaction_isolation) and [MySQL transaction_isolation](https://dev.mysql.com/doc/refman/8.4/en/server-system-variables.html#sysvar_transaction_isolation).

#### If contention continues

Use a version containing PR #1872 and retain transaction retries. Compare rollback frequency, processing throughput, and release/NZB completeness under similar load before and after the isolation change. Inspect `SHOW ENGINE INNODB STATUS\G` for the latest deadlock, and review worker concurrency, transaction/chunk size, and indexes. Raising `innodb_lock_wait_timeout` only allows longer waits; with deadlock detection enabled, it does not fix detected deadlocks. See [MariaDB lock-wait timeout](https://mariadb.com/docs/server/server-usage/storage-engines/innodb/innodb-system-variables#innodb_lock_wait_timeout).

If the workload regresses, restore the previous isolation setting in the option file and repeat the restart/reconnection and verification steps. Restore any logging-format change only after checking replication and backup requirements.


## Backups and restoration

Back up the database together with NZB storage, persistent application files and the original `APP_KEY`. Protect credentials and encrypted application data. Test recovery on a separate instance.

A logical InnoDB backup can use the vendor's dump client with `--single-transaction --quick --routines --triggers`; arrange credentials through a protected option file or interactive prompt. Avoid concurrent schema changes during the backup and check consistency requirements for any non-transactional tables. Confirm the dump exited successfully and is readable before relying on it.

For physical backups, use the backup tool/version compatible with the server, perform its required prepare stage and follow the vendor restoration procedure. Do not delete a live data directory or paste a generic `rm -rf` restore recipe. Restoration should target a stopped, isolated server with a verified backup and rollback plan.

Sources: [database configuration](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/config/database.php), [table-maintenance command](https://github.com/NNTmux/newznab-tmux/blob/b10532027a5f6e9a38e1cb56c004d706f6f94b96/app/Console/Commands/NntmuxOptimizeTables.php). Related: [Monitoring](Monitoring), [Maintenance mode](Maintenance-mode), [Postprocessing](Postprocessing).
