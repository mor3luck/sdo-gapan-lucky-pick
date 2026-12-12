# SDO Gapan City — ASCEND Official Grand Lucky Pick

> **Official, 100%-Offline Grand Lucky Pick Web Application** built for the **Schools Division of Gapan City (Department of Education — Region III)** **ASCEND** Celebration.

### Live Demo
**Open directly in your browser (no download required):**  
https://mor3luck.github.io/sdo-gapan-lucky-pick/

---

## What This Web App Is For

This application is an event-grade, stage-ready digital raffle and lucky pick system designed specifically for **SDO Gapan City** official division-wide events, assemblies, and award ceremonies.

It replaces fragile spreadsheets, internet-dependent raffle websites, and manual fishbowl draws with a **single self-contained HTML application** that runs smoothly on any laptop or LED wall projector — even with **zero internet connection** and **3,000+ participants**.

---

## How the Web App Works (Step-by-Step)

### 1. Load Participants
- Open the right-hand **Pool** panel.
- Choose **Consolidated List** (combines all districts/schools) or create/select individual lists (e.g., *Division Office*, *North District*, *South District*, or per-school lists).
- Load participants in three ways:
  - **Bulk Excel/CSV Import:** Click **Import** and upload any `.xlsx`, `.xls`, or `.csv` file with `Name`, `Position`, and `School/Office` columns (click **Template** to download a ready-to-use Excel template).
  - **Manual Entry:** Add individual participants directly from the quick-add form.
  - **Sample / Benchmark Data:** Load 30 sample entries (or 3,000 benchmark entries in **Settings**) to rehearse before the event.

### 2. Configure the Draw
- **Award Category:** Select or customize categories in **Categories** (e.g., *Grand Prize*, *Major Prize*, *Minor Prize*) and assign either **Normal** audio (built-in tension drumroll & fanfare) or **Intense** audio (custom MP3s uploaded once in **Settings**).
- **Active Pool List:** Draw from the **Consolidated List** (all remaining participants across every list) or from a specific district/group list.
- **Pick Mode:** Switch between **1 Pick** (single spotlight reel) and **Multi Pick** (2, 3, 4, or 5 simultaneous side-by-side winners).
- **Display Info:** Choose whether reels and winner cards display **Both** (Position + School/Office), **School** only, or **Position** only.

### 3. Spin & Reveal Winners
- Click **Spin Reel Now** (click the **Fullscreen** icon in the top-right header for clean LED wall projection, and **Hide List** to expand the stage full-width).
- The app runs a **cryptographically strong unique draw** (`window.crypto.getRandomValues`) and animates virtualized 52-slot GPU-accelerated reels with synchronized audio.
- After the reels lock on the winning name(s), there is a **1-second suspense pause**, followed by:
  - Celebratory **SDO Gapan City confetti** (Royal Blue, Laurel Gold, Torch Crimson, White) and win audio.
  - Full-screen **Winner Celebration Board** displaying the official SDO Gapan City seal and all drawn winners cleanly.
  - **Automatic Two-Way Winner Removal:** Drawn winners are immediately removed from both the Consolidated List and their source list, and logged in the **Winners** tab so **no participant can ever win twice**.

### 4. Review & Export Official Winners
- Switch to the **Winners** tab to filter winners by Award Category.
- Click **Display** to project all winners (or a specific category's winners) back onto the full-screen Celebration Board at any time.
- Click **Export Winners (.xlsx)** to download an official Excel report complete with `#`, `Award Category`, `Full Name`, `Position`, `School / Office`, `Source List`, and `Time Drawn`.

---

## Key Features & Safeguards

| Feature | Details |
| :--- | :--- |
| **100% Offline Single-File App** | React 18, Tailwind CSS, SheetJS (`xlsx`), Canvas Confetti, inline SVG icons, pre-compiled JS, and the official SDO Gapan City circular seal are all embedded inside `index.html`. Zero external CDNs or internet required. |
| **Fair & Duplicate-Free Draws** | Uses `window.crypto.getRandomValues()` with strict UUID deduplication across simultaneous reels and across all subsequent draws. |
| **3,000+ Participant Performance** | Windowed infinite-scroll pool list + lightweight 52-item virtual reel strips keep animations at a smooth 60 FPS even with thousands of entries. |
| **Audio Engine** | Built-in Web Audio API accelerating snare drumroll and brass/applause fanfare with instant Mute/Reset cutoff, plus support for custom **Intense Spin MP3** (reels halt 2 seconds before track end) and **Intense Win MP3**. |
| **Persistent Local Storage** | Participant pools, winners log, categories, and settings persist automatically in `localStorage`; custom MP3s, background images, and optional logo overrides persist in `IndexedDB`. |
| **Official SDO Gapan City Theme** | Ceremonial **Royal Blue (`#0038A8`)**, **Deep Navy (`#07173E`)**, **Laurel Gold (`#F5B700`)**, **Torch Crimson (`#CE1126`)**, and **Heritage Emerald (`#15803D`)** with the embedded official division seal. |
| **Crash Protection** | Wrapped in a React Error Boundary so an unexpected display error never wipes saved event data. |

---

## Quick Start (Running Locally)

No installation, server, or internet connection is needed:

1. Download or clone this repository.
2. Double-click **`index.html`** to open it in **Google Chrome** or **Microsoft Edge**.
3. Click the **Fullscreen** button (`[ ]`) in the top-right header for stage/projector mode.

> **Tip:** Press `Esc` to close the **Settings**, **Categories**, or **Confirmation** dialogs. The Winner Celebration Board requires clicking **Continue Drawing** so winners are never accidentally dismissed on stage.

---

## Event-Day Checklist

- [ ] Test opening `index.html` on the event laptop with Wi-Fi turned off.
- [ ] Click **Reset System** before importing the final consolidated participant list.
- [ ] Import your final verified `.xlsx` participant file and confirm the **Active Pool** count matches your masterlist.
- [ ] Upload your **Intense Spin MP3** and **Intense Win MP3** in **Settings** (if using Intense categories) and do one test spin on a rehearsal list.
- [ ] Click **Hide List** and **Fullscreen** when ready to go live on the main screen.

---

## Repository Structure

```text
sdo-gapan-lucky-pick/
├── index.html   # Complete 100%-offline SDO Gapan City ASCEND Lucky Pick web app
└── README.md    # Documentation, operator workflow, and event-day checklist
```

---

*Built for the **Schools Division of Gapan City (DepEd Region III) — ASCEND** Celebration.*
