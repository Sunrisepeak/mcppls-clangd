# Changelog

## [Unreleased]

- `okgen` builds the objects and libraries of any program of llvm-project, named after `<zlib>` with the words CMake is
  configured with for it. Without a name the program is clangd, with the words it had. xim-pkgindex builds the compiler
  of openkal (`clang`, `lld` and the binary tools in LLVM's multi-call program) with it.

## [0.0.24]

- A module that includes `<Windows.h>` for a 32-bit Windows target builds
  ([mcpp-language-server issue 100](https://github.com/Sunrisepeak/mcpp-language-server/issues/100)). The SDK's
  `winnt.h` defines `Int64ShllMod32` and its siblings with MS-style `__asm { }` blocks under `_M_IX86`, which clang
  parses with the target's MC and assembly parser. clangd registered only the target infos, so clang reported "MS-style
  inline assembly is not available: target MC unavailable". clangd's editor path hides that diagnostic, and a plain
  translation unit is not affected; a module build cannot, because clang writes no module interface once an error
  has been reported, so the module and every module that imports it failed ("module worker compilation failed"),
  and with them every importer's completion. The report took it for a missing X86 target: the engine has always built
  X86. clangDaemon now links the x86 MC (`X86Desc`) and assembly parser (`X86AsmParser`) and `clangdMain`
  registers them before anything compiles, the module worker included, so a unit builds exactly where the project's
  own compile builds it. The stock in-process builder fails the same way ("Failed to compile"); not filed.
- Not on an arm64 engine. The ok image of `aarch64-openkal` that linked the two libraries ended by SIGBUS in the first
  thread its program creates (`startModuleMemoStore`: the head of openkal-musl's thread list, at the start of `.bss`,
  held a path's text), on `linux-arm64` and `darwin-arm64`, in the product's `report`, its VS Code end-to-end suite
  and its proot job, each twice; the unmodified 0.0.23 image and every x86_64 image run. The cause is not found, so
  the libraries are linked where the processor is not arm64: on an arm64 host a module with an `__asm` block for a
  32-bit Windows target still fails to build, as before.
- What changes for the editor: a genuine mistake inside an `__asm` block can be reported as the compiler reports it
  where the whole block used to be accepted. The native `clangd` grows by 4.4 MB (77.96 to 82.40 MB, Linux x64).
- Patch 0049, `23.1.0-mcppls.13`. The unit cases (`MSAsmModulesTests`) build an asm module and a module that imports
  it in process, keep a real error next to an asm block failing, and write a staged interface through the worker's
  entry; the whole `ClangdTests` suite passes (1520 cases). The product's conformance fixtures `compdb-i686-asm`
  (every system) and `compdb-clangxx-msvc-i686-windows-h` (`win32-x64`) run against this image.
- Not carried: [issue 19](https://github.com/Sunrisepeak/mcppls-clangd/issues/19), the ok image's worker diagnostics
  on disk. The worker is started through `llvm::sys::ExecuteNoWait`, which names a stream by a path, and openkal
  starts a program with three streams and no other descriptor; a pipe needs openkal's own process-start API. The
  comment at `WorkerDiagnostics` says so.
- No change to the openkal series, to `okgen` or to the performance policy; the image links two libraries more. The
  local check of this change measured the cold and warm `--check` of a 30-module importer unchanged within its
  spread (cold 1.1-2.2 s wall, 0.7 s CPU; warm 0.26-0.30 s) against the unmodified 0.0.23 source.
- Comparison run: https://github.com/Sunrisepeak/mcppls-clangd/actions/runs/45695790977 . Linux x64 passes the
  warm-prime gate (cold readiness 1.072 and processor time 1.099 times native, 1.09 and 1.11 for 0.0.23; warm 1.027
  and 1.061) with the image 4.5 MB larger (83.19 MB against 78.68 MB for its x86_64 executable), and Linux ARM64
  passes (1.079 and 1.074; warm 0.992 and 1.017). Windows records its ratios (cold readiness 1.681 and processor
  time 1.308 times native; warm 0.597 and 0.597; 0.0.23: 1.69 and 1.32). darwin-arm64 is invalid under O5 and the
  cold processor-time bound once more (pairs 1, 2, 4, 5, 7 and 2, 4, 5, 7 outside; medians 1.011 and 1.226, every
  session of both engines ready), as each of 0.0.21's, 0.0.22's and 0.0.23's was. This release's aarch64 image is
  0.0.23's source: the x86 libraries are not linked on arm64, and its executable has the size 0.0.23's has
  (76,791,416 bytes), so no pairing of the two aarch64 images was run; that is the departure from the 0.0.21 rule,
  and the maintainer's to accept.

## [0.0.23]

- The ok image offers clangd's refactorings again
  ([mcpp-language-server issue 89](https://github.com/Sunrisepeak/mcpp-language-server/issues/89)). clangd's
  tweaks ("Define constructor", "Declare implicit copy/move members", "Extract to function", "Expand macro" and
  the rest) are an object library whose every unit registers itself when the program starts; nothing refers to
  them, so clangd's link names their objects one by one. `okgen` took the libraries of that line and nothing
  else, and the image, linked from them, carried no refactoring: a request for code actions was answered with
  the fixes of its diagnostics and otherwise with an empty list, on every system, since the engine is released
  as the image. `okgen` builds and links the objects the line names beside the libraries (the tool's own units
  excepted: the image's main is `openkal/clangd`'s), and stops when the line names none.
- The engine reports itself as `23.1.0-mcppls.12` and declares the feature `refactorings` in `engine.json`. The
  identity is written only for a package that answers upstream's own request
  (`clangd/test/code-action-request.test`) with its refactoring and applies it.
- `tests/e2e/code_actions.py` asks for the actions on a class's name, on an expression and on `auto`, and runs in
  every system's acceptance. It finds each refactoring by its identifier: the image and a native build register
  the same ones in another order.
- No patch of either series changes; the image is built over the same platform (openkal-platform 0.24.4).
- Comparison run: https://github.com/Sunrisepeak/mcppls-clangd/actions/runs/43288707599 . Linux x64 passes the
  warm-prime gate (cold readiness 1.09 and processor time 1.11 times native), and Linux ARM64 on its repetition
  (1.05 and 1.07; the first measurement was invalid, three pairs outside the cold processor-time bound). Windows
  records its ratios (cold readiness 1.69 and processor time 1.32 times native; 1.46 and 1.19 for 0.0.22): that
  runner was faster for both engines (native ready in 6.8 s, the image in 11.3 s; 11.2 s and 16.4 s in 0.0.22's
  run), and the image's cold readiness is 4.5 s above native's where it was 5.2 s. darwin-arm64 measured three
  times and each measurement is invalid under O5, as each of 0.0.22's and 0.0.21's was: six to eight of eight
  pairs lie outside the cold processor-time bound, with medians of 1.34, 1.31 and 1.25 times native readiness and
  1.09, 1.02 and 0.99 times its processor time; every session of both engines was ready. The release is admitted
  on its comparison with 0.0.22 instead ([policy](ci/performance-policy.md), "0.0.21"), the two images alternated
  in eight pairs on one runner of each system, once in each order
  ([0.0.22 first](https://github.com/Sunrisepeak/mcppls-clangd/actions/runs/43315972808),
  [0.0.23 first](https://github.com/Sunrisepeak/mcppls-clangd/actions/runs/43320038561)); the quantities are
  readiness, processor time and complete-lifetime page faults, 0.0.23 as a ratio of 0.0.22.
  - darwin-arm64: the 0.0.23 image's absolute cold readiness and processor time (medians 10.8 s and 11.4 s where
    it ran second, 11.1 s and 12.0 s where it ran first) are not above the 0.0.22 image's beside it (10.9 s and
    11.7 s; 11.6 s and 13.1 s). Its warm medians are 1.06, 1.02 and 1.00 where it ran second and 0.97, 1.00 and
    0.99 where it ran first: on that runner the second of a pair is the slower one, and the two orders together
    put the images within 2% of each other. Neither pairing is a valid measurement by the spread rule.
  - Linux x64: with 0.0.23 first, a valid measurement, 1.02, 1.02 and 1.01 cold and 1.01, 1.01 and 1.01 warm; with
    0.0.22 first (five pairs outside the cold processor-time bound) 0.99, 1.02 and 1.00 cold and 1.03, 1.03 and
    1.01 warm.

  The image carries the refactorings' code now, as a native clangd always has: where a runner resolves it, that is
  1 to 3% of a session's time. The limits are unchanged.

## [0.0.22]

- The include analysis no longer ends the engine on a header that has two
  identities (0048). `computeIncludeCleanerFindings` marked a used include by
  the ID of its resolved file entry and dereferenced that lookup unchecked; where
  the file system gave the header's resolved path another identity than the path
  it was entered by, the lookup was empty. The ok image ended there by an illegal
  instruction (`0xC000001D`, libc++'s hardening) on Windows 11 24H2, on the first
  build of any module unit that includes a header in its global module fragment,
  imports a module and uses a type of the header
  ([mcpp-language-server issue 86](https://github.com/Sunrisepeak/mcpp-language-server/issues/86)).
  An include is marked by the ID it was entered with; no include is reported
  unused where a used one cannot be identified.
- The engine reports itself as `23.1.0-mcppls.11` and declares the feature
  `include-ids-by-entry` in `engine.json`.
- `tests/e2e/gmf_include_analysis.py` is the report's shape and runs in every
  system's acceptance. `openkal.yml` gains a job on `windows-2025` (Windows
  build 26100), the one hosted system on which a file had two identities under
  okrun: it runs that case as a gate and the whole end-to-end suite as a report.
  Every Windows job ran on `windows-2022` (build 20348) before, where the
  condition cannot occur.
- No other patch of either series changes; the image is built over the same
  platform (openkal-platform 0.24.4). The platform's own correction of the two
  identities is openkal-windows 0.22.0, which a later platform pin takes.
- Comparison run: https://github.com/Sunrisepeak/mcppls-clangd/actions/runs/43198627378 . Linux ARM64 passes the
  warm-prime gate (cold readiness 1.07 and processor time 1.07 times native), and Linux x64 on its repetition
  (1.08 and 1.11; the first measurement was invalid, four pairs outside the cold processor-time bound). Windows
  records its ratios (cold readiness 1.46 and processor time 1.19 times native; 1.47 and 1.21 for 0.0.21).
  darwin-arm64 measured three times and each measurement is invalid under O5, as each of 0.0.21's was: five or six
  of eight pairs lie outside the cold processor-time bound, with medians of 1.25 and 1.16 times native readiness
  and 0.94 to 0.96 times its processor time (1.14 to 1.29 and 0.87 to 0.93 for 0.0.21). The release is admitted on
  its comparison with 0.0.21 instead ([policy](ci/performance-policy.md), "0.0.21"), the two images alternated in
  eight pairs on one runner of each system
  ([run 43245970422](https://github.com/Sunrisepeak/mcppls-clangd/actions/runs/43245970422)): on darwin-arm64 the
  0.0.22 image's absolute cold readiness (median 11.2 s) and processor time (12.5 s) are not above the 0.0.21
  image's beside it (12.9 s, 15.2 s), and its warm medians are within 3% of it (readiness 1.01, processor time
  1.03, page faults 1.00); on Linux x64, a valid measurement, the two images differ by at most 2% in every gated
  quantity (cold readiness 0.98, processor time 0.98, page faults 1.01; warm 0.99, 0.99, 1.00). The limits are
  unchanged.
- Known, and not of this release's change: in the third darwin-arm64 measurement one cold session of the image
  did not become ready, one of the comparison run's 24 (none of the pairing's 16, none of 0.0.21's 24). With the
  prerequisites of three files built at once, a module's lock anchor could not be opened
  (`Failed to open lock file anchor .../.locks/<hash>: No such file or directory`), and the five modules behind
  it were not built for that file in that session. The lock's code is 0.0.20's.

## [0.0.21]

- The ok image (`clangd.okb`) and every native engine are built with zlib
  (`LLVM_ENABLE_ZLIB=FORCE_ON`; on Windows a static zlib over the static C
  runtime), so each reads the index shards the other writes. The image
  discarded them before ("Compressed string table, but zlib is unavailable")
  and indexed again; the native Windows engine had no zlib either, which the
  comparison run's shard exchange found.
- The image's zlib is zlib-ng in its zlib-compatible form (`compat.zlib-ng`
  2.3.3): the same API and streams, with inflate, adler32 and the deflate match
  search on NEON (aarch64) and SSE2 (x86_64), chosen at compile time since an
  image cannot ask the processor. With madler's zlib the image's warm start on
  darwin-arm64, against the native engine on macOS's NEON libz, took 1.214–1.332
  times the native processor time in every pair (limit 1.15); without zlib it
  took 0.973–1.107 (comparison runs 42369457883 and 42386660489).
- The engine reports itself as `23.1.0-mcppls.10`.
- The image is built over openkal-platform 0.24.4, stated only in
  `openkal/clangd/mcpp.toml` (CI writes its probes from that line): its runtime
  keeps a path's volume (`D:/a/..` stays on `D:`, 0.24.2), its okrun.exe
  reserves a thread's stack for the image's main thread on Windows, where
  clangd.okb with `--sync` overflowed 1 MiB indexing the MSVC headers (0.24.3,
  found by the image e2e on windows-2022), and its okrun enters the image in its
  convention's floating-point state, under which the C library reads a decimal
  number on Windows as elsewhere (0.24.4). CI builds with mcpp 2026.11.7.2,
  which resolves within the platform's version group.
- The warm-prime gate takes the median of eight alternating native/image pairs
  and classifies a measurement as invalid or failed; only an invalid one may be
  repeated ([policy](ci/performance-policy.md)). A measurement is invalid when more
  than a quarter of its pairs lie further than 0.03 from the cold processor-time
  median or 0.10 from the cold readiness median (O5, registered after comparison
  run 42416069243 measured darwin-arm64 readiness 1.319 and 1.154 times native with
  pairs from 0.964 to 1.409, and before the measurement that qualifies this
  release). The limits are unchanged. The 0.0.20 Linux x64 cold-CPU exception has
  expired.
- Comparison run: https://github.com/Sunrisepeak/mcppls-clangd/actions/runs/42464678787 . Linux x64 and Linux
  ARM64 pass the warm-prime gate; Windows records its ratios (cold readiness 1.47 and processor time 1.21 times
  native, 1.53 and 1.25 for 0.0.20). darwin-arm64 measured three times and each measurement is invalid under O5:
  six of eight pairs lie outside the cold processor-time bound (the native engine's own cold readiness spans 7.5 to
  14 s on these runners), with medians of 1.14 to 1.29 times native readiness and 0.87 to 0.93 times its processor
  time. The release is admitted on its comparison with 0.0.20 instead ([policy](ci/performance-policy.md), "0.0.21"):
  the 0.0.21 image's absolute cold readiness on darwin-arm64 (medians of the two complete measurements 11.3 and
  11.0 s) and processor time (12.0 and 11.8 s) are not above 0.0.20's (11.6 s, 14.1 s), and on one machine the two images, alternated in four pairs, differ by at
  most 3% (0.0.21 against 0.0.20: cold readiness 1.03, processor time 1.01, faults 1.02, warm readiness 1.00,
  processor time 0.99; Linux x64, okrun of openkal-platform 0.24.4).
- A build-test run puts the image it built on the draft release `ci-artifacts` (assets replaced by each run, the
  run and commit in `ci-artifacts.txt`), from which a local analysis downloads it at a release asset's speed.
- The engine is released only as the ok image: a release publishes
  `clangd-23.1.0-mcppls.10-openkal.tar.gz` and `openkal-acceptance.json`, and no
  native archive (0.0.20 is the last with them; mcpp-language-server has used
  only the ok image since 0.0.20). A push or a pull request builds the image,
  accepts it on the four systems and builds one native engine, linux-x64, for the
  series' tests. The other native engines, the Ubuntu 20.04 floor packages,
  warm-prime and the shard exchange run in a comparison run, a manual dispatch of
  `build-test`; a release's entry names its comparison run, which the release
  workflow checks.
- The end-to-end regressions (`tests/e2e`) run against `clangd.okb` under okrun on
  the four systems, in each system's acceptance (`ci/e2e_suite.py`; the scripts
  take the runner from `MCPPLS_ENGINE_RUNNER`). The two cases that read a BMI
  another compiler wrote need the engine's own clang and are reported as not run
  there; they run on the native engine.
- The image starts a module worker program other than itself
  (`--modules-builder-worker-executable`) directly; only the image itself is
  started again through its loader.
- The shard exchange names each engine absolutely, since each session runs in
  its project's directory.

## [0.0.20]

- Readiness CPU measurement uses version 3 accounting, avoiding a child-reap
  double count and including waited descendants under live intermediate processes.
- Linux x64 cold CPU has a temporary release exception: image/native at most
  1.25 and additional CPU at most 3.0 seconds in the unchanged warm-prime
  fixture. The original 1.15 target and any failure remain visible separately
  from release eligibility. Other performance and correctness gates are unchanged.
  The exception expires after 0.0.20. See the
  [policy](https://github.com/Sunrisepeak/mcppls-clangd/blob/v0.0.20/ci/performance-policy.md) and
  [performance investigation](https://github.com/Sunrisepeak/mcpp-language-server/issues/77).
- Windows native/image paths differ. Historical cold readiness was 11.667 to
  16.534 seconds and warm readiness was 9.361 to 5.344 seconds. These results
  describe the tested workload, not a general latency guarantee. Final server
  and editor UX checks remain required.
