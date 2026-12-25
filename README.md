<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img src="assets/header-light.svg" width="680" alt="Frankfurtlin — Tools for DeepSeek Harness — Self-hosted, no telemetry">
</picture>

<p>
  <img src="assets/badges.svg" height="20" alt="DSH · DeepSeek Harness — Android / Flutter — self-hosted, no telemetry"/>
</p>

</div>

---

### What I'm building

Most of my work is one thing: **[DSH](https://github.com/deepseek-ai/deepseek-harness)** (DeepSeek
Harness), the plugin-based agent harness I run on my own server. The projects below turn it from a
web page into something that can reach the devices in my room — a phone, a real browser, a pet on
the desktop — and turn the server into the machine I actually live on.

**New here?** Install the harness first, then add one plugin. `dsh-pet` is the smallest to try —
a host module and one client file, no config: [install steps](https://github.com/frankfurtlin/dsh-pet#install).

<div align="center">

<table>
  <tr>
    <td align="center"><img src="assets/dsh-kb.png" width="420" alt="dsh-kb"/><br/><sub><b>dsh-kb</b> — reports in, cited answers out</sub></td>
    <td align="center"><img src="assets/dsh-wallstreet.png" width="420" alt="dsh-wallstreet"/><br/><sub><b>dsh-wallstreet</b> — the A-share panel</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/dsh-pet.png" width="420" alt="dsh-pet"/><br/><sub><b>dsh-pet</b> — a capybara that watches the session</sub></td>
    <td align="center"><img src="assets/dsh-enhance.png" width="420" alt="dsh-enhance"/><br/><sub><b>dsh-enhance</b> — a dotfiles switch, more previews</sub></td>
  </tr>
</table>

</div>

| | Project | What it is |
|---|---|---|
| 📱 | **[dsh-pocket](https://github.com/frankfurtlin/dsh-pocket)** | Android client for DSH: native Flutter UI over an SSH tunnel, plus a phone bridge that lets the agent read the screen, tap, type and move files on a real device. |
| 🖥️ | **[AgentHub](https://github.com/frankfurtlin/AgentHub)** | A floating ball for people who run four AI coding tools at once. It shows which window is waiting for a click, and jumps you there. Windows, MIT. |
| ⛏️ | **[mixinenhance](https://github.com/frankfurtlin/mixinenhance)** | A vanilla-friendly Minecraft 26.3 / Fabric mod: vein mining, fast leaf decay, auto-sorting containers. The one project here that is played rather than run. |

### Seven plugins inside the harness

| Plugin | What it does | CI |
|---|---|---|
| [dsh-enhance](https://github.com/frankfurtlin/dsh-enhance) | A dotfiles switch in the right-Sidebar files header (off by default, remembered in localStorage), plus native previews for audio, video, fonts, AVIF/JFIF/APNG images and ZIP/JAR archives. | [![CI](https://github.com/frankfurtlin/dsh-enhance/actions/workflows/ci.yml/badge.svg)](https://github.com/frankfurtlin/dsh-enhance/actions/workflows/ci.yml) |
| [dsh-gate](https://github.com/frankfurtlin/dsh-gate) | A single-user password gate in front of the harness — session cookies, SSE/WebSocket passthrough, settings inside DSH itself. | [![CI](https://github.com/frankfurtlin/dsh-gate/actions/workflows/ci.yml/badge.svg)](https://github.com/frankfurtlin/dsh-gate/actions/workflows/ci.yml) |
| [dsh-kb](https://github.com/frankfurtlin/dsh-kb) | Knowledge base: hybrid search, a co-occurrence graph, and a wiki the model writes itself. | [![CI](https://github.com/frankfurtlin/dsh-kb/actions/workflows/ci.yml/badge.svg)](https://github.com/frankfurtlin/dsh-kb/actions/workflows/ci.yml) |
| [dsh-webpilot](https://github.com/frankfurtlin/dsh-webpilot) | A real Chrome inside the host, driven by the agent; a login wall is handed to the human and picked up afterwards. | [![CI](https://github.com/frankfurtlin/dsh-webpilot/actions/workflows/ci.yml/badge.svg)](https://github.com/frankfurtlin/dsh-webpilot/actions/workflows/ci.yml) |
| [dsh-pet](https://github.com/frankfurtlin/dsh-pet) | A capybara on the desktop that reacts to session state — approvals first, thinking second. | [![CI](https://github.com/frankfurtlin/dsh-pet/actions/workflows/ci.yml/badge.svg)](https://github.com/frankfurtlin/dsh-pet/actions/workflows/ci.yml) |
| [dsh-wallstreet](https://github.com/frankfurtlin/dsh-wallstreet) | A-share market panel: indices, breadth, turnover, valuation. | [![CI](https://github.com/frankfurtlin/dsh-wallstreet/actions/workflows/ci.yml/badge.svg)](https://github.com/frankfurtlin/dsh-wallstreet/actions/workflows/ci.yml) |
| [dsh-ziwei](https://github.com/frankfurtlin/dsh-ziwei) | Zi Wei Dou Shu charting, read by the agent. | [![CI](https://github.com/frankfurtlin/dsh-ziwei/actions/workflows/ci.yml/badge.svg)](https://github.com/frankfurtlin/dsh-ziwei/actions/workflows/ci.yml) |

### Archived

These repositories are kept read-only:

- **[dsh-tavern](https://github.com/frankfurtlin/dsh-tavern)** — character-card roleplay, archived 2026-12-04. It worked; it just never got used, while it kept two systemd services, a Postgres instance and a vendored upstream app alive.
- **[dsh-fun](https://github.com/frankfurtlin/dsh-fun)** — poker, mahjong and bartending in one panel, archived 2026-12-10; the games now live in [games](https://github.com/frankfurtlin/games).
- **[dsh-creative-studio](https://github.com/frankfurtlin/dsh-creative-studio)** — writing, design and logo benches, archived 2026-12-11; its work moved into standalone skills.
- **[dsh-skin](https://github.com/frankfurtlin/dsh-skin)** — theme tokens and visual primitives, archived 2026-12-25.
- **[dsh-mobile](https://github.com/frankfurtlin/dsh-mobile)** — the early Android WebView shell, archived and superseded by [dsh-pocket](https://github.com/frankfurtlin/dsh-pocket).

### How I build

- **Plain files first.** Every artifact stays readable without the program that produced it; indexes,
  vectors and graphs are rebuildable side products, never the only copy.
- **Self-hosted, no telemetry.** No accounts, no analytics, no cloud dependency — the only server is
  the one in my room. The same rule applies to this page: no counters, no stats cards.
- **The deployment ships with the code.** systemd units, e2e scripts and verification reports live in
  the repositories, not in a private wiki or on a machine only I can reach.

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/frankfurtlin/frankfurtlin/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/frankfurtlin/frankfurtlin/output/github-contribution-grid-snake.svg">
  <img alt="contribution snake" src="https://raw.githubusercontent.com/frankfurtlin/frankfurtlin/output/github-contribution-grid-snake.svg">
</picture>

</div>

---

<div align="center">
  <sub>Everything here assumes you run your own server.
  · <a href="https://frankfurtlin.top">frankfurtlin.top</a></sub>
</div>
