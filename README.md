# SDO Gapan City - ASCEND Official Grand Lucky Pick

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

### 1. Load & Verify Participants
- Open the right-hand **Pool** panel.
- Choose **Consolidated List** (combines all districts/schools) or create/select individual lists (e.g., *Division Office*, *North District*, *South District*, or per-school lists).
- Load participants in three ways:
  - **Bulk Excel/CSV Import:** Click **Import** and upload any `.xlsx`, `.xls`, or `.csv` file with `Name`, `Position`, and `School/Office` columns (click **Template** to download a ready-to-use Excel template).
  - **Manual Entry:** Add individual participants directly from the quick-add form.
  - **Sample / Benchmark Data:** Load 30 sample entries (or 3,000 benchmark entries in **Settings**) to rehearse before the event.
- **Search & Sort:** Search by Name, Position, School/Office, or List Group, and sort the sidebar view (*Default*, *Name A–Z*, *Name Z–A*, *School A–Z*, *Position A–Z*) to audit entries — sorting affects the sidebar display only while reels stay 100% random.

### 2. Configure the Draw
- **Award Category:** Select or customize categories in **Categories** (e.g., *Grand Prize*, *Major Prize*, *Minor Prize*) and assign either **Normal** audio (standard accelerating drumroll & fanfare) or **Intense** audio (longer suspenseful drumroll with deep timpani pulse & grand fanfare, or custom MP3s uploaded once in **Settings**).
- **Active Pool List:** Draw from the **Consolidated List** (all remaining participants across every list) or from a specific district/group list.
- **Pick Mode:** Switch between **1 Pick** (single spotlight reel) and **Multi Pick** (2, 3, 4, or 5 simultaneous side-by-side winners).
- **Display Info:** Choose whether reels and winner cards display **Both** (Position + School/Office), **School** only, or **Position** only.

### 3. Present & Spin for Winners
- Click **`Present`** in the top-right header to:
  - **Present on This Screen:** Enter a clean fullscreen presentation stage on your main display (`Esc` to exit).
  - **Present on External Display:** Open a dedicated, clutter-free Audience Stage window for your projector / 2nd monitor that mirrors your spins and winner boards live in real time while you control everything from your laptop.
  - **Show Winners Board:** Project **All Categories** or any specific **Award Category's** winners onto the full-screen Celebration Board at any time.
- Click **Spin Reel Now** to trigger a **cryptographically strong unique draw** (`window.crypto.getRandomValues`) with GPU-accelerated virtualized reels and synchronized drumroll audio.
- After the reels lock on the winning name(s), a **1-second suspense pause** leads into confetti, celebratory fanfare, and the **Winner Celebration Board**.
- **Automatic Two-Way Winner Removal:** Drawn winners are immediately removed from both the Consolidated List and their source list, and logged in the **Winners** tab so **no participant can ever win twice**.

### 4. Review & Export Official Winners
- Switch to the **Winners** tab to filter winners by Award Category or click **Display** to project them again.
- Click **Export Winners (.xlsx)** to download an official Excel report complete with `#`, `Award Category`, `Full Name`, `Position`, `School / Office`, `Source List`, and `Time Drawn`.

---

## Key Features & Safeguards

| Feature | Details |
| :--- | :--- |
| **100% Offline Single-File App** | React 18, Tailwind CSS, SheetJS (`xlsx`), Canvas Confetti, inline SVG icons, pre-compiled JS, and the official SDO Gapan City seal are embedded inside `index.html`. Zero external CDNs or internet required. |
| **Fair & Duplicate-Free Draws** | Uses `window.crypto.getRandomValues()` with strict UUID deduplication across simultaneous reels and across all subsequent draws. |
| **3,000+ Participant Performance** | Windowed infinite-scroll pool list + lightweight 52-item virtual reel strips keep animations at a smooth 60 FPS even with thousands of entries. |
| **Dual-Screen Present Mode** | Supports fullscreen single-screen presentation, synced external projector/2nd-monitor Audience Stage, and on-demand Winners Board projection (all or by category). |
| **Normal & Intense Drumroll Engine** | Built-in Web Audio API synthesizer with standard Normal drumroll/fanfare and extended suspenseful Intense drumroll (timpani + snare crescendo + cymbal climax + grand fanfare), plus optional custom MP3 support and instant Mute/Reset cutoff. |
| **Persistent Local Storage** | Participant pools, winners log, categories, and settings persist automatically in `localStorage`; custom MP3s, background images, and optional logo overrides persist in `IndexedDB`. |
| **Crash Protection** | Wrapped in a React Error Boundary so an unexpected display error never wipes saved event data. |

---

## Quick Start (Running Locally)

No installation, server, or internet connection is needed:

1. Download or clone this repository.
2. Double-click **`index.html`** to open it in **Google Chrome** or **Microsoft Edge**.
3. Click **`Present`** in the top-right header to project on your screen or external display.

> **Tip:** Press `Esc` to exit **Present on This Screen** or close **Settings**, **Categories**, and **Confirmation** dialogs. The Winner Celebration Board requires clicking **Continue Drawing** so winners are never accidentally dismissed on stage.

---

## Event-Day Checklist

- [ ] Test opening `index.html` on the event laptop with Wi-Fi turned off.
- [ ] Click **Reset System** before importing the final consolidated participant list.
- [ ] Import your final verified `.xlsx` participant file and confirm the **Active Pool** count matches your masterlist.
- [ ] Test **Normal** and **Intense** audio (or upload custom Intense MP3s in **Settings**) on a rehearsal list.
- [ ] Click **`Present`** -> **Present on External Display** (or **Present on This Screen**) when ready to go live.

---

## Repository Structure

```text
sdo-gapan-lucky-pick/
├── index.html   # Complete 100%-offline SDO Gapan City ASCEND Lucky Pick web app
└── README.md    # Documentation, operator workflow, and event-day checklist
```

---

*Built for the **Schools Division of Gapan City (DepEd Region III) — ASCEND** Celebration.*
