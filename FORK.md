# Why this fork exists

`github.com/curo-open/goleveldb` is a fork of
[`github.com/syndtr/goleveldb`](https://github.com/syndtr/goleveldb) carrying
fixes that upstream cannot currently take: its last commit to `master` is
2022-07-21, with 100+ issues and pull requests unattended.

It exists because goleveldb is the storage engine of a medical records system
([GouchDB](https://git.curo.sk/curo-open/gouchdb)), and a data-loss bug there
is not something we can wait out.

The module path is `github.com/curo-open/goleveldb`, so consumers import it
directly rather than through a `replace` directive. That is on purpose: Go
ignores `replace` directives in non-main modules, so a library that patched
goleveldb via `replace` would silently hand its own consumers the unpatched
upstream.

## Base

This branch is upstream commit
[`2ae1ddf`](https://github.com/syndtr/goleveldb/commit/2ae1ddf74ef7) (2021-08-19,
"Updated snappy version") plus the patches below.

It is deliberately **not** based on upstream `master`, and no longer on the
`v1.0.0` tag either.

### Why not `v1.0.0`

`v1.0.0` is from 2019 and misses eight upstream fixes that touch code GouchDB
actually exercises. All of them are contained in `2ae1ddf`:

| upstream | what | why it matters here |
|---|---|---|
| [#316](https://github.com/syndtr/goleveldb/pull/316) | Windows read-only open adds `FILE_SHARE_WRITE` | GouchDB opens databases read-only and ships on Windows; without this the open fails when another handle holds the directory |
| [#320](https://github.com/syndtr/goleveldb/pull/320) | `Snapshot.Get`/`Has`/`NewIterator` touched `snap.db` before checking `released` | `Close` nils `db`, so `ErrSnapshotReleased` was never returned — it was a nil dereference instead. GouchDB uses `GetSnapshot` |
| `eb13543` | `fsync` after writing a new manifest | without it a crash between the manifest write and the `CURRENT` update leaves a manifest holding one incomplete record, and the next open reports it as corrupt |
| `7581283` | data race on `session.stNextFileNum` in `markFileNum`/`reuseFileNum` | GouchDB's test suite runs under `-race` |
| `c8392d1` | `DB.Stats` skipped levels with no tables and no compaction time | the reported `LevelSizes`/`LevelDurations` indices did not correspond to level numbers, which GouchDB exposes verbatim in `/_stats` |
| `ab84d19` | oversize file reference in the version ref loop | |
| `5c35d60` | `filterWriter.baseLg` should be unsigned | |
| [#317](https://github.com/syndtr/goleveldb/pull/317) | `pickCompaction` via binary search | |

None of these change the on-disk format. `DefaultFilterBaseLg` is 11, the same
value `v1.0.0` hard-coded as `filterBaseLg`, so SSTable filter blocks are
written identically and PouchDB compatibility is unaffected.

### Why not `master`

`master` is 18 commits beyond `2ae1ddf`, and that range is where the risk is.

The June 2022 batch rewrote the cache (`4bbca4e`) and the merged iterator
(`678c1e8`). The cache rewrite introduced
[#418](https://github.com/syndtr/goleveldb/issues/418): `Cache.Close` clears
`mHead` under the write lock, and the newly added `Cache.GetStats` reads
`len(mHead.buckets)` without the lock or the closed check every other exported
method takes. It is reachable from `DB.Stats`, which GouchDB calls from its
statistics endpoints while databases can be closed concurrently — a nil
dereference that takes the process down. Reproduced on `master`:

```go
c := cache.NewCache(cache.NewLRU(2))
c.Close(false)
_ = c.GetStats() // panic: nil pointer dereference
```

`v1.0.0` and `2ae1ddf` have no `GetStats` at all, so neither can hit it.

Both large consumers avoid that range too: go-ethereum pins `2ae1ddf`, and
cosmos-sdk pins `master` with a `replace` back to `2ae1ddf` commented
`// replace broken goleveldb`.

The rest of the range is either unusable here or a wash. `afa5311` adds
`MaxManifestFileSize` to rotate manifests, and
[#409](https://github.com/syndtr/goleveldb/pull/409) fixes a table file leak
that rotation introduced. Measured on real GouchDB tenants, manifests run
0.2–6.5 MB against a 64 MiB default threshold, so rotation would never trigger
and taking both would add code paths for no gain. The remainder is test
hygiene, `manualtest`, a Go version bump, and a `MakeBatchWithConfig` API we do
not use.

Moving to `master` remains a separate decision, and needs a fix for #418 first
(offered upstream as
[#456](https://github.com/syndtr/goleveldb/pull/456)).

## Patches

### Journal recovery drops records the reference implementation reads

`decodeBatchToMem` rejected any journal batch whose sequence number was below
the sequence recovery had already reached, reporting it as `invalid sequence
number` — a corruption error. Because `opt.StrictJournal` is set by neither
`DefaultStrict` nor `NoStrict`, `recoverJournal` skipped those batches and
carried on, so committed records vanished with no error and no signal an
application could see. Worse, the read-write path then commits a new manifest
and deletes the journal, making the loss permanent for every later reader.

Journals written by the reference C++ LevelDB contain such batches routinely.
`VersionSet::LogAndApply` stores `last_sequence_` — the live counter — in every
manifest edit, while `DBImpl::CompactMemTable` records `log_number` as the
journal *still being written*; the flush runs with the database lock released,
so concurrent writes advance the counter before the manifest is written. The
manifest therefore names a journal whose first batch is older than the
manifest's own sequence. `DBImpl::RecoverLogFile` replays all of them anyway and
only raises its running maximum.

goleveldb's own writers never produced this shape, because a goleveldb memtable
flush records `frozenSeq` — the sequence at rotation — rather than the live
counter. Only foreign-written directories were affected, which is exactly the
case of reading a database PouchDB or any C++ LevelDB wrote.

Measured on a crash image produced by killing a `leveldown` writer: the
reference recovers 20 000 records, unpatched goleveldb 19 980, and after
unpatched goleveldb has opened it read-write the reference agrees with 19 980.

The fix accepts those batches and takes the maximum sequence rather than the
last one seen, matching `RecoverLogFile`. Upstream's full test suite passes.

Regression tests live in `leveldb/db_journal_recovery_test.go`: a LevelDB
directory built by hand in the shape the reference implementation leaves
behind, with the manifest's last-sequence field as the only variable. No data
from any real database. GouchDB additionally carries a test against a committed
crash image made by the reference implementation, in
`internal/storage/leveldbrecovery`.

Offered upstream as [#455](https://github.com/syndtr/goleveldb/pull/455). The
same symptom is reported upstream as
[#452](https://github.com/syndtr/goleveldb/issues/452).

## Version history

| tag | base | contents |
|---|---|---|
| `v1.0.0-curo.0` | `v1.0.0` | module path rename only |
| `v1.0.1-curo.1` | `v1.0.0` | + journal recovery fix |
| `v1.0.2-curo.0` | `2ae1ddf` | + the eight upstream fixes above, + journal recovery fix with in-repo regression tests |
