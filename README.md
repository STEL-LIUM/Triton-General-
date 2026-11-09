# Triton by Stellium

Triton is a local AI desktop app, made by Stellium, together with its own model, Triton v1. It runs on your own computer. Chats, files and pictures stay there.

Triton v1 is a 35B-parameter Mixture-of-Experts model (about 3B active per token) with vision. It is a weight merge of open models, not a model trained from scratch. Website: https://stellium.club

This repository hosts releases, documentation and issues. The app's source is not published here.

## What it does today (REV 1.0.5, v2.1.5)

- **Chat.** Ask questions, send pictures, and write in English, German or Spanish. A claim checker compares what Triton says with what it really did, so it makes up fewer answers.
- **Agents and tools.** Give Triton a goal and it uses tools to work on your files. Long tasks end with a short summary of what was done; say "continue" to go on. Triton Code shows a clear message when the model rejects a request.
- **Workflows.** Node graphs you can build and run. Ask in chat, for example "make a workflow for colouring manga", and Triton builds it, opens it and runs it.
- **Pictures and 3D.** Image generation and colouring, including manga colouring that keeps the original lettering and line art.
- **CAD.** Triton plans a product, designs each part with the app's native CAD tools, checks fits, runs a stress screen and writes a bill of materials. This is early work. Plans can still contain engineering mistakes, so a person has to check them.
- **The HUD.** The app's main window, with copy and paste (including files and pictures in the message box), a readable Workflows graph, and a taskbar icon with Triton's own name.

## Download

Get the files from the [Releases](../../releases) page.

| Platform | Release | File | SHA256 |
|---|---|---|---|
| Windows | v2.1.5 | `TritonChat-Setup.exe` | `bbf9ab7b5ea2b8619a1dd4b5a0716f013b6a43c53d47aa7a88c1749f84b03557` |
| Linux (x86-64) | v2.1.5L | `Triton-Chat-2.1.5-x86_64.AppImage` | `b7b00851d30aed562f041c06a935a4d3c3b6ebb7e9ac19d2b5173bb9a832f731` |
| Mac (Apple Silicon) | v2.1.5M | `Triton-2.1.5-mac-arm64.dmg` | `3d29f15cfabdea74bd71c2e52a483b19a70e09fccb1cefd57026fceb05b6a1bf` |

The Mac release also has `Triton-2.1.5-mac-arm64.zip` (SHA256 `9ac6723f9146131427c21d32b088985d576b86ec1bd0a2b9b19ff4effd7f1038`), which the updater uses.

Linux and Mac builds have their own release tags (an L or M at the end), so the Windows release stays the one marked Latest.

### Notes per platform

- **Windows:** run `TritonChat-Setup.exe`. The browser extension (Chrome or Brave) is for Windows only for now.
- **Linux:** download the AppImage, `chmod +x` it, and run it. Add `--appimage-extract-and-run` if your system has no FUSE. You may need `libxkbfile1`.
- **Mac:** download the `.dmg`, drag Triton to Applications, and right-click Open the first time. The app is not signed yet. It is built for Apple Silicon (arm64).

### System requirements

The release notes state only the platforms above (64-bit Windows, x86-64 Linux, Apple Silicon Mac). The Triton v1 model needs 21.7 GB for the weights and 0.9 GB for the vision projector, plus the context cache (see the model card). That test setup was two 16 GB GPUs with a 131072-token context; smaller setups were not measured.

## Install and update

Updates install in the same folder Triton is already in. If you moved Triton to another drive or folder, it stays there.

If you have REV 1.0.4 or later, Triton updates itself: restart Triton, and the update installs after a few minutes of not using it. Your chats and settings are kept. You can also run `/update` in the app.

## Online mode and the access code

Online mode lets you reach a Triton server from another device. It can ask for an access code, which you type once in a small popup inside Triton. Triton remembers it on that device. If you were not given a code, ask whoever runs the server you want to use.

## The model

Triton v1 is on Hugging Face: https://huggingface.co/STEL-LIUM/Triton-v1-GGUF

It has the 4-bit GGUF (21.7 GB) and the vision projector (0.9 GB), ready for llama.cpp. In short, it is a good local model for chat, coding and tool-calling agents, and it is the model behind the CAD feature, which is still early. It does not beat large frontier models on hard maths or science code. On AIME 2026 (30 problems, one try each) it scored 50.0 percent. The model card lists the tests and the limits in full. All scores come from Stellium's own test runs.

### Examples: Triton's own CAD builds

These are renders of CAD products that Triton planned and built with the app's native CAD tools. The renders come from the app with no editing. They are early work, not finished engineering, and passing the CAD engine check does not certify that a design would work or print.

![Quadcopter (quad5s)](https://huggingface.co/STEL-LIUM/Triton-v1-GGUF/resolve/main/examples/01_quad5s.jpg)

*Quadcopter (quad5s): a four-motor quadcopter with catalogue parts (motors, propellers, flight-controller stand, battery, landing legs). 78 parts; passed Triton's CAD engine check with 0 errors and 0 warnings.*

![Mars rover](https://huggingface.co/STEL-LIUM/Triton-v1-GGUF/resolve/main/examples/02_mars_rover.jpg)

*Mars rover: a six-wheel rocker-bogie rover with a body, solar panel and camera mast. 58 parts; passed the check with 0 errors and 0 warnings.*

![Mars rover, front view](https://huggingface.co/STEL-LIUM/Triton-v1-GGUF/resolve/main/examples/03_mars_rover_front.jpg)

*Mars rover, front view: the front view shows the rocker-bogie links joining the three wheels on each side. 58 parts; same build, passed the check.*

![3D-printable gearbox, exploded view with labelled parts](https://huggingface.co/STEL-LIUM/Triton-v1-GGUF/resolve/main/examples/04_gearbox_exploded.jpg)

*3D-printable gearbox, exploded view: Triton's best CAD build so far. A printed PETG barrel housing in two halves with input and output end covers, a 15-tooth pinion driving a 45-tooth gear, 608 bearings, E-clips, a dowel pin, M3 heat-set inserts with M3x12 cover screws, and an 8 mm steel output shaft. Every part is labelled as printed or bought.*

## Coming next (2.1.6) - NOT RELEASED YET

These changes are finished on the development side but are not in any download yet. They may change before release.

- No time limit on agent turns. Triton stops when it stalls or makes no progress, not on a clock.
- Live status with time left, instead of the model name in the reply header.
- A file finder, so Triton can find your files and folders faster.
- An Outputs panel that lists your outputs, assets and models, with search and thumbnails.
- A fix for an app crash.
- A queue for up to 3 people at once on a shared Triton server.
- Better CAD checks.
- A check for 3D models.
- Better manga colouring.
- Your CAD builds are kept outside the install folder, so updates never remove them.

## Privacy

Triton runs on your own PC. When friends use a Triton server online, their chats are not saved. If Triton hits an error, it can send a short report with the error and the Triton version only: no chats, no files, no keys, no names.

## Licence and attribution

Triton v1 (the model) is released under the Apache License 2.0. It is derived from works under Apache-2.0 and MIT; the full list and notices are in `NOTICE.md` in the model repository:

- Qwen3.6-35B-A3B by the Qwen team (Apache-2.0)
- Qwen3.8-35B-A3B-Distill by Empero (Apache-2.0 as stated on its card)
- KAT-Coder-V2.5-Dev by Kwaipilot (Apache-2.0)
- Ornith-1.5-35B-A3B by ornith-ai (MIT)

Changes made: weights merged, converted to GGUF, quantised to Q4_K_M. "Qwen", "Ornith" and other names belong to their owners; this is not an official release of any of those projects.

See [LICENSE](LICENSE) in this repository for the app's licence terms.

## Help

Found a bug or want a feature? Open an [issue](../../issues).

Triton is made by Stellium. Website: https://stellium.club
