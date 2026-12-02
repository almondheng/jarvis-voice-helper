# Jarvis voice helper

Compiled builds of the voice helper for the Jarvis app. The helper hears "Jarvis", turns speech into text and speaks the replies. The Jarvis app downloads the right file during setup and checks it against the SHA-256 it was published with. You don't need to download anything from here yourself.

| File | For |
| --- | --- |
| `jarvis-listener-windows-x64.exe` | Windows 10 and 11, 64-bit (needs a processor with AVX2) |
| `jarvis-listener-macos-arm64` | Macs with Apple silicon |
| `jarvis-listener-macos-x64` | Intel Macs |

Jarvis pins each download to the commit that holds that version, so a file it was published with never changes underneath it. New versions are added on top.

The helper's source code isn't published here. The programs include open-source components, mainly:

- whisper.cpp
- Silero VAD
- sonora, a port of WebRTC's echo canceller
- cpal

Their licences and copyright notices are in `THIRD-PARTY-NOTICES.txt`.
