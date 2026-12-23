<div align="center">

<img width="100%" alt="Banner" src="https://capsule-render.vercel.app/api?type=venom&color=0:6D28D9,50:BE185D,100:F59E0B&height=260&section=header&text=Signal%20Lab%20Pro&fontSize=64&fontColor=ffffff&animation=fadeIn&desc=React%20%E2%80%A2%20Three.js%20%E2%80%A2%20Pyodide&descAlignY=72"/>

### *Every signal in motion. Every system put to the test.*

![React](https://img.shields.io/badge/React-18-6D28D9?style=flat-square&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5-BE185D?style=flat-square&logo=vite&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-3D%20scenes-7C3AED?style=flat-square&logo=threedotjs&logoColor=white)
![Python](https://img.shields.io/badge/Python-Pyodide-DB2777?style=flat-square&logo=python&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-ready-F59E0B?style=flat-square&logo=vercel&logoColor=white)

[✨ Features](#-features) · [🏗️ Architecture](#️-architecture) · [🚀 Quick Start](#-quick-start) · [⚙️ Configuration](#️-configuration) · [🧪 Tests](#-tests)

</div>

---

## ✨ Features

An interactive Signals and Systems laboratory that brings the course topics to life in the browser.

<table>
<tr>
<td width="50%" valign="top">

### 📈 Signals
Step, pulse, impulse, exponential, sinusoid and custom expressions, with shifting, scaling, energy, power and periodicity.

</td>
<td width="50%" valign="top">

### ⚙️ Systems
Numerical tests for linearity, time invariance, memory, causality and stability, with counterexamples on the plot.

</td>
</tr>
<tr>
<td valign="top">

### 🔁 Convolution
Step-by-step flip and slide in discrete and continuous time, with a 3D product surface.

</td>
<td valign="top">

### 🧮 Convolution Properties
Check commutativity and distributivity on your own sequences.

</td>
</tr>
<tr>
<td valign="top">

### 🌊 Fourier Series
Harmonics, spectrum, Gibbs phenomenon, Parseval, LTI filtering and audio playback.

</td>
<td valign="top">

### 📡 Fourier Transform
Spectra, LTI response, sampling and aliasing, ADC and Euler views.

</td>
</tr>
<tr>
<td valign="top">

### 🧩 Block Diagrams
Series, parallel and feedback connections with transfer function, poles, step response and direct form.

</td>
<td valign="top">

### 🔌 Physical Systems
RC integrator and differentiator, resistor and spring models with schematics and 3D sweeps.

</td>
</tr>
<tr>
<td valign="top">

### 🐍 Python Lab
Real Python with NumPy, SciPy and Matplotlib in the browser, plus MATLAB-like 2D and 3D plotting.

</td>
<td valign="top">

### 💬 Persian Assistant
Press `Ctrl + K` and describe what you want to see in plain Persian.

</td>
</tr>
</table>

The interface is **Persian and right-to-left**, with light and dark themes.

---

## 🏗️ Architecture

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#6D28D9", "primaryTextColor": "#ffffff", "lineColor": "#BE185D"}}}%%
flowchart LR
    APP[App shell] --> LAB[Feature labs]
    LAB --> UI[Components]
    LAB --> S3D[3D scenes]
    LAB --> ENG[Math engine]
    UI --> ENG
    S3D --> ENG
```

```text
src/
├── app/         shell, navigation, home page, global store, guide
├── features/    one folder per lab
├── components/  2D plots, phasors, block graphs, UI
├── scene3d/     shared Three.js stage and 3D scenes
├── engine/      pure math, expression parser, assistant, Python client
└── styles/      design tokens and stylesheets
tests/           unit tests
e2e/             browser tests
```

The math engine has no React or DOM UI dependency. See [ARCHITECTURE.md](ARCHITECTURE.md) for the conventions.

---

## 🚀 Quick Start

<details open>
<summary><b>💻 Local</b></summary>

```bash
npm install
npm run dev
```

Open the address printed by Vite, usually http://localhost:5173

</details>

<details>
<summary><b>📦 Build</b></summary>

```bash
npm run build
npm run preview
npm run single
```

`npm run single` creates a standalone HTML build in `dist-single`.

</details>

<details>
<summary><b>▲ Vercel</b></summary>

Import the repository in Vercel and press **Deploy**. The settings are already in `vercel.json`.

</details>

Node.js 18 or newer is required.

---

## ⚙️ Configuration

| Option | Purpose |
|---|---|
| `npm run pyodide` | Downloads Pyodide so the Python lab can be served locally after the next build |
| `window.__PYODIDE_URL__` | Overrides the Pyodide location |

Without a local copy, the Python lab downloads about 30 MB from a CDN on first use. It does not run where network access is blocked.

---

## 🧪 Tests

```bash
npm test
```

96 unit tests cover the math engine, block algebra, transforms and course examples.

Browser tests:

```bash
npx playwright install chromium
npm run e2e
```

---

<div align="center">

<img width="100%" alt="Footer" src="https://capsule-render.vercel.app/api?type=waving&color=0:F59E0B,50:BE185D,100:6D28D9&height=140&section=footer"/>

**Built with 💜 for students of Signals and Systems**

[![GitHub](https://img.shields.io/badge/GitHub-nikifarzami--dev-6D28D9?style=for-the-badge&logo=github&logoColor=white)](https://github.com/nikifarzami-dev)

</div>
