---
layout: page
title: "AI Home Lab"
permalink: /ai-home-lab/
featured_image: /assets/images/home-ai-lab.jpg
---

The lab is now run by **camel**, **donkey** and **grizzly** over the private tailnet. **shadowfax** and **zebra** were both sold in November 2026; their details are retained below as historical records.

<figure>
  <img src="{{ '/assets/images/home-ai-lab.jpg' | relative_url }}" alt="The AI home lab: camel and donkey workstations" style="width:100%;max-width:100%;border-radius:8px;" />
  <figcaption>camel and donkey</figcaption>
</figure>

<figure>
  <video controls preload="metadata" style="width:100%;max-width:100%;border-radius:8px;">
    <source src="{{ '/assets/images/home-ai-lab-video.mp4' | relative_url }}" type="video/mp4">
    Your browser does not support the video tag.
  </video>
  <figcaption>shadowfax and zebra</figcaption>
</figure>

## camel

camel is a Minisforum MS-S1 Max mini PC running Linux, serving local models over the tailnet.

### Hardware

- **Machine:** Minisforum MS-S1 Max mini PC
- **CPU:** AMD Ryzen AI Max+ 395 "Strix Halo" — 16 Zen 5 cores / 32 threads, up to 5.1 GHz, 64 MB L3
- **GPU:** AMD Radeon 8060S, 40 CU RDNA 3.5 integrated graphics
- **Memory:** 128 GB LPDDR5x-8000 unified (shared with GPU on a 256-bit bus)
- **Storage:** Dual M.2 NVMe SSD slots
- **Networking:** Dual 10GbE, 2 × USB4 v2 (80 Gbps), Wi-Fi 7
- **Operating system:** Linux, amdgpu kernel driver, ROCm 10.2 userspace at `/home/camel/opt/rocm-10.2`
- **GPU access:** member of `render` and `video` groups
- **Chassis:** 2U rack-mountable aluminum case, built-in 320 W PSU, PCIe x16 slot, Wi-Fi 7.

### Serving stack

- **Gufo** — the [Gufo](https://github.com/gufo-org/gufo) serving engine (also used by the Exocortex model board) serves **Qwen3.8-Flash-Next UD-Q4_K_XL with DFlash2 speculative decoding** in a rootless Podman container, 256K context, managed by **llama-swap** on port `8080` at `http://100.103.20.81:8080/v1`. llama-swap swaps between on-demand lanes (Gufo Qwen3.8-Flash-Next, Qwen4-35B, DeepSeek-V4.1-Flash, Crucible and Halogen engines) on a single shared GPU.
- **Multi-rail TP=2 with donkey** — camel and donkey run a tensor-parallel pair over **two RoCE v2 links** (dual E810-XXVDA2 2×25 GbE SFP28 DAC), striping one TP=2 link across both rails. Measured: prefill **2,205.8 tok/s** on a 65,661-token prompt (**+16.1%** over single-rail), decode ~62–63 tok/s (unchanged, GPU-bound). A ~10-hour production soak carried 310+ requests with zero failures.
- camel joins donkey as an RPC worker (llama.cpp RPC2 over the dual rails) when a model needs more memory than either machine has alone — e.g. **DeepSeek-V4.1-Flash-1214** at 4.4–7.5 tok/s streamed.

## donkey

donkey is a second Minisforum MS-S1 Max mini PC running Linux, providing RPC worker capacity to camel's llama-server over the tailnet.

### Hardware

- **Machine:** Minisforum MS-S1 Max mini PC
- **CPU:** AMD Ryzen AI Max+ 395 "Strix Halo" — 16 Zen 5 cores / 32 threads, up to 5.1 GHz, 64 MB L3
- **GPU:** AMD Radeon 8060S, 40 CU RDNA 3.5 integrated graphics
- **Memory:** 128 GB LPDDR5x-8000 unified (shared with GPU on a 256-bit bus)
- **Storage:** Dual M.2 NVMe SSD slots
- **Networking:** Dual 10GbE, 2 × USB4 v2 (80 Gbps), Wi-Fi 7
- **Operating system:** Linux, amdgpu kernel driver, ROCm 10.2 userspace at `/home/camel/opt/rocm-10.2`
- **GPU access:** member of `render` and `video` groups
- **Chassis:** 2U rack-mountable aluminum case, built-in 320 W PSU, PCIe x16 slot, Wi-Fi 7.

### Serving stack

- **ggml-rpc-server** on ports `50052`/`50053` (one per 25 GbE rail), providing RPC worker capacity for streamed MoE models.
- **Gufo TP=2 rank 1** — the second half of the multi-rail tensor-parallel pair with camel, serving its shard of **Qwen3.8-Flash-Next UD-Q4_K_XL + DFlash2** at 256K context over the twin RoCE links (rails=2 verified on both ranks post-recovery).
- donkey joins camel as an RPC worker for models that exceed a single machine's memory.

## grizzly

grizzly is a 2026 ThinkPad X1 Carbon Gen 14 running Linux, serving as the lab's orchestration host.

### Hardware

- **Machine:** ThinkPad X1 Carbon Gen 14 (21V7CTO1WW)
- **CPU:** Intel Core Ultra 7 355, 8 cores / 8 threads
- **GPU:** Intel Arc integrated (Panther Lake iGPU)
- **Memory:** 32 GB DDR5
- **Storage:** 1 TB NVMe (Micron MTFDKBA1T0TGW-2BP15ABLT)
- **Networking:** 10 GbE
- **Operating system:** Linux, Intel i915 / Xe graphics stack

### Serving stack

- **Hermes Agent** — the lab's control plane runs here as `hermes-gateway.service`, started at boot, restarted on failure, and keeping its state under `~/.hermes`. Hermes connects the chat interfaces, model endpoints, tools, skills, memory and scheduled jobs, and coordinates work across camel and donkey.

## shadowfax (sold)

**shadowfax** was a custom AMD desktop running Ubuntu, sold on 13 November 2026 after 3 days on the market.

### Hardware

- **Motherboard:** ASUS ROG Crosshair X870E Hero
- **CPU:** AMD Ryzen 9 9950X3D — 16 cores, 32 threads, 5.76 GHz boost, 128 MB L3 cache
- **CPU cooler:** DeepCool Assassin IV dual-tower air cooler
- **Memory:** 64 GB Kingston Fury Beast DDR5-6000 CL30 (2 × 32 GB), about 62 GiB usable
- **GPUs:** two EVGA GeForce RTX 3090 FTW3 Ultra cards (GA102, 24 GB GDDR6X each), driver 595.99.02, CUDA 13.2; board power limits 500 W and 450 W
- **GPU interconnect:** EVGA 4-slot NVLink bridge, four links at 14.062 GB/s each (`NV4`, roughly 56 GB/s per direction)
- **Storage:** WD_BLACK SN850X 4 TB NVMe, about 1.7 TB in use
- **Power supply:** Seasonic PRIME PX-1600 ATX 3, 1600 W 80+ Platinum, fully modular
- **Case:** Fractal Design Torrent, high-airflow tower
- **Networking:** Aquantia AQC107 10 GbE (connected at 10 Gb/s), Intel I226-V 2.5 GbE, Realtek RTL8126 5 GbE, MediaTek MT7927 Wi-Fi 7 and a Thunderbolt 3 add-in card
- **Operating system:** Ubuntu 24.04.5 LTS, kernel 7.0.0-38-generic

### Serving stack

- **Tabby with ExLlamaV3 1.6.3** served **Qwen3.8-27B at EXL3 5 bpw** (19 GB) across both GPUs, with tensor parallelism and a 22/22 GB split.
- Speculative decoding used **MTP with 5 draft tokens**; the maximum batch size was 4.
- Context was a single **262,144-token (256K)** window with a 327,680-token FP16 KV cache.
- The model backend was bound to `127.0.0.1:18083`; an inference-only proxy exposed port `18080` on the tailnet.
- **DeepSeek-V4-Flash-REAP** — a 132-expert FP8 mixture-of-experts (6 active experts, 43 layers, 1M-token maximum context) with 79 GB of local weights — ran through the [Colibri](https://github.com/bobsummerwill/colibri) runtime.

## zebra (sold)

**zebra** was a Mac mini M4 Pro running macOS, sold on 13 November 2026 after 3 days on the market.

### Hardware

- **Machine:** Mac mini (Mac16,11), Apple M4 Pro
- **CPU:** 14 cores — 10 performance and 4 efficiency
- **GPU:** 20-core Apple GPU, Metal 4
- **Memory:** 64 GB unified
- **Storage:** 1 TB Apple SSD (AP1024Z, 994.7 GB), about 615 GB in use (379 GB free)
- **Networking:** 10 Gigabit Ethernet (10Gbase-T), Wi-Fi 6E (802.11ax), three Thunderbolt 5 ports (up to 120 Gb/s)
- **Operating system:** macOS 27.0.1 (build 26A434)

### Serving stack

- **llama.cpp 0.6.0-dev** (build 132, commit `42c787e`, Metal) served **Gemma-4-31B-it Q4_K_M** (17 GB) on demand.
- The server ran 999 GPU layers with flash attention, batch 1024 / ubatch 512, a **131,072-token context** and the alias `gemma-4-31b` on port `18080`, managed by the `com.zebra.llama-gemma` LaunchAgent so it was available after a reboot.
- The local model cache also carried Qwen3.8-27B and Qwen3-30B-A3B Q4_K_M.
- zebra could join shadowfax as an RPC worker when a model needed more memory than either machine had alone.

## Hermes Agent

Hermes Agent is the control plane for the lab: one gateway process connects the chat interfaces, model endpoints, tools, skills, memory and scheduled jobs. It runs on **grizzly** as `hermes-gateway.service`, started at boot, restarted on failure, and keeps its state under `~/.hermes`.

### Custom skills

Custom skills extend Hermes Agent beyond its base capabilities. The live skill set covers:

- **AI agents & models:** autonomous agent orchestration (claude-code, codex, computer-use), direct access to external models (gpt-6-astra via OpenAI), Qwen GGUF model downloads, red teaming
- **Personal & finance:** Bob's job search (resume, positioning, outreach), Amazon.ca/Monarch transaction enrichment, Monarch HTML reports
- **Website & publishing:** Jekyll post publishing for this site, Exocortex tailnet preview, Exocortex refresh on GitHub issue mutations
- **GitHub & devops:** GitHub workflow management (PRs, issues, CI/CD), verifying GitHub remote truth via App tokens, live-canonical state sync to the openclaw-team mirror, cron prompt drift repair, software development, mcp client/bridge
- **System & diagnostics:** crash diagnosis from coredumps, Omarchy skills, networking, media, email, smart home, gaming, social media, web, music creation, diagramming, domain, note-taking, feeds
- **Research & data:** academic research and literature review, data science, productivity, work discipline (anomaly monitoring, verification gates, effort allocation)
- **Apple / macOS:** native app integration, accessibility, iMessage, reminders, find-my

Historical shadowfax-era skills (llama-cpp-shadowfax, shadowfax-serving-stack, shadowfax heartbeats and harnesses, shadowfax eval scaffolds) are retained but no longer active since the machine was sold.

---

*Last updated 2026-12-19. camel, donkey and grizzly are the active lab; shadowfax and zebra hardware and software details are retained as historical records.*
