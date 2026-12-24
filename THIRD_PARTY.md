# Third-party software

## FFmpeg

The installer includes unmodified FFmpeg programs and shared libraries, licensed under the GNU Lesser General Public License version 3 or later. RustReplay runs them as separate programs. The licence text is installed next to them as `resources/ffmpeg/LICENSE.txt`, and you can replace the files with your own compatible build.

- Windows build: `ffmpeg-n8.1.3-1018-g945159fc5b-win64-lgpl-shared-8.1`, release `autobuild-2026-11-30-12-45` of [BtbN/FFmpeg-Builds](https://github.com/BtbN/FFmpeg-Builds)
- Linux build: the `linux64-lgpl-shared` build from the same project and release
- FFmpeg source: <https://github.com/FFmpeg/FFmpeg/commit/945159fc5b>
- Build scripts and the versions of the libraries inside: <https://github.com/BtbN/FFmpeg-Builds>

FFmpeg is a trademark of Fabrice Bellard. This project is not affiliated with it.

## Fonts

Onest and JetBrains Mono, both under the SIL Open Font License 1.1.

## Rust and JavaScript libraries

Listed with exact versions in `src-tauri/Cargo.lock` and `package-lock.json`. They include Tauri, Svelte, the `windows` crate, `wasapi`, `objc2`, `x11rb`, `pipewire`, `ashpd`, `cosmic-text`, `tiny-skia`, `nnnoiseless`, `ureq` and `keyring`, under permissive licences.
