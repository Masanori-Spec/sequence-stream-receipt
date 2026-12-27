# SequenceStreamReceipt

[配布ZIPをダウンロード](./SequenceStreamReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline workbench for bounded synthetic Java SequenceInputStream member boundaries, byte provenance and closure. Compare an old sequence of permitted operations and candidate alternatives against explicit observations, then select a minimum edit vector and export reproducible JVM evidence. Fixed in-memory bytes only; no real files, networking, object deserialization, external resource access, custom user stream, or real service.

## Why

One bulk read may return fewer bytes at a member boundary even when later members contain data. readNBytes, skip and readAllBytes can cross boundaries. A member's final byte may be consumed before a later EOF probe closes it. available reflects the current member, not total concatenated data. Explicit close closes remaining members without reading their bytes. DataReadBoundaryReceipt covers primitive reads of a single stream; PushbackCursorReceipt unread; LineNumberReceipt Reader state. This tool focuses on multiple-member ownership, enumeration requests, byte origins and closure.

## Quick start

Python 3 and validated Linux OpenJDK 21.0.13.1 (Java source-file launcher). No packages, accounts or network.

    python3 -B sequence_stream.py plan examples/01-bulk-does-not-span-members.json --out receipt.json --export replay
    python3 -B sequence_stream.py check examples/01-bulk-does-not-span-members.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir replay-output

Use fresh output paths only. Exit 0 match/repair, verified check/replay; 2 invalid input/tampered receipt; 3 HOLD. Self-contained replay source/fixture exported.

## Fixture and operations

Fixture members: 0–6 fixed lowercase even-length hex byte strings, max 16 bytes each. Empty members allowed. dest: 0–16 bytes lowercase hex, mutable synthetic destination buffer. ctor enum or pair; pair requires exactly two members. Each member is a new ByteArrayInputStream subclass with a recording successful close method; positions and remaining are observed directly from synthetic member state, not reflection. Enumeration records requested element indices; the pair constructor has no observable enumeration and requests=null. No close failures or arbitrary InputStreams.

Fixed op/off/count:
- available, read_one, mark_supported, close, reset, noop use off=0,count=0. reset invokes the actual unsupported InputStream.reset, not a reopen.
- bulk uses read(dest,off,count); full uses readNBytes(dest,off,count). null_bulk/null_full pass null for the corresponding call. Off −2..18, count −4..100, including deliberately invalid slices.
- read_blob calls readNBytes(count); skip/skip_exact call skip / skipNBytes(count); mark calls mark(count). Off=0,count −4..100.
- read_all calls readAllBytes; transfer calls transferTo on a fresh in-memory ByteArrayOutputStream, also recording bytes transferred. Off/count=0.

Each stage records actual positions, remaining bytes per member, dest, exact close log/counts, actual enumeration requests, available, result (int, long decimal string, bytes hex, exception class, void or bool), payload from reads/transfer, delivered cumulative bytes and markSupported. Derived active member is inferred from successful close prefix, total_open_remaining excludes closed/discarded bytes, closed_unread_bytes records discarded bytes, origins give [member, start, exclusive end] of consumed bytes including skips; step_skipped is actual consumed minus delivered payload size for that step. writes reports destination offsets for positive returned bulk/full count, even if data equals the original byte. Step close/requests distinguish end consumption from explicit EOF observation. All are deterministic for these fixed successful-close streams; exception class not wording.

Terminal SequenceInputStream bulk read can return -1 before checking buffer/offset/length, even count=0, while InputStream.readNBytes validates first and returns 0 for valid zero length. Before terminal EOF detection, a zero-length bulk call returns 0 and does not advance exhausted or empty members. EOFException from skipNBytes can leave bytes consumed and members closed; error is a measured observation and later steps continue. No generalized behavior for other InputStream implementations, close failures, concurrent use or resource-safety claim.

## Planner

Version 1: steps 1–12 (old plus choices 1–5 unique, first candidate); fixtures 1–4; views 1–60 (id,fixture,stage 0 initial,metric,target old/candidate/soft). Hard views preserve selected observation, at least one required; soft used for tie-break. Specify member closure, returned byte counts, exact bytes, writes and relevant intermediate stages. Objective changed step sites, changed declared views vs candidate, then choice vector. Complete all candidates at first feasible depth. Cap, unsupported runtime, native/model discrepancy, invalid old evidence or no solution HOLD without export. Bounded fixtures/choices do not establish universal stream equivalence.

Primary docs: [SequenceInputStream](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/SequenceInputStream.html), [InputStream](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/InputStream.html), [ByteArrayInputStream](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/ByteArrayInputStream.html). Original local implementation, MIT and inherited notices. See VALIDATION.md, verification JSON and tests/oracle.py, tests/matrix.py, tests/release.py.
