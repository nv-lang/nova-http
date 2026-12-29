# Upgrading nova-http from 0.4.1 to 0.5.0

[Русская версия](upgrading-0.5.0.ru.md)

HTTP 0.5 uses D524 stability attributes such as `#stable(since: "0.1")`.
Before the Oracle release, use the exact revision in pkg-gate.yml. After release, build with Oracle from `refs/tags/oracle-v0.1.20` and use the standard library,
C runtime and libuv submodule from that same checkout. For a source build of
Oracle, use Rust 1.85 and run `cargo build --release --locked --bin nova` in
`nova-cli`. The Linux package gate also needs clang, CMake, Make, the system C
toolchain and Boehm GC development files.

HTTP 0.5.0 requires TLS 0.5.x and Compress 0.4.x. In consuming packages, update the HTTP constraint and any
direct TLS or Compress constraints to compatible ranges, then run `nova update`
and review the resolved versions and commits in `nova.lock.toml` against their
tags. Commit the generated lockfile. Use a clean checkout without
`nova.override.toml` to verify the released graph.

For the HTTP package gate, build `src/worker/main.nv` from the exact Compress
commit in the lockfile. Set `COMPRESS_WORKER_EXE` to the resulting executable
before running `nova test src --full`. Set `NOVA_STD_PATH`, `NOVA_RT_DIR` and
`NOVA_CG_INCLUDE` to the matching Oracle checkout.
