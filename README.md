# casid

SQLite health checker: casid opens a database read only and reports the things that tend to hurt after an application has been running for months.

## Run it

```sh
casid app.db
```

```
journal mode        delete   (writers block readers; consider WAL)
foreign keys        3 orphaned rows in order_items
free pages          38% of file is empty space
page size           1024     (4096 suits this filesystem)
planner statistics  never gathered
largest table       events, 1.9 GB of 2.4 GB
```

## Reading each line

**Journal mode.** The rollback journal makes a writer exclude everyone. Write ahead logging lets readers carry on. It creates two extra files beside the database and does not work over network shares.

**Orphans.** SQLite enforces foreign keys only when a connection turns them on with `PRAGMA foreign_keys=ON`. Many applications never do, so broken references accumulate without an error.

**Free space.** Deleting rows does not shrink the file. `VACUUM` does, but it needs spare disk roughly the size of the database and an exclusive lock while it works.

**Statistics.** Without `ANALYZE` the query planner guesses at table sizes, and a guess that was fine with a hundred rows can be poor with ten million.

## Installing

Any Python 3.10 build that includes the `sqlite3` module will do. Drop `casid.py` where you like; there is nothing to configure.

## Options

`--quick` skips the orphan scan and table sizing, which are the slow parts. `--script` prints the SQL that would address each finding and runs none of it. `--json` is there for monitoring. `--busy-timeout 5000` waits for a lock instead of failing immediately.

## Safety

The file is opened through a URI with `mode=ro`. A database in WAL mode may still need its `-shm` file to be writable for any reader, so on a read only mount casid asks you to add `--immutable`. Use that only when you are sure no other process is writing, otherwise the answers can be garbage.

Never copy a live database with `cp`. Take a snapshot with `sqlite3 app.db ".backup snap.db"` and inspect the copy if you want to be completely hands off.

## Exit status

0 for nothing to report, 1 for advice, 2 for damage found by `integrity_check`. A 2 means stop writing and restore from backup; no flag here repairs corruption.

## Beyond its reach

Slow queries depend on the statements your program sends, and a file on disk does not record them. Turn on tracing in your application and run `EXPLAIN QUERY PLAN` on what it finds. Encrypted databases cannot be read without the matching extension and are reported as not a database.

## Acting on the advice

Switching to WAL is a single statement, `PRAGMA journal_mode=WAL`, and it persists in the file. Afterwards watch the size of the `-wal` companion: a reader that holds a transaction open for hours prevents checkpoints and lets it grow without bound.

Before turning on foreign key enforcement, repair the orphans, or the first update touching those rows will fail at an awkward moment. Running `ANALYZE` is safe at any time and finishes in seconds for most application databases; schedule it after large imports.
