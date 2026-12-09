# How Percona XtraBackup works

Percona XtraBackup is based on InnoDB crash recovery. It copies the InnoDB
data files while the server keeps running, so the copied files are not
consistent with each other. Percona XtraBackup then runs crash recovery on
the copy to make it a consistent, usable database.

InnoDB keeps two logs, in separate files and in different formats:

* The redo log, in the `#innodb_redo` directory, records every change made
  to InnoDB pages.

* The undo log, in the undo tablespaces, keeps the previous version of each
  row that a transaction changes, so that the transaction can be rolled back.

Crash recovery uses both, in two steps:

1. Apply the redo log to the InnoDB data files (the `.ibd` files, the
   system tablespace and the undo tablespaces). The redo log also has the
   changes of transactions that did not commit, so after this step those
   changes are in the pages too.

2. Roll back the transactions that did not commit, using the undo log.

## How a full backup works

The server keeps running and writing during a backup. XtraBackup does not
stop InnoDB writes to get a consistent copy. It copies the InnoDB data
files as they are, and at the same time it copies the InnoDB redo log,
which records every change made while the files are being copied. The
copied files are therefore not consistent on their own; the prepare step
later uses the copied redo to bring every page to the same point in time.

**Blocking DDL.** XtraBackup first connects to the server, checks that the
server version is supported, and takes a backup lock: `LOCK INSTANCE FOR
BACKUP` on MySQL, `LOCK TABLES FOR BACKUP` on Percona Server for MySQL
([Backup locks :octicons-link-external-16:](https://docs.percona.com/percona-server/8.4/backup-locks.html)).
Backup locks are a lightweight alternative to `FLUSH TABLES WITH READ LOCK`
(FTWRL).
The lock blocks DDL (`CREATE`, `ALTER`, `DROP`, `RENAME`, `TRUNCATE`) so
that no table file is created, renamed or removed while files are copied.
Inserts, updates and deletes continue. This is the default,
`--lock-ddl=ON`; the lock is held until the end of the backup.

!!! important

    The `BACKUP_ADMIN` privilege is required. See [Privileges](privileges.md)
    for the full list.

!!! admonition "See also"

    [MySQL Documentation: LOCK INSTANCE FOR BACKUP :octicons-link-external-16:](https://dev.mysql.com/doc/refman/{{vers}}/en/lock-instance-for-backup.html)

The [`--lock-ddl`](xtrabackup-option-reference.md#lock-ddl) option controls
when XtraBackup takes the backup lock:

| Value | Behavior |
|-------|----------|
| `ON` (default) | Takes the lock at the start of the backup |
| `REDUCED` | Takes the lock after copying the `.ibd` files and before copying the non-InnoDB files |
| `OFF` | Not recommended. Does not take the backup lock at the start. If the server has MyISAM or RocksDB tables, takes `LOCK TABLES FOR BACKUP` (Percona Server) or FTWRL (MySQL) before copying the non-InnoDB files |

`--no-backup-locks` turns off backup locks and sets `--lock-ddl=OFF`.
XtraBackup then uses FTWRL, when one is needed, before copying the
non-InnoDB files.

!!! warning

    Do not use `--lock-ddl=OFF` or `--no-backup-locks`. Without the backup
    lock, DDL can run while files are copied. The backup can then be
    inconsistent, and prepare or restore can fail.

**Copying the redo log that is not yet checkpointed.** Before any data file
is copied, XtraBackup reads the server's redo log from the last checkpoint
to the current end of the log and writes it to `xtrabackup_logfile` in the
backup directory. Changes made after the last checkpoint may not be in the
data files yet; they exist only in the redo log, so this part of the log
must be in the backup. When this first copy has caught up, a background
redo thread takes over and keeps copying new redo, by default every
second, until the end of the backup. The server reuses redo space once it
is no longer needed for its own recovery, so the redo thread must keep up
with the server's write rate; with `--register-redo-log-consumer` the
server waits for XtraBackup instead of overwriting redo it has not read.
If the server overwrites redo before XtraBackup copies it, the backup
fails. To avoid this, enable `--register-redo-log-consumer` or configure
redo log archiving with `--redo-log-arch-dir`.

**Copying the InnoDB files.** Copy threads (`--parallel`, default 1) copy
the system tablespace (`ibdata1`), the undo tablespaces and every `.ibd`
file. While a file is copied, the server keeps changing pages in its
buffer pool and flushes changed pages to disk at any time. So a copied page
may or may not have a recent change: a change that was not flushed before
the page was copied exists only in the redo log. This is expected.
XtraBackup copies the redo log too, and prepare applies it to bring every
page up to date. A page can also be read while the server is writing it;
XtraBackup checks each page and reads it again if it is half written.

**Copying the non-InnoDB tables.** MyISAM, CSV, Archive and Merge tables
have no redo log, so they must not change while they are copied. With
Percona Server, `LOCK TABLES FOR BACKUP` already blocks writes to them.
With MySQL, `LOCK INSTANCE FOR BACKUP` does not, so when the server has
MyISAM tables XtraBackup takes `FLUSH TABLES WITH READ LOCK` at this point,
which blocks all writes, InnoDB included, until the end of the backup.
On MySQL, FTWRL is also taken with `--slave-info` when replication does not
use `SOURCE_AUTO_POSITION`. On Percona Server, `log_status` includes the
relay log coordinates, so `--slave-info` needs no extra lock.
XtraBackup then copies the non-InnoDB files: `.MRG`, `.MYD`, `.MYI`,
`.MAD`, `.MAI`, `.ARM`, `.ARZ`, `.CSM`, `.CSV`, `.opt`, and `.sdi`.

MyRocks tables (Percona Server) are copied through RocksDB checkpoints: the
server creates a checkpoint directory of hard links to the RocksDB data
files, and XtraBackup copies it. If copying took longer than
`--rocksdb-checkpoint-max-age`, XtraBackup creates a new checkpoint and
copies only the files it does not have yet, up to
`--rocksdb-checkpoint-max-count` times. A final checkpoint is created
before the consistency point below; its write-ahead log files are copied at
that point and its remaining data files after the locks are released.

**The consistency point.** XtraBackup runs `FLUSH NO_WRITE_TO_BINLOG BINARY
LOGS` and then reads `performance_schema.log_status`. The server returns,
as one consistent snapshot, the binary log file and position, the executed
GTID set, the InnoDB LSN and checkpoint LSN, the positions of each
replication channel and the RocksDB write-ahead log state. This is the
moment the backup represents after prepare. XtraBackup copies the last
binary log up to that position, then writes:

- `xtrabackup_binlog_info`: binary log file and position, and the GTID set
  when `gtid_mode=ON`, all taken from `log_status`;
- `xtrabackup_slave_info`, with `--slave-info`: the replication source
  coordinates of this replica;
- `xtrabackup_galera_info`, with `--galera-info`.

**Finishing.** The redo thread copies redo up to the LSN returned by
`log_status` and stops. XtraBackup writes `xtrabackup_checkpoints`:
`backup_type = full-backuped`, `from_lsn = 0`, `to_lsn` (the checkpoint
LSN at the consistency point) and `last_lsn` (the LSN where the redo copy
stopped). Then it releases the locks, copies the buffer pool dump if
there is one, and writes `backup-my.cnf` (the InnoDB settings of this
server, which prepare uses instead of a `my.cnf`) and `xtrabackup_info`
(a summary: tool and server versions, times, binary log position, LSNs).
See [Index of files created by Percona XtraBackup](xtrabackup-files.md).

XtraBackup prints the binary log position to `STDERR` and exits with code 0
if all steps succeed. It does not write `STDERR` to a file; redirect it,
for example `xtrabackup OPTIONS 2> backupout.log`.

With `--lock-ddl=REDUCED`, the backup lock is taken only after the InnoDB
files are copied, so DDL can run during most of the backup. XtraBackup
follows DDL in the redo log and copies again, or marks for prepare, the
tables changed by it. See [Reduced backup lock time](reduction-in-locks.md).

## How prepare works

A backup cannot be used as it is: its pages come from different moments
and the changes made during the copy are only in `xtrabackup_logfile`.
`xtrabackup --prepare --target-dir=<backup>` makes it consistent by running
InnoDB crash recovery on the backup directory. The server is not involved:
XtraBackup contains InnoDB and runs the recovery itself.

Prepare does two things. First it applies the redo recorded during the
backup, which is in `xtrabackup_logfile`, so that every page reaches the
moment the backup finished. Then it applies the undo log, which is in the
undo tablespaces (`undo_001`, `undo_002`, ...) copied into the backup
directory, to roll back the transactions that were still running at that
moment.

**Reading the backup's own settings.** Prepare does not read the server's
`my.cnf`. It reads `backup-my.cnf`, written by the backup, which has the
InnoDB settings of the server the backup came from: page size, system
tablespace layout, undo tablespaces, checksum algorithm and encryption
settings. It then reads `xtrabackup_checkpoints`. `backup_type =
full-backuped` means the backup has not been prepared yet; `log-applied`
means it was prepared with `--apply-redo-only`; `full-prepared` means it is
already prepared. For an encrypted backup, the keyring is loaded so the
tablespace keys can be read.

**Turning the copied redo into a redo log.** XtraBackup renames
`xtrabackup_logfile` to `#innodb_redo/#ib_redo0`, so that InnoDB finds it
as its own redo log, and starts InnoDB on the backup directory.

**Memory.** Prepare uses an InnoDB buffer pool whose size is set by
`--use-memory` (default 100 MB). The buffer pool holds both the pages being
changed and the parsed redo records waiting to be applied, so its size
decides how much redo can be applied in one batch. A larger value means
fewer batches and fewer page reads; `--use-free-memory-pct` sizes it from
the free memory of the host instead (see
[Smart memory estimation](smart-memory-estimation.md)).

**Parsing the redo.** Recovery reads the redo log from the checkpoint at
which the backup started copying it, in chunks of 64 KB. It parses each
record and stores it in a hash table, grouped by the page it changes. When
the records fill the memory available to them, or the end of the redo is
reached, recovery applies what it has collected (a batch) and then
continues parsing.

**Applying a batch.** For every page in the hash table, recovery checks
whether the page is already in the buffer pool. If it is, the records are
applied at once. If it is not, an asynchronous read is issued for it (and
for the pages next to it that also have records). The read I/O threads,
`--innodb-read-io-threads` (default 4, up to 64), read these pages from
the data files and apply the records to each page as soon as it is read,
so many pages are read and changed in parallel. A record is applied only
if its LSN is newer than or equal to the LSN stored on the page; older
records are skipped, because the page was copied after that change was
made. Each changed page gets the LSN of the last record applied. When all
pages of the batch are done, the changed pages are written to disk, the
buffer pool and the hash table are emptied, and parsing continues.

**End of the redo apply phase.** After the last record, which is at the LSN
reported by `log_status` during the backup, every page is at the same
point in time. All changed pages are written to disk before anything else
happens. With `--apply-redo-only` prepare stops here.

**Undo apply (roll back).** When the backup finished, some transactions
were still running and had not committed. Their changes are in the redo,
so after the redo apply phase they are in the pages too, and they must be
removed. XtraBackup replaces the copied redo log with new, empty redo files
(rolling back writes redo, like on a running server) and starts InnoDB as
on a server restart. InnoDB reads the undo log pages from the undo
tablespaces in the backup directory (brought up to date by the redo apply
phase like every other page), finds the transactions that had not
committed, and a background thread rolls them back using their undo
records. To apply undo, InnoDB needs the table definitions; XtraBackup
loads them from the SDI (Serialized Dictionary Information) stored in the
`.ibd` files of the backup. Transactions in XA PREPARED state are kept,
unless `--rollback-prepared-trx` is used.

**Finishing.** InnoDB shuts down and writes all changed pages. The redo
file is renamed back to `xtrabackup_logfile` and marked as applied, so a
second `--prepare` does not apply it again. `xtrabackup_checkpoints` is
rewritten with `backup_type = full-prepared` (or `log-applied` with
`--apply-redo-only`). A `full-prepared` backup can be restored.

`--apply-redo-only` is needed only when incremental backups will be
applied on top ([How an incremental backup is prepared](#how-an-incremental-backup-is-prepared)). `--apply-log-only` is an old name of the same
option.

## How an incremental backup works

Every InnoDB page stores the LSN of its last change. An incremental backup
copies only the pages changed since an earlier backup, which it finds by
comparing these LSNs.

**Where to start.** The incremental needs the LSN where the earlier backup
ended. With `--incremental-basedir`, XtraBackup reads `to_lsn` from the
earlier backup's `xtrabackup_checkpoints`; with `--incremental-lsn` it is
given directly. This is the incremental's `from_lsn`.

**Same flow as a full backup.** The lock, the redo copy, the non-InnoDB
files, the binary log and `log_status` work as in a full backup. The
incremental has its own `xtrabackup_logfile` with the redo written during
it.

**Changed pages only.** The copy threads read every page of every InnoDB
file in the server's data directory and keep a page only if its LSN is
greater than or equal to `from_lsn`; only those pages are written to the
backup. For each InnoDB file the incremental writes two files:

- `<table>.delta`: the changed pages, each with its page number, in blocks
  of a header page (the list of page numbers) followed by the pages;
- `<table>.meta`: page size, compressed page size, tablespace id and flags,
  so that prepare can create the tablespace if it is new.

Non-InnoDB files and MyRocks files are copied in full every time.
`xtrabackup_checkpoints` has `backup_type = incremental` and the
`from_lsn` used.

With `--page-tracking`, the server records which pages change.
XtraBackup asks it for the pages changed since the earlier backup and
reads only those, without reading every file in the data directory. See
[Take an incremental backup using page tracking](page-tracking.md).

## How an incremental backup is prepared

An incremental backup is applied onto its full backup, which becomes the
restorable result. The incrementals must be applied in the order they were
taken, and rollback must run only once, at the very end: rolling back in
the middle would undo transactions that commit in a later incremental.

**Prepare the full backup without rollback.**
`xtrabackup --prepare --apply-redo-only --target-dir=full` applies the
full backup's redo and stops (`log-applied`).

**Apply each incremental.** For every incremental except the last:
`xtrabackup --prepare --apply-redo-only --target-dir=full
--incremental-dir=incN`. XtraBackup checks that the full backup is
`log-applied` and that its `to_lsn` equals the incremental's `from_lsn`;
otherwise the chain is broken (wrong order or a missing incremental) and
prepare stops with an error. It then:

1. writes every page of every `.delta` file into the full backup at its
   page number (in parallel with `--parallel`), creating tablespaces that
   are new and removing those dropped since the earlier backup;
2. applies the incremental's redo, as in [How prepare works](#how-prepare-works), without rollback;
3. replaces the non-InnoDB files and the backup metadata files in the full
   backup with the ones from the incremental;
4. moves `to_lsn` and `last_lsn` of the full backup forward to the
   incremental's.

**The last incremental.** Run the same command without `--apply-redo-only`.
After the deltas and the redo, prepare rolls back the transactions that
were not committed, as in [How prepare works](#how-prepare-works). The full backup directory is now
`full-prepared`. The incremental directories are no longer needed.

## How copy-back works

`xtrabackup --copy-back` copies a prepared backup into the server's data
directory; `--move-back` moves the files instead. The server must be
stopped. XtraBackup reads the target paths (`datadir`,
`innodb_data_home_dir`, `innodb_undo_directory`, `innodb_log_group_home_dir`)
from the configuration file. The data directory must be empty unless
`--force-non-empty-directories` is used.

Files are copied in this order: the undo tablespaces, then the
`#innodb_redo` directory is created, then the system tablespace, then the
binary log and its index file; then the remaining files are copied in
parallel by `--parallel` threads; then the buffer pool dump and the
MyRocks files.

These files are not copied:

* Backup metadata files: `backup-my.cnf`, `xtrabackup_logfile`,
  `xtrabackup_checkpoints`, `xtrabackup_binlog_info`,
  `xtrabackup_tablespaces`, and the keyring configuration files
* Compressed or encrypted files (`.qp`, `.lz4`, `.zst`, `.xbcrypt`,
  `.pmap`): run `--decompress` or `--decrypt` first
* Temporary files (`.tmp`)

The copied files belong to the user who ran XtraBackup; change their owner
(for example to `mysql`) before starting the server.

`--move-back` moves the files instead of copying them, so the backup is
gone afterwards. Use it with caution, for example when the disk has no room
for both the data files and the backup.

## Options that change the backup

* `--lock-ddl=REDUCED` takes the backup lock only after the InnoDB files are
  copied, so DDL can run during most of the backup. See
  [Reduced backup lock time](reduction-in-locks.md).
* `--page-tracking` lets an incremental backup read only the pages the
  server reports as changed. See
  [Take an incremental backup using page tracking](page-tracking.md).
* `--register-redo-log-consumer` makes the server keep redo until
  XtraBackup has read it. If XtraBackup reads redo more slowly than the
  server writes it, the server waits before reusing redo space, which can
  stall writes. Default `OFF`.
* Streaming (`--stream`), compression and encryption change how files are
  written, not the phases above. A slower destination makes the whole
  backup, and so the time the backup lock is held, longer. See
  [Take a streaming backup](take-streaming-backup.md) and
  [xbcloud binary overview](xbcloud-binary-overview.md).
