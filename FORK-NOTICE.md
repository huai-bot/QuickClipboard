# QuickClipboard Windows taskbar fix

This is an unofficial fork of [MoSheng's QuickClipboard](https://github.com/mosheng1/QuickClipboard), based on `v0.5.0`. The original copyright and Apache-2.0 license are retained.

- `src-tauri/vendor/tao-0.35.3` comes from the published Tao 0.35.3 crate. The fork changes `src/platform_impl/windows/event_loop.rs` to release the window state mutex before the shell call when handling `TaskbarCreated`, adapting the fix from [tauri-apps/tao#1264](https://github.com/tauri-apps/tao/pull/1264). The Tao license and upstream source attribution are retained in that directory.
- `src-tauri/vendor/tray-icon-0.23.1` comes from the published tray-icon 0.23.1 crate. Its Windows backend now remembers requested visibility and only restores visible icons on `TaskbarCreated`. The original licenses are retained.
- Fork releases are distributed manually; update checks and signed updater artifacts are disabled for this build. The inherited GitHub release workflow is removed from this branch.

## Build on Windows x64

With the MSVC C++ build tools, Rust MSVC toolchain, and Node.js installed, run `npm ci` then `npm exec -- tauri build --no-bundle --ci`. The portable executable is `src-tauri/target/release/QuickClipboard.exe`.
