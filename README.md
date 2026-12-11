<div align="center">

# 🎬 Beat-Synced Promo Edit Skill

### Download the template, hand it to your AI agent, say "start" 🚀

![Agent Skill](https://img.shields.io/badge/Type-Agent%20Skill-blueviolet?style=for-the-badge)
![Length](https://img.shields.io/badge/Length-28.2s%20%40%2030fps-orange?style=for-the-badge)
![BPM](https://img.shields.io/badge/Beat-125%20BPM-red?style=for-the-badge)
![RTL](https://img.shields.io/badge/Arabic-RTL%20Ready-success?style=for-the-badge)

</div>

---

## ✨ What is this?

A ready-made **template + skill** that lets an AI agent edit a **28-second promo video** for any service, product, or personal brand. Every cut is synced to the beat of a built-in **125 BPM** track. 🥁

You don't edit anything by hand. The agent asks you for what it needs, fills the config, and renders the video. 🤖

- 🌍 Arabic (RTL) and English (LTR)
- 📐 `16:9` (1280×720) and `9:16` (720×1280)
- 🎨 Two styles: **Brand / SaaS** and **Creator / Freelancer**
- 🎵 Music and sound effects included

---

## 🧭 How to Use (Step by Step)

### 1️⃣ Download the whole template 📥

Download **the entire folder, everything together**. Don't pick individual files.

- Click **Code ▸ Download ZIP**, then unzip it
- Or clone it:
  ```bash
  git clone <THIS-REPO-URL>
  ```

> ⚠️ The agent needs the full folder: `SKILL.md`, `templates/`, `scripts/`, and `assets/`. If anything is missing, the video won't build.

### 2️⃣ Open your AI agent inside the folder 🤖

Open the folder in an AI coding agent, such as **Antigravity**, **Cursor**, or **Claude Code**. Make sure the agent's working directory is this template folder.

### 3️⃣ Tell the agent to start ▶️

Type:

> **"Read `SKILL.md` and start"**

or in Arabic:

> **"اقرأ `SKILL.md` وابدأ"**

### 4️⃣ Answer the agent's questions 💬

The agent checks what's already in `assets/`, then asks you for what's missing. Expect these:

| # | The agent asks | Your answer |
|---|---|---|
| 1️⃣ | **Domain / niche** | Your field or service (programming, AI, video editing, photography, 3D, a local business...) |
| 2️⃣ | **Style** | 🏢 **Style 1:** product / brand / SaaS (ends with logo + website)<br>🧑‍💻 **Style 2:** freelancer / creator (ends with your portrait + LinkedIn / Portfolio) |
| 3️⃣ | **Format and language** | `16:9` or `9:16` · Arabic (RTL) or English (LTR) |
| 4️⃣ | **Script and showcase mode** | Let the agent write the script for you, and pick a mode: `code`, `timeline`, `camera_exif`, or `render_3d` |

### 5️⃣ Give the agent your files 🖼️

Put your files in `assets/` (or send them to the agent when it asks):

| File | What it is |
|---|---|
| 🧑 `assets/portrait.png` | Your portrait photo (face and shoulders). It becomes a silhouette. |
| 🪪 `assets/profile.png` | Screenshot of your profile (LinkedIn, Behance, GitHub, or your site) |
| 🏷️ `assets/logo.png` | Your logo, transparent PNG (for Style 1) |
| 🖼️ `assets/projects/` | **1 to 4** images or short video clips of your best work |
| 🔗 **Link** | Your website, LinkedIn, or portfolio URL for the final call-to-action |
| 🎵 `assets/audio.mp3` | *Optional.* Your own music. By default the built-in track is used. |

> 💡 You don't need to provide music. The built-in track is used automatically.

### 6️⃣ Say "start" again ✅

Once the agent has everything it asked for, tell it to **start**. It fills `config.json`, prepares your assets, and generates preview frames. 🎞️

### 7️⃣ Render and watch 🎥

Two possible outcomes:

- 🤖 **The agent renders for you** if you asked it to finish and export the video.
- 💻 **The agent gives you one command** to run yourself (this saves tokens). Run it in PowerShell:

  ```powershell
  powershell -ExecutionPolicy Bypass -File ".\scripts\render_all.ps1"
  ```

When it finishes, your video is here:

```text
output/final-promo.mp4
```

🎉 Done! It already includes the music and sound effects.

---

## 🎞️ What You Get (28.2 seconds)

| # | Scene | Time |
|---|---|---|
| 1 | 💬 WhatsApp chat hook with zoom-out and whip-zoom | `0 – 12.6s` |
| 2 | 🏷️ Hero title with kinetic headline | `12.6 – 14.6s` |
| 3 | 🔍 Interactive search demo | `14.6 – 16.9s` |
| 4 | 🖼️ Beat-synced project montage | `16.9 – 19.3s` |
| 5 | 🧾 Service card and proof ring (`4% → 100%`) | `19.3 – 22.7s` |
| 6 | 🧊 3D domain showcase | `22.7 – 24.7s` |
| 7 | 🏁 Silhouette reveal and CTA endcard | `24.7 – 28.2s` |

---

## 🧰 Showcase Modes (Scene 6)

| Mode | Best for |
|---|---|
| 💻 `code` | Programming, Fullstack, AI (typewriter code with a highlighted word) |
| 🎞️ `timeline` | Video editing, Motion graphics (NLE tracks) |
| 📷 `camera_exif` | Photography (camera, lens, and color specs) |
| 🧊 `render_3d` | 3D / CGI (render settings) |

---

## 📋 Requirements

- 🐍 Python 3
- 🟢 Node.js
- 🪟 PowerShell (Windows)
- 🎞️ FFmpeg

---

## ⚠️ Good to Know

- ✏️ Customize everything through `config.json`. Don't edit `templates/scene.html` unless you're adding a new feature.
- 🔁 Want a different version? Change `config.json` (or ask the agent) and run the render command again.
- 🎵 Only use music you have the rights to if you replace the default track.

---

## 🆘 Troubleshooting

| Problem | Fix |
|---|---|
| Agent doesn't know what to do | Make sure it's opened **inside** the template folder and tell it: *"Read `SKILL.md` and start"* |
| Video has no sound | Check that `assets/default-music.m4a` (or your own `assets/audio.*`) exists, then re-run `python scripts/prep_assets.py` |
| Arabic text looks broken | Make sure you chose **Arabic (`ar`)** so the agent sets RTL |
| Render command fails | Confirm Python, Node.js, and FFmpeg are installed, then run it again |

---

## 📄 License

Released under the **MIT License** 📝

---

<div align="center">

### 💙 Built by [Ammar](https://github.com/myammar864-ux)

⭐ **If this helped you, star the repo!** ⭐

</div>
