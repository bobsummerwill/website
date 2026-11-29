---
layout: page
title: "AI Home Lab"
permalink: /ai-home-lab/
---

The lab is now run by **camel**, **donkey** and **grizzly** serving local models over the private tailnet. **shadowfax** and **zebra** were both sold on 13 November 2026, after 3 days on the market each; their details are retained below as historical records.

<img src="{{ '/assets/images/home-ai-lab.jpg' | relative_url }}" alt="The AI home lab: camel and donkey workstations" style="width:100%;max-width:100%;border-radius:8px;margin-bottom:1rem;" />

<video controls preload="metadata" style="width:100%;max-width:100%;border-radius:8px;">
  <source src="{{ '/assets/images/home-ai-lab-video.mp4' | relative_url }}" type="video/mp4">
  Your browser does not support the video tag.
</video>

## Fleet

| | **camel** | **donkey** | **grizzly** | **shadowfax** | **zebra** |
|---|---|---|---|---|---|
| Status | **Active** | **Active** | **Active** | **Sold** — 3 days on market | **Sold** — 3 days on market |
| Role | Local LLM serving (llama.cpp), RPC worker | Local LLM serving (llama.cpp), RPC worker | Hermes Agent control plane, orchestration | GPU serving and orchestration | Local model serving and RPC |
| Machine | Minisforum MS-S1 Max mini PC | Minisforum MS-S1 Max mini PC | Custom desktop (Intel Panther Lake) | Custom desktop | Mac mini (Mac16,11) |
| CPU | AMD Ryzen AI Max+ 395, 16C/32T, up to 5.1 GHz, 64 MB L3 | AMD Ryzen AI Max+ 395, 16C/32T, up to 5.1 GHz, 64 MB L3 | Intel Core Ultra 7 355, 8C/8T | AMD Ryzen 9 9950X3D, 16C/32T, up to 5.76 GHz, 128 MB L3 | Apple M4 Pro, 14 cores (10 performance + 4 efficiency) |
| GPU | AMD Radeon 8060S, 40 CU RDNA 3.5 | AMD Radeon 8060S, 40 CU RDNA 3.5 | Intel Arc (Panther Lake iGPU) | 2 x NVIDIA GeForce RTX 3090, 24 GB each, NVLink-bridged | Apple M4 Pro, 20-core GPU, Metal 4 |
| Memory | 128 GB LPDDR5x-8000 unified | 128 GB LPDDR5x-8000 unified | 32 GB DDR5 | 64 GB DDR5 | 64 GB unified |
| Storage | Dual M.2 NVMe SSD slots | Dual M.2 NVMe SSD slots | NVMe | WD_BLACK SN850X 4 TB NVMe | 1 TB Apple SSD (AP1024Z) |
| Networking | Dual 10GbE, 2 x USB4 v2 (80 Gbps), Wi-Fi 7 | Dual 10GbE, 2 x USB4 v2 (80 Gbps), Wi-Fi 7 | 10 GbE | 10 GbE, 2.5 GbE, 5 GbE, Wi-Fi 7, Thunderbolt 3 | 10 GbE, Wi-Fi 6E, 3 x Thunderbolt 5 |
| Operating system | Linux, amdgpu + ROCm 10.2 | Linux, amdgpu + ROCm 10.2 | Linux, Intel i915 / Xe | Ubuntu 24.04.5 LTS (kernel 7.0.0-38) | macOS 27.0.1 |

## camel

camel is a Minisforum MS-S1 Max mini PC powered by the AMD Ryzen AI Max+ 395 "Strix Halo" — 16 Zen 5 cores / 32 threads up to 5.1 GHz, 40-CU Radeon 8060S integrated graphics (RDNA 3.5), and 128 GB of LPDDR5x-8000 unified memory on a 256-bit bus shared with the GPU. It runs Linux with the amdgpu kernel driver and a hand-installed ROCm 10.2 userspace at `/home/camel/opt/rocm-10.2`, and is a member of the `render` and `video` groups for GPU access.

### Hardware

- **Machine:** Minisforum MS-S1 Max mini PC
- **CPU:** AMD Ryzen AI Max+ 395 "Strix Halo" — 16 Zen 5 cores / 32 threads, up to 5.1 GHz, 64 MB L3
- **GPU:** AMD Radeon 8060S, 40 CU RDNA 3.5 integrated graphics
- **Memory:** 128 GB LPDDR5x-8000 unified (shared with GPU on a 256-bit bus)
- **Storage:** Dual M.2 NVMe SSD slots
- **Networking:** Dual 10GbE, 2 × USB4 v2 (80 Gbps), Wi-Fi 7
- **Operating system:** Linux, amdgpu kernel driver, ROCm 10.2 userspace at `/home/camel/opt/rocm-10.2`
- **GPU access:** member of `render` and `video` groups

### Chassis

2U rack-mountable aluminum case, built-in 320 W PSU, PCIe x16 slot, Wi-Fi 7.

### Serving stack

- **llama.cpp `llama-server`** serves **deepseek-v4.1-flash** on port `8080` at `http://100.103.20.81:8080/v1`, live-verified end-to-end (~11–25 s round-trip for transcript cleanup).
- camel joins donkey as an RPC worker when a model needs more memory than either machine has alone.

## donkey

donkey is a second Minisforum MS-S1 Max mini PC with the same configuration as camel: AMD Ryzen AI Max+ 395 "Strix Halo" (16 Zen 5 cores / 32 threads, 40-CU Radeon 8060S RDNA 3.5 GPU, 128 GB LPDDR5x-8000 unified memory), Linux, amdgpu kernel driver, ROCm 10.2 userspace at `/home/camel/opt/rocm-10.2`, and membership in the `render` and `video` groups. It serves as a second local-LLM host and RPC worker alongside camel.

### Hardware

- **Machine:** Minisforum MS-S1 Max mini PC
- **CPU:** AMD Ryzen AI Max+ 395 "Strix Halo" — 16 Zen 5 cores / 32 threads, up to 5.1 GHz, 64 MB L3
- **GPU:** AMD Radeon 8060S, 40 CU RDNA 3.5 integrated graphics
- **Memory:** 128 GB LPDDR5x-8000 unified (shared with GPU on a 256-bit bus)
- **Storage:** Dual M.2 NVMe SSD slots
- **Networking:** Dual 10GbE, 2 × USB4 v2 (80 Gbps), Wi-Fi 7
- **Operating system:** Linux, amdgpu kernel driver, ROCm 10.2 userspace at `/home/camel/opt/rocm-10.2`
- **GPU access:** member of `render` and `video` groups

### Chassis

2U rack-mountable aluminum case, built-in 320 W PSU, PCIe x16 slot, Wi-Fi 7.

### Serving stack

- **llama.cpp `llama-server`** on port `8080`, mirroring camel's endpoint for redundancy and load sharing.
- donkey joins camel as an RPC worker for models that exceed a single machine's memory.

## grizzly

grizzly is an Intel Panther Lake custom desktop running Linux, serving as the lab's orchestration host.

### Hardware

- **Machine:** Custom desktop
- **CPU:** Intel Core Ultra 7 355, 8 cores / 8 threads
- **GPU:** Intel Arc integrated (Panther Lake iGPU, PCI device `0xb090`)
- **Memory:** 32 GB DDR5
- **Storage:** NVMe
- **Networking:** 10 GbE
- **Operating system:** Linux, Intel i915 / Xe graphics stack

### Serving stack

- **Hermes Agent** — the lab's control plane runs here as `hermes-gateway.service`, started at boot, restarted on failure, and keeping its state under `~/.hermes`. Hermes connects the chat interfaces, model endpoints, tools, skills, memory and scheduled jobs, and coordinates work across camel and donkey.

## shadowfax (sold)

**shadowfax** was a custom AMD desktop with two RTX 3090s joined by NVLink. It ran the large-model serving stack and the Hermes Agent gateway. It was listed at **US$5,100** (≈ C$7,200) on 10 November 2026 and sold with the EVGA 4-slot NVLink bridge for **C$8,500** (≈ US$6,000) on 13 November 2026 — **3 days on the market**. The bridge had been listed separately at US$1,000 and sold with the machine, also after 3 days. The [SOLD listing](/2026/11/10/shadowfax-dual-rtx-3090-workstation-for-sale/) has the full specifications and photos.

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

**zebra** was a Mac mini with an M4 Pro, 64 GB of unified memory and 10 Gigabit Ethernet. It served local models and could act as an RPC worker. It had been left running for long stretches, but in practice it saw light, occasional use rather than a constant workload. It was listed at **US$2,500** (≈ C$3,500) on 10 November 2026 and sold for **C$3,500** (≈ US$2,500) on 13 November 2026 — **3 days on the market**. The [SOLD listing](/2026/11/10/zebra-mac-mini-m4-pro-for-sale/) has the full specifications and photos.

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

## On the tailnet

- [Tailscale](https://tailscale.com) provides the private mesh, MagicDNS names and ACL-based SSH access.
- Current OpenAI-compatible endpoints:
  - `http://camel:18080/v1` — deepseek-v4.1-flash, via llama.cpp `llama-server` (100.103.20.81:8080)
  - `http://donkey:18080/v1` — deepseek-v4.1-flash, via llama.cpp `llama-server`
- Hermes Agent (`hermes-gateway.service`) runs on **grizzly** as the lab's control plane, coordinating chat interfaces, model endpoints, tools, skills, memory and scheduled jobs across camel and donkey.
- Access is per-device through Tailscale ACLs; no ports are forwarded to the internet.
- While shadowfax and zebra were running, their endpoints were:
  - `http://shadowfax:18080/v1` — Qwen3.8-27B, through the inference-only proxy
  - `http://zebra:18080/v1` — Gemma-4-31B
- With both machines sold, the `shadowfax` and `zebra` endpoints are gone. The tailnet itself remains in use for the family's laptops, phones and desktops.

## On the tailnet (devices)

- **camel** — 100.103.20.81 (`camel.tailbcc578.ts.net`), tag:lab — local LLM serving
- **donkey** — 100.120.61.26 (`donkey.tailbcc578.ts.net`), tag:lab — local LLM serving
- **grizzly** — 100.125.126.125 (`grizzly.tailbcc578.ts.net`), tag:lab — Hermes Agent control plane

## Hermes Agent

Hermes Agent is the control plane for the lab: one gateway process connects the chat interfaces, model endpoints, tools, skills, memory and scheduled jobs. It runs on **grizzly** as `hermes-gateway.service`, started at boot, restarted on failure, and keeps its state under `~/.hermes`.

### Custom skills

Most of the useful behavior here came from custom skills the agent wrote for this lab. They covered running and benchmarking the serving stack, publishing services on the tailnet and diagnosing peer or ACL problems, keeping long-running autonomous work anchored to GitHub issues and live state, and handling recurring personal finance and task workflows. Others wired in local browser automation, coding harnesses, email and file services.

---

*Last updated 2026-11-29. camel, donkey and grizzly are the active lab; shadowfax and zebra hardware and software details are retained as historical records.*
