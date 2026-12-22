# Capsh

A free Windows app, published on the Microsoft Store, that turns the speech in
a video into word-by-word captions. You can style them, translate them and
export the video with the captions burned in. Speech recognition, translation
and export run on the computer: video and sound never leave it.

- Word-synchronized captions in 13 languages (whisper.cpp; Vulkan on NVIDIA, AMD and Intel graphics, or the processor).
- 28 caption templates, word highlighting, karaoke, your own fonts and templates.
- Video editing: trim, cuts, crop, rotate, colour looks, fades, sound clean-up.
- Speakers, translations (on the PC or Google Translate), two languages on screen.
- Watermark (text or logo, still or moving).
- Export to MP4 with burned-in captions, SRT/VTT files, batch export.

Built with Tauri 2 (Rust) and React + TypeScript; packaged as MSIX for the Store.

## Requirements

To build (Windows 10 or 11, 64-bit):

| Tool | Version |
|---|---|
| Visual Studio Build Tools 2022 | workload "Desktop development with C++" (includes the Windows SDK: makeappx, makepri, signtool) |
| Rust (MSVC toolchain) | 1.90 or newer |
| Node.js | 20 LTS or newer |
| CMake | on PATH |
| LLVM (libclang) | `winget install LLVM.LLVM` |
| Vulkan SDK | for the GPU speech engine (optional: CPU otherwise) |

FFmpeg (LGPL shared build) is downloaded by the setup script. People who use
the app install it from the Microsoft Store (Windows 10 version 1809 or later,
or Windows 11).

## Build

```powershell
npm run setup                 # checks the PC, downloads FFmpeg, npm install, builds the speech engine
npm run tauri dev             # run the app in development
npm run store                 # release build + Store package: target\msix\*.msix
npm run store -- --test       # same, signed with a local test certificate to install on this PC
```

Tests:

```powershell
cargo test --workspace        # Rust tests
npm run typecheck             # TypeScript
npm run test:review           # Node tests
npm run test:parity           # preview vs export, pixel by pixel (needs FFmpeg)
```

Product details (name, publisher, Store identity, website) are in `brand.json`;
apply them with `npm run brand`. Publishing steps: `docs/store/publishing.md`.
Developer notes: `docs/dev/`.

Help: `help.md` · Privacy: `privacy.md` · Terms: `terms.md` ·
Questions: [Discussions](https://github.com/moubelkacem/capsh/discussions) ·
Problems: [Issues](https://github.com/moubelkacem/capsh/issues) ·
Support the project: [Donate with PayPal](https://paypal.me/moubelkacemPayMe)
