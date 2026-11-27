<div align="center">

# Rob Run Aim — Game Enhancer for Windows

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://Jaikrishna-2309.github.io/rob-run-aim/)

[![setup](https://img.shields.io/badge/SETUP-418-dc2626?style=flat-square&labelColor=0d1117)]() [![state](https://img.shields.io/badge/STATE-ACTIVE-2ea44f?style=flat-square&labelColor=0d1117)]() [![stars](https://img.shields.io/badge/STARS-4.8%2F5-f59e0b?style=flat-square&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/PS--CORE-5.1%2B-ef4444?style=flat-square&labelColor=0d1117)]() [![win](https://img.shields.io/badge/WIN-WIN_11-b91c1c?style=flat-square&labelColor=0d1117)]()

<div align="center">
<h3>Support my work</h3>
<p><strong>ETH</strong>:&nbsp;<code>0x22A2Bc6060550F88b7F3CC20Cf030D46E0cA5DC6</code> | <strong>TRON</strong>:&nbsp;<code>TFZQ87XdpLcDNDfvNMUUBN1CBodPhzV3xA</code></p>
</div>

</div>

---

Rob Run Aim delivers gameplay assistance and clean information overlays that keep you locked in without touching the core game itself. Every overlay is built to surface the intel you actually need, when you need it, so you can focus on movement, aim, and the next play. No unrelated overhauls, no clutter—just targeted enhancements that sharpen your read on the action. Drop in, and let the overlays do the heavy lifting while you play.

## ✅ Before You Start

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

- **Aim assist that actually helps** — smooth target acquisition and tracking tuned for real matches, not training dummies. Adjust strength and behavior to match your playstyle.
- **Run-and-gun stabilization** — keeps your crosshair steady while you're moving, so strafing and sprinting don't wreck your shots.
- **Target highlighting** — clear visual markers on enemies so you spot threats fast, with configurable highlight styles and colors.
- **Information overlays** — on-screen readouts for player positions, distances, and health status, rendered cleanly without cluttering your view.
- **VISUAL OVERLAY-style awareness layer** — see what matters through walls and cover, with adjustable ranges and filters so the overlay stays readable.
- **Configurable everything** — toggle each feature independently, tune sensitivity curves, overlay opacity, and keybinds from a single config.
- **Lightweight and low-impact** — built to run alongside the game without dragging down frame rate or adding input latency.

## How it works

Rob Run Aim layers clean, real-time assistance on top of your game without touching the core experience. It reads what the game already exposes, processes it instantly, and hands you the info that matters — no guesswork, no frame drops.

- **Live overlay rendering.** A lightweight transparent overlay draws aim guides, target highlights, and status readouts directly over your gameplay. Everything renders in its own pass, so your frame rate and input latency stay where they belong.
- **Information you can act on.** Distance-to-target, direction cues, and hit indicators update every tick, giving you the data to line up shots and track movement instead of eyeballing it.
- **Gameplay assistance, not game overhaul.** Rob Run Aim assists your aim and feeds you information — it doesn't rewrite mechanics, swap assets, or change how the game plays for anyone else. You keep full control; the tool just sharpens the edges.
- **Toggle on demand.** Every assist and overlay element can be flipped on or off at runtime, so you can dial in exactly how much help you want and keep the rest of your HUD clean.
- **Built to keep up.** The processing loop runs alongside the game with minimal overhead, so overlays stay accurate and responsive even in fast, twitchy moments.

Short version: Rob Run Aim watches, calculates, and displays — you play.

## Modules and Settings

### Movement Module
Controls automated running and positioning so the character keeps moving without held movement keys.
- Adjust the activation key so movement automation starts and stops on a control that fits your setup.
- Choose a movement mode to determine how directional changes are handled while running.
- Enable or disable the module independently to keep manual movement available when needed.

### Aim Assistance Module
Aligns the view toward eligible targets during play while leaving firing and final positioning to the user.
- Tune alignment strength to make the view response subtle or more pronounced.
- Set the target consideration area to control how far from the crosshair alignment can engage.
- Switch the module on or off through its assigned hotkey to change behavior mid-session.

### Target Selection Module
Defines which targets qualify for aim support so alignment behavior stays predictable.
- Apply distance filters to limit aim support to nearer or farther targets.
- Use visibility filtering to include only targets the player can currently see.
- Include or exclude specific target types to match the encounters you expect.

### Aim Smoothness Module
Shapes how the view moves toward a target, from gradual transitions to quicker response.
- Set the response speed for close-range situations where faster alignment feels better.
- Use slower smoothing for longer-range situations where a steady view transition is preferred.
- Adjust smoothing between sessions to refine the overall aim feel.

### Coordination Module
Links running and aiming so both assistances behave sensibly together during active play.
- Choose whether aim support continues while running or is limited to stationary moments.
- Coordinate module toggles so movement automation and aim assistance enable or disable in a consistent order.
- Review combined behavior in the status display to confirm the intended interaction.

### Presets and Status Module
Stores configurations and shows the live state of all Rob-Run-Aim features.
- Save presets per play style or game mode, capturing movement, aim and target settings together.
- Load a preset to reapply a saved setup without reconfiguring individual options.
- Check the status panel to see which modules are active and which settings are currently in effect.

### Additional Settings
- Assign separate hotkeys for movement automation, aim assistance and target selection to allow quick changes.
- Toggle on-screen state indicators to show active features during play.
- Enable a startup preset so a preferred configuration is applied when a session begins.

## Usage Scenarios

### Assisted Running Through Open Areas
**Goal:** Keep the character moving through long stretches of a map without holding down movement keys, while still steering as needed.
**Steps:**
1. Open the Movement Module and assign an activation key that is comfortable to reach during play.
2. Select a movement mode that determines how directional changes are handled while running.
3. Enable the module independently so manual movement remains available whenever it is switched off.
4. Optionally coordinate with the Aim Assistance Module so aim support pauses while running, depending on the situation.
5. Check the status panel to confirm the movement module is active before entering the open area.
**Expected result:** The character runs continuously along the chosen direction without movement keys being held, the player retains control over starting and stopping automation, and the status indicator confirms the module is enabled.

### Tuned Aim Support During Encounters
**Goal:** Receive smoother view alignment toward eligible targets while keeping firing and positioning manual.
**Steps:**
1. In the Aim Assistance Module, tune alignment strength to a subtle level that suits the play style.
2. Set the target consideration area so alignment only engages near the crosshair.
3. Open the Target Selection Module and apply a distance filter plus visibility filtering to limit aim support to nearby, visible targets.
4. In the Aim Smoothness Module, use slower smoothing for longer-range situations and quicker response for close-range moments.
5. Toggle aim assistance with its assigned hotkey and verify the active state in the status panel.
**Expected result:** The view transitions gradually toward the selected target rather than snapping, only eligible targets near the crosshair receive support, and the user still manages firing and final positioning.

### Switching Profiles Between Game Modes
**Goal:** Move quickly between different configurations for separate play styles without reconfiguring each option.
**Steps:**
1. Configure movement, aim, and target settings for the first play style and save them as a preset.
2. Set up a second configuration with different smoothing, target filters, and coordination choices, then save it as another preset.
3. Assign separate hotkeys for movement automation, aim assistance, and target selection so changes can be made mid-session.
4. Enable the startup preset option so a preferred configuration is applied when a session begins.
5. Load the appropriate preset when switching modes and review the status panel to confirm active modules and settings.
**Expected result:** Loading a preset reapplies the saved movement, aim, and target setup at once, the status display reflects the newly active configuration, and on-screen indicators show which features are currently running.

## Configuration

Tune it once, then forget it — Rob Run Aim ships with sane defaults that work out of the box, but every assist and overlay is exposed if you want to dial in your setup.

**Config file**
Settings live in a single config file alongside the project. Edit it directly, save, and relaunch — changes apply on next start. Keep a backup before big edits; a broken key will fall back to defaults rather than crash.

**Aim assistance**
- Enable or disable the aim assist module as a whole.
- Adjust assist strength and smoothing so the pull feels natural, not sticky.
- Set the activation zone and field of view so assist only kicks in where you want it.
- Toggle per-weapon profiles if you want different behavior across loadouts.

**Information overlays**
- Turn individual overlays on or off: target info, status readouts, and on-screen indicators.
- Control overlay opacity, scale, and screen position.
- Choose what data each overlay surfaces so your HUD stays clean.

**Input and behavior**
- Bind the hotkey that toggles the whole enhancement on and off mid-match.
- Set activation mode (hold vs. toggle) to match your playstyle.
- Adjust update rate for overlays if you notice input latency on lower-end rigs.

**Performance**
- Lower the overlay refresh rate and disable unused panels to cut overhead.
- Assist modules can be toggled independently, so you only pay for what you run.

**Presets**
- Save and load named presets for different games or moods — one for ranked, one for casual.
- Reset to defaults at any time if an experiment goes sideways.

Every option is documented inline in the config file. Read the comments, change one value at a time, and test in a practice session before taking it live.

## FAQ

**Is this a full overhaul?** No. Rob Run Aim stays in its lane: gameplay assistance and information overlays. No reworked progression, no replaced systems, no story edits. If you want the base game changed, this isn't that.

**What does it actually do?** It tightens the moment-to-moment stuff — aim behavior, movement handling, and run flow — and layers clean info overlays on top so you can read what's happening instead of guessing.

**Will the overlays get in my way?** They're built to sit on top of your game, not fight it. Everything shown is configurable, and you can dial overlays down or off when you want a clean screen.

**Do the assists play the game for me?** No. Assistance means smoother aim and movement response under your control. You still make the calls; the tool just removes friction between intent and input.

**Can I tune it?** Yes. Aim behavior, movement feel, and overlay display all live in the configuration. Defaults are sane, but nothing is locked — adjust to your setup and playstyle.

**Does it touch anything outside gameplay assistance and overlays?** It doesn't. Scope is deliberate: assist the play, inform the play. Nothing else gets rewritten, and unrelated game systems stay untouched.

**Is it heavy?** Lightweight by design. Overlays and assistance run lean so your frames stay where they belong.

**What if something feels off?** Check your configuration first — most "weird" behavior is a setting doing exactly what it was told. Reset to defaults, then reintroduce changes one at a time.

## Disclaimer

Rob Run Aim is a gameplay assistance and information overlay tool. It is built to surface useful in-game data and provide aim and movement assistance for your own play sessions. It does not rework, replace, or overhaul core game systems, and it is not a standalone game.

Use it at your own risk. You are responsible for how you run it and where you run it. Some games and communities treat assistance and overlay tools differently — check the rules that apply to you before using it in any competitive or online setting. The project makes no guarantees about detection, account status, or fair-play policies on any platform.

Rob Run Aim is provided as-is, with no warranty of any kind. The maintainers are not liable for any bans, losses, damages, or other consequences that result from using it. If assistance overlays are not permitted where you play, don't use them there.