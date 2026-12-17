# AutoPilot GUI

Standalone Rust desktop interface for [AutoPilot-rs](https://github.com/streamtechteam/autopilot-rs), built with egui and eframe.

This early scaffold has Overview, Jobs, and Settings tabs. It does not yet connect to the daemon or manage jobs.

## Run from source

Use stable Rust and a graphical desktop session. On Debian/Ubuntu, install `libxcb1-dev libxau-dev libxrandr-dev`.

```sh
cargo run --locked
```

Run the tests with `cargo test --locked`.

Extracted from [AutoPilot-rs at bfff501](https://github.com/streamtechteam/autopilot-rs/tree/bfff501/crates/autopilot-gui). Licensed under [GPL-3.0-or-later](LICENSE).
