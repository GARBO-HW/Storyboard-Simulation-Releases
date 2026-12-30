[繁體中文](README.md) | **English**

# Storyboard Simulation

Turn a script into a storyboard, preview every shot's framing, blocking and camera moves on a 3D stage, then export a storyboard PDF and an animatic video.

Built for directors, cinematographers, art directors and producers to agree on "what the shot looks like" before production. Rough is fine and speed comes first: everything the AI creates can be adjusted directly on the stage.

> The app's interface is in Traditional Chinese.

![Demo: set two keyframes and the camera moves](docs/images/demo.webp)

**[⬇ Download the latest version (Windows)](https://github.com/GARBO-HW/Storyboard-Simulation-Releases/releases/latest)**

---

## What it does

### ① Script → shots

Paste or drop in a script (Word or text file), let AI break it into shots, or add shots one by one yourself. Every shot remembers which part of the script it came from.

![Script](docs/images/script.png)

The shot list holds each shot's size, angle, camera move, duration, characters and dialogue, in a table or card view (click a card's frame to enlarge it), with CSV import and export. When the script changes, each shot's script passage moves with it.

With no shot selected, the right side shows the project check: length, shots that lost their script passage, dialogue too long for the shot, axis jumps (180-degree rule) and more, most with a one-click fix.

![Shot list](docs/images/shots.png)

### ② 3D stage

The camera and characters are placed automatically from the shot list. The **camera** view is exactly what gets exported; the **director** view shows the whole set, where the camera is and how it moves.

![Camera view](docs/images/stage-camera.png)

![Director view](docs/images/stage-director.png)

### ③ Keyframes and camera moves

Set a keyframe at two points in time and the camera, character pose or lighting moves from the first to the second. Each parameter (position, direction, focal length, tilt) can be keyed on its own.

![Keyframes](docs/images/keyframes.png)

### ④ Blocking, poses and expressions

Drag characters to move them; apply poses from the pose library (stand, sit, walk, run, point…) or pose the joints yourself; adjust expressions, hands and gaze. Import your own character models, and use non-human characters such as birds.

![Poses and expressions](docs/images/pose.png)

### ⑤ Lighting, effects and sound

Lighting presets (day, golden hour, night, indoor…), sun direction and height, and panorama backgrounds; effect placeholders (shockwave, debris, flash…) to preview timing and position; music, dialogue and sound-effect tracks, with microphone recording or AI voices.

![Lighting](docs/images/lighting.png)

### ⑥ Export

- **Storyboard PDF**: several layouts and frames per page, with a preview
- **Animatic MP4**: the stage camera view with sound
- **Frames + prompts / stage views + prompts**: one image per shot plus a single prompt file
- **Video prompts**: one plain paragraph per shot that can be pasted into Flow, Seedance, Kling and similar tools; transitions, continuity and dubbing go into separate editing notes
- **Versions**: save a version before big changes, then compare or restore; keep separate edit versions

![Storyboard PDF export](docs/images/sheet-pdf.png)

### ✨ AI assistance (optional)

- 🔍 Proofread the script before splitting: find missing places or times, characters without an introduction and lines without a speaker; fixes become edit cards
- Break a script into shots (one per section, standard or fine) and fill in camera settings; durations follow the target length, and likely typos are listed first. Afterwards you can have frames drawn first and the stage built from them, draw frames only, or build the stage directly
- Visual impact: calm, normal or strong, followed by AI shot breakdown, AI director and camera design; "⚡ 加強運鏡" strengthens shots already set up, without AI
- After changing a frame you can rebuild the stage from it; "清空舞台…" clears only the stage and keeps the shot and its frame
- 🎬 Prepare the stage in one click: set dressing, blocking (characters can walk several legs and turn, and the camera follows) with poses and expressions, camera moves
- 🖼 Frames and stage for many shots: draw storyboard frames, then build the set, characters and camera from each frame; character photos win over text in frames
- Edit shots with one sentence (e.g. "make shot 3 a close-up")
- 🔁 Redo this shot: regenerate only the shot you are not happy with
- Build a similar 3D set from a location photo; write character looks from photos, or compare look notes with photos to see where they disagree
- 📋 AI job log: what each AI run did, how long it took, and the error when it failed

### 🎓 Built-in tutorial

A tutorial is offered the first time you open the app: 10 lessons, about 20 minutes. You do every step yourself and it moves on when you've done it; each lesson also has a demo video.

![Tutorial hub](docs/images/tutorial.png)

---

## Download and install

1. Download `Storyboard-Simulation-Setup-x.y.z.exe` from the **[latest release](https://github.com/GARBO-HW/Storyboard-Simulation-Releases/releases/latest)**
2. Run the installer and follow the steps (you can choose the install folder)
3. Open **Storyboard Simulation** from the desktop or the Start menu

**Requirements**: Windows 10/11 (64-bit); 8 GB of memory or more and a graphics chip that can run 3D (integrated graphics are fine).

### "Windows protected your PC"?

The installer is not code-signed, so Windows SmartScreen may stop it the first time. Click **More info → Run anyway** to install.

### AI features need a separate install (optional)

Every manual feature works without AI. To use AI, install and sign in to one of these (the app detects it automatically):

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) (`claude`)
- Codex: either the desktop app or the [Codex CLI](https://github.com/openai/codex), signed in (also used to generate storyboard frames)

AI voices use [ElevenLabs](https://elevenlabs.io/) with your own API key (entered in the app's Settings).

## Automatic updates

After the app opens it checks this page for a new version in the background. A new version downloads automatically, and when it's ready the app asks to **restart and update**, now or later. In **⚙ Settings → About and updates** you can check manually or turn automatic checks off.

Updates never touch your projects: they live in folders you choose.

## Privacy

- Projects (scripts, shots, assets) stay on your computer and are never uploaded to a server
- AI features run through the Claude Code or Codex you installed, so content goes to the service you signed in to; AI voices send dialogue to ElevenLabs
- The app only connects to this GitHub page to check for updates

## FAQ

**Where are projects saved?**
When you create a project you pick where it goes. If you pick a drive or a folder that already has files, a new folder named after the project is created there; an empty folder is used as is. The project file (`.sbsproj`) and asset folders all go in that one folder. Copy the whole folder to another computer to keep working there.

**I broke something. What now?**
Every change is saved automatically and Ctrl+Z undoes it step by step; **🕘 Versions** restores an earlier saved version.

**Is there a Mac version?**
Windows only for now.

**Found a problem or have an idea?**
Please report it in this page's [Issues](https://github.com/GARBO-HW/Storyboard-Simulation-Releases/issues).
