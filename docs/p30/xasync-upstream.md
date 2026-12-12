# XAsync upstream fixes for the p30 fork

This branch ports two upstream XAsync fixes from `larpcity/larp` onto the
fork's `main` (base `e15b380`). They are separate from the p30 sync
workstream (`5d61d6c`, `dfd9485`, `3e056e6`, `29e18b6`), which is already
present in fork `main` and is not part of this patch.

## Upstream changes

| Fork commit | Upstream commit | Upstream author | Upstream PR |
| --- | --- | --- | --- |
| `8dc7bf49` | `d4592b39` | yaro `<238576565+kdima8398-ctrl@users.noreply.github.com>` | #5490 |
| `10cddf51` | `9670f4c6` | s3lverd `<101513517+s3lverd@users.noreply.github.com>` | #4913 |

The upstream commits are preserved by author and message; the fork commits
were created by applying the upstream patches on top of `e15b380`.

### 1. Retain completion Queue and callback before publishing status

Upstream: `d4592b39` / yaro / larpcity/larp #5490.

The completion queue and callback are retained before status is published,
so a completion cannot race with the publish path and leave the caller
holding a freed or stale queue/callback.

### 2. Tie scheduled work to the call that scheduled it

Upstream: `9670f4c6` / s3lverd / larpcity/larp #4913.

Scheduled work is tied to the call that scheduled it, preventing stale or
misattributed work from completing against a different operation.

## Diff scope

`crates/larp-hle/src/modules/xasync.rs`: +395 / -31 against fork `main`
`e15b380`. No other source files are changed by the fix commits.

## Build

The fix was built with the cross-toolchain in `/home/anima/larp-toolchain`:

- `dxc` 1.10.2611 (shader compilation)
- LLVM/clang-cl 20.1.2 (C/C++ and MSVC-compatible driver)
- cargo-xwin Windows SDK/CRT under `/home/anima/.cache/cargo-xwin/xwin`
- `llvm-lib`/`llvm-ar` 18 wrappers for `lib.exe`/`llvm-ar`

Build command:

```sh
cd /tmp/larp-custom
export PATH=/home/anima/larp-toolchain/msvc/bin:$PATH
export LD_LIBRARY_PATH=/home/anima/larp-toolchain/llvm20/usr/lib/x86_64-linux-gnu:/home/anima/larp-toolchain/dxc/lib:$LD_LIBRARY_PATH
export DXC=/home/anima/larp-toolchain/dxc/bin/dxc
cargo xwin build --release -p larp --target x86_64-pc-windows-msvc
```

Result: `target/x86_64-pc-windows-msvc/release/larp.exe` (PE32+ x86-64,
19 MB). It was not executed here (no Windows runtime/wine); the build
completed and linked successfully.

Toolchain note: `libmimalloc-sys` 0.1.49 calls `__movsb` in its MSVC path.
clang-cl 20 + lld-link does not resolve that intrinsic, so the local build
uses a one-line replacement of `__movsb(...)` with `memcpy(...)` in the
crate's `internal.h`. This is a build workaround only and is not part of the
fork patch; a normal MSVC `cl.exe` build does not need it.