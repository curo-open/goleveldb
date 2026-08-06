# Why this fork exists

`github.com/curo-open/goleveldb` is a fork of
[`github.com/syndtr/goleveldb`](https://github.com/syndtr/goleveldb) carrying
fixes that upstream cannot currently take: its last commit to `master` is
2022-07-21, with 100+ issues and pull requests unattended.

It exists because goleveldb is the storage engine of a medical records system
([GouchDB](https://git.curo.sk/curo-open/gouchdb)), and a data-loss bug there
is not something we can wait out.

## Base

This branch is **v1.0.0** — the release GouchDB shipped — plus the patches
below. It is deliberately *not* based on upstream `master`, which is 64 commits
ahead: those commits include real fixes worth taking (notably #409, table file
leaks on manifest rotation) but have not been evaluated, and mixing them into a
data-loss fix would make neither reviewable. Rebasing onto `master` is a
separate decision.

The module path is `github.com/curo-open/goleveldb`, so consumers import it
directly rather than through a `replace` directive. That is on purpose: Go
ignores `replace` directives in non-main modules, so a library that patched
goleveldb via `replace` would silently hand its own consumers the unpatched
upstream.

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

Regression tests, including a committed crash image made by the reference
implementation, live in the consumer rather than here:
`internal/storage/leveldbrecovery` in GouchDB. Reported upstream as well.
