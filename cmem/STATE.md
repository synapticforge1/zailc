# STATE: zailc

Updated: 2026-11-27, at the end of the session

## Version
- Released: nothing; `build.zig.zon` reads `0.1.0` (the first release will be `0.0.1`, the MVP)
- Release gate (`.github/release-gate`): `closed`
- Working branch: `chore/owner-words-2026-11-27`, pushed to GitHub, not merged ("push" vs "merge to main", DD-51)

## Now
- zailc is a clean slate: a new implementation entirely in Zig 0.17.1, with zilc as its reference corpus
- Nothing of the new implementation exists yet; the existing code is the 0.686 history, not a base
- `cmem/` migrated to the memory guide (H38); size check clean but the held ★ copy
- Ready for the drive to leave the dev machine: work-area records in the gitignored `work/`; old branches gone
- The owner's words redefined: "push" sends the branch, "merge to main" merges and prunes (DD-51; C54)

## Review
- Run for: none in progress
- Position: not applicable
- Open issues: 0
- Platforms passed: none yet

## Next
1. H37: rewrite review-process.md to the five classes; `review-issues.md` gitignored; `platforms.md`
2. H37 (d), (e): review set before release; tests out of CI; `surface.ts:5` pointer — own branch, rehearsed
3. Scope stage 1, the zailc compiler on Zig 0.17.1 (open-work.md § S1)

## Waiting on owner
- The `0.0.1` follow-ups: nightly numbering, what the MVP contains
- The ★ best-practices copy (held as is, letter H38)
- The pre-purge commits GitHub still serves by hash: a GitHub Support request
- C54: whether "push" / "merge to main" hold for every project (the workspace amends rule 12) or zailc only

## Read next
- [open-work.md](open-work.md): the open items and the resume point
- [working-rules.md](working-rules.md): the session routine and the owner commands
