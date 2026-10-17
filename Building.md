For developers. The repository is a Rust workspace (Rust stable, Docker with arm64 emulation for console builds).

## Run on a PC

```
cargo build --release -p slot
env SLOT_ROOT=./sdcard SLOT_WINDOW=640x480 SLOT_CORE=target/host-core/mgba_libretro.so ./target/release/slot
```

- `SLOT_WINDOW=640x480` matches the RG35XXSP (SP frame strip, Classic bezels). `720x480` matches the RG SP; `1280x960` is a larger 4:3 window.
- Without `SLOT_CORE` (a Linux mgba libretro core) games show a test pattern.
- Keys: arrows = D-pad, Z/X = A/B, C/V = X/Y, A/S = L1/R1, Q/W = L2/R2, Enter = START, Right Shift = SELECT, Tab = MENU.

## Build for the console (arm64)

```
docker run --rm --platform linux/arm64 -v "$PWD":/src -w /src -e CARGO_HOME=/src/target-device/cargo-home rust:1-bullseye \
  sh -c 'cargo build --profile device --target-dir target-device -p slot --no-default-features --features device'
```

Copy `target-device/device/slot` to `System/slot` on the card.

## Test ROMs

mGBA only accepts a Game Boy ROM whose header has the bytes `CE ED 66 66` at `0x104`. A homemade test ROM needs them, plus a valid header checksum.

## Checks

```
cargo test --workspace --exclude slot-gfx --lib --bins --tests
cargo clippy -p slot --no-default-features --features device -- -D warnings
```
