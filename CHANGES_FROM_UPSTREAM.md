# Changes from upstream

This repository, `research-software-systems/bbp`, is the SCEC Broadband Platform
([SCECcode/bbp](https://github.com/SCECcode/bbp), BSD-3-Clause) with a small number of
documented changes of ours on top. It is not a SCEC release. We use this build until
SCEC releases equivalent fixes, then rebase onto that release and drop our copies.

Each change below says what it fixes, why we need it, what it touches, how it was
tested and where it stands upstream. Any pull request to SCEC is opened by the
maintainer of this fork personally.

## Base

| | |
|---|---|
| Upstream | `https://github.com/SCECcode/bbp`, branch `dev` |
| Base commit (merge base) | `8358eaa` (SCEC `dev`, 2026-12-16, "Added Python 3.15 to test matrix, updated srf_downsampler to use double precision"), merged in by `7f33bb8` (our policy: take every SCEC fix first). Previous base `1e315f6118073c93423c49b7703b49a3f98dc1b0` (2026-06-23), the base of build `f0d569a` (version `dev-2026.07`) |
| Our branch | `t285-scec-dev` (to become `dev` when version `dev-2026.12` ships); last code change `2363f08` (BBP-RSS-5), on the merge `7f33bb8`. Version `dev-2026.07` is build `f0d569a` on base `1e315f6` |
| Upstream checked | 2026-12-16: SCEC `dev` at `8358eaa`, 0 commits past the base. The 24 SCEC commits merged (GP 5.6.3 with new reference files, double-precision SRF downsampling, `eigh`, gcc 14/15, C23) fix nothing BBP-RSS-1 to 4 fix, so ours stay on top |

## How changes are referenced

Each change of ours has an id in the table below (`BBP-RSS-n`). Commit messages and these
notes cite only those ids and a plain reason; they do not refer to private trackers or
repositories. (Commits before 2026-12-18 still carry such references; history is not rewritten.)

## Changes carried

| Id | Commit | Summary | Files | Upstream |
|---|---|---|---|---|
| BBP-RSS-1 | `b35667b` (merged by `10131b6`) | BBToolbox makefile honours `CFLAGS` / `FFLAGS` | `bbp/src/sdsu/bbtoolbox/makefile` | Not offered |
| BBP-RSS-2 | `52cfe03` (merged by `f0d569a`) | `raytracing_`: bounds check before array access, 72 two-clause sites | `bbp/src/sdsu/bbtoolbox/ray3DJHfor.c` | Not offered |
| BBP-RSS-3 | `0f74fca` (merged by `f0d569a`) | `raytracing_`: `time0` allocation and its init loop agree on the float count | `bbp/src/sdsu/bbtoolbox/ray3DJHfor.c` | Not offered |
| BBP-RSS-4 | `8313a5e` (merged by `f0d569a`) | `raytracing_`: bounds check before array access, 48 three-clause diagonal sites | `bbp/src/sdsu/bbtoolbox/ray3DJHfor.c` | Not offered |
| BBP-RSS-5 | `2363f08` | `syn_1d`: a peak time a rounding error below zero is read as zero | `bbp/src/ucsb/Syn1D/syn_1d.f90` | Not offered |

BBP-RSS-2, 3 and 4 are needed together: with any one missing, `method=SDSU` jobs still
crash in `BBtoolbox.exe`. BBP-RSS-1 changes no default and is a build convenience.

### BBP-RSS-1: BBToolbox makefile honours CFLAGS / FFLAGS

- **Problem.** `sdsu/bbtoolbox/makefile` hard-coded `-O0` in both the C and Fortran
  recipes and never read `CFLAGS` or `FFLAGS`, so `make FFLAGS="-fsanitize=address ..."`
  silently built an uninstrumented binary (it then failed to link with undefined
  `__asan_*` symbols).
- **Change.** `CFLAGS ?= -O0`, `FFLAGS ?= -O0`, used in place of the literal. The default
  build is unchanged.
- **Why we need it.** Building BBToolbox with AddressSanitizer is how BBP-RSS-3 and 4
  were found.
- **Test.** Default build compiles as before; an ASan build links and runs.

### BBP-RSS-2: bounds check before array access (72 sites)

- **Problem.** `ray3DJHfor.c` guarded its finite-difference stencils as
  `if ( time0[index-nxy] < 1.e9 && X2>0 )`. `&&` evaluates left to right, so the array is
  read before the bounds check meant to guard it. When the expanding front reaches a
  model wall the index runs before the start of `time0`, and `BBtoolbox.exe` exits with
  SIGSEGV (rc 139) after `Completed radius = 10`, ending every `method=SDSU` run.
- **Change.** The 72 two-clause sites rewritten to test bounds first:
  `if ( X2>0 && time0[index-nxy] < 1.e9 )`. Same terms, reordered.
- **Test.** Compiles at `-O0` with identical warnings and object size. On its own it
  does not fix SDSU (see BBP-RSS-3 and 4). Crash analysis: bbpapi
  `docker/patches/README.md`.

### BBP-RSS-3: time0 allocation and init loop agree

- **Problem.** `time0 = malloc(4*nxyz*1.25)` and `for (i=0; i<nxyz*1.25; i++)` truncate a
  fractional `nxyz*1.25` differently (for example `nxyz = 599886` gives 749857.5 floats),
  so the loop's last iteration writes 4 bytes past the allocation. Confirmed with ASan on
  a real SDSU job's inputs: heap-buffer-overflow WRITE of size 4.
- **Change.** The float count is computed once in integer arithmetic, rounded up
  (`nxyz + nxyz/4 + 1`), and used for both the allocation and the loop bound.
- **Test.** ASan run on the same inputs reports no overflow at this loop.

### BBP-RSS-4: bounds check before array access (48 more sites)

- **Problem.** The same defect as BBP-RSS-2 at 48 three-clause diagonal stencils, for
  example `if(time0[index-nx] < 1.e9 && time0[index+nxy-nx] < 1.e9 && time0[index+nxy] < 1.e9 && X2<nz-1 && X1>0)`,
  which the first rewrite's pattern did not match. ASan: heap-buffer-overflow READ 232
  bytes before `time0`, at what was line 1271.
- **Change.** The two bounds terms moved to the front of each chain. Checked by script:
  each site keeps the same five terms, and no `if(time0[...]` site remains.
- **Test.** With BBP-RSS-2, 3 and 4 applied, SDSU scenario jobs at three geometries
  (different stations, magnitudes and hypocentre-to-wall distances) run to completion
  through bbpapi, where each failed before.

### BBP-RSS-5: a peak time a rounding error below zero

- **Problem.** The UCSB rupture generator, `ffsp_dcf_v2`, shifts its random peak times
  (fractions of the rise time) so that the smallest is 0 (`random_slip_am_C`). In single precision the smallest can come
  out as about -1e-8 instead; whether it does depends on the compiler. `syn_1d` stops
  when a peak time is negative, but with exit code 0, so the run fails one step later, in
  `stitch`, with nothing that names the cause.
- **Change.** For source function type 8, `syn_1d` reads a value between -1e-6 and 0 as
  0. A larger negative value still stops the run.
- **Why we need it.** Built with gfortran 13, 18 of 136 trial ruptures (17 earthquakes of
  SCEC's validation set, 8 seeds each) had such a value, in 7 of the earthquakes, and so
  could not finish; lowest -1.8e-8. Built from release 22.4.0 with gfortran 8, none of 136.
- **Test.** The Parkfield and Ridgecrest 19C validation runs, which failed, finish. The
  Chino Hills and Whittier Narrows runs, which worked, give byte-identical records,
  response spectra and goodness-of-fit files.

## Accepted upstream

| Commit | Summary | Status |
|---|---|---|
| `3b5a081` (2026-03-14) | Fix SDSU ray tracer buffer overflow (`timefile` / `velfile` allocations, missing `<stdlib.h>` / `<unistd.h>`) and modernize Python tests | In SCEC `dev` |

## Notes for the next rebase

- SCEC's `9966d79` and `b556e6a` (2026-12-04, C23 declarations) edit `ray3DJHfor.c`, the
  file BBP-RSS-2, 3 and 4 change. Expect conflicts there; check each site still tests
  bounds first after resolving.
- There is no automated SDSU test in this fork or in bbpapi. A rebase is verified the
  way BBP-RSS-4 was: an ASan build of BBToolbox, then SDSU jobs at several geometries.
- bbpapi `docker/patches/*.patch` are the same four changes as patch files, kept for
  review. The engine image is built from this branch, not by applying them.

## Adding a change

Give it the next id (`BBP-RSS-<n>`), add a row and a section above (problem, change,
why we need it, test, upstream status), and update the last code change under *Base*.
Then update `UPSTREAM.json` to match: its base commit and its `changes` list are what the
bbpapi image build copies into `BUILD_PROVENANCE.json`, and what `/v1/catalog/versions`
and each job's `engine.upstream` report. Drop an id from both files when SCEC releases the
fix and we rebase onto it.
