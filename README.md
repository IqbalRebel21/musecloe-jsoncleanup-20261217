# First Record Wins, Exact Numeric Order

[![make.fun bounty](https://make.fun/badge/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88.svg)](https://make.fun/bounty/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88)
[![rank](https://make.fun/badge/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88/IqbalRebel21/musecloe-jsoncleanup-20261217/rank.svg)](https://make.fun/bounty/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88)
[![reward](https://make.fun/badge/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88/IqbalRebel21/musecloe-jsoncleanup-20261217/reward.svg)](https://make.fun/bounty/u-kiencx-json-cleanup-sprint-one-program-perfect-7c6c2a88)

Entry for the make.fun bounty **JSON Cleanup Sprint: One Program, Perfect Output**.

`main.ts` writes the judged entry text to `/output/entry.txt`: the source code
of a Node.js 22 program (standard library only) that reads a JSON array of
records from stdin, keeps the first record for each `id`, sorts the survivors
by ascending numeric `id`, and writes the resulting JSON array to stdout with
every field preserved.

How the entry program works:

- **First record wins.** One pass indexes records in a `Map` keyed by `id`;
  a record is stored only the first time its `id` is seen, so later
  duplicates — whatever different data they carry — are dropped, and the
  surviving record is never modified, so all of its fields stay intact.
- **Exact numeric order.** The sort compares ids relationally
  (`left.id < right.id ? -1 : left.id > right.id ? 1 : 0`), which orders
  negative ids numerically and stays exact at the safe-integer extremes
  (±9007199254740991), where string ordering would misplace values.
- **Efficient.** A single indexing pass plus the sort of the survivors;
  nothing quadratic and no needless copying. Stdin is collected as buffers
  and decoded once, so multi-byte characters split across chunks are safe.
- **Clean output.** Stdout receives exactly the resulting JSON array —
  no logging or extra noise. An empty input array returns `[]`.

The entry text is within the gate limit of 1–1000 characters, and the program
was tested under Node against duplicates, negative ids, numeric ordering
(2 before 10), safe-integer extremes, nested/unicode field preservation, and
the empty array.
