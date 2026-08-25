# PokéMeow Bot v8.2 – Feature Overview

> **English:** This document describes the features currently present in source `bot_ready_v8_2_fixed`, based on the reviewed `modes/`, `helpers/`, `systems/`, `config/`, `settings.yml`, `bot.py`, and accompanying tests.
>
> It is intended to clarify what the bot contains, what can be enabled/disabled, and what depends on configuration. Feature availability may vary by account, server, message format, permissions, and runtime configuration.

## 📌 Overview

The bot uses a **Priority Scheduler + independent modes** architecture. Modes are queued by priority and executed according to configured intervals.

| Mode | Function | Console key | Default |
|---|---|---:|---:|
| Hunting | Pokémon hunting | `h` | On |
| Fishing | Fishing | `f` | On |
| Battle | Automated battles | `b` | On |
| Explore | Map exploration | `e` | Off |
| Swap | Pokémon/material exchange | `w` | Off |
| Release | Duplicate release | `r` | On |
| Checklist | Auxiliary task checks | `c` | On |
| Daily | Daily rewards | `d` | On |
| Event | Event checklist/ticket | `v` | On |
| Auxiliary | Auxiliary information checks | `a` | On |
| Faction | Clan/faction | `g` | Off |
| Research | Research/exchange | `x` | Off |
| Maintenance | Eggs, lootboxes, quests, inventory | `m` | On |

The source also includes catching, Ball selection, Ball purchasing, captcha handling, release, webhooks, statistics, anti-spam/timing and recovery systems.

## 🎯 1. Hunting – `;p`

**Automatic catching:** periodic hunt commands, encounter parsing, rarity detection, configurable Ball selection, fallback Ball handling, and continued hunting after a catch or escape.

**Ball priority:** rarity mappings, held-item mappings, Daily Hunt Ball, Faction Hunt Ball, per-Pokémon mappings, priority Pokémon and fallback handling.

**Current default rarity mapping:** Common → Poké Ball; Uncommon → Great Ball; Rare → Great Ball; Super Rare → Ultra Ball; Legendary → Master Ball; Shiny → Master Ball; Golden → Master Ball.

**Daily Hunt:** target parsing, completion tracking, embed/content support, configurable `;h reroll`, and duplicate-processing protection.

**Faction Hunt:** faction detection, own/other faction Ball rules, rarity whitelist, and optional other-faction catching.

## 🎣 2. Fishing – `;f`

Automatic fishing, water-state parsing, Pokémon detection, rarity/fallback Ball selection, token/result tracking, optional Ball purchasing, and protection against incomplete fish-footer parsing.

Supported water states: `GOLD`, `INTENSE`, `STRONG`, `CALM`, `MODERATE`.

## ⚔️ 3. Battle – `;b`

Heuristic battle automation with battle-state parsing, Pokémon/move selection, switching, forfeit conditions, HP thresholds, NPC battles, single-NPC mode, optional league progression, and configurable NPC ID/max.

Example:

```yaml
battle_mode: solo
battle_npc_id: 1
battle_npc_max: 78
battle_forfeit_hp: 0.18
battle_switch_hp: 0.35
```

This is a heuristic system, not a complete damage-calculation engine.

## 🗺️ 4. Explore – `;exp` / `;explore`

Map movement, X/Y tracking, snake/zigzag patterns, direction selection from available buttons, multiple maps, step limits, encounter handling, Ball fallback, and auto-restock during exploration.

Example configurable maps include `gm1`, `gm2`, `fire_map_1`, `fire_map_2`, `water_map_1`, and `water_map_three`.

## 🔄 5. Swap – `;swap`

Configurable Pokémon/material exchange, material lists, minimum token thresholds, and mode-level enable/disable.

## 🗑️ 6. Release – `;r d`

Duplicate release automation, preview UI support, duplicate-count parsing, release-lock unlocking, result checking, skip logic when no valid duplicates exist, and locked-release handling.

## 🎁 7. Lootbox – `;lb all`

Inventory lootbox counting, automatic opening when conditions are met, parse-failure handling, and `min_lootbox` protection.

Configured maintenance actions include:

```yaml
lootbox_auto_repel: true
lootbox_auto_grazz: true
```

Direct commands:

```text
;repel use
;grazz all
```

The source distinguishes inventory markers such as `[N uses left]` from plain item quantities to avoid unnecessary repeated use commands.

## 🥚 8. Egg System

Egg-state checks, multiple `;inv` formats, ready-to-hatch detection, realtime ready-to-hatch handling, configurable `egg_auto_hold`, hatch-result tracking, and optional special hatch notifications.

Commands used:

```text
;egg hatch
;egg hold
```

## 📋 9. Daily / Quest / Checklist

**Daily:** daily checks, daily rewards, reset tracking.

**Quest:** quest list parsing, matching, remaining scroll parsing, reroll, and keyword whitelist.

**Checklist:** weighted command selection for auxiliary tasks, including `;daily`, `;q`, `;cb`, `;vote`, `;egg`, `;buddy`, and `;e cl`. The checklist does not call `;h` again to avoid duplicate Daily Hunt/spawn checks.

## 🎪 10. Event

Event checklist/status checks, optional event-ticket purchasing, and configurable purchase command such as `;shop buy ticket`.

## 🏴 11. Faction / Clan

Clan stats, faction checks, optional auto-donation, configurable donation coin amount, and separate Faction Hunt rarity/Ball rules.

## 🔬 12. Research

Research checks, valuable-item parsing, optional relic/fossil exchange, configurable upgrades, and item-to-PC exchange thresholds.

Configured item groups include Nugget/Big Nugget, Pearl/Big Pearl, Star Piece, Comet Shard, and selected relic/fossil groups.

## 🛒 13. Shop & Auto Buy Ball

Thresholds, min/max purchase quantities, max price, Ball type, budget and purchase delay can be configured.

Supported shop Ball configuration includes Poké Ball, Great Ball, Ultra Ball, Master Ball, Premier Ball, Dusk Ball and Beast Ball.

The source checks inventory/Ball footer context before purchasing and skips Ball types that are not actually present in the current context to reduce false positives.

## 📦 14. Inventory Parser & Maintenance

Maintenance is a central subsystem covering inventory, lootboxes, eggs, Repel, GRAzz Berries, quests, Daily Hunt and other maintenance tasks.

`helpers/inventory_parse.py` contains an inventory parser for multiple `;inv` formats, including Balls, Eggs, Repels, Super/Max Repels, GRAzz Berries, Honey, Lootboxes and other items.

## 📣 15. Rare Handler / Notification

Default notification rarities:

```yaml
notify_rarities:
  - Golden
  - Legendary
  - Shiny
  - Super Rare
```

Supports rare pinning, webhooks, optional encounter forwarding, custom Pokémon notifications, and Pokémon information lookup only when a specific Pokémon name is available.

` ;m view` is not generated as a bare command. When eligible, the source creates:

```text
;m view <pokemon_name>
```

## 🤖 16. Captcha System

Captcha submission to a solver, retries, attempt tracking, timeout handling, download/HTTP error handling, captcha notifications, and optional queue pausing while captcha is processed.

Captcha URL is configured through settings/environment.

## 🧠 17. Priority Scheduler

Current priority order:

```text
10  Hunting
15  Fishing
25  Battle
35  Explore
45  Swap
55  Release
60  Checklist
65  Daily
68  Event
70  Auxiliary
72  Faction
75  Research
80  Maintenance
```

Lower numbers have higher priority.

The scheduler supports per-mode intervals, pause/resume, shutdown checks, and command coordination.

## 🛡️ 18. Anti-band / Timing / Recovery

The source includes state/error handling for rate limits, maintenance, temporary/permanent bans, captcha, command overlap, retry/recovery, shutdown/finalization, and idle revive.

Randomized min/max timing is configurable for click, hunt, fishing, shop, captcha, auxiliary and checklist operations.

These are timing/recovery mechanisms, not a guarantee against platform restrictions.

## 📊 19. Statistics & Logging

Session statistics/logging cover Pokémon caught, rarity, battle results, fishing, egg hatches, captcha, explore steps, coins/rewards, command execution and session uptime.

Logs distinguish encounter, caught, escaped, error, maintenance, captcha, vote and rare/shiny/golden/mega states.

## 🔔 20. Webhook & Notifications

Configurable webhook events include rare Pokémon, captcha, daily encounter limits, session end, custom Pokémon, egg hatch and encounter forwarding.

## 🧰 21. Auxiliary System

Weighted/random auxiliary checks include:

` ;cb`, `;q`, `;coin`, `;wb`, `;team`, `;moves`, `;box`, `;clan stats`, `;i`, `;e cl`, `;buddy`, `;stats`, `;egg`, `;vote`.

Inventory/status browsing is handled separately to reduce Maintenance contention.

## ⚙️ 22. Configuration

Main settings groups include Hunting, Shop, Battle, Explore, Maintenance and Notifications.

## 🧪 23. Tests

The source includes tests for Ball selection, strict rarity Ball mapping, inventory maintenance, lootbox commands, release with no duplicates, and V3 systems.

## ⌨️ 24. Console Hotkeys

```text
h → Hunting
f → Fishing
b → Battle
e → Explore
w → Swap
r → Release
c → Checklist
d → Daily
v → Event
a → Auxiliary
g → Faction
x → Research
m → Maintenance
s → Session statistics
p → Pause/resume
Ctrl+C → Stop
```

## 🔎 25. Source Capability Summary

**Available:** Hunting, Fishing, multi-level Ball selection, Daily Hunt, Faction Hunt, Battle, Explore, Swap, duplicate release, Daily, Quest, Checklist, Event, Research, Shop/auto-buy, Egg management, Lootbox, Repel/GRAzz maintenance logic, inventory parsing, captcha service, Priority Scheduler, logging/statistics, webhooks/notifications, recovery/rate-limit/maintenance handling.

**Optional/config-dependent:** Explore, Swap, Faction, Research, auto-donate, event-ticket purchase, auto-hold egg, auto Repel/auto GRAzz, webhook/forwarding, desktop notifications.

## ⚠️ Important Notes

This overview is based on the actual v8.2 source rather than an old README. Some features depend on `settings.yml`, current PokéMeow message/embed formats, Discord permissions, captcha service, actual inventory/Ball counts, and server/command state.

---

# 🇻🇳 Tiếng Việt

> Tài liệu này mô tả **những chức năng hiện có trong source `bot_ready_v8_2_fixed`** sau khi rà soát các module `modes/`, `helpers/`, `systems/`, `config/`, `settings.yml`, `bot.py` và các test đi kèm.
>
> Mục tiêu của tài liệu là làm rõ **bot đang có gì**, **chức năng nào bật/tắt được**, và **chức năng nào chỉ là tùy chọn cấu hình**. Không coi các mục này là cam kết rằng mọi tài khoản/server đều hỗ trợ tất cả tính năng.

---

## 📌 Tổng quan

Bot được tổ chức theo mô hình **Priority Scheduler + nhiều mode độc lập**. Các mode được xếp hàng theo độ ưu tiên và chạy theo khoảng thời gian cấu hình được.

### Các mode chính trong source

| Mode | Chức năng | Phím console | Mặc định |
|---|---|---:|---:|
| Hunting | Săn Pokémon | `h` | Bật |
| Fishing | Câu cá | `f` | Bật |
| Battle | Tự động chiến đấu | `b` | Bật |
| Explore | Khám phá bản đồ | `e` | Tắt |
| Swap | Đổi Pokémon/material | `w` | Tắt |
| Release | Thả Pokémon trùng | `r` | Bật |
| Checklist | Kiểm tra các tác vụ phụ | `c` | Bật |
| Daily | Daily reward | `d` | Bật |
| Event | Event checklist/ticket | `v` | Bật |
| Auxiliary | Kiểm tra thông tin phụ | `a` | Bật |
| Faction | Clan/faction | `g` | Tắt |
| Research | Research/exchange | `x` | Tắt |
| Maintenance | Trứng, lootbox, quest, inventory | `m` | Bật |

Ngoài các mode trên, bot còn có hệ thống bắt Pokémon, chọn Ball, mua Ball, captcha, release, webhook, thống kê, anti-spam và recovery.

---

# 🎯 1. Hunting – `;p`

## Bắt Pokémon tự động

- Tự gửi lệnh hunt theo chu kỳ.
- Đọc thông tin Pokémon xuất hiện từ message/embed.
- Nhận diện rarity và một số trạng thái đặc biệt.
- Tự chọn Ball theo cấu hình.
- Có fallback khi Ball ưu tiên không còn.
- Sau khi bắt hoặc Pokémon chạy mất, bot tiếp tục chu kỳ.

## 🎯 Hệ thống ưu tiên Ball

Source hiện có nhiều tầng cấu hình:

- Ball theo rarity.
- Ball riêng cho Pokémon có held item.
- Ball riêng cho một số held item đặc biệt.
- Ball cho Daily Hunt.
- Ball cho Faction Hunt.
- Ball riêng cho từng Pokémon.
- Priority Pokémon.
- Fallback Ball khi Ball ưu tiên không khả dụng.

### Rarity mapping hiện tại trong `settings.yml`

| Rarity | Ball mặc định |
|---|---|
| Common | Poké Ball |
| Uncommon | Great Ball |
| Rare | Great Ball |
| Super Rare | Ultra Ball |
| Legendary | Master Ball |
| Shiny | Master Ball |
| Golden | Master Ball |

> Mapping có thể được thay đổi trong `settings.yml`. Các cấu hình Pokémon cụ thể có thể override mapping rarity.

## 🏹 Daily Hunt

- Đọc target Daily Hunt từ message của PokéMeow.
- Theo dõi trạng thái đã hoàn thành/chưa hoàn thành.
- Có hỗ trợ message dạng embed và content.
- Có `;h reroll` theo cấu hình khi cần.
- Có cơ chế chống việc cùng một Daily Hunt bị xử lý hai lần.

## 🛡️ Faction Hunt

Có hệ thống riêng cho Faction Hunt:

- Nhận diện faction.
- Cấu hình Ball cho faction của mình.
- Cấu hình Ball cho faction khác.
- Whitelist rarity.
- Có thể bật/tắt bắt faction khác.

---

# 🎣 2. Fishing – `;f`

- Tự động câu cá.
- Phân tích trạng thái nước.
- Nhận diện Pokémon từ kết quả câu.
- Chọn Ball theo rarity và fallback.
- Theo dõi token/kết quả câu.
- Có auto-buy Ball khi cấu hình cho phép.
- Có xử lý trường hợp footer của lệnh fish không hiển thị đầy đủ các loại Ball để tránh mua nhầm.

### Water state được hỗ trợ

- GOLD
- INTENSE
- STRONG
- CALM
- MODERATE

---

# ⚔️ 3. Battle – `;b`

Battle mode có AI chiến đấu theo heuristic.

### Chức năng

- Đọc trạng thái trận đấu.
- Chọn Pokémon.
- Chọn move.
- Chuyển Pokémon khi cần.
- Có điều kiện forfeit.
- Có ngưỡng HP để switch.
- Hỗ trợ battle NPC.
- Hỗ trợ chế độ single NPC.
- Có tùy chọn league progression.
- Có NPC ID và NPC max cấu hình được.

### Cấu hình hiện tại

```yaml
battle_mode: solo
battle_npc_id: 1
battle_npc_max: 78
battle_forfeit_hp: 0.18
battle_switch_hp: 0.35
```

> Đây là AI/heuristic của source hiện tại, không nên mô tả thành hệ thống tính damage hoàn chỉnh như một engine battle đầy đủ.

---

# 🗺️ 4. Explore – `;exp` / `;explore`

- Tự di chuyển trên bản đồ.
- Theo dõi vị trí X/Y.
- Di chuyển theo pattern snake/zigzag.
- Tự chọn hướng dựa trên button hiện có.
- Hỗ trợ nhiều map.
- Có giới hạn số bước.
- Có xử lý encounter trong quá trình explore.
- Có Ball config riêng/fallback.
- Có auto-restock khi hết Ball giữa quá trình explore.

### Map có thể cấu hình

Ví dụ trong source:

- `gm1`
- `gm2`
- `fire_map_1`
- `fire_map_2`
- `water_map_1`
- `water_map_three`

---

# 🔄 5. Swap – `;swap`

- Tự đổi các Pokémon/material được cấu hình.
- Có danh sách material cần swap.
- Có ngưỡng token tối thiểu.
- Chỉ chạy khi mode Swap được bật.

---

# 🗑️ 6. Release – `;r d`

Hệ thống release duplicate Pokémon.

### Chức năng

- Gửi lệnh duplicate release.
- Hỗ trợ UI preview mới.
- Đọc số Pokémon cần release.
- Hỗ trợ unlock release lock trước khi xử lý.
- Kiểm tra kết quả release.
- Có cơ chế bỏ qua khi không có duplicate Pokémon hợp lệ.
- Có xử lý khi release bị khóa.

---

# 🎁 7. Lootbox – `;lb all`

- Kiểm tra số lượng lootbox từ inventory.
- Nếu đủ điều kiện, tự mở lootbox.
- Có xử lý trường hợp không parse được lootbox.
- Có giới hạn `min_lootbox` để tránh mở khi số lượng quá thấp.

### Auto Repel / Auto Grazz

Source có cấu hình:

```yaml
lootbox_auto_repel: true
lootbox_auto_grazz: true
```

Maintenance cũng có logic xử lý trực tiếp:

- Repel: `;repel use`
- Grazz: `;grazz all`

Bot phân biệt trường hợp inventory có marker `[N uses left]` với trường hợp chỉ có số lượng item để tránh gửi lệnh sử dụng lặp lại không cần thiết.

---

# 🥚 8. Egg System

- Kiểm tra trạng thái trứng.
- Parse nhiều format của `;inv`.
- Nhận diện trạng thái ready-to-hatch.
- Có handler realtime cho thông báo:
  - Pokémon egg đã sẵn sàng nở.
- Khi nhận đúng thông báo ready-to-hatch, bot có thể xử lý hatch ngay.
- Có `egg_auto_hold` để cấu hình giữ trứng.
- Có theo dõi hatch result.
- Có notification cho hatch đặc biệt khi được bật.

### Lệnh được source sử dụng

```text
;egg hatch
;egg hold
```

---

# 📋 9. Daily / Quest / Checklist

## Daily

- Tự kiểm tra Daily.
- Nhận daily reward.
- Theo dõi thời gian reset.

## Quest

- Đọc danh sách quest.
- Kiểm tra quest phù hợp.
- Parse số scroll còn lại.
- Có reroll quest.
- Có keyword whitelist cho reroll.

## Checklist

Checklist có weighted command selection để kiểm tra các tác vụ phụ theo tần suất khác nhau.

Các command hiện được dùng trong checklist gồm các nhóm như:

- `;daily`
- `;q`
- `;cb`
- `;vote`
- `;egg`
- `;buddy`
- `;e cl`

` ;h ` không được checklist gọi lại để tránh tạo duplicate Daily Hunt/spawn check.

---

# 🎪 10. Event

- Kiểm tra Event checklist.
- Đọc trạng thái event.
- Có tùy chọn mua event ticket.
- Command mua ticket có thể cấu hình.

Ví dụ mặc định:

```text
;shop buy ticket
```

---

# 🏴 11. Faction / Clan

- Kiểm tra clan stats.
- Kiểm tra faction.
- Có tùy chọn auto donate.
- Có cấu hình số coin donate.
- Faction Hunt có whitelist riêng về rarity/Ball.

---

# 🔬 12. Research

Research mode hỗ trợ:

- Kiểm tra Research.
- Parse số lượng vật phẩm có giá trị.
- Tự exchange relic nếu bật.
- Tự exchange fossil nếu bật.
- Nâng cấp sang loại lớn hơn khi cấu hình cho phép.
- Exchange vật phẩm sang PC theo ngưỡng.

Các nhóm vật phẩm được cấu hình gồm:

- Nugget / Big Nugget
- Pearl / Big Pearl
- Star Piece
- Comet Shard
- Một số relic/fossil tùy cấu hình.

---

# 🛒 13. Shop & Auto Buy Ball

Shop system không chỉ mua khi Ball bằng 0.

### Có thể cấu hình

- Threshold.
- Số lượng mua min/max.
- Giá tối đa.
- Loại Ball.
- Budget.
- Delay giữa các lần mua.

### Ball hỗ trợ trong shop config

- Poké Ball
- Great Ball
- Ultra Ball
- Master Ball
- Premier Ball
- Dusk Ball
- Beast Ball

Bot có kiểm tra inventory/ball footer trước khi mua và bỏ qua loại Ball không thực sự xuất hiện trong context hiện tại để hạn chế false-positive.

---

# 📦 14. Inventory Parser & Maintenance

Maintenance là một trong các hệ thống trung tâm của source.

Nó có thể kiểm tra và xử lý:

- Inventory.
- Lootbox.
- Eggs.
- Repel.
- Grazz Berries.
- Quest.
- Daily Hunt.
- Các tác vụ maintenance khác.

### Inventory parser

Có parser riêng trong `helpers/inventory_parse.py` để xử lý nhiều format của `;inv`.

Source có khả năng parse các nhóm item như:

- Balls
- Eggs
- Repels
- Super/Max Repels
- Grazz Berries
- Honey
- Lootboxes
- Các vật phẩm khác.

---

# 📣 15. Rare Handler / Notification

Rare handler có thể xử lý các Pokémon đáng chú ý.

### Rarity notification mặc định

```yaml
notify_rarities:
  - Golden
  - Legendary
  - Shiny
  - Super Rare
```

### Có thể

- Pin rare.
- Gửi webhook.
- Forward encounter nếu bật.
- Thông báo Pokémon custom.
- Chỉ xem thông tin Pokémon khi có **tên Pokémon cụ thể**.

### `;m view`

Source **không chủ động gửi bare `;m view`**.

Khi đủ điều kiện, command được tạo theo dạng:

```text
;m view <pokemon_name>
```

Điều này tránh gửi command thiếu tên Pokémon.

---

# 🤖 16. Captcha System

Source có captcha service riêng.

### Chức năng

- Gửi captcha đến solver.
- Retry khi solve thất bại.
- Theo dõi attempt.
- Có timeout.
- Có xử lý lỗi download/HTTP.
- Có thông báo captcha.
- Có thể pause queue trong thời gian captcha được xử lý.

Captcha URL được cấu hình qua settings/environment.

---

# 🧠 17. Priority Scheduler

Toàn bộ mode không chạy hoàn toàn độc lập mà đi qua scheduler.

### Ưu tiên hiện tại

```text
10  Hunting
15  Fishing
25  Battle
35  Explore
45  Swap
55  Release
60  Checklist
65  Daily
68  Event
70  Auxiliary
72  Faction
75  Research
80  Maintenance
```

Số càng thấp = ưu tiên càng cao.

Scheduler hỗ trợ:

- Interval theo từng mode.
- Pause/resume mode.
- Kiểm tra shutdown.
- Không để các mode chính tranh chấp command một cách tùy tiện.

---

# 🛡️ 18. Anti-band / Timing / Recovery

Source có lớp xử lý trạng thái và lỗi nhằm giúp session không bị văng ngay khi gặp tình huống bất thường.

### Có xử lý

- Rate limit.
- Maintenance.
- Temporary ban.
- Permanent ban.
- Captcha.
- Command overlap.
- Retry/recovery.
- Shutdown/finalize session.
- Idle revive.

### Randomized timing

Nhiều thao tác có min/max delay trong settings, ví dụ:

- Click delay.
- Hunt interval.
- Fish interval.
- Shop delay.
- Captcha delay.
- Auxiliary/checklist interval.

> Các cơ chế này được mô tả ở đây như **hệ thống timing/recovery của phần mềm**, không phải cam kết tránh mọi hình thức hạn chế của nền tảng.

---

# 📊 19. Statistics & Logging

Bot có session statistics và logger riêng.

Có thể theo dõi các nhóm dữ liệu như:

- Pokémon bắt được.
- Rarity.
- Kết quả battle.
- Fishing.
- Egg hatch.
- Captcha.
- Explore steps.
- Coins/reward.
- Command execution.
- Session uptime.

Log cũng phân biệt nhiều trạng thái:

- Encounter.
- Caught.
- Escaped.
- Error.
- Maintenance.
- Captcha.
- Vote.
- Rare/Shiny/Golden/Mega.

---

# 🔔 20. Webhook & Notifications

Có hệ thống webhook riêng cho các sự kiện quan trọng.

Có thể cấu hình:

- Rare Pokémon.
- Captcha.
- Daily encounter limit.
- Session ended.
- Custom Pokémon.
- Egg hatch.
- Encounter forwarding.

Các notification có thể bật/tắt trong settings.

---

# 🧰 21. Auxiliary System

Auxiliary mode thực hiện các kiểm tra phụ theo weighted/random schedule.

Các nhóm kiểm tra hiện có trong source:

- Catchbot info `;cb`
- Quest `;q`
- Coin `;coin`
- World Boss `;wb`
- Team `;team`
- Moves `;moves`
- Box `;box`
- Clan stats `;clan stats`
- Item `;i`
- Event checklist `;e cl`
- Buddy `;buddy`
- Stats `;stats`
- Egg `;egg`
- Vote `;vote`

Có thêm inventory/status browsing được xử lý riêng để tránh tranh chấp với Maintenance.

---

# ⚙️ 22. Configuration

Source sử dụng `settings.yml` để điều chỉnh hành vi.

Một số nhóm cấu hình chính:

### Hunting

- Ball theo rarity.
- Ball theo held item.
- Daily Hunt Ball.
- Faction Ball.
- Priority Pokémon.
- Custom Pokémon.

### Shop

- Budget.
- Ball threshold.
- Purchase amount.
- Max price.
- Shop delay.

### Battle

- NPC.
- Battle mode.
- Switch HP.
- Forfeit HP.

### Explore

- Map list.
- Max steps.

### Maintenance

- Egg auto hold.
- Lootbox auto repel.
- Lootbox auto grazz.
- Idle revive.

### Notification

- Rare rarity list.
- Custom Pokémon.
- Captcha.
- Egg hatch.
- Webhook/forwarding.

---

# 🧪 23. Tests đi kèm source

Source hiện có test cho các phần quan trọng như:

- Ball selection.
- Strict rarity Ball.
- Inventory maintenance.
- Lootbox commands.
- Release khi inventory không có duplicate.
- Các hệ thống v3.

Các test này giúp kiểm tra những phần logic nhạy cảm trước khi chạy source.

---

# ⌨️ 24. Console Hotkeys

Trong lúc bot chạy:

```text
h  → bật/tắt Hunting
f  → bật/tắt Fishing
b  → bật/tắt Battle
e  → bật/tắt Explore
w  → bật/tắt Swap
r  → bật/tắt Release
c  → bật/tắt Checklist
d  → bật/tắt Daily
v  → bật/tắt Event
a  → bật/tắt Auxiliary
g  → bật/tắt Faction
x  → bật/tắt Research
m  → bật/tắt Maintenance
s  → xem thống kê session
p  → tạm dừng / tiếp tục
Ctrl+C → dừng bot
```

---

# 🔎 25. Tóm tắt khả năng của source

## Có sẵn

- ✅ Hunting
- ✅ Fishing
- ✅ Ball selection theo nhiều tầng
- ✅ Daily Hunt
- ✅ Faction Hunt
- ✅ Battle
- ✅ Explore
- ✅ Swap
- ✅ Release duplicate
- ✅ Daily
- ✅ Quest
- ✅ Checklist
- ✅ Event
- ✅ Research
- ✅ Shop / auto-buy
- ✅ Egg management
- ✅ Lootbox
- ✅ Repel / Grazz maintenance logic
- ✅ Inventory parsing
- ✅ Captcha service
- ✅ Priority Scheduler
- ✅ Logging / statistics
- ✅ Webhook / notification
- ✅ Recovery / rate-limit / maintenance handling

## Tùy chọn / phụ thuộc cấu hình

- ⚙️ Explore
- ⚙️ Swap
- ⚙️ Faction
- ⚙️ Research
- ⚙️ Auto donate
- ⚙️ Event ticket purchase
- ⚙️ Auto hold egg
- ⚙️ Auto repel / auto grazz
- ⚙️ Webhook / forwarding
- ⚙️ Desktop notification

---

# ⚠️ Ghi chú quan trọng

Tài liệu này được viết theo **source thực tế của bản v8.2**, không lấy nguyên danh sách tính năng từ một README cũ rồi coi tất cả là đã hoạt động.

Một số tính năng có thể phụ thuộc:

1. Cấu hình trong `settings.yml`.
2. Format message/embed hiện tại của PokéMeow.
3. Quyền truy cập Discord/channel.
4. Captcha service.
5. Số lượng item/Ball thực tế trong inventory.
6. Trạng thái server hoặc command của PokéMeow.

Vì vậy nên xem đây là **Feature Overview của source**, còn trạng thái vận hành thực tế cần được kiểm tra bằng test/runtime trên môi trường sử dụng.

---

## 📦 Source được rà soát

`bot_ready_v8_2_fixed.zip`

Các khu vực chính đã đối chiếu:

- `bot.py`
- `main.py`
- `modes/`
- `helpers/`
- `systems/`
- `config/`
- `settings.py`
- `settings.yml`
- `tests/`


---

## 🔎 GitHub SEO / Repository Keywords

### Repository name

```text
pokemeow-tool
```

### Title

```text
PokéMeow Bot v8.2 – Automation Tool & Feature Overview
```

### Mô tả GitHub – Tiếng Việt

```text
Bot PokéMeow v8.2 tự động hóa bằng Python: hunting, fishing, battle, explore, Daily Hunt, Faction Hunt, Ball selection, auto-buy, eggs, lootbox, inventory, release, captcha, scheduler, recovery và webhook.
```

### GitHub Description – English

```text
PokéMeow v8.2 Python automation tool featuring hunting, fishing, battle, explore, Daily Hunt, Faction Hunt, Ball selection, auto-buy, eggs, lootboxes, inventory, release, captcha, scheduler, recovery and webhooks.
```

### GitHub Topics

```text
pokemeow
pokemeow-tool
pokemeow-bot
pokemeow-automation
pokemeow-v8
pokemon
pokemon-bot
pokemon-automation
pokemon-catcher
pokemon-catcher-bot
discord
discord-bot
discord-automation
python
python-automation
termux
android
daily-hunt
pokemon-hunting
pokemon-fishing
pokemon-battle
pokemon-lootbox
pokemon-eggs
inventory-manager
automation-tool
```

### Từ khóa ưu tiên

- `PokéMeow Bot`
- `PokéMeow Tool`
- `PokéMeow Automation`
- `PokéMeow v8.2`
- `PokéMeow Python`
- `PokéMeow Discord Bot`
- `Pokémon Automation`
- `Pokémon Catcher`
- `PokéMeow Hunting`
- `PokéMeow Daily Hunt`
- `PokéMeow Ball Selection`
- `PokéMeow Auto Catch`
- `PokéMeow Fishing`
- `PokéMeow Battle`
- `PokéMeow Lootbox`
- `PokéMeow Egg`
- `PokéMeow Inventory`
- `PokéMeow Termux`
