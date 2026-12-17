<p align="center"><img src="docs/brand/banner.png" alt="ITXINFEI LOTTERY" width="100%"/></p>

<h1 align="center">ITXINFEI Lottery</h1>

<p align="center">
  <b>A live-draw desktop program built for the projector at events: two windows, works offline, and results that can be reproduced</b><br/>
  Python 3.10 + PySide6 (Qt 6), packaged as a folder with PyInstaller, JSON + SQLite storage, open source under Apache-2.0
</p>

<p align="center">
  <b>GitHub Pages</b>　
  <a href="https://itxinfei.github.io/itxinfei-lottery/"><b>🌐 Website</b></a> ·
  <a href="https://itxinfei.github.io/itxinfei-lottery/demo/desktop/"><b>💻 Desktop Demo</b></a>
</p>

<p align="center">
  <b>Cloudflare</b>　
  <a href="https://itxinfei-lottery.pages.dev/"><b>🌐 Website</b></a> ·
  <a href="https://itxinfei-lottery.pages.dev/demo/desktop/"><b>💻 Desktop Demo</b></a>
</p>

<p align="center">
  <a href="https://gitee.com/itxinfei/itxinfei-lottery" target="_blank">Gitee</a> ·
  <a href="https://github.com/itxinfei/itxinfei-lottery" target="_blank">GitHub</a> ·
  <a href="https://gitee.com/itxinfei/itxinfei-lottery/releases">Releases</a>
</p>

<p align="center">
  <a href="https://gitee.com/itxinfei/itxinfei-lottery/stargazers"><img src="https://gitee.com/itxinfei/itxinfei-lottery/badge/star.svg?theme=gvp" alt="star"></a>
  <a href="https://gitee.com/itxinfei/itxinfei-lottery/members"><img src="https://gitee.com/itxinfei/itxinfei-lottery/badge/fork.svg?theme=gvp" alt="fork"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.10+-3776AB.svg?logo=python&logoColor=white" alt="Python 3.10+"/>
  <img src="https://img.shields.io/badge/GUI-PySide6-41CD52.svg" alt="PySide6"/>
  <img src="https://img.shields.io/badge/storage-JSON%20%2B%20SQLite-003B57.svg?logo=sqlite&logoColor=white" alt="JSON + SQLite"/>
  <img src="https://img.shields.io/badge/license-Apache--2.0-blue.svg" alt="License Apache-2.0"/>
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg" alt="Windows | macOS | Linux"/>
</p>

<p align="center">English · <a href="README.md">简体中文</a></p>

<p align="center"><sub>The online "desktop demo" is a static web mock that only shows the interface and interactions; it does not run the real draw logic. To use the full program, run it locally per Quick start or download the packaged Windows build from Releases (no Python required, works offline). Demo entry access code: <code>itxinfei</code>; demo account <code>admin / 123456</code>. GitHub Pages is the backup mirror.</sub></p>

<p align="center">
  <a href="#what-it-is">What it is</a> ·
  <a href="#features">Features</a> ·
  <a href="#fairness">Fairness</a> ·
  <a href="#tech-and-key-numbers">Tech</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#development-and-testing">Dev &amp; test</a> ·
  <a href="#packaging">Packaging</a> ·
  <a href="#branding">Branding</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#license">License</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#contact">Contact</a>
</p>

---

## What it is

A live-draw program for on-site events. The host operates one window while the audience watches a second screen.

Three things go wrong at real events, and this program answers each of them:

- **It just runs.** Packaged by PyInstaller into one folder — copy it to the venue machine, double-click, no Python install, no internet.
- **It reads from the back of the room.** The big screen is an independent window whose font size is computed from screen height; after fullscreen, only the rolling names and the reveal remain.
- **The result can be checked.** The random seed can be published on the spot; the same roster with the same seed produces an identical draw order, so results are reproducible.

The operator console and the big screen are two windows on purpose: the screen only presents and has no clickable elements, so the audience view never follows the host's mouse.

Best suited for company annual meetings, appreciation galas, team-building draws, exhibition and storefront interactions, and events with dozens to hundreds of people. It is **not** suited to formal lotteries requiring audit trails, multi-party supervision or per-person verification (license plates, school places, housing allocation); those need a reviewable process and third-party witnesses, which a single-machine tool cannot provide.

## Features

### Roster

Type a name and press Enter to add it; import and export Excel, CSV and TXT. Pick the name column, employee-ID column and an optional group column for group quotas; encoding defaults to UTF-8-BOM with automatic GBK fallback. Total and won counts stay visible; delete, clear, deduplicate and shuffle in one row.

### Draw

Five award tiers plus custom tiers, each with its own quota. No one is drawn twice in a round; per-person weights default to equal probability; a cap on wins per person and optional per-group rate limiting are supported. A wrong pick can be voided (stock and eligibility returned) or redrawn for the same tier without touching earlier results.

The result is computed first and then animated — calculation and presentation are separated, so animation frame drops cannot change the decided outcome, and twenty consecutive rounds never blank the screen.

### Big screen

F11 fullscreen, Esc exit, Space to draw, arrow keys to switch tiers; all keys can be disabled or remapped. After a name is revealed the card stays until the host moves on (read aloud, wait for the winner, take a photo). An opening cover image with a 3–10 second countdown, SVG background support for crisp 4K projection, and four skins (deep red, ink black, paper white, pure white) are included. The reveal is a solid card — dark background, gold border, large white name — with no soft glow or transparency that would blur on low-brightness projectors.

### Sound

Four built-in synthesized sounds (opening, rolling, reveal, applause); replace any with your own WAV in settings, preview it and restore the built-in one. Without `pygame` the program silently degrades and draws still work.

### Data

Participants, prizes and settings are stored as JSON (editable in a text editor); activity and draw history live in `data/lottery.db`. The program writes nothing to system directories — copy the whole folder to carry all data, and run it from a USB stick on another computer.

### Interface and settings

The console has ten pages in three groups (activity, data, tools) and five color schemes. Settings expose ten groups and about ninety items, all wired to real logic and applied on save without restart. Only layout dimensions are fixed (toolbar 52, sidebar 216, status bar 30) so the host's muscle memory stays reliable.

## Fairness

Sampling uses Python's `random` with a seed defaulting to `secrets.randbits(32)` (system cryptographic entropy); an external seed is also accepted, and the same seed reproduces the exact sampling order. This is intentional — unpredictable by default, reproducible when proof is needed. Publishing the seed on site (a public number such as the date or sign-in count) lets anyone rerun the roster and verify who won and in what order.

The mechanism cannot prevent the roster itself from being swapped beforehand, but it guarantees a fixed roster, no backdoor, fully offline operation and reproducible results. "Whether to trust this machine" is a process question, not a code question.

Compliance boundary: China's Anti-Unfair Competition Law prohibits deliberately making designated people win, and the maximum prize in a lottery-style sale may not exceed 50,000 yuan. The software therefore has **no "force this person to win" switch**; targeting is done only by narrowing the eligible scope (a department, a customer group, a tenure range), which is both legal and practically useful. See [docs/SCENARIOS.md](docs/SCENARIOS.md) for ready-made configurations for annual meetings, banquets, mall promotions, school classes and community events, plus a pre-draw checklist.

## Tech and key numbers

- **Python 3.10+** + **PySide6** (Qt 6 desktop GUI), packaged with PyInstaller into a single folder
- Storage: **JSON + SQLite** dual backend; reproducible seeds
- **2** windows: operator console (`main_window.py`) and big screen (`stage_window.py`), each with its own skin
- **160** unit tests across 14 test files; **87** Python source files, about **15,677** lines
- Cross-platform: Windows / macOS / Linux; current version **v3.0.2**

These are engineering-structure and version statistics, not performance benchmarks.

## Quick start

Python 3.10 or newer is required.

```bash
git clone https://gitee.com/itxinfei/itxinfei-lottery.git
cd itxinfei-lottery

python -m venv .venv

# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
python -m app.main
```

Three equivalent entry points open the same desktop app:

```bash
python main.py        # root entry
python -m app         # package entry
python -m app.main     # module entry
```

On Windows you can also double-click `run.cmd` in the root.

> Install dependencies inside the virtual environment. Running the system `python` without activating `.venv` fails with `No module named 'PySide6'` — the wrong Python, not a broken program.

On Linux, if Qt platform plugin loading fails (`xcb`), install the system libraries: Debian/Ubuntu `apt install libxcb-cursor0 libxkbcommon-x11-0`.

## Development and testing

160 unit tests cover data-model validation, the sampling engine, import/export, audio, themes and big-screen text rendering:

```bash
pytest tests -q
```

A UI audit launches the windows and clicks buttons in order, treating "click does nothing" as an assertion; 321 checks currently pass:

```bash
python tools/ui_audit/run_all.py
```

A static wiring audit scans settings-field references:

```bash
python tools/audit_settings_wiring.py --unwired
```

README screenshots are generated by a script; rerun it after UI changes:

```bash
python tools/capture_readme_shots.py
```

## Packaging

`XinfeiLottery.spec` is configured for the 3.x entry points and resource paths; paths resolve relative to the spec directory, so it builds on another machine:

```bash
pip install pyinstaller
pyinstaller --noconfirm XinfeiLottery.spec
```

The output is the whole `dist/XinfeiLottery/` folder (`XinfeiLottery.exe` plus dependencies). Distribute the entire folder; double-click the exe on a target machine with no Python and no internet.

**Why a folder rather than a single file**: a one-file build extracts tens of MB to a temp directory on every launch (slower cold start) and is more often flagged by antivirus for self-extraction. The folder mode pays the copy cost once and then loads directly.

Common packaging pitfalls are covered in the spec: QSS templates and SVG icons must be bundled (otherwise dropdown arrows, checkboxes and buttons show white backgrounds), the built-in brand icon must be bundled or the title bar degrades to plain text, and `PySide6.QtSvg` is in `hiddenimports`.

## Branding

The program is built for the "心飞为你飞" project line, but others can rebrand it for their own events. Open **Settings → Brand**:

| Item | Meaning |
|---|---|
| Software name | Window title, taskbar and status bar |
| English name | Small line under the event name on the big screen (defaults to uppercase) |
| Publisher | Signature at the bottom of settings |
| Icon fallback character | The glyph shown in the square when no icon image exists |
| Icon file | Your own PNG / ICO / SVG; the path is stored in settings |

Changing the icon only needs one square image (512×512 recommended, transparent or solid background). The program does not embed the image into config, only stores the path; "Built-in" restores the bundled icon, and a missing path (USB removed, file deleted) falls back to the built-in icon without crashing.

To permanently replace the built-in icon, replace `app/resources/logo-source.png` and run:

```bash
python tools/make_icon.py
```

This generates the 512px `app/resources/logo.png` and 256px `app/resources/app.ico` (used by packaging and the taskbar).

## FAQ

**1. Linux: `could not load the Qt platform plugin "xcb"`.** Missing system libraries, not a Python package issue. Debian/Ubuntu install `libxcb-cursor0 libxkbcommon-x11-0`; CentOS-family install `libxcb libxkbcommon-x11`.

**2. Chinese text shows as boxes.** The system lacks a CJK font. Windows usually has one; on Linux install e.g. `fonts-noto-cjk` and restart.

**3. Projected text is too small or edges look soft.** Press F11 for fullscreen first; font size recomputes from screen height. If still small, lower the display resolution one notch — projectors often have far lower resolution than a PC screen, and forcing a larger font only blurs it. Avoid OS scaling (125%/150%), which resamples glyphs.

**4. Can the draw be rigged?** The program is offline, has no backdoor and results are reproducible, but it cannot prove the roster was untouched. Stronger credibility comes from a public seed plus on-site supervision (see Fairness).

**5. Where is data stored?** Participants, prizes and settings in JSON under `data/`; draw history in `data/lottery.db`. Nothing is written to system directories; copy the folder to carry all data.

**6. No sound.** Audio depends on `pygame`; without it the program disables sound automatically. Install with `pip install pygame`, then replace each of the four sounds with your own WAV in settings.

**7. Want another color scheme?** Switch among five schemes from the top-right dropdown; the choice persists. To add a sixth, append a color set in `app/ui/theme_manager.py` instead of copying a stylesheet.

## License

This project is licensed under the Apache License 2.0 (SPDX `Apache-2.0`); see [LICENSE](LICENSE) for the full text and [NOTICE](NOTICE) for third-party component notices.

In short: commercial use, private deployment, modification and resale are all allowed without separate authorization, provided the copyright notice and NOTICE are retained and modified files are marked as changed.

| You may | You must |
|---|---|
| Commercial use, on-site delivery | Keep LICENSE and NOTICE; do not remove copyright notices |
| Modify source, rebrand and redistribute | Mark modified files as changed |
| Bundle into your own product or service | Include a copy of the Apache-2.0 license |
| Redistribute, including commercially | Do not imply author endorsement when using patents/trademarks |

No warranty is provided. Early versions were released under MIT and BUSL-1.1; those versions remain governed by their original licenses, and the current version applies Apache-2.0.

Before contributing, read [CONTRIBUTING.md](CONTRIBUTING.md): commit messages use Chinese `type: summary`, and one PR does one thing. Security issues follow [SECURITY.md](SECURITY.md).

## Screenshots

> The screenshots below are the real running desktop program from `docs/screenshots/` (not the web mock).

<div align="center">
<img src="docs/screenshots/01_lottery.png" alt="Lottery main window" width="100%">
</div>

<p align="center"><sub>Main draw window</sub></p>

<div align="center">
<img src="docs/screenshots/02_participants.png" alt="Participants management" width="100%">
</div>

<p align="center"><sub>Participants management</sub></p>

<div align="center">
<img src="docs/screenshots/03_prizes.png" alt="Prize settings" width="100%">
</div>

<p align="center"><sub>Prize settings</sub></p>

<div align="center">
<img src="docs/screenshots/08_stage_idle.png" alt="Big screen idle state" width="100%">
</div>

<p align="center"><sub>Big screen · waiting state</sub></p>

## Contact

Questions, bug reports, cooperation and commercial licensing — reach me directly:

- Email: [itxinfei@gmail.com](mailto:itxinfei@gmail.com)
- QQ: 747011882 · QQ group: [661543188](https://qm.qq.com/cgi-bin/qm/qr?k=gNgch-wCkfUu-QbI7DZSudrax2BN7vY0)
- WeChat official account: 心飞为你飞 · scan to follow
  <img src="docs/心飞为你飞.jpg" alt="ITXINFEI WeChat official account QR code" width="160">
- Gitee: [gitee.com/itxinfei](https://gitee.com/itxinfei) · GitHub: [github.com/itxinfei](https://github.com/itxinfei)
