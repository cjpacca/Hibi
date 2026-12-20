<p align="center">
  <img src="assets/hibi-logo.png" alt="Hibi Logo" width="112" height="112" />
</p>

<h1 align="center">Hibi</h1>

<p align="center">
  <strong>Observe your days, cultivate your path.</strong><br/>
  A fast, local-first, non-judgmental Android companion for habits, living memory, skill trees, relationships, agenda, notes, and objective self-reflection.
</p>

<p align="center">
  <a href="README.md"><strong>English</strong></a> ·
  <a href="README.es.md">Español</a> ·
  <a href="https://github.com/cjpacca/Hibi/releases/tag/v1.0.0">Download APK (v1.0.0)</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Release-v1.0.0-5E8366?style=flat-square" alt="Release v1.0.0" />
  <img src="https://img.shields.io/badge/Android-APK%20(ARM64)-3DDC84?style=flat-square&logo=android&logoColor=black" alt="Android APK" />
  <img src="https://img.shields.io/badge/Local--First-100%25%20Offline-A88F6B?style=flat-square" alt="100% Offline" />
  <img src="https://img.shields.io/badge/License-MIT-887BA8?style=flat-square" alt="MIT License" />
</p>

---

## Philosophy

Most habit trackers turn everyday life into guilt and broken streaks. **Hibi** (*"days"* in Japanese) takes a calmer approach: **observe without judging**.

You decide what matters to you—reading, training, sleep, hydration, mood, screen time, personal notes, or meaningful moments. Hibi gives you a serene, tactile Japanese stationery space inspired by Studio Ghibli warmth right on your Android phone, showing objective patterns, heatmaps, and correlations—leaving every judgment strictly to you.

---

## Download & Installation (`v1.0.0`)

Download the Android installer from the **[Releases page (v1.0.0)](https://github.com/cjpacca/Hibi/releases/tag/v1.0.0)**:

1. Download **`Hibi-v1.0.0-android.apk`** (or `app-universal-debug.apk`) on your Android phone.
2. Open the downloaded `.apk` file and allow *"Install unknown apps"* if prompted by Android.
3. Launch **Hibi**—no account, no login, no internet required!

> **100% Private & Offline:** Everything is stored locally on your phone inside an embedded SQLite database (`hibi.db`).

---

## How to Use Hibi

### 1. Today — Your Living Welcome Space
- Opens with a time-aware greeting (*dawn, morning, afternoon, night*) and subtle seasonal/firefly artwork.
- Summarizes today's habits, overdue *"Last time I..."* reminders, upcoming agenda events, active skill trees, and your optional daily check-in.
- Use the top-right buttons to switch between **Washi Day** and **Firefly Night**, toggle **organic sound effects**, or open **Settings & Aesthetics**.

### 2. Habits — Built for Your Thumb
- **Quick List & Full Cards:** Switch between **Quick List** (check off 30+ habits in seconds with 1-tap controls, `+1` / `0` steppers, and a 5-day micro-ribbon) and **Cards** (full atmosphere cards).
- **Pending Filter & Day Swipe:** Tap **Pending** to focus only on unlogged habits today, or **swipe left / right** to move between Yesterday, Today, and Tomorrow.
- **5 Habit Types:** Yes/No (`boolean`), Counter (`counter`), Quantity/Time (`quantity`), Scale 1–5 (`scale`), and pure non-judgmental Observation (`observation`).
- **Smart Frequencies & Semantic Colors:** Daily, Every X hours, Specific weekdays, X times/week, Every N days (auto-painting scheduled rest days), or Free. Fulfilled days shine with the **most vibrant** accent color; partial/out-of-bounds days use **distinct softer muted tones**; unlogged days stay **uncolored**.
- **Interactive 12-Month Heatmap:** Tap any habit to inspect and edit any past day directly on the heatmap, view 12-week / 12-month / 4-quarter trends, weekday & hour patterns, and notes journal.

### 3. "Last Time I..." — Living Memory
- Track irregular or periodic events (*changed bedsheets, dentist visit, haircut, called a friend*).
- Log occurrences with notes, view elapsed time, average/min/max intervals, and gentle cadence cues (*calm, soon, overdue*).

### 4. Visual Skill Tree
- Build freeform visual skill trees for any personal goal on a touch pan & pinch-to-zoom canvas (**Goal at the top**, milestones branching downward).
- Link nodes directly to your habits and *"Last time I..."* items with hybrid XP and custom rules (*N recent consecutive days doing or avoiding a habit*, *minimum completions*, *child node prerequisites*, or *manual milestones*).

### 5. Personal CRM, Unified Agenda & Markdown Notebook
- **People (CRM):** Contact cards with birthdays, important dates, Do's & Don'ts, contact cadence, and interaction history synced bidirectionally with *"Last time I..."*.
- **Unified Agenda:** Monthly calendar combining recurring events with CRM birthdays and anniversaries.
- **Markdown Notebook:** Lightweight Markdown notes with tags, pinning, search, and bidirectional links to any habit, person, tree, or event.

### 6. Mirror — Objective Self-Reflection
- Optional daily check-in (*mood, energy, tags, reflection*).
- Compare any two variables over 30, 60, or 90 days with neutral conditional averages and Pearson correlation ($r$), plus a **Monthly Postcard** editorial summary.

### 7. Modular Atmosphere Engine
Give every module—and **every individual habit, memory item, tree, or contact**—its own atmosphere:
- **22 curated Day/Night palettes**, **64 custom SVG icons**, **9 stationery textures**, **10 calm ambient animations**, **8 organic Web Audio sound profiles**, and custom reusable presets.

---

## Privacy & Backups

Open **Settings & Aesthetics → Local Backups & Sync** at any time to:
- **Export / Share JSON backups** directly from Android (via Web Share API or file download).
- **Import JSON backups** (*Merge* or *Replace*), including converted exports from Loop Habit Tracker.
- **Create atomic SQLite `.db` snapshots** (`VACUUM INTO`) locally.

---

## Technologies Used

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Mobile Runtime & Packaging** | [Tauri v2 Mobile](https://v2.tauri.app/) | Lightweight native Android app shell (`.apk` / `.aab`) |
| **Backend & Analytics Engine** | [Rust](https://www.rust-lang.org/) | Fast native IPC, habit & correlation analytics, migrations, and integrity |
| **Local Database** | [SQLite](https://www.sqlite.org/) via `rusqlite` (bundled) | Zero-config embedded local-first storage with UUIDv7 IDs and sync changelog |
| **User Interface** | [Svelte 5](https://svelte.dev/) + [TypeScript](https://www.typescriptlang.org/) | Fine-grained reactive mobile UI powered by Svelte Runes |
| **Styling** | [Tailwind CSS v4](https://tailwindcss.com/) | Adaptive Day/Night theme tokens & Modular Atmosphere variables |
| **Audio** | Web Audio API | Procedural organic sound synthesizer (zero external audio files) |
| **Visualizations** | Native SVG | Interactive heatmaps, trend charts, correlations, and touch Skill Tree canvas |

---

## License

Hibi is released under the **MIT License**. See [`LICENSE`](LICENSE) for full details.
