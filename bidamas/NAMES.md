# The bidama name ledger

Every bidama and level in this repository has a row here, carried from pleme-io/blue's `bidamas/NAMES.md` when the bidama moved.

## Moved names

| bidama | old | new | since |
|---|---|---|---|
| `kuzushi` | `meet` | `shuugou::intersection` | 0.1.0 |
| `kuzushi` | `count_of` | `retsu::count_of` | 0.1.0 |
| `kuzushi` | `has_lambda?` | `kuzushi::holds_head?` | 0.1.0 |
| `kuzushi` | `has_gcall?` | `kuzushi::holds_head?` | 0.1.0 |
| `kuzushi` | `has_failed_check?` | `kuzushi::holds_head?` | 0.1.0 |

## The ledger

| name | kanji | gloss | swept | verdict | note |
|---|---|---|---|---|---|
| `kuzushi` | 崩し | breaking down — blue's core forms taken apart into A-normal form, where every call's arguments are atoms and every intermediate value is named by a `let`, plus an interpreter for the result, so a compiler pass can be checked against the tree-walker on the same program (`docs/PURE-BLUE.md` B1) | 2026-11-18 | KEEP | Swept 2026-11-18 with `rg --no-ignore -w -i` over ~/code/github/pleme-io: 0 hits, no repo directory, not a bidama. Its own bidama over `junjo`, `kyohi`, `retsu` and `shuugou`, not a level of any of them. |
