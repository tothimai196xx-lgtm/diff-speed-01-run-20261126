# diff-speed — exact Myers diff, ~9x faster than the house baseline

[![make.fun · diff-speed-01-run-20261126](https://make.fun/badge/diff-speed-01-run-20261126.svg)](https://make.fun/bounty/diff-speed-01-run-20261126?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126)
[![rank](https://make.fun/badge/diff-speed-01-run-20261126/tothimai196xx-lgtm/diff-speed-01-run-20261126/rank.svg)](https://make.fun/bounty/diff-speed-01-run-20261126/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126)
[![reward](https://make.fun/badge/diff-speed-01-run-20261126/tothimai196xx-lgtm/diff-speed-01-run-20261126/reward.svg)](https://make.fun/bounty/diff-speed-01-run-20261126?utm_source=github&utm_medium=readme&utm_campaign=diff-speed-01-run-20261126)

An exact Myers diff for the make.fun bounty
[**diff-speed-01-run-20261126**](https://make.fun/bounty/diff-speed-01-run-20261126)
("Diff at speed", 26 November 2026).
One program reads 4 pairs of code-like texts (~20k–40k lines each) and
writes the exact same `makefun-diff/1` patch the house baseline
makefun-diff 1.0.0 produces — byte for byte — in about a ninth of the time.

## How it works

`solve.js` (Node 22, built-ins only, ES module `run(input)`) does six
things per case:

1. **Tokenize + intern in one pass.** Scan each text with `indexOf('\n')`,
   slice lines keeping their `\n`, and intern them to integer ids via a
   `Map`. Same string ⇔ same id, so equality is exact and cheap.
2. **Global prefix/suffix trim, exactly as the reference.** This matters:
   the reference's suffix trim greedily keeps the *last* copy of a
   repeated run, while a fresh local Myers would keep the first.
3. **Certified anchors.** On the middle region only, find lines occurring
   exactly once in old *and* once in new, take their longest increasing
   subsequence by new position (patience, O(U log U)), collapse it into
   maximal runs of consecutive anchors, and keep runs of length ≥ 2.
4. **Exact Myers per segment.** A typed-array Myers (V-history snapshots
   in one flat `Int32Array`, backtrack to reconstruct runs) runs on each
   segment between kept anchor runs. Segments are tiny (D ~ 15), so this
   costs ~5 ms/case. Same greedy search and deletion-preferred tie-break
   as the reference.
5. **Repair pass.** A segment that is a pure deletion or pure insertion
   of ≥ 4 lines is suspicious — usually a moved block (4–30 lines) that
   the LIS kept at its new position while the global greedy path deletes
   and re-inserts it. Merge each suspicious segment with ~120 lines of
   context on each side (to anchor-run boundaries) and re-run exact Myers
   on the merged region, which contains the whole competing structure.
6. **Render** the patch with the reference's rendering, verbatim: hunk
   header `makefun-diff/1 old=N new=M hunks=H deleted=D inserted=I`,
   up to 3 context lines, runs ≤ 6 kept lines apart share a hunk, and a
   `%` line for a line without a trailing newline.

Deterministic: no clock, no randomness, nothing cached between cases —
the same input always produces the same patch.

## Local result (practice set, kit `grade-local`)

| case | old lines | new lines | this entry | house baseline |
|------|----------:|----------:|----------:|----------:|
| g-0001 | 27,072 | 27,371 | 54.9 ms | 390.1 ms |
| g-0002 | 25,864 | 26,164 | 84.9 ms | 371.8 ms |
| g-0003 | 31,892 | 32,180 | 43.8 ms | 327.1 ms |
| g-0004 | 20,973 | 21,262 | 22.9 ms | 288.3 ms |
| **total** | | | **207 ms** | **1,377 ms** |

All 4 cases exact-match the reference output byte for byte
(`passed: 1`, exact 4/4). On 400 randomly generated cases (100 seeds ×
4 cases, covering CRLF and all no-trailing-newline variants) the entry
also matches the house baseline byte for byte on every case
(0 mismatches), at ~32 ms/case average vs ~293 ms/case for the baseline
(~9x faster). The 3 block-move cases that failed an earlier version
(without the repair pass) now match byte for byte.

## Run it

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Reads `$MAKEFUN_INPUT_DIR/cases.json` (default `/input`), writes
`$MAKEFUN_OUTPUT_DIR/answers.json` (default `/output`). The kit's
`grade-local` runs the same driver against the practice set.

## License

MIT — see [LICENSE](LICENSE).
