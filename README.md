# chia riscv_extensions — prebuilt stress binaries

Prebuilt RISC-V stress-test binaries for the CHIA `riscv_extensions` example,
consumed via `--prebuilt-stress` so the stress phase runs without an Xcelium
license. One gzipped tarball of ELFs per extension:

- `bitmanip.tar.gz`, `crypto.tar.gz`, `zicond.tar.gz` — each 5 heavy tests.

Vendored into `chia` as a git submodule at
`examples/riscv_extensions/prebuilt_stress/`. Regenerate with riscv-dv (see the
example's docs) and replace the tarball to refresh a set.
