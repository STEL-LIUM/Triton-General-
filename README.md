# Triton by Stellium

Triton is an AI app that works on real files: 3D models, CAD parts, physics and code. You say what you want. It opens the files, runs its tools one step at a time, reads the results and checks them before it says it is done.

Website: https://stellium.club

## Made in the Triton OS app

The CAD models and pictures we show are made inside the Triton OS app, not by a model on its own. Three parts work together:

- **The model, Triton V1.1,** plans the job.
- **The harness** gives the model tools (files, CAD, simulation, pictures), runs them, feeds the results back and checks the work.
- **The Triton engine,** our own build of llama.cpp, runs the model on your graphics cards.

Load the model in another program and you get chat, vision and code, but not the CAD builder or the app's tools.

## What you can make with it

- **CAD parts and assemblies** for 3D printing: it designs the parts, checks fits, runs a stress screen and writes a parts list. This is early work: check a design yourself before you print or use it.
- **3D models and pictures:** make and edit pictures, colour manga, turn a picture into a 3D model.
- **Stress checks:** a first screen of where a part is likely to be weak.
- **Work on your files:** it reads, writes and repairs files, runs jobs with many steps and says what is still wrong.
- **Workflows:** node graphs you build yourself or ask for in chat.

## Our scores (not verified)

Stellium's own small tests of Triton V1.1 on an RTX 5060 Ti 16 GB and an RTX 4060 Ti 16 GB, December 2026. Nobody outside Stellium has checked them.

| Task | Result |
|---|---|
| Coding as an agent, 9 tasks run twice | 18 of 18 (Triton v1: 16 of 18) |
| Hard code tasks with 131k context | 15 of 15 |
| Real chat prompts replayed: clean answer or valid tool call | 30 of 30 |
| Understanding and answering in 12 languages | 24 of 24 |
| Reading pictures (count, identity, angle, no false claims) | 4 of 4 |
| Speed, one chat, with draft decoding | about 97 tokens a second |

We think Triton does better than most models of its size at building CAD, because of the app around it. This is not verified: we have not run other models through the same tests. The full tables, including what got worse, are on the model page.

## Things made with our models

Renders from the Triton app's own CAD engine, unedited. These were made with Triton v1. The CAD builder has ready-made layouts for many common products, which the model picks and adjusts, so these show what the app can build rather than designs from a blank page. Passing the app's CAD check does not mean a design would work or print. New builds, with videos, are being made.

![Quadcopter](https://huggingface.co/STEL-LIUM/Triton-v1-GGUF/resolve/main/examples/01_quad5s.jpg)

*Quadcopter: 78 parts, passed the CAD check with 0 errors and 0 warnings.*

![Mars rover](https://huggingface.co/STEL-LIUM/Triton-v1-GGUF/resolve/main/examples/02_mars_rover.jpg)

*Six-wheel Mars rover: 58 parts, passed the check with 0 errors and 0 warnings.*

![Gearbox, exploded view](https://huggingface.co/STEL-LIUM/Triton-v1-GGUF/resolve/main/examples/04_gearbox_exploded.jpg)

*3D-printable gearbox, exploded view, with each part labelled as printed or bought.*

The model has almost no built-in refusals: it refused 2 of 15 harmful test prompts. Do not put it in front of other people without a guard.

## Get Triton

| | Triton Online | Triton Full App |
|---|---|---|
| Price (US dollars) | $25 a month or $125 for 6 months | $30 once |
| Runs on | Stellium's graphics cards | your own computer |
| What you get | text chat | 3D, images and CAD too |
| Status | by invitation: apply on the website | not on sale yet; planned for Windows and Linux |

Apply and read more at https://stellium.club/triton/

With Online, your chat is processed on our graphics cards. With the Full App, your work stays on your computer. If Triton hits an error, it can send a short report with the error and the Triton version only: no chats, no files, no keys, no names.

## The model

**Triton V1.1:** https://huggingface.co/STEL-LIUM/Triton-V1.1-GGUF

It is Qwen4-35B-A3B (35B parameters, about 3B active per token, with vision) in a 3-bit file that fits on two 16 GB graphics cards. This release ships the "Uncensored" files that AtomicChat made from Qwen's model, unchanged. What Stellium adds is the app, the harness, the engine settings and the testing.

The earlier model, Triton v1: https://huggingface.co/STEL-LIUM/Triton-v1-GGUF

## Licence and attribution

Triton V1.1 is released under the Apache License 2.0. It comes from Qwen4-35B-A3B by the Qwen team (Apache-2.0), through AtomicChat's GGUF release.

Triton v1 is released under the Apache License 2.0. It is a weight merge (merged, converted to GGUF and quantised to Q4_K_M) of:

- Qwen3.6-35B-A3B by the Qwen team (Apache-2.0)
- Qwen3.8-35B-A3B-Distill by Empero (Apache-2.0 as stated on its card)
- KAT-Coder-V2.5-Dev by Kwaipilot (Apache-2.0)
- Ornith-1.5-35B-A3B by ornith-ai (MIT)

The full notices are in `NOTICE.md` in each model repository. "Qwen", "Ornith" and other names belong to their owners; this is not an official release of any of those projects. See [LICENSE](LICENSE) for the app's licence terms.

## Help

Found a bug or want a feature? Open an [issue](../../issues).

Triton is made by Stellium.
