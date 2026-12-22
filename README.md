<div align="center">

<img src="./assets/banner.png" alt="Export Screenshot" width="100%" />

<br />

# Export

**Back up your JanitorAI bots, lorebooks, personas, and profile CSS into clean SillyTavern-ready archives.**

<p>
  <a href="https://export.domcord.org">
    <img src="https://img.shields.io/badge/Live%20App-export.domcord.org-ffffff?style=for-the-badge&labelColor=000000" alt="Open Export" />
  </a>
  <a href="https://discord.gg/domcord">
    <img src="https://img.shields.io/badge/Discord-Join%20Domcord-5865F2?style=for-the-badge&logo=discord&logoColor=white&labelColor=000000" alt="Join Domcord Discord" />
  </a>
  <a href="https://janitorai.com/profiles/20394fdf-c461-468d-a720-db53940be487_profile-of-lucid-67">
    <img src="https://img.shields.io/badge/JanitorAI-Lucid's%20Profile-8A2BE2?style=for-the-badge&labelColor=000000" alt="Lucid on JanitorAI" />
  </a>
</p>

**[Open Live Site](https://export.domcord.org)** · **[Quickstart](#getting-started-in-2-minutes)** · **[Archive Structure](#whats-inside-your-backup-zip)** · **[Security](#privacy-and-token-safety)**

</div>

---

If you spend months writing bots, lorebooks, and custom profiles on JanitorAI, keeping everything on one website is a gamble. One deleted account, site outage, or accidental edit can wipe out hours of writing with no clean way to export it in bulk.

**Export solves that.** Connect your session in memory, pull your public, unlisted, and private bots into real **SillyTavern Character Card V2 PNGs**, grab your lorebooks and personas, and save the whole library as one organized `.zip` file.

---

## Why Use Export?

| Feature | Doing It Manually | Export |
| :--- | :--- | :--- |
| **Backing Up 50+ Bots** | Copy-paste definitions one by one | **Batched queue with automatic 429 pacing** |
| **SillyTavern Compatibility** | Rebuild cards by hand | **Character Card V2 PNGs with embedded `chara` chunk** |
| **Private & Unlisted Bots** | Easy to miss | **Filters public, unlisted, and private bots** |
| **Lorebooks & Personas** | Separate exports | **World Info JSON, raw scripts, and persona avatars** |
| **Profile CSS** | Digging through DevTools | **One-click CSS extractor with live sandbox preview** |

---

## What It Includes

- **Character Card V2 PNGs & Raw JSON:** Embeds character definitions, alternate greetings, and tags right into PNG metadata (`tEXt` / `chara` chunk) in pure JavaScript, alongside raw JSON backups.
- **Lorebooks & Scripts:** Converts JanitorAI scripts into SillyTavern World Info JSON while keeping the original script text.
- **Custom Personas:** Saves your personas and their avatars together.
- **Profile CSS Studio:** Paste any creator's JanitorAI profile URL or `@handle` to extract, clean, and download their custom "About Me" CSS with a live sandbox preview.
- **Memory-Safe Batching:** Chunks large exports with built-in jitter to handle Cloudflare 429 rate limits so 200+ bot libraries finish without crashing your browser tab.

---

## Getting Started in 2 Minutes

### Option 1: Hosted Web App
Open **[export.domcord.org](https://export.domcord.org)** in your browser. Nothing to install.

### Option 2: Local Standalone File
Clone or download this repo and open `index.html` in your browser.

### Option 3: Local Companion Server (Zero-CORS)
Runs on Python's standard library with no `pip install` required:

**Linux & macOS**
```bash
git clone https://github.com/DomcordFr/Export.git
cd Export
chmod +x run.sh
./run.sh
```

**Windows**
Double-click `run.bat`, or run:
```cmd
python server.py
```

Your browser opens automatically at `http://127.0.0.1:8095`.

---

## What's Inside Your Backup Zip

```text
JanitorAI_Backup_[Date].zip
├── characters/
│   ├── sillytavern_png/       # Character Card V2 PNGs (embedded chara chunk)
│   └── raw_json/              # Raw definitions and alternate greetings
├── lorebooks/                 # World Info JSON and original Janitor scripts
├── personas/                  # User personas and avatar images
└── manifest.json              # Full backup metadata and item index
```

---

## Project Layout

```text
Export/
├── index.html                 # Main single-file web application
├── app.js                     # Application source JavaScript
├── export_styles.css          # Application source stylesheet
├── assets/jszip.min.js        # Bundled JSZip library
├── scripts/sync_assets.py     # Inlines app.js and export_styles.css into index.html
├── server.py                  # Optional local CORS companion server
├── run.sh / run.bat           # Quickstart launchers
└── wrangler.jsonc             # Cloudflare deployment config
```

If you edit `app.js` or `export_styles.css`, sync them into `index.html` with:

```bash
python3 scripts/sync_assets.py
```

---

## Privacy and Token Safety

- **Memory Only:** Your Supabase session JWT stays strictly in browser `sessionStorage` or runtime memory. Closing the tab clears it.
- **No Stored Logs:** The local companion server and cloud proxy forward requests in-stream and store zero bytes of your tokens or definitions.
- **No Tracking:** No analytics scripts, no ads, no third-party telemetry.

---

## Community & Links

- **Live App:** [export.domcord.org](https://export.domcord.org)
- **Discord Community:** [discord.gg/domcord](https://discord.gg/domcord)
- **Lucid on JanitorAI:** [Profile](https://janitorai.com/profiles/20394fdf-c461-468d-a720-db53940be487_profile-of-lucid-67)
- **Message Lucid:** [Discord](https://discord.com/users/725960339547488308)

---

## License

Released under the [MIT License](./LICENSE).
