<p align="center">
  <img src="./assets/liquid-morph-wordmark.svg" alt="Vedant — software engineering, AI systems and security tooling" width="100%" />
</p>

---

<table border="0" align="center" width="84%">
  <tr>
    <td valign="top" width="60%">

### what

I build AI systems, software and interfaces that explain themselves: a security layer on Android
where a deterministic engine decides, a browser that composes its own music, and command-line tools
that report a number you can trace back to its source.

### now

Extending on-device threat classification and the scoring model in Vigil OS. Writing small tools
that replace the shell one-liner with something a second person can read — `log-triage`,
`threat-model`, `subnet-forge`, `regex-lens`.

### approach

Deterministic code makes the decision; a model may only add a signal. Keys stay server-side. Every
README says what the project does **not** do. Test suites run without a GPU, a microphone or a network.

    </td>
    <td valign="top" width="40%" align="right">
      <p><strong>SELECTED</strong><br>
      <code>01</code> &nbsp; <a href="https://github.com/Sleigh-stack/Vigil-OS">Vigil OS</a><br>
      <code>02</code> &nbsp; <a href="https://github.com/Sleigh-stack/ZenRadio-AI">ZenRadio AI</a><br>
      <code>03</code> &nbsp; <a href="https://github.com/Sleigh-stack/SENTINEL">SENTINEL</a><br>
      <code>04</code> &nbsp; <a href="https://github.com/Sleigh-stack/Nexus">NEXUS</a><br>
      <code>05</code> &nbsp; <a href="https://github.com/Sleigh-stack/Ultron">ULTRON</a><br>
      <code>06</code> &nbsp; <a href="https://github.com/Sleigh-stack/regex-lens">regex-lens</a></p>

      <p><strong>FIND</strong><br>
      <a href="https://vedant-kumar.netlify.app/">vedant-kumar.netlify.app</a><br>
      <a href="mailto:email2vedantk@gmail.com">email2vedantk@gmail.com</a><br>
      <a href="https://www.linkedin.com/in/vedant-kumar-development/">linkedin</a><br>
      <a href="https://github.com/Sleigh-stack?tab=repositories">all 15 repositories</a></p>
    </td>
  </tr>
</table>

---

## Index

Every public repository, in one place. GitHub pins six; this list does not stop. Each project is
MIT licensed and documented in proportion to its size.

| # | Repository | What it is | Stack | Tests |
|---|---|---|---|---|
| 01 | **[Vigil OS](https://github.com/Sleigh-stack/Vigil-OS)** | Android security layer. An on-device classifier and a deterministic 0–100 risk engine decide; a model may add a signal but never sets a verdict. Opt-in redacted cloud escalation. | Kotlin · Compose · ONNX · 8 Gradle modules | 197 |
| 02 | **[ZenRadio AI](https://github.com/Sleigh-stack/ZenRadio-AI)** | A radio app that composes its own music. A bar-scheduled Web Audio engine builds each track from a recipe and a seed; discovery is a prompt lexicon, not a catalogue search. | TypeScript · React 19 · Web Audio · Zustand | — |
| 03 | **[SENTINEL](https://github.com/Sleigh-stack/SENTINEL)** | Security operations interface built around four questions: what is happening, what is dangerous, what is affected, what to do next. Remediating a finding recomputes the whole estate. | React · TypeScript · hand-rolled SVG | — |
| 04 | **[NEXUS](https://github.com/Sleigh-stack/Nexus)** | AI command centre that scans the repository it runs in. Shader-driven core bound to real state; a server-side relay keeps model keys out of the browser. | React 19 · Three.js · Vite | — |
| 05 | **[ULTRON](https://github.com/Sleigh-stack/Ultron)** | Fully local voice loop: VAD-gated capture, Whisper transcription, a local model, then a NumPy/SciPy chain that shapes the reply. No hardware needed to test it. | Python · faster-whisper · Ollama · DSP | 81 |
| 06 | **[ZombieOutbreak](https://github.com/Sleigh-stack/ZombieOutbreak)** | Multiplayer wave-defence game written as a real Rojo project, with server-authoritative logic rather than client trust. | Luau · Rojo | — |
| 07 | **[OS Image Library](https://github.com/Sleigh-stack/OS-Image-Library)** | Portable Ventoy multiboot library: resumable downloads of current official releases, real SHA-256 verification, boot menu generated from one manifest. | PowerShell 5.1 · Ventoy | — |
| 08 | **[log-triage](https://github.com/Sleigh-stack/log-triage)** | Finds brute force, password spray, enumeration and off-hours access in SSH authentication logs without a SIEM. Thresholds sit in the open; each finding carries its evidence. | Python · stdlib only | 28 |
| 09 | **[threat-model](https://github.com/Sleigh-stack/threat-model)** | A threat model as data. Validates a STRIDE model in YAML, cross-checks references, renders the review document, a mermaid diagram and a risk register that can fail a build. | Python · PyYAML | 41 |
| 10 | **[git-archaeology](https://github.com/Sleigh-stack/git-archaeology)** | Reads a commit log and reports what it means: change hotspots, bus factor, single-author files, cadence, directory ownership. | Python · stdlib only | 27 |
| 11 | **[subnet-forge](https://github.com/Sleigh-stack/subnet-forge)** | IPv4 planning: inspect, split and VLSM-allocate address space with best fit, overlap detection and waste reported per allocation. `/31` and `/32` handled correctly. | Python · stdlib only | 56 |
| 12 | **[regex-lens](https://github.com/Sleigh-stack/regex-lens)** | Parses a regular expression, explains it in sentences, matches with it and draws its structure — checked against JavaScript's own engine as the oracle. | TypeScript · Node 22+ · no build step | 47 |

<sub>Two more public repositories are forks — <code>MusicBot</code> and <code>warp</code> — kept for reference. Upstream code, not mine. A dash in the Tests column means the project has no automated suite yet.</sub>

---

## Evidence

Measured from the repositories, not estimated. Each figure is reproduced by cloning a repository and
running one command.

| | |
|---|---|
| **Tests** | 477 passing — 197 Vigil OS (`./gradlew test`), 81 ULTRON, 152 across the four Python CLIs, 47 regex-lens |
| **CI** | 9 GitHub Actions pipelines, each on Ubuntu and Windows |
| **Dependencies** | Four of the five CLIs use the standard library only; the fifth uses PyYAML |
| **Languages** | TypeScript, Python, Kotlin, Luau, PowerShell |
| **Licence** | MIT on every project repository |

---

## Stack

| | |
|---|---|
| **Languages** | TypeScript · Python · Kotlin · Luau · PowerShell · SQL |
| **Web & UI** | React 19 · Vite · Tailwind · Three.js · Web Audio · hand-written SVG |
| **AI & data** | ONNX Runtime · faster-whisper · Ollama · NumPy · SciPy |
| **Platform** | Android · Gradle · Node.js · Git · GitHub Actions · Linux |

---

## How I build

| Principle | What it looks like in the code |
|---|---|
| **Deterministic over clever** | Seeded data and seeded audio. A generated number can always be explained. |
| **Real data or empty space** | A readout without a source is deleted, not decorated. |
| **Limits written down** | Each README states what the project does not do. Limits age better than roadmaps. |
| **Security as architecture** | Keys server-side, models propose but never decide, private content stays on the device. |

---

<div align="center">
<sub>Interfaces by hand. Numbers from real sources. Limits written down.</sub>
</div>
