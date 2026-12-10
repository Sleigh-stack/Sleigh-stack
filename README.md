<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" alt="Vedant Kumar — software that shows its work" width="100%">
</picture>

I build software that has to be correct before it is impressive: a machine learning framework whose
engine is written from first principles, an Android security layer where a model may suggest but never
decide, a browser that composes its own music instead of streaming it, and command-line tools that
return a number you can trace back to its source.

<p>
<a href="https://github.com/Sleigh-stack?tab=repositories">Repositories</a> &nbsp;·&nbsp;
<a href="https://vedant-kumar.netlify.app/">Portfolio</a> &nbsp;·&nbsp;
<a href="mailto:email2vedantk@gmail.com">Email</a>
</p>

---

## 01 — Selected work

### CORTEX — a machine learning framework built from first principles

C++20 · pybind11 · Python · React + TypeScript · D3 · 101 tests · Apache-2.0

<img src="https://raw.githubusercontent.com/Sleigh-stack/CORTEX/main/assets/screenshots/studio-training-live.png" alt="CORTEX Studio: live loss curve, evaluation accuracy, gradient magnitude and throughput from a real training run" width="100%">

A tensor engine, reverse-mode autodiff, convolution, attention and a training loop written in this
repository — no PyTorch, TensorFlow or JAX underneath. Strided views cost nothing; the backward pass
walks a recorded graph and scatters gradients through storage offsets. Studio streams a real run over
SSE and plots what the engine produced, including the autograd graph itself. The benchmarks are
measured and honest: NumPy's BLAS is 2–3× faster at 512×512.

[Repository](https://github.com/Sleigh-stack/CORTEX) · [Architecture](https://github.com/Sleigh-stack/CORTEX/blob/main/docs/architecture.md) · [Limitations](https://github.com/Sleigh-stack/CORTEX/blob/main/docs/limitations.md)

### Vigil OS — security decisions you can audit

Kotlin · Jetpack Compose · ONNX · eight Gradle modules · 197 tests

An Android security layer built on one rule: **the risk engine decides, the model only contributes
signals.** On-device classification, opt-in redacted cloud escalation, and a deterministic 0–100 score
that can be recomputed and explained. No verdict depends on an LLM.

[Repository](https://github.com/Sleigh-stack/Vigil-OS) · [Architecture](https://github.com/Sleigh-stack/Vigil-OS#architecture)

### SENTINEL — a security workspace organised around four questions

React · TypeScript · hand-written SVG charts · deterministic estate

<img src="https://raw.githubusercontent.com/Sleigh-stack/SENTINEL/main/assets/screenshots/overview.png" alt="SENTINEL command centre: posture and risk score, critical findings, active incidents, threat activity and priority actions" width="100%">

What is happening, what is dangerous, what is affected, what to do next. Every figure on the screen
comes from one seeded data graph, so a screenshot, a bug report and a review describe the same system.
Remediating a finding recomputes the whole estate.

[Repository](https://github.com/Sleigh-stack/SENTINEL)

### NEXUS — an AI console that keeps the keys off the client

React 19 · Three.js · Vite · server-side model relay

<img src="https://raw.githubusercontent.com/Sleigh-stack/Nexus/main/assets/screenshots/dashboard.png" alt="NEXUS dashboard: shader core in the ONLINE state, live instrument band and system resources" width="100%">

A shader-driven core that reads application state, a workspace scanner that indexes the repository it
runs in, and a relay that holds provider keys on the dev server. The cinematic part is honest: every
number on the HUD is measured.

[Repository](https://github.com/Sleigh-stack/Nexus)

### ZenRadio AI — radio that composes instead of streaming

TypeScript · React 19 · Web Audio · Zustand

<img src="https://raw.githubusercontent.com/Sleigh-stack/ZenRadio-AI/main/assets/screenshots/home.png" alt="ZenRadio AI home: editorial hero, saved stations, live global directory and playback bar" width="100%">

Each track is a recipe — tempo, mode, energy, seed — sequenced bar by bar into the Web Audio graph. No
audio files, no bitrate, no buffering state. A mood is a filter over recipes; a request in plain
language composes a set rather than returning a list.

[Repository](https://github.com/Sleigh-stack/ZenRadio-AI)

---

## 02 — Tools

Four command-line programs, each built because the shell one-liner it replaced was silently wrong.

**[subnet-forge](https://github.com/Sleigh-stack/subnet-forge)** — Inspect, split and VLSM-allocate IPv4
space: best fit, overlap detection, waste reported per allocation. `Python · stdlib`

**[log-triage](https://github.com/Sleigh-stack/log-triage)** — Credential attacks in SSH logs: brute
force, password spray, enumeration, off-hours access. `Python · stdlib`

**[threat-model](https://github.com/Sleigh-stack/threat-model)** — A STRIDE model as YAML, rendered to a
review document, a mermaid diagram and a risk register that can fail a CI build. `Python · PyYAML`

**[regex-lens](https://github.com/Sleigh-stack/regex-lens)** — Parse a regular expression, explain it in
sentences, match with it, draw its structure. `TypeScript · Node 22+`

Captured from the installed build:

```
$ subnet-forge allocate 10.20.0.0/24 --request web:60 --request api:28 --request db:12 --request vpn:6

Plan for 10.20.0.0/24

  requests       4
  allocated      120 addresses (46.9% of the parent)
  free           136 addresses
  host use       41.7% of usable capacity

label  cidr            wanted  usable  waste  range
-----  --------------  ------  ------  -----  --------------------------
web    10.20.0.0/26    60      62      2      10.20.0.1 -> 10.20.0.62
api    10.20.0.64/27   28      30      2      10.20.0.65 -> 10.20.0.94
db     10.20.0.96/28   12      14      2      10.20.0.97 -> 10.20.0.110
vpn    10.20.0.112/29  6       6       0      10.20.0.113 -> 10.20.0.118
```

---

## 03 — All repositories

Sixteen public repositories. Thirteen are mine, licensed and documented with their limits; two are
forks kept for reference.

| Repository | What it is |
|---|---|
| **[CORTEX](https://github.com/Sleigh-stack/CORTEX)** | From-scratch ML framework: C++20 tensor engine, autograd, transformers, Studio · 81 tests |
| **[Vigil OS](https://github.com/Sleigh-stack/Vigil-OS)** | Android security layer: on-device detection, deterministic risk engine, 197 tests |
| **[SENTINEL](https://github.com/Sleigh-stack/SENTINEL)** | Security operations interface over a seeded, self-consistent estate |
| **[NEXUS](https://github.com/Sleigh-stack/Nexus)** | AI command centre with a shader core, workspace scanner and server-side relay |
| **[ZenRadio AI](https://github.com/Sleigh-stack/ZenRadio-AI)** | Generative radio: a bar-scheduled Web Audio engine and a prompt lexicon |
| **[ULTRON](https://github.com/Sleigh-stack/Ultron)** | Local voice loop: VAD, Whisper, a local model, a DSP chain for the reply · 81 tests |
| **[ZombieOutbreak](https://github.com/Sleigh-stack/ZombieOutbreak)** | Multiplayer wave-defence in typed Luau with server-authoritative logic |
| **[OS Image Library](https://github.com/Sleigh-stack/OS-Image-Library)** | Ventoy multiboot library with resumable downloads and real SHA-256 checks |
| **[subnet-forge](https://github.com/Sleigh-stack/subnet-forge)** | IPv4 planning and VLSM allocation · 56 tests |
| **[regex-lens](https://github.com/Sleigh-stack/regex-lens)** | Regex parser, explainer, matcher and diagrammer, checked against `RegExp` · 47 tests |
| **[threat-model](https://github.com/Sleigh-stack/threat-model)** | STRIDE models as data, rendered and gated in CI · 41 tests |
| **[log-triage](https://github.com/Sleigh-stack/log-triage)** | SSH credential-attack detection without a SIEM · 28 tests |
| **[git-archaeology](https://github.com/Sleigh-stack/git-archaeology)** | History analytics: hotspots, bus factor, cadence, ownership · 27 tests |
| *[MusicBot](https://github.com/Sleigh-stack/MusicBot)* · *[warp](https://github.com/Sleigh-stack/warp)* | Forks, kept for reference. Upstream code, not mine |

---

## 04 — Evidence

| | |
|---|---|
| **Tests** | 578 passing, reproducible from a clean clone. The four Python and TypeScript tools need no network, GPU or device; CORTEX builds its engine locally |
| **CI** | 10 GitHub Actions pipelines, on Ubuntu and Windows |
| **Licence** | MIT on the application projects, Apache-2.0 on CORTEX |
| **Languages** | C++20 · TypeScript · Python · Kotlin · Luau · PowerShell |
| **Stack** | CMake · pybind11 · React 19 · Vite · D3 · FastAPI · Three.js · Web Audio · ONNX Runtime · faster-whisper · Ollama · Gradle |

---

## 05 — Method

- **Deterministic core, probabilistic edge.** Seeded data, seeded audio, fixed inputs. A model may rank and suggest; it does not decide.
- **Limits written down.** Every README has a section on what the project does not do. It is the first thing a reviewer should read.
- **Show the work.** No readout without a source, no metric without a command that reproduces it, no screenshot taken from a mock-up. When a benchmark says another library is faster, the README says so.

---

<p align="center">
<sub>Vedant Kumar · <a href="https://vedant-kumar.netlify.app/">vedant-kumar.netlify.app</a> · <a href="mailto:email2vedantk@gmail.com">email2vedantk@gmail.com</a> · <a href="https://www.linkedin.com/in/vedant-kumar-development/">linkedin</a></sub>
</p>
