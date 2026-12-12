# prebuilts-clang-aarch64-termux

Rules-only AOSP Clang toolchain package for native Termux (aarch64 / Bionic) Kleaf builds. It contains no x86_64 host compiler binaries; the actual compiler, LLD, Rust and NDK come from `llvm-rust-system`.

## Provenance

- Upstream: `https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86`
- Branch: `main-kernel-2025`
- Pinned commit: `77c95e8253c2c82ffd4fee92c0ad9f5ac1e8ca04`
- Upstream `kleaf.tar.gz` SHA-256: `7784c0038ebb884cba2c31254d81203f2ac26a8855c50c00a01a1ccd196e8422`

## Local delta

Only `kleaf/clang_toolchain_repository.bzl` differs from the pinned upstream archive: its toolchain filegroup also includes `lib/clang/*/lib/linux/libclang_rt.builtins-*-android.a` and `lib/clang/*/lib/linux/*/libunwind.a`, which the Bionic NDK linker resolves at resource-relative paths. All other 11 files are byte-identical to upstream.
