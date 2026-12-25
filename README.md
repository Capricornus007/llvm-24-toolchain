# llvm-24-toolchain

Fixed CI asset repository for the clang/LLD 24 toolchain used by Capricornus007/linux-zen1th GitHub Actions.

Release tag: `llvm24`

Assets:
- `llvm24-dist.tar.zst`
- `llvm24-dist.tar.zst.sha256`

Current asset: `llvm24-dist.tar.zst` (sha256 `e76b79f0439a931c540a56a8efaffb95eea186825f98aea7856827419fb33c49`)

## Workflows

- `.github/workflows/keepalive.yml`: weekly keepalive run (Monday 03:17 UTC) so scheduled workflows stay enabled.
- `.github/workflows/build-llvm24.yml`: builds LLVM/clang/lld 24 from `llvm/llvm-project` on `ubuntu-24.04`, packages the toolchain into `llvm24-dist.tar.zst` and uploads it to the `llvm24` release. Runs on the 1st of each month at 04:37 UTC and can be dispatched manually with an `llvm_ref` input.
