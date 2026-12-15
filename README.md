<p align="center">
  <img src="assets/hibi-logo.png" alt="Hibi Logo" width="112" height="112" />
</p>

<h1 align="center">Hibi</h1>

<p align="center">
  <strong>Observe your days, cultivate your path.</strong><br/>
  A fast, local-first, non-judgmental personal companion for habits, living memory, skill trees, relationships, agenda, notes, and objective self-reflection.
</p>

<p align="center">
  <a href="README.md"><strong>English</strong></a> ·
  <a href="README.es.md">Español</a> ·
  <a href="https://github.com/cjpacca/Hibi/releases/tag/v1.0.0">Download v1.0.0</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Release-v1.0.0-5E8366?style=flat-square" alt="Release v1.0.0" />
  <img src="https://img.shields.io/badge/Linux-AppImage-3D6A61?style=flat-square&logo=linux&logoColor=white" alt="Linux AppImage" />
  <img src="https://img.shields.io/badge/Windows-.exe-4F8394?style=flat-square&logo=windows&logoColor=white" alt="Windows Installer" />
  <img src="https://img.shields.io/badge/Local--First-100%25%20Offline-A88F6B?style=flat-square" alt="100% Offline" />
  <img src="https://img.shields.io/badge/License-MIT-887BA8?style=flat-square" alt="MIT License" />
</p>

---

## Philosophy

Most trackers turn everyday life into guilt and broken streaks. **Hibi** (*"days"* in Japanese) takes a calmer approach: **observe without judging**.

You decide what matters to you—reading, training, sleep, hydration, mood, screen time, personal notes, or meaningful moments. Hibi provides a serene, tactile Japanese stationery space inspired by Studio Ghibli warmth where you record your days and view objective patterns, heatmaps, and correlations—leaving every judgment to you.

---

## Download & Installation (`v1.0.0`)

Grab the latest installers from the **[Releases page (v1.0.0)](https://github.com/cjpacca/Hibi/releases/tag/v1.0.0)**:

| Platform | File | How to install & run |
| :--- | :--- | :--- |
| **Linux (x86_64)** | `Hibi_*.AppImage` | Right-click → *Properties → Allow executing file as program* (or run `chmod +x Hibi_*.AppImage`), then double-click to launch. |
| **Windows (x64)** | `Hibi_*_setup.exe` | Double-click the `.exe` installer and follow the setup wizard (includes automatic WebView2 bootstrapper if needed). |

> **100% Private & Offline:** Hibi requires **no account, no cloud, and no internet connection**. Everything is stored locally on your machine in a single SQLite database (`hibi.db`).

---

## How to Use Hibi

### 1. Today — Your Living Dashboard
- Opens with a time-aware greeting (*dawn, morning, afternoon, night*) and subtle seasonal/firefly artwork.
- Gives you a calm pulse of today's habits, overdue *"Last time I..."* reminders, upcoming agenda events, skill tree progress, and your optional daily check-in.
- Use the bottom-left controls (or mobile top bar) to switch between **Washi Day** and **Firefly Night**, toggle **organic sound effects**, or open **Settings & Aesthetics**.

### 2. "Last Time I..." — Living Memory
- Ideal for irregular or periodic events (*changed bedsheets, dentist visit, cleaned PC, haircut, called a friend*).
- Tap **Log now** (or backdate any occurrence with notes) to track elapsed time, average/shortest/longest intervals, and gentle cadence cues (*calm, soon, overdue*).

### 3. Habits & Deep Analytics
Create any habit with **5 flexible types**:
- **Yes / No (`boolean`)** — Simple daily check + optional *Minimum Viable* mode.
- **Counter (`counter`)** — Count occurrences (`+1`, `−1`, or `0`).
- **Quantity / Time (`quantity`)** — Track minutes, hours, pages, liters, etc.
- **Scale 1–5 (`scale`)** — Rate intensity, focus, or quality.
- **Observation (`observation`)** — Neutral timestamped notes with zero pressure.

**Smart frequencies & semantic colors:**
- Set frequencies as *Daily, Every X hours, Specific weekdays, X times per week, Every N days* (automatically painting scheduled rest days on the heatmap), or *Free*.
- Optionally configure **Ideal Target**, **Minimum Viable**, and **Maximum Viable** bounds:
  - **Fulfilled / Ideal target** uses the **most vibrant** accent color.
  - **Partial / Viable / Out-of-bounds** uses distinct **softer muted tones**.
  - **Unlogged days** stay **uncolored**.
- Click any habit title (or **Analytics**) to open its **interactive 12-month heatmap** (click any cell to log, edit, or mark rest directly), 12-week / 12-month / 4-quarter trend charts, weekday & hour patterns, 30-day comparison, and notes journal.

### 4. Visual Skill Tree
- Build freeform visual skill trees for any long-term goal on an interactive pan & zoom canvas.
- Place your main **Goal at the top** and branch milestones and skills downward.
- Connect nodes to **real habits** and *"Last time I..."* items using hybrid XP and custom requirement rules (e.g., *N consecutive recent days doing or avoiding a habit*, *minimum completions in X days*, *child node prerequisites*, or *manual checkpoints*). Every change in your habits updates linked trees live.

### 5. Personal CRM, Unified Agenda & Notebook
- **People (CRM):** Keep a warm record of friends, family, and mentors—birthdays, important dates, Do's & Don'ts, desired contact cadence, and interaction history synced bidirectionally with *"Last time I..."*.
- **Unified Agenda:** Monthly calendar combining your custom recurring events/reminders with CRM birthdays and anniversaries.
- **Markdown Notebook:** Write lightweight Markdown notes with tags, pinning, search, and bidirectional links to any habit, person, skill tree, or event.

### 6. Mirror — Objective Self-Reflection
- Log an optional daily check-in (*mood, energy, tags, reflection*).
- Compare any two variables (habits, mood, energy) over 30, 60, or 90 days to see neutral conditional averages and Pearson correlation ($r$).
- Browse your **Monthly Postcard** for a serene editorial snapshot of each month.

### 7. Modular Atmosphere Engine
Customize the global palette of every module—or give **any individual habit, memory item, tree, or contact** its own atmosphere:
- **22 curated Day/Night palettes** (*Matcha, Sakura, Slate Rain, Amber Lantern, Indigo Night, Warm Cocoa…*)
- **64 custom SVG icons**, **9 subtle paper & stationery textures**, **10 calm ambient animations** (*Gentle Rain, Fireflies, Floating Petals, Lantern Glow…*), and **8 organic Web Audio sound profiles**.
- Save and reuse your favorite combinations as custom presets.

---

## Data, Privacy & Backups

All your data stays locally on your device:
- **Linux:** `~/.local/share/app.hibi.desktop/hibi.db`
- **Windows:** `%APPDATA%\app.hibi.desktop\hibi.db`

Open **Settings & Aesthetics → Local Backups & Sync** at any time to:
- **Export / Import JSON backups** (choose *Merge* or *Replace* to migrate between Linux and Windows).
- **Create atomic SQLite `.db` snapshots** (`VACUUM INTO`) saved in your local `backups/` folder.

---

## Technologies Used

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **App Runtime & Packaging** | [Tauri v2](https://v2.tauri.app/) | Lightweight native desktop & mobile shell (`.AppImage`, `.deb`, `.exe`, `.msi`, Android) |
| **Backend & Analytics Engine** | [Rust](https://www.rust-lang.org/) | Fast IPC commands, habit & correlation analytics, migrations, and data integrity |
| **Local Database** | [SQLite](https://www.sqlite.org/) via `rusqlite` (bundled) | Zero-config embedded local-first storage with UUIDv7 IDs, tombstones, and sync changelog |
| **User Interface** | [Svelte 5](https://svelte.dev/) + [TypeScript](https://www.typescriptlang.org/) | Reactive fine-grained UI powered by Svelte Runes |
| **Styling** | [Tailwind CSS v4](https://tailwindcss.com/) | Adaptive Day/Night design system & CSS custom properties for atmospheres |
| **Audio** | Web Audio API | Procedural organic sound synthesizer (zero external audio dependencies) |
| **Data Visualization** | Native SVG | Interactive annual heatmaps, trend charts, scatter/comparison plots, and freeform Skill Tree canvas |

---

## License

Hibi is released under the **MIT License**. See [`LICENSE`](LICENSE) for full details.
