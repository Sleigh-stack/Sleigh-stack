<div align="center">

<img src="assets/profile-banner.svg" alt="Vedant — software engineering, AI/ML, security and open source" width="100%">

<br>

**Software engineer.** I work on realtime systems, on-device AI, and security tooling — the kind of
software where the output has to be explainable, not just plausible.

<a href="#all-repositories"><img src="https://img.shields.io/badge/Projects-12-161b22?style=flat-square&logo=github&logoColor=white" alt="Projects"></a>
<img src="https://img.shields.io/badge/Tests-477%20passing-2dd4bf?style=flat-square&labelColor=0d1117&color=2dd4bf" alt="Tests">
<img src="https://img.shields.io/badge/Focus-AI%20%2F%20Security%20%2F%20Systems-0d1117?style=flat-square&labelColor=0d1117&color=2dd4bf" alt="Focus">
<img src="https://img.shields.io/badge/License-MIT-0d1117?style=flat-square&labelColor=0d1117&color=22c55e" alt="License">

</div>

---

## What I work on

<table>
<tr>
<td width="25%" valign="top">

**AI / ML systems**

Local inference, streaming models, and pipelines where the model proposes and deterministic code decides.
No API keys in the browser.

</td>
<td width="25%" valign="top">

**Cybersecurity**

Threat analysis with auditable verdicts, on-device classification, and tooling that verifies instead of
hopes.

</td>
<td width="25%" valign="top">

**Systems & platforms**

Real-time audio, Android/JVM modules, and desktop tooling — memory, timing and failure behaviour matter as
much as features.

</td>
<td width="25%" valign="top">

**Open source**

Code that explains its own limits: README sections on what a project does *not* do, and why.

</td>
</tr>
</table>

---

## Selected work

<table>
<tr>
<td width="50%" valign="top">

### [ZenRadio AI](https://github.com/Sleigh-stack/ZenRadio-AI)

A radio app that **synthesizes its own music**. A bar-scheduled Web Audio engine composes each track from a
recipe and a seed; discovery is a prompt lexicon that composes a mix instead of searching a catalogue.

`TypeScript` `React 19` `Web Audio` `Zustand`

</td>
<td width="50%" valign="top">

### [Vigil OS](https://github.com/Sleigh-stack/Vigil-OS)

An Android security layer where **an LLM may contribute signals but never decides a verdict**. On-device
classifier, opt-in redacted cloud escalation, deterministic 0–100 risk engine, 197 tests.

`Kotlin` `Compose` `ONNX` `7 JVM modules`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [SENTINEL](https://github.com/Sleigh-stack/SENTINEL)

Security operations interface organised around four questions: what is happening, what is dangerous, what is
affected, what to do next. Remediating a finding recomputes the whole estate.

`React` `TypeScript` `Hand-rolled SVG` `Deterministic data`

</td>
<td width="50%" valign="top">

### [NEXUS](https://github.com/Sleigh-stack/Nexus)

An AI command centre that scans the repository it runs in. Shader-driven core wired to real state; a
server-side relay keeps model keys out of the browser.

`React 19` `Three.js` `Vite` `Streaming APIs`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [ULTRON](https://github.com/Sleigh-stack/Ultron)

A fully local voice loop: VAD-gated capture, Whisper, a local model, and a NumPy/SciPy chain that turns SAPI
output into a machine voice. 81 tests, no hardware required.

`Python` `faster-whisper` `Ollama` `DSP`

</td>
<td width="50%" valign="top">

### [OS Image Library](https://github.com/Sleigh-stack/OS-Image-Library)

A portable Ventoy multiboot library: resumable downloads of current official releases, real checksum
verification, and a dark boot menu built from a single manifest.

`PowerShell 5.1` `Ventoy` `SHA-256`

</td>
</tr>
</table>

---

## Tooling

Five single-purpose command-line tools. Each one exists because the spreadsheet or the shell one-liner it replaced
was wrong in a way nobody noticed.

| Tool | What it does | Evidence |
|---|---|---|
| **[git-archaeology](https://github.com/Sleigh-stack/git-archaeology)** | Reads a commit log and reports what it means: change hotspots, bus factor, cadence, directory ownership | 27 tests · stdlib only |
| **[log-triage](https://github.com/Sleigh-stack/log-triage)** | Finds brute force, password spray, enumeration and off-hours access in SSH logs — no SIEM | 28 tests · stdlib only |
| **[threat-model](https://github.com/Sleigh-stack/threat-model)** | Validates a STRIDE model written as YAML, then renders the review document, a mermaid DFD and a risk register that can fail a build | 41 tests · 1 dependency |
| **[subnet-forge](https://github.com/Sleigh-stack/subnet-forge)** | Inspects, splits and VLSM-allocates IPv4 space, with `/31`, `/32` and alignment handled correctly | 56 tests · stdlib only |
| **[regex-lens](https://github.com/Sleigh-stack/regex-lens)** | Parses a regex, explains it in sentences, matches it, and draws its structure — checked against JavaScript's engine as an oracle | 47 tests · no build step |

---

## All repositories

GitHub only pins six, so the complete list lives here. Every repository below is public, MIT licensed, and has a
README that states what the project does *not* do.

**Systems & interfaces**

| Repository | What it is | Stack |
|---|---|---|
| [Vigil OS](https://github.com/Sleigh-stack/Vigil-OS) | Android security layer where a model may contribute signals but never decides a verdict | Kotlin · Compose · ONNX |
| [ZenRadio AI](https://github.com/Sleigh-stack/ZenRadio-AI) | Radio app that composes its own music in the browser from a recipe and a seed | TypeScript · React 19 · Web Audio |
| [NEXUS](https://github.com/Sleigh-stack/Nexus) | AI command centre: shader-driven core, real repository scanning, server-side model relay | React 19 · Three.js · Vite |
| [ULTRON](https://github.com/Sleigh-stack/Ultron) | Fully local voice loop: VAD capture, Whisper, a local model, and a DSP chain for the reply | Python · faster-whisper · Ollama |
| [ZombieOutbreak](https://github.com/Sleigh-stack/ZombieOutbreak) | Multiplayer Roblox wave-defence written as a real Rojo project with server-authoritative logic | Luau · Rojo |
| [OS Image Library](https://github.com/Sleigh-stack/OS-Image-Library) | Portable Ventoy multiboot library: resumable downloads, real checksum verification, generated boot menu | PowerShell 5.1 · SHA-256 |

**Security engineering**

| Repository | What it is | Stack |
|---|---|---|
| [SENTINEL](https://github.com/Sleigh-stack/SENTINEL) | Security operations interface organised around four questions; remediating a finding recomputes the estate | React · TypeScript · hand-rolled SVG |
| [log-triage](https://github.com/Sleigh-stack/log-triage) | Five rules over SSH authentication logs, with thresholds you can see and findings that carry their evidence | Python |
| [threat-model](https://github.com/Sleigh-stack/threat-model) | A threat model as data: schema, cross-references, fixed risk matrix, `--check` gate for CI | Python · PyYAML |

**Engineering tooling**

| Repository | What it is | Stack |
|---|---|---|
| [git-archaeology](https://github.com/Sleigh-stack/git-archaeology) | Repository history analytics: hotspots, bus factor, single-author files, cadence, ownership | Python |
| [subnet-forge](https://github.com/Sleigh-stack/subnet-forge) | IPv4 planning: split, VLSM allocate with best fit, overlap detection, waste per allocation | Python |
| [regex-lens](https://github.com/Sleigh-stack/regex-lens) | Regex parser, explainer, backtracking matcher and SVG diagrammer, differentially tested against `RegExp` | TypeScript · Node 22+ |

<sub>Also public: two forks (<code>MusicBot</code>, <code>warp</code>) kept for reference — upstream code, not mine.</sub>

---

## Engineering snapshot

Numbers below are measured from the repositories, not estimated — every one is reproducible by cloning and
running the same command.

| | |
|---|---|
| **Test suites** | 477 tests: 197 in Vigil OS (`./gradlew test`), 81 in ULTRON, 152 across the four Python CLIs, 47 in regex-lens |
| **Continuous integration** | 9 GitHub Actions pipelines, each running on Ubuntu and Windows |
| **Languages in production use** | TypeScript, Python, Kotlin, Luau, PowerShell |
| **Architecture** | 8 Gradle modules in Vigil OS · 5 subpackages in ULTRON · hand-rolled SVG charts and a Web Audio engine in the web projects · 5 zero-dependency CLIs |
| **Licensing** | MIT across all project repositories |

<sub>Live contribution graphs rely on third-party image services that are frequently unavailable, so this page
shows measured facts instead — see the <a href="https://github.com/Sleigh-stack?tab=repositories">repositories</a>
for the current state.</sub>

---

## Toolbox

**Languages**

![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776ab?style=flat-square&logo=python&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7f52ff?style=flat-square&logo=kotlin&logoColor=white)
![Luau](https://img.shields.io/badge/Luau-00a2ff?style=flat-square&logo=lua&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391fe?style=flat-square&logo=powershell&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479a1?style=flat-square&logo=sqlite&logoColor=white)

**Web & UI**

![React](https://img.shields.io/badge/React-61dafb?style=flat-square&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646cff?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-38bdf8?style=flat-square&logo=tailwindcss&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=three.js&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5fa04e?style=flat-square&logo=nodedotjs&logoColor=white)

**AI & data**

![PyTorch](https://img.shields.io/badge/ONNX%20Runtime-005ced?style=flat-square&logo=onnx&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8caae6?style=flat-square&logo=scipy&logoColor=white)

**Platform & tooling**

![Android](https://img.shields.io/badge/Android-3ddc84?style=flat-square&logo=android&logoColor=black)
![Gradle](https://img.shields.io/badge/Gradle-02303a?style=flat-square&logo=gradle&logoColor=white)
![Git](https://img.shields.io/badge/Git-f05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/Actions-2088ff?style=flat-square&logo=githubactions&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-fcc624?style=flat-square&logo=linux&logoColor=black)

---

## How I build

| Principle | What it means in the code |
|---|---|
| **Deterministic over clever** | Seeded data, seeded audio, reproducible verdicts. If a number is generated, it can be explained. |
| **Real data or empty space** | A readout without a source is deleted, not decorated. |
| **Limits written down** | Every README states what the project does not do. Honest limitations age better than roadmaps. |
| **Security as architecture** | Keys stay server-side, models propose but never decide, private content stays on-device. |
| **Test what is testable** | 197 tests in Vigil OS, 81 in ULTRON — and none of them need a GPU, a microphone or a network. |

---

## Currently

- Extending on-device threat classification and the deterministic scoring model in Vigil OS.
- Building analysis interfaces that explain their own numbers instead of aggregating dashboards.
- Keeping the engineering decisions documented next to the code they affect, not in a separate blog.

## Contact

Open to collaboration on systems that have to be both fast and trustworthy.

<a href="https://github.com/Sleigh-stack?tab=repositories"><img src="https://img.shields.io/badge/All%20repositories-161b22?style=flat-square&logo=github&logoColor=white" alt="All repositories"></a>
<a href="https://github.com/Sleigh-stack?tab=stars"><img src="https://img.shields.io/badge/Starred-161b22?style=flat-square&logo=github&logoColor=white" alt="Starred repositories"></a>

---

<div align="center">
<sub>Interfaces by hand. Numbers from real sources. Limits written down.</sub>
</div>
