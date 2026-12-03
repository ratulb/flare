# AGENTS.md (OpenCode)

Full agent guide is `.agent/AGENT.md`; edit `.agent/` sources, not the `.claude/`/`.cursor/` symlinks. No root `opencode.json` exists.

## Hard project rules

- Do not edit `README.md` unless explicitly asked; report stale docs instead.
- No new conda/pypi/cargo dependency or FFI library without user sign-off.
- Smallest change that completes the outcome; no speculative knobs/abstractions. Security, correctness and performance are all required; untrusted input fails closed with sanitized errors. Avoid hot-path allocation; pooled/reused buffers need caps and exactly-once return.
- Every fix needs a failing regression test; every new test file needs `pixi run tests-gen`; every new example needs an `example-*` task; every new parser/codec needs a `fuzz/` harness.

## Commands (everything through pixi)

```bash
pixi install                         # default env: tests, examples, format-check
pixi install -e dev                  # mojodoc + pre-commit hook
pixi install -e formal               # Lean 4
pixi run tests                       # per-area aggregates + all examples (CI gate)
pixi run mojo -I . tests/http/test_router.mojo   # single test file
pixi run test-<name>                 # named per-file task, e.g. test-quic-varint
pixi run tests-gen                   # required after adding/removing test files
pixi run format-check                # CI check; note: mojo format runs first, then git diff
pixi run -e dev format               # fix formatting; also installs pre-commit
pixi run bash benchmark/scripts/_make_self_signed.sh  # certs needed by TLS tests
```

- Environments: `default`, `dev`, `fuzz`, `bench`, `metrics`, `formal` (`pixi.toml` is the task list; `docs/development.md` summarizes it).
- CI structural lints run on a bare checkout: `pixi run check-sans-io`, `check-no-http-http2-cycle`, `check-reactor-size`, `check-example-tasks`. CI then does `format-check` → TLS cert setup → `tests` (Ubuntu is the hard gate; macOS tests are watchdog/`continue-on-error`).
- Pixi activation auto-builds native FFI wrappers (`flare/tls/ffi/build.sh`, `flare/http/ffi/build.sh`, `flare/tls/ffi/build_rustls.sh`); Linux needs the declared `g++`. QUIC/H3 tasks depend on `pixi run build-rustls-quic`.
- No standalone typecheck task: compile/elaboration happens through `mojo` test/build. Build modes: `-D ASSERT=none` for production/bench, default `safe`, `-D ASSERT=all` for CI; extra defines go via `MOJO_DEFINES` plus a separate `BUILD_DIR`.

## Test workflow quirks

- Tests must be module-level `def test_<name>() raises:` with a thin `main()` delegator. Never hand-edit `tests/_agg/`; stale aggregates fail `pixi run tests`, and un-regenerated files silently would not run.
- Process-global-state tests stay standalone; the generator and runner exclude lists must match. `tests/h3/test_h3_0rtt_e2e.mojo` is deliberately excluded as flaky (`test-h3-0rtt-e2e`).
- Real-port tests use `flare.testing.fork_server`; handler tests use in-process `TestClient[H]`/`H2cTestClient[H]`.
- ASan/TSan are AOT-only and Linux-only (`pixi run tests-asan`, `tests-tsan`; focused form: `bash tests/tools/run_sanitizer_tests.sh asan <file>`). `tests-asserts-all` is the cross-platform stand-in; TSan is not a CI leg.
- Conformance (`pixi run conformance`) and `interop-smoke` need external binaries/certs; unprovisioned conformance legs skip rather than pass.

## Architecture traps

- Strict one-way layering: protocol layers depend only on lower layers. `flare/http2` and `flare/http3` reach `flare.http` only via the neutral re-export `flare.http.wire` (plus `flare.http.proto`); do not reintroduce the H1/H2 cycle.
- Sans-I/O codec files listed in `tests/tools/check_sans_io.sh` must not import runtime/io/tcp/udp/uds/tls/net. `flare/http/_reactor/` files have a 600-line cap with dated allowlists.
- `flare/runtime/scheduler.mojo` is generic over the `Frontend` trait; runtime must not import HTTP. `flare/prelude/__init__.mojo` is the intentionally narrow public surface; do not widen it casually.

## Formal verification (Lean models mirror Mojo)

- Before editing Mojo: `python3 formal/scripts/anchors.py who-models flare/x.mojo:LINE`. After: `anchors.py check --base HEAD`, `python3 formal/difftest/run.py --affected --base HEAD`, `pixi run -e formal lake build` in `formal/`, and `pixi run -e formal formal-status`.
- Never edit theorem statements, spec definitions, or `formal/spec.lock`; never run `formal-spec-lock` / `spec_guard.py --lock`. If a spec looks wrong, stop and ask the user.
- Refresh an anchor only when the model truly mirrors current Mojo and `lake build` passes. A broken proof needs triage (counterexample + difftest) as stale model vs real bug before touching proofs; fix real bugs in Mojo with a test, then update the model. No `sorry`, `admit`, `axiom`, `native_decide`; do not use `FORMAL_SKIP=1` unless asked.
- The `formal-drift` pre-commit hook runs on `^(flare|formal)/` changes and blocks stale pinned anchors; use `.agent/skills/` (`formal-sync`, `formal-kernel`, `formal-difftest`) for blocked commits, large protocol/accounting changes, and difftest mismatches.
