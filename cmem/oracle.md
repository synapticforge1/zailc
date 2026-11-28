# The oracle: zilc and upstream Fil-C

zailc is right when it reproduces what zilc produces, and zilc is right because it runs upstream
Fil-C's own pass and runtime (zilc's `cmem/testing.md`: its corpus has 0 unexplained output
differences from native Zig, and Fil-C's 7,003 tests pass through its patched clang exactly as
through stock).

🔁 **2026-11-05:** zilc moved to Fil-C **0.687** and released `v0.15.2-0.687.1` on 2026-10-27
(workspace C23: Fil-C's suite 0 differences on 7,269 tests, gate 8/8, corpus 78/78 ×4); its oracle
trees are now `~/zilc-work/tools/filc-0.687-linux-x86_64` (stock) and `filc-0.687-zilc`
(patched), with 0.686's still installed. Everything below and every result in `testing.md` is
zailc's **0.686** record; a comparison against zilc today is against 0.687. Since steps 2–3 moved
to zilc (C24), the step-2 rows below describe how zailc checked its own 0.686 work; zilc's
`testing.md` holds the current checks for that track.

🧱 **From the clean slate on (owner, 2026-11-05): how zailc uses zilc as its oracle.** zailc is a
new implementation on the latest Zig, so the comparison is across Zig versions and is of
RESULTS, never bytes:

Each item: **what zailc takes from zilc** — how it is used.

- **zilc's test programs and examples (`tests/basics`, the gate's cases, its examples), Zig 0.15.2** —
  translated into the latest Zig (0.17.1): a port, since the standard library and build API changed
  *the comparison:* the translation, built by zailc, gives zilc's result: same output (one stream, addresses
  and pids normalised), same exit code, same safety trap at the same source line

- **zilc's recorded results (gate, corpus, Fil-C's suite, `compare-chains.ts`)** — the expected answers
  *the comparison:* a translation counts only once it matches; a difference is classified (a translation slip,
  a zailc defect, or a recorded departure such as W-10) before it is accepted

- **each new zilc release (a new Fil-C)** — new tests and results to translate
  *the comparison:* the same, again

Byte-level comparisons (the step-2 rows below) remain how zailc checked its own 0.686 work; they
do not apply to the clean-slate implementation.

## What is compared, per kind of piece

Each item: **piece** — the oracle's output.

- **a generated file (`filc_native.h`, `filc_native_forwarders.c`)** — Ruby's output from the pinned Fil-C
  tree
  *the comparison:* `cmp`: byte-identical. SHA-256 pinned in the Zig tests; `tools/gen/verify-forwarders.ts`
  reruns Ruby

- **a generated header tree (`yolo-include`)** — musl's `./configure && make install-headers` on the pinned
  `projects/yolomusl`
  *the comparison:* `diff -r`: identical trees (`tools/gen/verify-musl-headers.ts`)

- **compiler-rt (step 2)** — the release tarball's `libyolort.a` (167 members, built by GCC 11.4),
  `crtbegin.o`, `crtend.o`
  *the comparison:* as yolo musl: members in order, defined globals with binding, undefined except W-8's
  compiler-rt sets (ratcheted), compile-unit names (none on either side); two `_Float16` definitions only in
  ours (W-10's departure, ratcheted); `tools/runtime/verify-compiler-rt.ts`

- **yolo musl (step 2)** — the release tarball's `libyoloc.a` (1,343 members, built by GCC 12.3), `crt1.o`
  `Scrt1.o` `rcrt1.o` `crti.o` `crtn.o`, `libyolom.a`
  *the comparison:* member by member IN ORDER (names repeat, so position pairs them): defined globals with
  their binding equal; undefined equal except the GCC-vs-clang set (W-8, ratcheted); compile-unit names equal
  (the one empty translation unit excepted, ratcheted); `tools/runtime/verify-yolomusl.ts`

- **a compiled runtime object (step 2)** — the release tarball's objects, built by upstream
  (`pizfix/lib/libpizlo.a` members `pas-pizlo-release-*.o`, `filc_crt.o`, `filc_mincrt.o`, `libyolounwind.a`)
  *the comparison:* the set of DEFINED global symbols per object must be equal; undefined-symbol differences
  only as listed in `KNOWN_UNDEF_DIFFS`, and every upstream object needs one of ours
  (`tools/runtime/verify-libpas.ts`; the why of this level: `design-decisions.md`). Then behaviour: link, run,
  trap; zilc's corpus and Fil-C's test suite against zailc's objects

- **runtime behaviour (step 2)** — the same Fil-C-compiled program statically linked against the release
  tarball's runtime, by the driver's own link line
  *the comparison:* identical output (stdout and stderr, one stream; pid and ASLR addresses normalised) and
  exit code, plus the expected exit; the link map proves which runtime each binary got
  (`tools/runtime/link-run.ts` with `tests/link/`; `tools/runtime/corpus-run.ts` with zilc's `tests/basics`,
  built by zilc; both through `tools/runtime/lib/two-runtimes.ts`). A program whose two stock runs differ is
  compared by shape (digits masked), as zilc's `compare-output.ts` does. A RECORDED departure (`// departure
  W-n: stock exit N`) is pinned on both sides instead: ours as expected, stock as the defect records

- **IR after the pass (step 3)** — Fil-C's clang on the same input module (`-S -emit-llvm` after the pass)
  *the comparison:* textual diff modulo names, then behaviour: zilc's corpus and Fil-C's suite

## Where the oracle lives on the development machine (inside WSL)

Each item: **what** — path.

- **Fil-C source, FULL tree (cosmo flavour, built)** — `~/zilc-work/filc-cosmo`
  *identity:* `163fae598eaf249b74065b0156f3a7e7ba8c0e5a` = v0.686; `build/bin/clang`, `pizfix/`. **The default
  source tree for zailc's tools**

- **Fil-C source, musl flavour** — `~/zilc-work/filc-src/repo`
  *identity:* same commit, but a PARTIAL checkout (no `libpas/src/libpas/generate_pizlonated_forwarders.rb`);
  not usable as the generator oracle

- ****Fil-C release tarball** (musl flavour, upstream-built)** — `~/zilc-work/tools/filc-0.686-linux-x86_64`
  *identity:* `pizfix/lib/libpizlo.a` (183 members: 178 `pas-pizlo-release-*.o` + 5 `fil-pizlo-*.o`),
  `filc_crt.o`, `filc_mincrt.o`, `libyolounwind.a`, `libyoloc.a`, `libyolort.a`, crt files;
  `pizfix/os-include`, `pizfix/stdfil-include` (but NO `yolo-include`: that is generated). **The object
  oracle, and the `-Dpizfix` for `zig build libpas`**

- **musl header oracle** — `~/zailc-work/ref/yolomusl/out/include` (the 2026-10-22 tree: `work/ref.tar.gz`)
  *identity:* produced by `verify-musl-headers.ts` from the pinned tree with the host clang (`config.mak`
  there records configure's flag set, useful for the yolo musl library item)

- **Fil-C prebuilt (stock)** — `~/zilc-work/tools/filc-0.686-linux-x86_64`
  *identity:* the release tarball

- **Fil-C with zilc's patches (built)** — `~/zilc-work/tools/filc-0.686-zilc`
  *identity:* zilc's `tools/filc/patch-*.ts`

- **Zig 0.15.2** — `~/zilc-work/tools/zig-0.15.2/zig`
  *identity:* `zig version` → `0.15.2`

- **zilc** — the sibling checkout `../zilc`, seen from WSL under `/mnt/<drive>/…` (the real path:
  `local/environment.md`, gitignored)
  *identity:* `v0.15.2-0.686.1` published 2026-10-05

- **Ruby (for the generator oracle)** — `/usr/bin/ruby`
  *identity:* 3.3.8

zailc's own work area is `~/zailc-work` (`WORK`): `ref/` holds oracle outputs (rebuilt by the verify tools;
the 2026-10-22 copy is `work/ref.tar.gz`, gitignored), `gen/` and `out/` zailc's, the Zig caches Zig's.

## Reference values (Fil-C v0.686)

| file | lines | bytes | SHA-256 (Ruby 3.3.8, 2026-10-08) |
| --- | --- | --- | --- |
| `filc_native.h` | 493 | 45,366 | `8dbba1005797433f44f5487c6edd43d4ec17193e22cc1b0d257166aa98d15510` |
| `filc_native_forwarders.c` | 24,139 | 976,926 | `aa72d0dd1354db9acd4fbe99ae03417936a99f735fd4fdf5225bdccd072c595c` |

These match the files checked into the built cosmo tree (`libpas/src/libpas/`), generated there
on 2026-10-05 by upstream's own Makefile, so the oracle is upstream's build, not just a rerun.
