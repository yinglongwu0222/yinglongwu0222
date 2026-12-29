<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.webp">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.webp">
    <img alt="Yinglong Wu — M.Sc. Financial &amp; Insurance Mathematics at LMU Munich" src="assets/hero-light.webp" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/yinglongwu/"><strong>LinkedIn</strong></a>
  &nbsp;·&nbsp;
  <a href="#quantitative-research">Quantitative Research</a>
  &nbsp;·&nbsp;
  <a href="#native-macos">Native macOS</a>
  &nbsp;·&nbsp;
  <a href="#browser-engineering">Browser Engineering</a>
  &nbsp;·&nbsp;
  <a href="#technical-stack">Technical Stack</a>
</p>

## Quantitative Research

### [Asian Option Pricing & Hedging](https://github.com/yinglongwu0222/asian_option_project) · `M.Sc. Thesis · LMU Munich`

<a href="https://github.com/yinglongwu0222/asian_option_project">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/asian-option-dark.webp">
    <source media="(prefers-color-scheme: light)" srcset="assets/asian-option-light.webp">
    <img alt="Three 3D surfaces from the LMU Munich master's thesis showing implied Asian option price, autograd Delta, and autograd Gamma manifolds" src="assets/asian-option-light.webp" width="100%">
  </picture>
</a>

Differential Machine Learning framework in PyTorch (`Softplus` MLP trained in Sobolev space *W*<sup>1,2</sup>) on scrambled Sobol quasi-Monte Carlo simulations and Broadie–Glasserman pathwise derivatives. Extracts smooth, arbitrage-free second-order Gamma via double automatic differentiation (`torch.autograd`) and establishes worst-case out-of-sample error bounds via Extreme Value Theory.

`~3,000× speedup (15 ms / 10k queries)` · `Price R² > 0.9998` · `Delta R² > 0.9993` · `EVT L∞ ≈ 0.0087`

[View repository →](https://github.com/yinglongwu0222/asian_option_project) &nbsp;·&nbsp; [Explore thesis figures →](https://github.com/yinglongwu0222/asian_option_project/tree/main/figures)

<br>

<table>
<tr>
<td width="38%" valign="middle">
  <a href="https://github.com/yinglongwu0222/Bankruptcy">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/bankruptcy-roc-dark.webp">
      <source media="(prefers-color-scheme: light)" srcset="assets/bankruptcy-roc-light.webp">
      <img alt="ROC curve from the Corporate Bankruptcy Prediction project" src="assets/bankruptcy-roc-light.webp" width="100%">
    </picture>
  </a>
</td>
<td width="62%" valign="middle">
  <h3><a href="https://github.com/yinglongwu0222/Bankruptcy">Corporate Bankruptcy Prediction</a></h3>
  <p>Zero-leakage actuarial ML pipeline over 6,819 companies (95 financial ratios, 3.23% default rate) combining train-fold 1%/99% winsorization and stateful Pearson &amp; recursive VIF denoising inside Stratified 5-Fold CV. Contrasts data-level <code>SMOTEENN</code> resampling against custom asymmetric log-loss XGBoost (gradient &amp; Hessian) with hold-out SHAP explainability.</p>
  <p><code>0.937 5-Fold AUC</code> · <code>0.789 Recall</code> · <code>0.417 F1</code> · <code>0.494 Test F1</code> · <code>SHAP</code></p>
  <a href="https://github.com/yinglongwu0222/Bankruptcy">View repository →</a>
</td>
</tr>
</table>

## Native macOS

<table>
<tr>
<td width="45%" valign="middle">
  <a href="https://github.com/yinglongwu0222/swiftclip-ultimate-mac">
    <img src="assets/swiftclip-mac.webp" alt="SwiftClip — Minimalist Apple Silicon clipboard manager with non-activating HUD, custom categories, Vision OCR, and iCloud CRDT sync" width="100%">
  </a>
</td>
<td width="55%" valign="middle">
  <h3><a href="https://github.com/yinglongwu0222/swiftclip-ultimate-mac">SwiftClip</a> &nbsp;<a href="https://github.com/yinglongwu0222/swiftclip-ultimate-mac/releases/latest"><img src="https://img.shields.io/github/v/release/yinglongwu0222/swiftclip-ultimate-mac?style=flat-square&amp;label=&amp;color=57606a" alt="SwiftClip latest release" align="absmiddle"></a><br><sub>Apple Silicon Clipboard Manager</sub></h3>
  <p>Minimalist native Apple Silicon (<code>macOS 14+</code>) menu-bar clipboard manager built with pure Swift 6, AppKit, and SwiftUI — featuring a zero-blur <code>.nonactivatingPanel</code> HUD (<code>⌃C</code>), custom categories, conflict-free atomic JSON + CRDT iCloud Drive sync, Vision OCR, sequential Paste Queue, and automatic password-manager privacy filtering.</p>
  <p><code>Swift 6</code> · <code>AppKit</code> · <code>iCloud CRDT</code> · <code>Vision OCR</code> · <code>Zero Deps</code></p>
  <a href="https://github.com/yinglongwu0222/swiftclip-ultimate-mac">View repository →</a> &nbsp;·&nbsp; <a href="https://github.com/yinglongwu0222/swiftclip-ultimate-mac/releases/latest">Latest release (.dmg) →</a>
</td>
</tr>
<tr>
<td width="45%" valign="middle">
  <a href="https://github.com/yinglongwu0222/swiftclick-ultimate-mac">
    <img src="assets/swiftclick-mac.webp" alt="SwiftClick — Minimalist Apple Silicon menu-bar auto-clicker with 24 MHz Mach timing, Toggle &amp; Hold hotkeys, and triple failsafe" width="100%">
  </a>
</td>
<td width="55%" valign="middle">
  <h3><a href="https://github.com/yinglongwu0222/swiftclick-ultimate-mac">SwiftClick</a> &nbsp;<a href="https://github.com/yinglongwu0222/swiftclick-ultimate-mac/releases/latest"><img src="https://img.shields.io/github/v/release/yinglongwu0222/swiftclick-ultimate-mac?style=flat-square&amp;label=&amp;color=57606a" alt="SwiftClick latest release" align="absmiddle"></a><br><sub>Apple Silicon Auto-Clicker</sub></h3>
  <p>Minimalist native Apple Silicon (<code>macOS 14+</code>) menu-bar auto-clicker engineered with pure Swift 6, CoreGraphics, and Carbon hotkeys — featuring a 24 MHz Mach hybrid scheduler (up to 1,000 CPS), Toggle &amp; Hold modes, multi-display crosshair picker, embedded 3-button Test Pad, and triple runaway failsafes.</p>
  <p><code>Swift 6</code> · <code>SwiftUI</code> · <code>CoreGraphics</code> · <code>Mach Timing</code> · <code>Zero Deps</code></p>
  <a href="https://github.com/yinglongwu0222/swiftclick-ultimate-mac">View repository →</a> &nbsp;·&nbsp; <a href="https://github.com/yinglongwu0222/swiftclick-ultimate-mac/releases/latest">Latest release (.dmg) →</a>
</td>
</tr>
<tr>
<td width="45%" valign="middle">
  <a href="https://github.com/yinglongwu0222/hongguo-manju-ultimate-mac">
    <img src="assets/hongguo-mac.webp" alt="Hongguo Manju Mac Client — SwiftUI, 10-bit MetalFX neural super-resolution, 48 kHz direct audio, and episode drawer" width="100%">
  </a>
</td>
<td width="55%" valign="middle">
  <h3><a href="https://github.com/yinglongwu0222/hongguo-manju-ultimate-mac">Hongguo Manju Mac Client</a> &nbsp;<a href="https://github.com/yinglongwu0222/hongguo-manju-ultimate-mac/releases/latest"><img src="https://img.shields.io/github/v/release/yinglongwu0222/hongguo-manju-ultimate-mac?style=flat-square&amp;label=&amp;color=57606a" alt="Hongguo Manju Mac Client latest release" align="absmiddle"></a><br><sub>红果漫剧</sub></h3>
  <p>Native Apple Silicon (<code>macOS 14+</code>) desktop client wrapping an isolated local AOSP 14 ARM64 runtime with a SwiftUI, MetalFX, gRPC, and AVFoundation layer — delivering 10-bit MetalFX neural super-resolution, direct 48 kHz stereo mixing, native macOS IME, trackpad episode swiping, and smart landscape fullscreen.</p>
  <p><code>Swift 6</code> · <code>SwiftUI</code> · <code>MetalFX</code> · <code>AVFoundation</code> · <code>gRPC</code></p>
  <a href="https://github.com/yinglongwu0222/hongguo-manju-ultimate-mac">View repository →</a> &nbsp;·&nbsp; <a href="https://github.com/yinglongwu0222/hongguo-manju-ultimate-mac/releases/latest">Latest release (.dmg) →</a>
</td>
</tr>
</table>

## Browser Engineering

> Zero-dependency, 100% local, CSP &amp; Trusted Types–safe pure-DOM browser engines.

<table>
<tr>
<td width="45%" valign="middle">
  <a href="https://github.com/yinglongwu0222/linkedin-ultimate-exporter">
    <img src="assets/linkedin-exporter.webp" alt="LinkedIn Ultimate Exporter — Dual-stack SDUI + Voyager fusion to Vector PDF, Markdown, JSON, and AI Dossier Vault" width="100%">
  </a>
</td>
<td width="55%" valign="middle">
  <h3><a href="https://github.com/yinglongwu0222/linkedin-ultimate-exporter">LinkedIn Ultimate Exporter</a> &nbsp;<a href="https://github.com/yinglongwu0222/linkedin-ultimate-exporter/releases/latest"><img src="https://img.shields.io/github/v/release/yinglongwu0222/linkedin-ultimate-exporter?style=flat-square&amp;label=&amp;color=57606a" alt="LinkedIn Ultimate Exporter latest release" align="absmiddle"></a></h3>
  <p>AI-ready LinkedIn profile and job intelligence suite fusing LinkedIn's new SDUI/PVS and classic Voyager pipelines into clean single-column vector PDFs, YAML-frontmatter Markdown, typed JSON, career analytics, and a multi-dossier local vault tailored for LLM workflows.</p>
  <p><code>SDUI + Voyager</code> · <code>PDF / MD / JSON</code> · <code>EN/ZH</code> · <code>Local</code></p>
  <a href="https://github.com/yinglongwu0222/linkedin-ultimate-exporter">View repository →</a> &nbsp;·&nbsp; <a href="https://github.com/yinglongwu0222/linkedin-ultimate-exporter/releases/latest">Latest release →</a>
</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">
  <a href="https://github.com/yinglongwu0222/focuskeeper-ultimate">
    <img src="assets/focuskeeper.webp" alt="FocusKeeper Ultimate — 0ms zero-flicker attention firewall, Pomodoro, and Deep Focus Lock" width="100%">
  </a>
  <br><br>
  <strong><a href="https://github.com/yinglongwu0222/focuskeeper-ultimate">FocusKeeper Ultimate</a></strong> &nbsp;<a href="https://github.com/yinglongwu0222/focuskeeper-ultimate/releases/latest"><img src="https://img.shields.io/github/v/release/yinglongwu0222/focuskeeper-ultimate?style=flat-square&amp;label=&amp;color=57606a" alt="FocusKeeper Ultimate latest release" align="absmiddle"></a>
  <br>
  <code>0ms</code> zero-flicker attention firewall with 5 action modes (Block, One Sec, Quota, Redirect, Grayscale), visual element picker, Pomodoro timer, and irrevocable Deep Focus Lock.
</td>
<td width="50%" valign="top">
  <a href="https://github.com/yinglongwu0222/youtube-ultimate-suite">
    <img src="assets/youtube-suite.webp" alt="YouTube Ultimate Suite — Fixed 3–8 column grid, original audio verification, and native feedback" width="100%">
  </a>
  <br><br>
  <strong><a href="https://github.com/yinglongwu0222/youtube-ultimate-suite">YouTube Ultimate Suite</a></strong> &nbsp;<a href="https://github.com/yinglongwu0222/youtube-ultimate-suite/releases/latest"><img src="https://img.shields.io/github/v/release/yinglongwu0222/youtube-ultimate-suite?style=flat-square&amp;label=&amp;color=57606a" alt="YouTube Ultimate Suite latest release" align="absmiddle"></a>
  <br>
  Fixed 3–8 column zero-drop grid, zero-hole Shorts/Movies/Ads purification, 4-tier original-audio verification against AI auto-dubbing, and native feedback with <code>Ctrl+Z</code> multi-undo.
</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">
  <a href="https://github.com/yinglongwu0222/x-ultimate-quick-block">
    <img src="assets/x-quick-block.webp" alt="X Ultimate Quick Block — Dual-stack xweb and rweb native one-click block and undo engine" width="100%">
  </a>
  <br><br>
  <strong><a href="https://github.com/yinglongwu0222/x-ultimate-quick-block">X Ultimate Quick Block</a></strong> &nbsp;<a href="https://github.com/yinglongwu0222/x-ultimate-quick-block/releases/latest"><img src="https://img.shields.io/github/v/release/yinglongwu0222/x-ultimate-quick-block?style=flat-square&amp;label=&amp;color=57606a" alt="X Ultimate Quick Block latest release" align="absmiddle"></a>
  <br>
  Dual-stack <code>xweb</code> (XDS) and classic <code>rweb</code> native one-click block &amp; mute engine with ~100ms zero-flicker confirmation, Following Guard, global i18n, and <code>Alt+Z</code> true undo.
</td>
<td width="50%" valign="top">
  <a href="https://github.com/yinglongwu0222/bilibili-ultimate-purifier">
    <img src="assets/bilibili-purifier.webp" alt="Bilibili Ultimate Purifier — 5-layer zero-duplicate recommendation engine and WBI refill" width="100%">
  </a>
  <br><br>
  <strong><a href="https://github.com/yinglongwu0222/bilibili-ultimate-purifier">Bilibili Ultimate Purifier</a></strong> &nbsp;<a href="https://github.com/yinglongwu0222/bilibili-ultimate-purifier/releases/latest"><img src="https://img.shields.io/github/v/release/yinglongwu0222/bilibili-ultimate-purifier?style=flat-square&amp;label=&amp;color=57606a" alt="Bilibili Ultimate Purifier latest release" align="absmiddle"></a>
  <br>
  Five-layer zero-duplicate recommendation engine with pure-JS WBI true-pagination refill, duration/view thresholds, and native negative feedback bypassing the 1,000-slot blocklist limit.
</td>
</tr>
</table>

<table>
<tr>
<td width="50%" valign="top">
  <a href="https://github.com/yinglongwu0222/manhuagui-ultimate-reader">
    <img src="assets/manhuagui-reader.webp" alt="Manhuagui Ultimate Reader — Isolated Shadow DOM 4-in-1 comic reader and 2.6x optical magnifier" width="100%">
  </a>
  <br><br>
  <strong><a href="https://github.com/yinglongwu0222/manhuagui-ultimate-reader">Manhuagui Ultimate Reader</a></strong> &nbsp;<a href="https://github.com/yinglongwu0222/manhuagui-ultimate-reader/releases/latest"><img src="https://img.shields.io/github/v/release/yinglongwu0222/manhuagui-ultimate-reader?style=flat-square&amp;label=&amp;color=57606a" alt="Manhuagui Ultimate Reader latest release" align="absmiddle"></a>
  <br>
  Isolated Shadow DOM comic reader with 4-in-1 layouts (scroll, single, RTL double-page), <code>2.6×</code> optical magnifier, scan contrast sharpening, instant chapter jumping, and lossless archive download.
</td>
<td width="50%" valign="top">
  <a href="https://github.com/yinglongwu0222/boss-ultimate-quick-apply">
    <img src="assets/boss-apply.webp" alt="BOSS直聘 Workflow Helper — Zero-flicker modal suppression, keyboard navigation, and local application ledger" width="100%">
  </a>
  <br><br>
  <strong><a href="https://github.com/yinglongwu0222/boss-ultimate-quick-apply">BOSS直聘 Workflow Helper</a></strong> &nbsp;<a href="https://github.com/yinglongwu0222/boss-ultimate-quick-apply/releases/latest"><img src="https://img.shields.io/github/v/release/yinglongwu0222/boss-ultimate-quick-apply?style=flat-square&amp;label=&amp;color=57606a" alt="BOSS直聘 Workflow Helper latest release" align="absmiddle"></a>
  <br>
  Zero-flicker SPA workflow utility that suppresses repetitive confirmation modals, streamlines keyboard list navigation, filters inactive listings, and maintains a local application ledger.
</td>
</tr>
</table>

## Technical Stack

| Domain | Core Technologies & Methods |
| :--- | :--- |
| **Quantitative Finance** | Stochastic Calculus · Derivatives Pricing & Greeks · Scrambled Sobol QMC · Extreme Value Theory · Actuarial Risk Modeling |
| **Machine Learning & Data** | Python · PyTorch (`torch.autograd`, Differential ML) · XGBoost (Custom Objectives) · SHAP · scikit-learn · NumPy · SciPy · pandas |
| **Native & Systems** | Swift 6 · AppKit · SwiftUI · Metal / MetalFX · AVFoundation · gRPC · C · Shell |
| **Browser Engineering** | Modern JavaScript · Pure DOM & Shadow DOM · Trusted Types / CSP-Safe Architecture · Dual-Stack SPA & API Interception |

<br>

<p align="center">
  <sub>Munich, Germany · Open to Quantitative Finance, Data &amp; Risk Analytics, Trading Operations, and AI Workflow Engineering roles · <a href="https://www.linkedin.com/in/yinglongwu/">Connect on LinkedIn →</a></sub>
</p>
