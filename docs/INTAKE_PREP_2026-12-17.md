<!-- Copyright (c) 2026 Mario Mathurin. All Rights Reserved. -->

# Project Malum — Pi 5 Bare-Metal VideoCore 7 / NVMe / DMA Research Digest & MarzsOS Bridge

**Repo:** `Marzssss/projectmalum` | **`main` HEAD:** `ea9783ef3e4a` (2026-12-08) | **Intake Date:** 2026-12-17 19:20 ET (America/New_York)

## Zero-Slippage Coverage Matrix for This Repo

| Item ID | Role | Source Lines | Title |
|---|---|---|---|
| INT-013 | Cross-Repo Avenue | L4930-L5344 | T06 — Operating System History & Survival Lessons (Windows/macOS/Linux/iOS/Android/ChromeOS/Unix/BSD/TempleOS) |
| INT-032 | Cross-Repo Avenue | L10596-L10750 | T17 + Bare-Metal Pi 5 Challenge (ProjectMalum macOS 27.2 on Pi 5 & MarzsOS DMA Mandate) |


## 1. Key Findings from Bare-Metal macOS 27.2 on Pi 5 Analysis (INT-032 / T17)
- **What Works:** Bare-metal XNU boot on Raspberry Pi 5 (8 GB) with no Linux layer, NVMe boot path, debug probe instrumentation, early USB/networking/input bring-up, and initial VideoCore 7 graphics path (~2 fps early unoptimized compositor).
- **Primary Bottlenecks:** Polled I/O paths, missing full DMA scatter-gather acceleration on early storage/bus drivers, and unaccelerated compositor paths.
- **Bridge to MarzsOS (Marzs's Directive L10747):** Feed Project Malum hardware bring-up telemetry (RP1 PCIe BAR mapping, VideoCore 7 command submission, NVMe queue bring-up) into **MarzsOS** so MarzsOS proves bare-metal/minimal-kernel Pi 5 speed with DMA-first storage (>50 MB/s SD / >400 MB/s NVMe vs 600 KB/s polled) and 60 Hz zero-copy KMS scanout.

## Cybernetic Team Execution Brief (Ready for Immediate Kickoff)

### Positive (Architecture, Queue Governance, Cross-Repo Coordination & Release Gates)
- INT-013 (cross-repo): Align MarzsOS 0.4.5+ roadmap with boot-time, driver-coverage, and UX-speed KPIs.
- INT-032 (cross-repo): Coordinate MarzsOS Pi 5 DMA/NVMe/VideoCore-7 performance bench plan and link to existing E0 display & kernel work (#130, #133, #134).

### Claude (Prototyping, Core Implementation, Shaders/Physics/UX & Offline Tooling)
- INT-013 (cross-repo): Document Pi 5 peripheral & display driver bring-up milestones alongside existing E0/KCVE/BPF work.
- INT-032 (cross-repo): Author RP1/PCIe DMA ring-buffer & zero-copy display-path architecture spec and benchmark methodology.

### Codex (Automated Verification, Benchmarks, Fuzz/Property Tests & CI Contracts)
- INT-013 (cross-repo): Automate boot-time and memory-footprint regression budgets in MarzsOS CI.
- INT-032 (cross-repo): Build automated Pi 5 storage throughput (DD/fio DMA vs polled) and KMS 60Hz frame-flip verification scripts.

---
*Positive MacBook: Intake Prep | Branch: `docs/intake-prep-2026-12-17` | Timestamp: 2026-12-17 19:20 ET (America/New_York) | Zero-Slippage Source SHA-256: `8f395715683d1e9e9276e7b7d8ad9fc5e9269a8dc766eb3f6b2ec69c4aacf252`*
