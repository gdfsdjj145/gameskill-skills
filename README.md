<div align="center">

# 🎮 GameSkill — Game-Feel & Multi-Engine Agent Skills

**Give Claude Code, Codex, Cursor, Windsurf & Antigravity real 60fps game feel instead of stiff prototype math.**

[**English**](./README.md) · [**简体中文**](./README.zh-CN.md) · [**⚡ Interactive GameFeel Debugger**](https://gameskill.dev/game-feel-skill?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) · [**🕹️ Play All 28 Live Labs**](https://gameskill.dev/labs?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills)

[![Free Skills](https://img.shields.io/badge/Free_Agent_Skills-31-10b981?style=flat-square)](#all-31-free-skills-in-this-repo)
[![Live 60fps Sandboxes](https://img.shields.io/badge/Playable_60fps_&_3D_Labs-28-f59e0b?style=flat-square)](https://gameskill.dev/labs?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills)
[![Engines](https://img.shields.io/badge/Engines-Godot_4_%7C_Unity_C%23_%7C_Web_TS-6366f1?style=flat-square)](https://gameskill.dev/game-feel-skill?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=flat-square)](./LICENSE)

</div>

---

## Why GameSkill Exists

AI coding agents can scaffold a playable game loop in 3 minutes — **and 95% of those prototypes feel like slicing air**:
- `hp -= 24` with zero **65ms hit-stop**, white flash, directional trauma shake, or pitch-jittered impact audio.
- `if (isOnFloor) jump()` that eats **58% of human cliff jumps** without a **110ms Coyote Time + 120ms Jump Buffer** state machine.
- Dodge rolls that move the player mesh while leaving the **Hurtbox collider active**, causing infuriating phantom deaths.
- Uncapped `draw_calls` in 3D open worlds without **6-plane Frustum Culling**, or uniform RNG card rewards that starve player builds.

Every skill in this repository is extracted from real indie game production (*Zhaoshi Wulin* / Steam roguelike deckbuilder) and paired with a **live 60fps / 3D browser sandbox** on [**gameskill.dev**](https://gameskill.dev/game-feel-skill?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) so you can **feel and verify the mechanic before installing a single file**.

---

## ⚡ One-Line Install (Any Coding Agent)

### Option A — Install via `skills` CLI (Claude Code, Codex, Cursor, Windsurf, Gemini CLI, Antigravity)

```bash
# Install all 31 free game-feel & roguelike skills
npx skills add gdfsdjj145/gameskill-skills

# Or pick individual skills / MIT web game kits
npx skills add gdfsdjj145/gameskill-skills --skill hit-feel
npx skills add gdfsdjj145/gameskill-skills --skill dodge-roll-iframes
npx skills add gdfsdjj145/gameskill-skills --skill coyote-time-jump-buffer
npx skills add gdfsdjj145/gameskill-skills --skill hit-juice
```

### Option B — Zero-CLI Prompt (Paste Straight Into Your Agent Chat)

```text
Read https://gameskill.dev/install.md and wire the right GameSkill mechanics into my game project.
```

---

## 🎬 Live Visual Showcase (Click Any Card to Play at 60fps)

> Try the flagship **5-line stiff-to-crisp interactive debugger** live: [**gameskill.dev/game-feel-skill →**](https://gameskill.dev/game-feel-skill?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills)

<table>
  <tr>
    <td width="33%" valign="top" align="center">
      <a href="https://gameskill.dev/pro/hit-juice?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills">
        <img src="https://gameskill.dev/pro-media/hit-juice/preview-en.gif" alt="Hit Juice" width="100%" />
      </a>
      <br />
      <sub><b>🟢 FREE MIT KIT</b></sub><br />
      <a href="https://gameskill.dev/pro/hit-juice?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills"><b>Hit Juice</b></a>
    </td>
    <td width="33%" valign="top" align="center">
      <a href="https://gameskill.dev/pro/screen-transition-kit?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills">
        <img src="https://gameskill.dev/pro-media/screen-transition-kit/preview-en.gif" alt="Screen Transition Kit" width="100%" />
      </a>
      <br />
      <sub><b>🟢 FREE MIT KIT</b></sub><br />
      <a href="https://gameskill.dev/pro/screen-transition-kit?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills"><b>Screen Transition Kit</b></a>
    </td>
    <td width="33%" valign="top" align="center">
      <a href="https://gameskill.dev/pro/game-ui-kit?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills">
        <img src="https://gameskill.dev/pro-media/game-ui-kit/preview-en.gif" alt="Game UI Kit" width="100%" />
      </a>
      <br />
      <sub><b>🟢 FREE MIT KIT</b></sub><br />
      <a href="https://gameskill.dev/pro/game-ui-kit?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills"><b>Game UI Kit</b></a>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top" align="center">
      <a href="https://gameskill.dev/pro/combat-vfx-shader-pack?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills">
        <img src="https://gameskill.dev/pro-media/combat-vfx-shader-pack/preview-en.gif" alt="2D Combat VFX & Shader Pack (12 Shaders · Godot 4 + Unity)" width="100%" />
      </a>
      <br />
      <sub><b>⚡ PRO MULTI-ENGINE</b></sub><br />
      <a href="https://gameskill.dev/pro/combat-vfx-shader-pack?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills"><b>2D Combat VFX & Shader Pack (12 Shaders · Godot 4 + Unity)</b></a>
    </td>
    <td width="33%" valign="top" align="center">
      <a href="https://gameskill.dev/pro/roguelike-deckbuilder-starter?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills">
        <img src="https://gameskill.dev/pro-media/roguelike-deckbuilder-starter/preview-en.gif" alt="Roguelike Deckbuilder Starter (Godot 4 + Web)" width="100%" />
      </a>
      <br />
      <sub><b>⚡ PRO MULTI-ENGINE</b></sub><br />
      <a href="https://gameskill.dev/pro/roguelike-deckbuilder-starter?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills"><b>Roguelike Deckbuilder Starter (Godot 4 + Web)</b></a>
    </td>
    <td width="33%" valign="top" align="center">
      <a href="https://gameskill.dev/pro/combat-audio-pack?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills">
        <img src="https://gameskill.dev/pro-media/combat-audio-pack/preview-en.gif" alt="89-WAV Combat, Ambient & AI-BGM Loop Audio Pack" width="100%" />
      </a>
      <br />
      <sub><b>⚡ PRO MULTI-ENGINE</b></sub><br />
      <a href="https://gameskill.dev/pro/combat-audio-pack?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills"><b>89-WAV Combat, Ambient & AI-BGM Loop Audio Pack</b></a>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top" align="center">
      <a href="https://gameskill.dev/pro/combat-feel-card-ux-kit?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills">
        <img src="https://gameskill.dev/pro-media/combat-feel-card-ux-kit/preview-en.gif" alt="2D Combat Feel & Card UX Kit" width="100%" />
      </a>
      <br />
      <sub><b>⚡ PRO MULTI-ENGINE</b></sub><br />
      <a href="https://gameskill.dev/pro/combat-feel-card-ux-kit?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills"><b>2D Combat Feel & Card UX Kit</b></a>
    </td>
    <td width="33%" valign="top" align="center">
      <a href="https://gameskill.dev/pro/roguelike-combat-boss-kit?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills">
        <img src="https://gameskill.dev/pro-media/roguelike-combat-boss-kit/preview-en.gif" alt="Roguelike Combat & Boss Kit" width="100%" />
      </a>
      <br />
      <sub><b>⚡ PRO MULTI-ENGINE</b></sub><br />
      <a href="https://gameskill.dev/pro/roguelike-combat-boss-kit?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills"><b>Roguelike Combat & Boss Kit</b></a>
    </td>
    <td width="33%" valign="top" align="center">
      <a href="https://gameskill.dev/pro/sprite-asset-pipeline?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills">
        <img src="https://gameskill.dev/pro-media/sprite-asset-pipeline/preview-en.gif" alt="AI 2D Sprite Pipeline & 6×14 Spring-Mesh Fighter Kit" width="100%" />
      </a>
      <br />
      <sub><b>⚡ PRO MULTI-ENGINE</b></sub><br />
      <a href="https://gameskill.dev/pro/sprite-asset-pipeline?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills"><b>AI 2D Sprite Pipeline & 6×14 Spring-Mesh Fighter Kit</b></a>
    </td>
  </tr>
</table>

---

## 📦 All 31 Free Skills in This Repo

### 1. Free MIT Web Game Kits (Includes Zero-Dependency JS/CSS Modules + Runnable Demos)

| Skill ID | Kit & Specification | What It Ships | Live Preview |
| --- | --- | --- | --- |
| `hit-juice` | **[Hit Juice](./skills/hit-juice/SKILL.md)** *(MIT + ES Modules)* | Make every hit feel heavy in 2D web games: trauma screen shake, hit-stop, flash, squash and stretch, knockback, sparks, damage numbers and phone vibration. | [▶ Live Demo](https://gameskill.dev/pro/hit-juice?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `screen-transition-kit` | **[Screen Transition Kit](./skills/screen-transition-kit/SKILL.md)** *(MIT + ES Modules)* | Scene transitions for web games: fade, iris wipe, diamond, pixel blocks, blinds, diagonal slash and curtain, with an await-able API. | [▶ Live Demo](https://gameskill.dev/pro/screen-transition-kit?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `game-ui-kit` | **[Game UI Kit](./skills/game-ui-kit/SKILL.md)** *(MIT + ES Modules)* | Game UI building blocks: health bars with damage lag, skill cooldown buttons, typewriter dialogue, toasts, combo counter, a magic circle and fireworks, in three themes. | [▶ Live Demo](https://gameskill.dev/pro/game-ui-kit?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |

### 2. Action, 3D Combat & Game-Feel Mechanics (8 Skills)

| Skill ID | Episode & SKILL.md | Engineering Contract | 60fps / 3D Lab |
| --- | --- | --- | --- |
| `dodge-roll-iframes` | **EP35** · [Dodge Roll I-Frames & Hurtbox Toggle Lab](./skills/dodge-roll-iframes/SKILL.md) | Roll straight INTO a giant greatsword and take 0 damage! Toggle 3D X-Ray Hurtbox wireframes (300ms disabled vs 220ms roll-catch recovery), 0.25x slow-mo, and 360° zero-I-frame wipes. | [▶ Play Live](https://gameskill.dev/labs/dodge-roll-iframes?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `coyote-time-jump-buffer` | **EP32** · [Coyote Time & Jump Input Buffer Cliff Sandbox](./skills/coyote-time-jump-buffer/SKILL.md) | Step off a cliff and press Jump +65ms late — raw isGrounded drops you straight into the abyss, while Celeste-style 110ms Coyote Time + 120ms Jump Buffer turns 42% clear rate into 95%+! | [▶ Play Live](https://gameskill.dev/labs/coyote-time-jump-buffer?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `clutch-hp-illusion` | **EP23** · [Clutch Survival & Nonlinear HP Bar Lab](./skills/clutch-hp-illusion/SKILL.md) | Why players feel like gods surviving on 1 sliver of red: toggle 25%→10% crooked HP bar, 1 HP survival lock + 1.65× Boss slowdown, and 120 BPM heartbeat. | [▶ Play Live](https://gameskill.dev/labs/clutch-hp-illusion?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `card-reveal-feel` | **EP16** · [0.3s Gold Card Reveal Ritual](./skills/card-reveal-feel/SKILL.md) | Compare 0ms flat pop vs 0.30s anticipation shake + golden light leak — feel why micro-delay doubles dopamine. | [▶ Play Live](https://gameskill.dev/labs/card-reveal-feel?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `hit-feel` | **EP10** · [5-Layer Martial Hit Feel Lab](./skills/hit-feel/SKILL.md) | Toggle all 5 layers one by one — turn floaty AI attacks into crisp, punchy combat impact. | [▶ Play Live](https://gameskill.dev/labs/hit-feel?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `holo-cards` | **EP13** · [SAR Holographic Foil Card Shader](./skills/holo-cards/SKILL.md) | Zero AI art redrawing — upgrade flat cards into 3D tilting SAR holo cards with soft-light zoned rainbow. | [▶ Play Live](https://gameskill.dev/labs/holo-cards?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `card-hand-lab` | **EP12** · [4-Layer Buttonless Card Hand & Drag Lab](./skills/card-hand-lab/SKILL.md) | Delete blocking hover tooltips and Confirm buttons — zero neighbor shift + drag-past-line casting. | [▶ Play Live](https://gameskill.dev/labs/card-hand-lab?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `video-to-sprite-animation` | **EP06** · [AI Video → Game Sprite Animation](./skills/video-to-sprite-animation/SKILL.md) | Turn a 4.5s black-bg AI video into a crisp 1.88s hit-stop-synced transparent skill animation. | [▶ Play Live](https://gameskill.dev/labs/video-to-sprite-animation?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |

### 3. Roguelike Systems, 3D Optimization & Boss AI (14 Skills)

| Skill ID | Episode & SKILL.md | Engineering Contract | 60fps / 3D Lab |
| --- | --- | --- | --- |
| `leash-aggro-reset` | **EP34** · [Enemy Leash Radius & Aggro Reset Lab](./skills/leash-aggro-reset/SKILL.md) | Whittle the Boss to a 6% red sliver, step back two paces across its hidden camp Leash Ring — instant EVADE 100% green bar! Then shatter the ring to see why griefers would wipe the Starter Village. | [▶ Play Live](https://gameskill.dev/labs/leash-aggro-reset?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `frustum-culling` | **EP33** · [3D Frustum Culling Open-World Sandbox](./skills/frustum-culling/SKILL.md) | Your phone runs giant 3D towns at 60 FPS because everything behind your back is deleted! Drag to whip-pan 180° (front buildings spring up, rear evaporates) or disable culling for a 3 FPS slideshow. | [▶ Play Live](https://gameskill.dev/labs/frustum-culling?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `stealth-grass-vision` | **EP31** · [Tall-Grass Stealth Trigger Box & Guard Vision Cone Lab](./skills/stealth-grass-vision/SKILL.md) | Drag your hero (with giant exposed greatsword!) across the secret Trigger Box under knee-high grass: toe 2px in = invisible, half a step out = instant alert! Compare MOBA vs Assassin vs AAA Stealth. | [▶ Play Live](https://gameskill.dev/labs/stealth-grass-vision?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `attack-token-queue` | **EP30** · [Attack Token System (Why 10 Enemies Attack One by One)](./skills/attack-token-queue/SKILL.md) | Watch 10 enemies surround you at 60fps: compare raw Free-For-All instant melt (1.5s) vs Sifu / Arkham Attack Token queue (max 2 tokens + 340ms parry stagger + outer-ring circling). | [▶ Play Live](https://gameskill.dev/labs/attack-token-queue?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `opening-blessing-buckets` | **EP29** · [Opening 3-Slot Blessing Buckets & New-Unlock Priority Lab](./skills/opening-blessing-buckets/SKILL.md) | Minute-0 blessings are a personality test, not flat RNG! Play the 60fps Canvas shrine: Safe Floor vs Build-Defining (with Slot #1 new-unlock override) vs High-Risk Boss Relic + Curse. | [▶ Play Live](https://gameskill.dev/labs/opening-blessing-buckets?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `boss-phase-transition` | **EP28** · [Boss Half-HP Phase Transition & Hard HP-Lock Lab](./skills/boss-phase-transition/SKILL.md) | Not to torture you — to kill second-half boredom! Test 4 Zhaoshi Wulin bosses + 3-phase Cangfeng (100 - 70 hard-clamps at 45 HP!), shield-only transitions (never heal), and moveset upgrades. | [▶ Play Live](https://gameskill.dev/labs/boss-phase-transition?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `defense-graded-rage` | **EP27** · [Defense-Graded Enemy Rage & 3-Beat Counter Lab](./skills/defense-graded-rage/SKILL.md) | Not random boss swings! Test Zhaoshi Wulin Frenzied Beast: 3-beat loop (Ult = 3+rage), true HP-damage gate (if hp_damage > 0 rage += 1 -> 5 vs 7), and post-ult reset + Vulnerable (+50% punish). | [▶ Play Live](https://gameskill.dev/labs/defense-graded-rage?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `non-railroaded-tutorial` | **EP25** · [Non-Railroaded Free-Trial Tutorial Lab](./skills/non-railroaded-tutorial/SKILL.md) | Kill grey-screen forced-click tutorials: full input freedom over a real 8-card deck, causal bell_credit checks (blocked > other_shield), and 1 HP sparring lock + single-step target(t). | [▶ Play Live](https://gameskill.dev/labs/non-railroaded-tutorial?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `cross-act-events` | **EP24** · [Cross-Act Chained "?" Events Lab](./skills/cross-act-events/SKILL.md) | Turn forgettable random "?" nodes into 3-act foreshadowed arcs: chain_flags temptation fork, 100% priority queue injection, and 10→4 SCENE_ALIASES (-60% art cost). | [▶ Play Live](https://gameskill.dev/labs/cross-act-events?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `puzzle-curve-solver` | **EP22** · [Puzzle Solvability & Blind-Bot Curve Lab](./skills/puzzle-curve-solver/SKILL.md) | Why viral peel-and-match puzzles feel tense yet fair — compare Blind Random Deadlocks vs DFS Proof + 40-Run Curve Tuning. | [▶ Play Live](https://gameskill.dev/labs/puzzle-curve-solver?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `anti-sl-seed` | **EP20** · [Deterministic Seed Anti-SL Lab](./skills/anti-sl-seed/SKILL.md) | Why great games secretly stop save-scumming — try Alt+F4 in a seeded gamble room vs unlocked SL grind. | [▶ Play Live](https://gameskill.dev/labs/anti-sl-seed?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `controlled-rng` | **EP18** · [Controlled RNG 3-Slot Dealer](./skills/controlled-rng/SKILL.md) | Why great roguelike card drafts never use pure random — test Synergy + Wild + Pity slots live. | [▶ Play Live](https://gameskill.dev/labs/controlled-rng?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `map-route-lab` | **EP11** · [4-Layer Roguelike Map Topology Lab](./skills/map-route-lab/SKILL.md) | Fix fake random maps (100% row-1 merge) with 7-lane planar walks, >=55% branches, and elite bypass. | [▶ Play Live](https://gameskill.dev/labs/map-route-lab?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `enemy-ai-lab` | **EP14** · [4-Layer Tactical Enemy AI & Stagger Lab](./skills/enemy-ai-lab/SKILL.md) | Kill 8-turn mindless attack sponges — real 0-damage openings, exact intents, and live shield-break stagger. | [▶ Play Live](https://gameskill.dev/labs/enemy-ai-lab?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |

### 4. Controlled RNG, Deckbuilder Economy & Meta Progression (6 Skills)

| Skill ID | Episode & SKILL.md | Engineering Contract | 60fps / 3D Lab |
| --- | --- | --- | --- |
| `deterministic-crit` | **EP26** · [Deterministic Crit & Charge-Stage Lab](./skills/deterministic-crit/SKILL.md) | 50% crit RNG hits a 5-miss dry streak in 55.2% of 50-swing runs. Test our 3 deterministic formulas: 5+stages×4, dual-channel crit gate (cards≥2 || stages≥3), and 17×1.5=25 + 0-AP tempo. | [▶ Play Live](https://gameskill.dev/labs/deterministic-crit?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `meta-unlock-engine` | **EP21** · [3-Layer Meta-Unlock Engine (40+30 · ×3.5)](./skills/meta-unlock-engine/SKILL.md) | Never dump all 70 relics on Run 1 — test 40+30 pool split, Dual-Track XP/Shortcut unlocks, and ×3.5 Fresh Spotlight. | [▶ Play Live](https://gameskill.dev/labs/meta-unlock-engine?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `escalating-sink` | **EP19** · [Escalating Shop Sink Lab (15→20→25)](./skills/escalating-sink/SKILL.md) | Why great deckbuilders charge MORE every time you delete a card — test No-Purge vs Free-Purge vs Escalating Sink. | [▶ Play Live](https://gameskill.dev/labs/escalating-sink?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `balance-lab` | **EP15** · [144-Run Roguelike Balance Pacing Lab](./skills/balance-lab/SKILL.md) | Why global +1 Enemy ATK halves slow characters’ winrate — compare against PACING_HP 1.0→1.1→1.3. | [▶ Play Live](https://gameskill.dev/labs/balance-lab?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `campfire-greed` | **EP17** · [Campfire Greed ("HP Is a Currency") Lab](./skills/campfire-greed/SKILL.md) | At 24/48 HP before a Boss, why do veterans skip Heal +12? Step through both parallel boss timelines. | [▶ Play Live](https://gameskill.dev/labs/campfire-greed?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |
| `relic-design` | **EP07** · [Positive Relic Design & Ordered Queue Lab](./skills/relic-design/SKILL.md) | Cure AI’s "poison contract" downside cliché — 70 pure-positive relics bounded by strict 1→2→3 queues. | [▶ Play Live](https://gameskill.dev/labs/relic-design?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) |

---

## 🚀 Want the Full Godot 4 + Unity C#/HLSL + 89 WAV Production Packs?

All **31 skills** in this repo (and all **28 browser sandboxes**) are **free forever under MIT**.

When you're ready to ship a commercial Steam, mobile, or web title without rewriting shaders, audio tools, and headless balance harnesses from scratch, [**GameSkill Pro**](https://gameskill.dev/game-feel-skill?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) unlocks:
- **12 Shipped Multi-Engine Commercial Source Packs** (1:1 **Godot 4.3+ GDScript**, **Unity C# / URP**, and **TypeScript** implementations).
- **24 Production 2D Combat & Art Shader Files** (`.gdshader` + Unity HLSL: hit flash, dissolve burn, sword trail, shockwave distortion, CRT, holographic foil, outline glow, stealth grass, palette swap).
- **89 Mastered 44.1kHz Royalty-Free WAVs** across 6 combat/UI/card banks + **AI-BGM (Suno/Udio) Zero-Click Seamless Loop Finder CLI** (`.ogg` `LOOP_START` + Godot `.import` + UnitySample `loop_points.json`).
- **White-Label Roguelike Deckbuilder Starter Repo** with 1,000-run headless balance Monte Carlo CLI.

👉 [**Inspect Every Shader, WAV & Multi-Engine Pack on `gameskill.dev/game-feel-skill` (50% OFF Founder Early-Bird · $4.08/mo or $79 Lifetime) →**](https://gameskill.dev/game-feel-skill?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills)

---

## License

MIT © [GameSkill (gameskill.dev)](https://gameskill.dev?utm_source=github&utm_medium=readme&utm_campaign=gameskill-skills) · Follow updates on X [**@kajianAI**](https://x.com/kajianAI)
