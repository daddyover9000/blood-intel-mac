# Blood on Intel macOS — experimental community port

This independent project investigates reproducible Intel macOS support for the open-source [Blood language](https://github.com/anomalyco/blood), pinned to v0.0.25. It is not an official upstream release.

## Findings

- Upstream publishes Linux x86-64 and Apple Silicon toolchains, but no Intel macOS compiler archive. [Intel Mac support discussion](https://github.com/anomalyco/blood/issues/179) documents a real community cross-bootstrap and fixes for trap relocations and file-stat ABI.
- A small Blood program was checked, tested and cross-compiled on Linux to 31 macOS x86-64 LLVM IR shards. Apple Clang 17 linked and executed the program on a 2019 Intel iMac; exit 0, 7.05 seconds, 44% peak system working RAM and zero new swap. This proves the generated-program route, **not** a complete native compiler.
- The Alley Desk Blood Studio source passed the pinned compiler's check and all five VM tests; it also emitted Intel IR. Lint reported still-unwired exports and API advice, so the end-to-end studio is not yet qualified.
- Full compiler IR emission on a 9.7 GiB Linux development host lost its session before completion, including a single-worker retry. Exact cause is unknown. Upstream [issue #3265](https://github.com/anomalyco/blood/issues/3265) reports potentially very high cold IR emission memory even with one worker.

## Reproducible build experiment

The GitHub Actions workflow uses a standard free public 16 GB Ubuntu runner to emit compiler IR, followed by a 14 GB Intel macOS runner to link and test it. Source and the seed archive are SHA-256 checked. No private data, accounts, or model weights are required. A successful build must pass native version, project check, test and execution smoke tests before being offered as an experimental compiler. Use the workflow artifacts only after inspecting status, provenance and checksums.

Local performance and compatibility still need verification on the actual 8 GiB Intel iMac. Do not replace an existing compiler or change operating-system settings. Upstream source remains under its upstream license; original project scripts and notes use MIT.

## Bootstrap progress — 2026-12-28

[Workflow run #1](https://github.com/daddyover9000/blood-intel-mac/actions/runs/52249847471) successfully emitted **279 LLVM IR shards** for the complete Blood 0.0.25 compiler using the pinned seed, `--dev`, and one worker. Emission completed in 322.77 seconds, with reported peak RSS 7,277,608 KiB (~6.94 GiB), zero process swaps, and exit 0. The [IR checkpoint artifact](https://github.com/daddyover9000/blood-intel-mac/actions/runs/52249847471/artifacts/18031922092) and diagnostics were saved by CI. Native Intel linking succeeded from all 279 objects. The resulting Mach-O x86_64 executable reports Blood 0.0.25; native source loading succeeded and the compiler sealed 387 source files into the standard-library store. The first smoke check correctly rejected an untyped test literal; this is a test-fixture defect, not a linker failure. The follow-up validation workflow reuses the verified IR artifact and supplies explicit `u64` types. It also saves the linked-only checkpoint independently of smoke qualification. The corrected validation workflow subsequently passed native application build and execution. The same artifact subsequently passed the smoke project on a 2019 Intel iMac with 8 GiB RAM.

## Experimental compiler artifact — verified CI build

[Validation run](https://github.com/daddyover9000/blood-intel-mac/actions/runs/52257756446) completed successfully on Intel macOS. The pinned source and all 279 IR shards verified; Blood 0.0.25 reports native x86-64 Mach-O architecture. Source loading, sealing the 387-file standard-library store, `check`, VM test (1/1), native `build smoke.main`, and execution (exit 0) all passed.

[Download the experimental compiler package](https://github.com/daddyover9000/blood-intel-mac/actions/runs/52257756446/artifacts/18035103962) (127,287,500 bytes; ZIP SHA-256 `a7b8a70f17fa6f77cbf259cef8f454eae280457f43e91a86d0186afa810f5aae`). GitHub artifacts expire after 14 days; check the workflow status and verify the included archive checksum before extracting. This is an independent experimental bootstrap, not an official upstream release. Do not replace an existing system toolchain. Local target-machine verification: the downloaded ZIP and inner tarball SHA-256 matched; native compiler version, project check, VM test 1/1, native x86-64 build and execution (exit 0) all passed. Complete guarded local archive extraction and smoke run took 12.01 seconds, peak working RAM 45.27%, zero new swap-outs. No OS, driver or system toolchain changes. More extensive projects require separate qualification.


### Archive integrity and expiration
The original IR checkpoint [workflow artifact 18031922092](https://github.com/daddyover9000/blood-intel-mac/actions/runs/52249847471/artifacts/18031922092) is 213,095,177 bytes, SHA-256 `d829705481b56a23a236142c22414d66daec79f762a38e200d6c1fff33aebeb0`, and expires 2027-01-11 07:46:57 UTC. It is build input, not an installer. The validated compiler ZIP expires 2027-01-11 08:54:50 UTC. Both original archives and build provenance have been independently digest-verified and retained. There is no permanent public release yet; the current public downloads are temporary workflow artifacts. Compiler smoke results do not demonstrate video inference gains.
