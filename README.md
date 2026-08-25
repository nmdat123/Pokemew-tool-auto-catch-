# PokéMeow Automation Tool

> Unofficial single-account automation toolkit for PokéMeow on Discord.

**PokéMeow Automation Tool** is a configurable Python automation project designed to automate repetitive PokéMeow tasks such as hunting, catching, fishing, battles, daily activities, inventory maintenance, eggs, lootboxes, releases, and other utility workflows.

> **Important:** This project is unofficial and is not affiliated with or endorsed by PokéMeow or Discord. Automated/selfbot usage may violate Discord's Terms of Service. Use at your own risk.

---

## ✨ Highlights

- 🎯 Automated Pokémon hunting and catching
- 🎣 Automated fishing
- 🎯 Rarity-based Poké Ball selection with configurable fallback
- 🛒 Automatic Poké Ball purchasing
- 🏆 Daily Hunt support, including reroll handling
- ⚔️ Battle automation with configurable HP thresholds
- 🗺️ Explore automation with map and step limits
- 🔄 Pokémon/material swap automation
- ♻️ Duplicate release workflow with release-lock handling
- 🥚 Egg monitoring, hatching and holding workflow
- 🎁 Lootbox handling
- 📋 Daily / Quest / Checklist / Event workflows
- 🏴 Faction / clan utilities
- 🔬 Research exchange automation
- 🧰 Inventory parsing and maintenance
- 🛡️ Anti-band / cooldown / recovery helpers
- 🔐 Captcha-service integration
- 🌟 Rare Pokémon notifications, pinning and `;m view <name>`
- 📊 Catch/session statistics
- 🔔 Discord webhook notifications
- 🎛️ Configurable scheduler and mode priorities
- 🖥️ Console hotkeys for starting/stopping modes

---

## 🧩 Feature Overview

| System | Status | Description |
|---|:---:|---|
| Hunting | ✅ | Automated Pokémon encounter/catch loop |
| Fishing | ✅ | Automated fishing workflow |
| Ball Selection | ✅ | Selects balls from rarity and custom mappings |
| Auto Buy | ✅ | Purchases configured balls when inventory is low |
| Daily | ✅ | Daily rewards and daily-related checks |
| Daily Hunt | ✅ | Checks hunt target and supports reroll |
| Battle | ✅ | NPC/league battle automation using HP heuristics |
| Explore | ✅ | Explore maps with configurable step limits |
| Swap | ✅ | Material/token based swap workflow |
| Release | ✅ | Duplicate release with lock/unlock handling |
| Eggs | ✅ | Detects ready eggs and handles hatch/hold workflow |
| Lootbox | ✅ | Lootbox checking and related maintenance actions |
| Checklist | ✅ | Periodic checklist/task handling |
| Quest | ✅ | Quest checks and configurable reroll keywords |
| Event | ✅ | Event checklist and optional ticket purchasing |
| Faction | ✅ | Faction/clan checks and optional donation |
| Research | ✅ | Research exchange for configured materials |
| Auxiliary | ✅ | Periodic utility checks |
| Maintenance | ✅ | Inventory, egg, lootbox and resource maintenance |
| Rare Handler | ✅ | Notifications/pinning/view for configured rarities |
| Captcha | ✅* | External/local solver endpoint integration |
| Webhook | ✅ | Configurable Discord webhook notifications |
| Statistics | ✅ | Catch/session/error/recovery statistics |
| Recovery | ✅ | Retry, cooldown and recovery helpers |

`*` Captcha solving requires a compatible external service.

---

## 🎯 Ball Selection

Ball selection is configurable in `settings.yml`.

The project supports:

- Rarity → ball mappings
- Pokémon-specific ball mappings
- Held-item → ball mappings
- Priority Pokémon mappings
- Faction-specific ball mappings
- Fallback handling when the preferred ball is unavailable
- Automatic shop purchasing based on thresholds

Example configuration:

```yaml
rarity_ball_mapping:
  Golden:
    regular_ball: masterball
    with_item_ball: masterball

  Legendary:
    regular_ball: masterball
    with_item_ball: masterball

  Shiny:
    regular_ball: masterball
    with_item_ball: masterball

  Super Rare:
    regular_ball: ultraball
    with_item_ball: ultraball

  Rare:
    regular_ball: greatball
    with_item_ball: greatball

  Uncommon:
    regular_ball: greatball
    with_item_ball: greatball

  Common:
    regular_ball: pokeball
    with_item_ball: greatball
```

You can customize this mapping without changing the core hunting logic.

---

## 🌟 Rare Pokémon Handling

Configured rarities can trigger special handling such as:

- Webhook notification
- Pinning rare messages
- `;m view <pokemon>` lookup
- Custom Pokémon notifications
- Post-rare anti-band/decoy handling

Example:

```yaml
notify_rarities:
  - Golden
  - Legendary
  - Shiny
  - Super Rare

pin_rare: true
```

The `;m view` action is intentionally generated with an explicit Pokémon name rather than using a bare `;m view`.

---

## 🥚 Eggs & Lootboxes

Maintenance includes periodic checks for:

- Eggs
- Ready-to-hatch status
- Egg holding
- Lootboxes
- Repels
- Grazz Berries
- Other configured inventory resources

Example configuration:

```yaml
egg_auto_hold: true
lootbox_auto_repel: true
lootbox_auto_grazz: true
```

---

## ⚔️ Battle Automation

Battle automation supports configurable NPC/league behavior and HP thresholds.

Example:

```yaml
battle_mode: solo
battle_npc_id: 1
battle_npc_max: 78
battle_forfeit_hp: 0.18
battle_switch_hp: 0.35
```

The battle system uses **heuristic HP-based decisions**. It should not be described as a complete type/STAB/damage-calculation AI.

---

## 🗺️ Explore

Explore supports configurable maps and a maximum step count.

```yaml
explore_max_steps: 75

explore_maps:
  - gm1
  - gm2
  - fire_map_1
  - fire_map_2
  - water_map_1
  - water_map_three
```

---

## 🏴 Faction & 🔬 Research

Faction features include:

- Faction/clan status checks
- Optional automatic donation
- Faction hunt support
- Configurable rarity whitelist
- Faction-specific ball selection

Research supports configurable exchanges for materials, relics, fossils and valuable items.

---

## 🛠️ Maintenance & Inventory

The maintenance layer coordinates periodic checks instead of requiring every subsystem to constantly query the inventory.

It can inspect and act on:

- Ball inventory
- Eggs
- Lootboxes
- Repels
- Grazz Berries
- Quest/checklist state
- Daily Hunt state
- Other configured resources

Inventory parsing supports multiple inventory-page responses and extracts item counts from the returned text.

---

## 🔔 Notifications

Webhook notifications can be configured for:

- Rare Pokémon
- Captcha events
- Egg hatch events
- Session events
- Custom Pokémon
- Other configured notifications

Example:

```yaml
notify_enabled: true
notify_custom_pokemon: true
notify_captcha: true
notify_egg_hatch: true

custom_notify_pokemon: []
```

**Never commit a real webhook URL to GitHub.** Store secrets in environment variables or a private local configuration file.

---

## ⚙️ Configuration

The project uses:

- `.env` for account/session/environment configuration
- `settings.yml` for behavior and automation settings

Copy the template:

```bash
cp .env.example .env
```

Then configure at minimum:

```env
DISCORD_TOKEN=your_discord_user_token_here
CHANNEL_ID=123456789012345678

ENABLE_HUNTING=True
ENABLE_FISHING=True
ENABLE_AUTO_BUY_BALLS=True
ENABLE_RELEASE=True
ENABLE_BATTLE=True
ENABLE_DAILY=True
ENABLE_AUXILIARY=True
ENABLE_MAINTENANCE=True
ENABLE_CHECKLIST=True
ENABLE_EVENT=True
```

Optional systems:

```env
ENABLE_EXPLORE=False
ENABLE_SWAP=False
ENABLE_FACTION=False
ENABLE_RESEARCH=False
```

---

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/pokemeow-tool.git
cd pokemeow-tool
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it:

**Linux / Termux**

```bash
source .venv/bin/activate
```

**Windows**

```powershell
.venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure

```bash
cp .env.example .env
```

Edit `.env` and `settings.yml`.

### 5. Start

```bash
python main.py
```

---

## 📱 Termux

The project can be run from an Android device using Termux, provided the required Python dependencies work in the user's environment.

Typical setup:

```bash
pkg update
pkg install python git
git clone https://github.com/YOUR_USERNAME/pokemeow-tool.git
cd pokemeow-tool
pip install -r requirements.txt
python main.py
```

---

## 🎛️ Console Controls

The project includes console-side mode controls and status/statistics handling.

The exact enabled modes are controlled through `.env` and the scheduler configuration.

Common controls include:

| Key | Purpose |
|---|---|
| `h` | Hunting |
| `f` | Fishing |
| `b` | Battle |
| `e` | Explore |
| `w` | Swap |
| `r` | Release |
| `c` | Checklist |
| `d` | Daily |
| `v` | Event |
| `a` | Auxiliary |
| `g` | Faction |
| `x` | Research |
| `m` | Maintenance |
| `s` | Statistics |
| `p` | Pause |

---

## 🧠 Architecture

The project is organized into independent systems:

```text
pokemeow-tool/
├── main.py
├── bot.py
├── settings.py
├── settings.yml
├── .env.example
│
├── modes/
│   ├── pokemon.py
│   ├── fish.py
│   ├── battle.py
│   ├── daily.py
│   ├── eggs.py
│   ├── lootbox.py
│   ├── release.py
│   ├── maintenance.py
│   ├── quest.py
│   ├── checklist.py
│   ├── event.py
│   ├── faction.py
│   ├── research.py
│   ├── explore.py
│   ├── swap.py
│   └── auxiliary.py
│
├── systems/
│   ├── ball_selection.py
│   ├── daily_hunt.py
│   └── faction_hunt.py
│
├── helpers/
│   ├── recovery.py
│   ├── retry.py
│   ├── antiband.py
│   ├── rare_handler.py
│   ├── inventory_parse.py
│   ├── webhook.py
│   └── ...
│
├── config/
├── validators/
└── tests/
```

This separation makes individual systems easier to configure, test and maintain.

---

## 🧪 Testing

The repository contains tests for important subsystems, including:

- Ball selection
- Strict rarity/ball mapping
- Lootbox commands
- Release behavior when no duplicates are available
- Inventory maintenance
- V3-related systems

Run:

```bash
pytest
```

---

## 🔐 Security

Before making the repository public:

- Never commit `.env`
- Never commit Discord tokens
- Never commit real webhook URLs
- Never commit API keys
- Review `settings.yml` for secrets
- Rotate any credential that has already been exposed

Recommended `.gitignore`:

```gitignore
.env
*.log
__pycache__/
.pytest_cache/
.venv/
```

---

## ⚠️ Disclaimer

This is an **unofficial community project**.

PokéMeow and Discord are trademarks/services of their respective owners. This project is not affiliated with, sponsored by, or endorsed by them.

Automated/selfbot behavior may violate Discord's Terms of Service and/or the rules of the service being automated. You are responsible for how you use this software.

---

## 📌 Project Positioning

Suggested short description:

> **A configurable Python automation toolkit for PokéMeow — hunting, fishing, ball selection, battles, daily tasks, eggs, lootboxes, inventory maintenance, notifications and more.**

Suggested repository title:

> **PokéMeow Automation Tool — Discord Pokémon Bot Toolkit**

---

## 🔎 Suggested GitHub Topics / SEO Keywords

Use these as **GitHub repository Topics** rather than stuffing them into the README:

```text
pokemeow
pokemeow-tool
pokemeow-bot
pokemeow-automation
pokemon
pokemon-bot
discord
discord-bot
discord-automation
pokemon-automation
pokemon-catcher
pokemon-hunting
python
python-bot
automation
termux
discord-selfbot
pokemeow-automation
```

### Recommended primary keywords

If you want to prioritize only a few:

1. `pokemeow`
2. `pokemeow-tool`
3. `pokemeow-automation`
4. `pokemon-automation`
5. `pokemon-bot`
6. `discord-automation`
7. `pokemeow-bot`
8. `python`
9. `termux`
10. `pokemon-catcher`

---

## ⭐ Why this repository?

A single configurable project for users who want to automate repetitive PokéMeow workflows while keeping the automation logic modular and configurable.

If you find the project useful, consider giving it a ⭐ on GitHub.
