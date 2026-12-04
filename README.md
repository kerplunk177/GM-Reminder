# GM Reminder

A Foundry VTT module that quietly whispers you about the stuff you always forget mid-session—mostly your players' passive feats, special senses, and random session notes.

Built with Pathfinder 2e / Starfinder 2e in mind, though the core reminders, triggers, and hub work in any system.

## Installation

1. In Foundry's **Add-on Modules** tab, click **Install Module**.
2. Paste this manifest URL into the bottom box and hit **Install**:
   ```text
   https://raw.githubusercontent.com/kerplunk177/GM-Reminder/main/module.json
   ```
3. Enable **GM Reminder** in your world's module settings.

**Compatibility:** Foundry VTT v13 – v14.

## How It Works

You organize reminders into **Categories** (like *Social*, *Exploration & Traps*, or *Combat Start*). Each category can be whispered manually, tied to specific scenes, or set to fire automatically when certain skills or combat events happen.

* **GM Reminder Hub:** Your live session dashboard. Open it with `Alt+R` (configurable in Foundry's Controls menu) or the bell icon under **Token Controls**.
* **Reminder Editor:** Click **Edit** inside the Hub (or **GM Reminders** in the Party Sheet header) to manage categories, drag and drop feats/items onto rows, or run the Party Scanner.

## Features

* **One-Click Party Scanner:** Click **Scan Party** in the editor to sweep your party for commonly forgotten passive feats (*Dubious Knowledge*, *Trap Finder*, *Incredible Scout*, etc.) and special senses (*Darkvision*, *Scent*, *Tremorsense*). Pick what you want from the checklist and it imports them with UUID links and skill triggers already filled in.
* **Skill & Combat Triggers:** Add comma-separated skill names (e.g., `perception, diplomacy, stealth`) to a category so it automatically whispers you when a player rolls that check. You can also use built-in combat lifecycle keywords:
  * `combat-start` — fires when an encounter starts
  * `combat-round` — fires at the start of every new round
  * `round-1`, `round-2`, `round-3`, etc. — fires on a specific round
  * `turn-start` — fires on a combatant's turn (filtered to that actor and "All Players" reminders)
  * `combat-end` — fires when the encounter is deleted
* **One-Shot Reminders & Scratchpad:** Mark any reminder as a one-shot in the editor, or type a quick note into the bottom bar of the Hub mid-session. Check them off when they're done so they stop whispering you, and hit **Clear Done** to sweep them out.
* **Clickable Enrichers & Item Links:** Dragging an item or feat onto a reminder row links its sheet (and auto-assigns the owning actor if you dragged it off a PC). Notes also support standard Foundry enrichers like `@UUID[...]`, `@Check[...]`, and `@Damage[...]`.
* **Scene Defaults:** Open any Scene's configuration to pre-select which reminder categories are relevant for that map.
* **Search, Collapse & Backups:** Filter the Hub live by actor, trigger, or keyword, collapse categories you don't need right now, and export/import your setup as JSON to move it between worlds.

## Module Settings

* **Prompt on Scene Change:** Pops up a quick checklist asking which reminder categories you want whispered whenever you load a new scene.
* **Skip Dialogue if Presets are Used:** If a scene has pre-configured GM Reminder Defaults, automatically whispers them instead of showing the dialog.
* **Remind on Every Roll:** By default, automated skill triggers only whisper once per actor/skill per scene so your chat doesn't get flooded. Turn this on if you want it to fire every single time.
* **Auto-Open Hub on Launch:** Opens the GM Reminder Hub automatically when you log into the world as GM.

## Author

Made by [kerplunk177](https://github.com/kerplunk177).