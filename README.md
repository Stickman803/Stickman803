# Julian Roth

Bare-metal GPU inference on consumer AMD hardware, local AI tooling, and low-level Windows/macOS utilities.

[stickman803.github.io](https://stickman803.github.io) · [Hugging Face](https://huggingface.co/ju1ian)

## Local AI & GPU Engineering

- [`forge`](https://github.com/Stickman803/forge) — Bare-metal multi-GPU AMD RDNA 2 / HIP inference engine (IR, placement planner, hand-tuned kernels, split execution, speculative decoding, `SVEL1` warm picture shelf, and a `llama.cpp` hook running MiniCPM-o 5.5 at `122–126 tok/s` on dual RX 6700 XTs).
- [`Strata` (`rdna2-leap`)](https://github.com/Stickman803/Strata/tree/rdna2-leap) — Opt-in RDNA 2 int8 prompt kernels and resident-program decode (`94 → 328–386 tok/s` on dual RX 6700 XT / RX 6600 setups).
- [`rdna2-win-tap`](https://github.com/Stickman803/rdna2-win-tap) — Keeping the PCIe/system-RAM path awake between dual RDNA 2 cards on Windows (header, benchmark, numbers).
- [`gptq-into-gguf`](https://github.com/Stickman803/gptq-into-gguf) — Pure-PyTorch GPTQ error-feedback rounding straight into stock `ggml` Q4_K and Q5_K GGUF blocks.
- [`opencode-prefix-cache`](https://github.com/Stickman803/opencode-prefix-cache) — OpenCode plugin that trims old images/tool output and includes an opt-in loopback image server to bypass OpenCode's 25 MiB base64 cap without invalidating a local server's KV prefix cache.
- **Weights & drafters on Hugging Face** — [`huggingface.co/ju1ian`](https://huggingface.co/ju1ian): [`Qwen4-35B-A3B-DFlash2-Strata`](https://huggingface.co/ju1ian/Qwen4-35B-A3B-DFlash2-Strata), [`Qwen4-35B-A3B-STRATA-KD-K5`](https://huggingface.co/ju1ian/Qwen4-35B-A3B-STRATA-KD-K5), [`Qwen4-35B-A3B-DFlash2-OpusM4-Strata`](https://huggingface.co/ju1ian/Qwen4-35B-A3B-DFlash2-OpusM4-Strata).

## Native Windows & macOS Utilities

- [`night`](https://github.com/Stickman803/night) — macOS menu-bar app that kills panel and keyboard backlight while staying awake, unlocked, and screenshot-able (reverse-engineered DisplayServices / CoreBrightness).
- [`live-dictation`](https://github.com/Stickman803/live-dictation) — Zero-cloud local streaming Windows dictation into any focused text box.
- [`focus-thief`](https://github.com/Stickman803/focus-thief) — Zero-dependency Windows CLI catching focus-stealing apps and managing stuck always-on-top windows.
- [`iotrace`](https://github.com/Stickman803/iotrace) — Windows ETW kernel disk tracer attributing I/O spikes to exact processes, command lines, and files.

## Upstream Contributions

- [`Niko1221/Strata`](https://github.com/Niko1221/Strata) — 4 bugfixes shipped in v0.2.37 ([`#8688`](https://github.com/Niko1221/Strata/pull/8688), [`#8694`](https://github.com/Niko1221/Strata/pull/8694), [`#9240`](https://github.com/Niko1221/Strata/pull/9240), [`#9372`](https://github.com/Niko1221/Strata/pull/9372)), plus RDNA 2 int8 kernel scope check ([`#9239`](https://github.com/Niko1221/Strata/issues/9239)).
- [`trycua/cua`](https://github.com/trycua/cua) — parallel Windows background input merged in [`#11090`](https://github.com/trycua/cua/pull/11090), mixed-plan click-point checks merged in [`#11395`](https://github.com/trycua/cua/pull/11395); all-monitor desktop scope ([`#11068`](https://github.com/trycua/cua/pull/11068)).
- [`jondkinney/mousehop`](https://github.com/jondkinney/mousehop) — Windows capture, hook, and per-display edge-detection fixes ([`#101`](https://github.com/jondkinney/mousehop/pull/101), [`#102`](https://github.com/jondkinney/mousehop/pull/102), [`#103`](https://github.com/jondkinney/mousehop/pull/103), [`#104`](https://github.com/jondkinney/mousehop/pull/104), [`#105`](https://github.com/jondkinney/mousehop/pull/105), [`#106`](https://github.com/jondkinney/mousehop/pull/106)).
- [`HoppouAI/Breeze-TTS-2.cpp`](https://github.com/HoppouAI/Breeze-TTS-2.cpp) — Metal vocoder fix ([`#27`](https://github.com/HoppouAI/Breeze-TTS-2.cpp/pull/27)).
- [`patientx-cfz/comfyui-rocm`](https://github.com/patientx-cfz/comfyui-rocm) — multi-AMD-GPU architecture detection merged in [`#165`](https://github.com/patientx-cfz/comfyui-rocm/pull/165).
- [`exeldro/obs-shaderfilter`](https://github.com/exeldro/obs-shaderfilter) — README `previous_image` / `previous_output` fix merged in [`#123`](https://github.com/exeldro/obs-shaderfilter/pull/123).
