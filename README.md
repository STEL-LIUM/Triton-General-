# Triton by Stellium

Triton is an AI app that works on real files: 3D models, CAD parts, physics and code. You say what you want. It opens the files, runs its tools one step at a time, reads the results and checks them before it says it is done.

Website: https://stellium.club

## Made in the Triton OS app

The CAD models and pictures we show are made inside the Triton OS app, not by a model on its own. The films further down were designed by Claude using the app's CAD tools, not by Triton's model. Three parts work together:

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

## What the app's CAD tools can build

**Designed by Claude using the Triton app (preview), not by Triton's model.** It is a preview of what we are working toward Triton doing by itself. It does not do this today.

Films of models built with the app's CAD tools, taken apart on screen. They are animations, not physics simulations. Passing the app's parts check does not mean a design would work: nothing here has been engineered for loads, built or tested. More films are being added.

![Six-axis robot arm, taken apart](media/arm_cutaway.webp)

*Six-axis robot arm: 200 parts, 0 errors and 0 overlaps in the app's parts check. [Full video (31 s, 1080p)](media/arm_cutaway.mp4)*

![Five-speed gearbox, taken apart](media/gearbox_cutaway.webp)

*Five-speed gearbox: 99 parts, 0 errors and 0 overlaps in the app's parts check. [Full video (30 s, 1080p)](media/gearbox_cutaway.mp4)*

![Air compressor, taken apart](media/air-compressor_cutaway.webp)

*Belt-driven air compressor: 40 parts, 0 errors and 0 overlaps in the app's parts check. [Full video (27 s, 1080p)](media/air-compressor_cutaway.mp4)*

![Suspension corner, taken apart](media/suspension-corner_cutaway.webp)

*Double-wishbone suspension corner: 34 parts, 0 errors and 0 overlaps in the app's parts check. [Full video (27 s, 1080p)](media/suspension-corner_cutaway.mp4)*

![Steering, taken apart](media/rack-and-pinion_cutaway.webp)

*Rack-and-pinion steering: 27 parts, 0 errors and 0 overlaps in the app's parts check. [Full video (27 s, 1080p)](media/rack-and-pinion_cutaway.mp4)*

![Scissor jack, taken apart](media/scissor-jack_cutaway.webp)

*Scissor jack: 25 parts, 0 errors and 0 overlaps in the app's parts check. [Full video (27 s, 1080p)](media/scissor-jack_cutaway.mp4)*

![Bicycle drivetrain, taken apart](media/bicycle-drivetrain_cutaway.webp)

*Eight-speed bicycle drivetrain: 192 parts, 0 errors and 0 overlaps in the app's parts check. [Full video (27 s, 1080p)](media/bicycle-drivetrain_cutaway.mp4)*

![Four-cylinder engine, taken apart](media/engine-4cyl_cutaway.webp)

*Four-cylinder engine: 106 parts, 0 errors and 0 overlaps in the app's parts check. [Full video (30 s, 1080p)](media/engine-4cyl_cutaway.mp4)*

![V8 engine, taken apart](media/v8_cutaway.webp)

*V8 engine: 119 parts, 0 errors and 0 overlaps in the app's parts check. Its valves do not move in this film. [Full video (30 s, 1080p)](media/v8_cutaway.mp4)*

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
