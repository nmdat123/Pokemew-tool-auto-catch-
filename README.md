# 🎮 PokéMeow Tool

> 🇬🇧 Discord automation toolkit for PokéMeow — hunting, catching, inventory, balls, eggs, lootboxes, fishing, battles, daily tasks and notifications.  
> 🇻🇳 Bộ công cụ tự động hóa PokéMeow trên Discord — săn bắt Pokémon, quản lý Ball, inventory, trứng, lootbox, câu cá, battle, nhiệm vụ hằng ngày và thông báo.

**Languages / Ngôn ngữ:** [🇬🇧 English](#-english) · [🇻🇳 Tiếng Việt](#-tiếng-việt)

---

# 🇬🇧 English

## 📌 Introduction

**PokéMeow Tool** is a Python-based automation toolkit designed to assist with repetitive tasks in PokéMeow on Discord.

The project focuses on automating and monitoring hunting, catching, inventory resources, balls, eggs, lootboxes, fishing, battles, daily tasks and maintenance workflows according to the configured settings.

> ⚠️ This is an unofficial community project and is not affiliated with or endorsed by PokéMeow, Discord, or their respective owners.

## ✨ Features

### 🎯 Hunting & Catching

- Automatically monitor Pokémon encounters.
- Prioritize Pokémon according to rarity and configured rules.
- Support multiple Poké Ball types.
- Configurable Ball priority.
- Support handling rare Pokémon, Super Rare, Legendary and Shiny according to configuration.
- Track catch rate and rarity streaks.
- Support Daily Hunt targets.
- Support hunt reroll when configured.

### 🎱 Ball Management

Supports multiple ball types, including:

- Poké Ball
- Great Ball
- Ultra Ball
- Master Ball
- Premier Ball
- Net Ball
- Heavy Ball
- Dive Ball
- and other supported Poké Balls available to the source.

Ball selection can be configured according to the project's priority rules.

### 🟢 Repel & GRAzz

- Monitor Repel inventory.
- Support automatic Repel usage.
- Read `uses left` information when available.
- Support automatic GRAzz Berry usage according to configuration.
- Integrate resource checks into maintenance/hunting workflows.

### 🎒 Inventory

- Automatically check inventory.
- Parse inventory pages and item information.
- Monitor Poké Balls and catching resources.
- Monitor Eggs, Incubators, Repels, Honey, GRAzz Berries, Lootboxes and other supported items.
- Stop scanning when the required information has been found, where the corresponding logic is enabled.

### 🥚 Eggs

- Monitor egg status.
- Detect when an egg is ready to hatch.
- Support automatic egg hatching.
- Continue with a new egg cycle according to the configured workflow.

### 📦 Lootboxes

- Monitor lootboxes in inventory.
- Support automatic lootbox-related actions when configured.
- Integrate lootbox checks into maintenance workflows.

### 🎣 Fishing

- Support fishing automation.
- Monitor fishing resources such as PokéLures, Misty's Lure and Sea Flutes.

### ⚔️ Battles

- Support automation for configured battle tasks.
- Configure NPC, battle mode, HP switching and surrender thresholds.
- Support solo battle mode.
- Configure battle targets and limits.

### 🏆 Daily Hunt & Quests

- Check available quests.
- Monitor Daily Hunt targets.
- Process supported quest-related actions.
- Handle daily rewards.
- Run scheduled maintenance tasks.

### 🔄 Pokémon Release

- Support automatic release of duplicate Pokémon according to configuration.
- Check release locks before release actions.
- Preview release actions where supported.

### 🔔 Notifications

Configurable notifications for:

- Custom Pokémon
- Rare Pokémon
- Golden
- Legendary
- Shiny
- Super Rare
- Captcha
- Egg hatch
- Encounters

Discord webhook notifications can be configured.

## ⚙️ Configuration

Main configuration file:

```text
settings.yml
```

Example settings:

```yaml
notify_enabled: true
notify_custom_pokemon: true
notify_captcha: true
notify_egg_hatch: true

lootbox_auto_repel: true
lootbox_auto_grazz: true

egg_auto_hold: true

pin_rare: true

notify_rarities:
  - Golden
  - Legendary
  - Shiny
  - Super Rare
```

> Note: A configuration option only works when the corresponding logic is actually implemented and called by the source.

## 📱 Termux / Android

The project can be run on Android through Termux when Python and the required dependencies are available.

Example:

```bash
pkg update
pkg install python git
git clone <repository-url>
cd <repository-folder>
pip install -r requirements.txt
python main.py
```

The actual startup file may differ depending on the source version.

## 🔐 Security

**Never publish secrets to a public GitHub repository.**

Check for:

- Discord webhook URLs
- Tokens
- Cookies / sessions
- API keys
- Account credentials
- Other authentication information

Use environment variables or example configuration files when possible:

```text
.env
.env.example
settings.example.yml
```

Add secret files to `.gitignore`.

## 📁 Project Structure

The exact structure depends on the source version. A typical organization may look like:

```text
├── main.py
├── settings.yml
├── requirements.txt
├── src/
│   ├── automation/
│   ├── hunting/
│   ├── inventory/
│   ├── maintenance/
│   └── ...
└── README.md
```

## 🚀 Highlights

- ⚡ Multi-task automation
- 🎯 Daily Hunt support
- 🎱 Configurable Ball priority
- 🟢 Repel & GRAzz management
- 🥚 Egg automation
- 📦 Lootbox support
- 🎣 Fishing automation
- ⚔️ Battle automation
- 🎒 Inventory monitoring
- 🔄 Duplicate release automation
- 🔔 Discord notifications
- 📱 Termux / Android support

## 🔎 GitHub SEO Keywords

```text
pokemeow
pokemeow-tool
pokemeow-automation
pokemeow-bot
pokemon
pokemon-bot
pokemon-automation
pokemon-catcher
pokemon-catcher-bot
discord
discord-bot
discord-automation
python
python-bot
termux
android
pokemeow-automation-tool
```

## ⚠️ Disclaimer

This project is provided for personal research, learning and automation purposes.

Users are responsible for complying with Discord and PokéMeow rules and policies.

---

# 🇻🇳 Tiếng Việt

## 📌 Giới thiệu

**PokéMeow Tool** là bộ công cụ tự động hóa viết bằng Python, hỗ trợ giảm các thao tác lặp lại khi sử dụng PokéMeow trên Discord.

Project tập trung vào việc tự động hóa và theo dõi quá trình săn bắt Pokémon, quản lý tài nguyên, Poké Ball, trứng, lootbox, câu cá, battle, nhiệm vụ hằng ngày và các chu kỳ bảo trì theo cấu hình.

> ⚠️ Đây là project cộng đồng không chính thức và không thuộc hoặc được chứng nhận bởi PokéMeow, Discord hay chủ sở hữu tương ứng.

## ✨ Tính năng

### 🎯 Săn & bắt Pokémon

- Tự động theo dõi Pokémon xuất hiện.
- Ưu tiên Pokémon theo độ hiếm và cấu hình.
- Hỗ trợ nhiều loại Poké Ball.
- Có thể cấu hình thứ tự ưu tiên Ball.
- Hỗ trợ xử lý Rare, Super Rare, Legendary và Shiny theo cấu hình.
- Theo dõi catch rate và rarity streak.
- Hỗ trợ mục tiêu Daily Hunt.
- Hỗ trợ reroll hunt khi được cấu hình.

### 🎱 Quản lý Poké Ball

Hỗ trợ nhiều loại Ball, bao gồm:

- Poké Ball
- Great Ball
- Ultra Ball
- Master Ball
- Premier Ball
- Net Ball
- Heavy Ball
- Dive Ball
- và các loại Ball khác được source hỗ trợ.

Thứ tự ưu tiên Ball có thể được cấu hình theo logic của project.

### 🟢 Repel & GRAzz

- Theo dõi số lượng Repel trong inventory.
- Hỗ trợ tự động sử dụng Repel.
- Đọc thông tin `uses left` khi có.
- Hỗ trợ tự động sử dụng GRAzz Berry theo cấu hình.
- Kết hợp kiểm tra tài nguyên vào chu kỳ maintenance/hunt.

### 🎒 Inventory

- Tự động kiểm tra inventory.
- Phân tích các trang inventory và thông tin item.
- Theo dõi Poké Ball và tài nguyên bắt Pokémon.
- Theo dõi Eggs, Incubators, Repels, Honey, GRAzz Berries, Lootboxes và các item được source hỗ trợ.
- Có thể dừng quá trình quét khi đã tìm thấy thông tin cần thiết nếu logic tương ứng được bật.

### 🥚 Trứng

- Theo dõi trạng thái trứng.
- Phát hiện khi trứng sẵn sàng nở.
- Hỗ trợ tự động hatch trứng.
- Tiếp tục chu kỳ với trứng mới theo workflow được cấu hình.

### 📦 Lootbox

- Theo dõi lootbox trong inventory.
- Hỗ trợ các hành động tự động liên quan đến lootbox khi được cấu hình.
- Kết hợp kiểm tra lootbox trong chu kỳ maintenance.

### 🎣 Câu cá

- Hỗ trợ tự động hóa fishing.
- Theo dõi các tài nguyên câu cá như PokéLures, Misty's Lure và Sea Flutes.

### ⚔️ Battle

- Hỗ trợ tự động hóa các tác vụ battle được cấu hình.
- Cấu hình NPC, chế độ battle, ngưỡng HP chuyển Pokémon và HP đầu hàng.
- Hỗ trợ chế độ solo.
- Có thể cấu hình mục tiêu và giới hạn battle.

### 🏆 Daily Hunt & Nhiệm vụ

- Kiểm tra nhiệm vụ.
- Theo dõi Daily Hunt.
- Xử lý các tác vụ nhiệm vụ được source hỗ trợ.
- Nhận daily reward.
- Chạy các tác vụ maintenance theo lịch.

### 🔄 Release Pokémon

- Hỗ trợ tự động release Pokémon trùng lặp theo cấu hình.
- Kiểm tra release lock trước khi release.
- Hỗ trợ preview thao tác release nếu source có hỗ trợ.

### 🔔 Thông báo

Có thể cấu hình thông báo cho:

- Pokémon tùy chỉnh
- Pokémon hiếm
- Golden
- Legendary
- Shiny
- Super Rare
- Captcha
- Egg hatch
- Encounter

Có thể cấu hình thông báo qua Discord webhook.

## ⚙️ Cấu hình

File cấu hình chính:

```text
settings.yml
```

Ví dụ:

```yaml
notify_enabled: true
notify_custom_pokemon: true
notify_captcha: true
notify_egg_hatch: true

lootbox_auto_repel: true
lootbox_auto_grazz: true

egg_auto_hold: true

pin_rare: true

notify_rarities:
  - Golden
  - Legendary
  - Shiny
  - Super Rare
```

> Lưu ý: một tùy chọn trong cấu hình chỉ có tác dụng khi logic tương ứng thực sự được triển khai và gọi trong source.

## 📱 Termux / Android

Project có thể chạy trên Android thông qua Termux nếu Python và các dependency cần thiết đã được cài đặt.

Ví dụ:

```bash
pkg update
pkg install python git
git clone <repository-url>
cd <repository-folder>
pip install -r requirements.txt
python main.py
```

Tên file khởi chạy thực tế có thể khác tùy phiên bản source.

## 🔐 Bảo mật

**Tuyệt đối không public secret lên GitHub.**

Hãy kiểm tra:

- Discord webhook
- Token
- Cookie / session
- API key
- Thông tin đăng nhập
- Các thông tin xác thực khác

Nên sử dụng:

```text
.env
.env.example
settings.example.yml
```

và thêm file chứa secret vào `.gitignore`.

## 📁 Cấu trúc project

Cấu trúc chính xác phụ thuộc phiên bản source. Một cấu trúc tham khảo:

```text
├── main.py
├── settings.yml
├── requirements.txt
├── src/
│   ├── automation/
│   ├── hunting/
│   ├── inventory/
│   ├── maintenance/
│   └── ...
└── README.md
```

## 🚀 Điểm nổi bật

- ⚡ Tự động hóa nhiều tác vụ
- 🎯 Hỗ trợ Daily Hunt
- 🎱 Ưu tiên Ball có thể cấu hình
- 🟢 Quản lý Repel & GRAzz
- 🥚 Tự động xử lý trứng
- 📦 Hỗ trợ Lootbox
- 🎣 Tự động câu cá
- ⚔️ Tự động battle
- 🎒 Theo dõi inventory
- 🔄 Tự động release Pokémon trùng lặp
- 🔔 Thông báo Discord
- 📱 Hỗ trợ Termux / Android

## 🔎 Từ khóa GitHub / SEO

```text
pokemeow
pokemeow-tool
pokemeow-automation
pokemeow-bot
pokemon
pokemon-bot
pokemon-automation
pokemon-catcher
pokemon-catcher-bot
discord
discord-bot
discord-automation
python
python-bot
termux
android
pokemeow-automation-tool
```

## ⚠️ Lưu ý

Project được cung cấp cho mục đích nghiên cứu, học tập và tự động hóa cá nhân.

Người sử dụng tự chịu trách nhiệm tuân thủ các quy định và chính sách của Discord và PokéMeow.

---

## 🏷️ GitHub Repository Info

### Tên repository

```text
pokemeow-tool
```

### Title

```text
PokéMeow Tool — Discord Pokémon Automation Toolkit
```

### Mô tả ngắn

```text
Bộ công cụ tự động hóa PokéMeow bằng Python — săn bắt Pokémon, quản lý Ball, Daily Hunt, Repel, GRAzz, trứng, lootbox, fishing, battle, inventory, release và thông báo Discord.
```

### English Description

```text
Python automation toolkit for PokéMeow — hunting, catching, Ball management, Daily Hunt, Repel, GRAzz, eggs, lootboxes, fishing, battles, inventory, release and Discord notifications.
```

### GitHub Topics

```text
pokemeow
pokemeow-tool
pokemeow-automation
pokemeow-bot
pokemon
pokemon-bot
pokemon-automation
pokemon-catcher
pokemon-catcher-bot
discord
discord-bot
discord-automation
python
python-bot
termux
android
pokemeow-automation-tool
```
