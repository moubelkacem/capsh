# Third-party notices

Capsh is built using open-source software. We thank the people who make it. Each component
remains under its own licence; the full licence texts are on the linked pages and in the source packages.

## Main components

| Component | Licence | Where | Notes |
| --- | --- | --- | --- |
| FFmpeg (video processing, separate DLLs and programs) | LGPL 2.1 or later | https://ffmpeg.org/legal.html | Unmodified LGPL build from https://github.com/BtbN/FFmpeg-Builds, used as separate programs and libraries. The exact FFmpeg source code of each version is attached to each release at https://github.com/moubelkacem/capsh/releases. You can use your own FFmpeg build instead: Settings → System → Use my own FFmpeg. |
| whisper.cpp / ggml (speech recognition engine) | MIT | https://github.com/ggml-org/whisper.cpp |  |
| OpenAI Whisper models (downloaded on request) | MIT | https://github.com/openai/whisper |  |
| Microsoft Visual C++ runtime | Microsoft Visual C++ Redistributable licence | https://learn.microsoft.com/cpp/windows/redistributing-visual-cpp-files |  |
| Vulkan loader (part of the graphics driver; not shipped) | Apache 2.0 | https://github.com/KhronosGroup/Vulkan-Loader |  |

## Contact

The list is long. If you need a licence text, a component's source code, or think something is missing or
wrong, contact us at [moubelkacem.dev@gmail.com](mailto:moubelkacem.dev@gmail.com).

