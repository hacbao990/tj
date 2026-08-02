# THIÊN CỔ – PHASE 2: TECHNICAL DESIGN DOCUMENT
**Version 1.0 | Godot 4.x | GDScript**  
**Tên game:** Thiên Cổ: Vạn Đạo Trùng Sinh  
**Engine:** Godot 4.x (GDScript)  
**Nền tảng:** Windows, Android, Linux  

---

## MỤC LỤC

1. [Tổng quan Kiến trúc](#1-tổng-quan-kiến-trúc)
2. [Folder Structure](#2-folder-structure)
3. [Core Systems & Managers](#3-core-systems--managers)
4. [Data Layer & Database Design](#4-data-layer--database-design)
5. [Save System](#5-save-system)
6. [Event System](#6-event-system)
7. [Design Patterns chính](#7-design-patterns-chính)
8. [Scene Architecture](#8-scene-architecture)
9. [Performance & Optimization Foundations](#9-performance--optimization-foundations)
10. [Localization & Mod Support (Foundation)](#10-localization--mod-support-foundation)
11. [Roadmap kỹ thuật ngắn hạn](#11-roadmap-kỹ-thuật-ngắn-hạn)

---

## 1. Tổng quan Kiến trúc

### 1.1 Nguyên tắc thiết kế
- **Clean Architecture**: Tách biệt rõ Presentation → Application → Domain → Infrastructure.
- **SOLID**: Đặc biệt Single Responsibility và Dependency Inversion.
- **Component-Based**: Ưu tiên Composition over Inheritance (Godot Node + Composition).
- **Event-Driven**: Giao tiếp giữa hệ thống qua Event Bus, giảm coupling.
- **Data-Driven**: Hầu hết nội dung (Cổ Trùng, Item, Skill, Quest, NPC…) được định nghĩa bằng Resource / JSON / SQLite, không hard-code.
- **Mod-Friendly**: Cấu trúc hỗ trợ tải Resource từ thư mục mods sau này.

### 1.2 Tầng kiến trúc

```
┌─────────────────────────────────────────────────┐
│                  Presentation                    │
│  (UI Scenes, HUD, Menus, Dialogue UI…)           │
└──────────────────────┬──────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────┐
│                  Application                     │
│  (Game Managers, Controllers, State Machines)    │
└──────────────────────┬──────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────┐
│                    Domain                        │
│  (Player, Gu, Cultivation, Combat Logic, Quest)  │
└──────────────────────┬──────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────┐
│               Infrastructure                     │
│  (Save/Load, Database, File IO, Networking…)     │
└─────────────────────────────────────────────────┘
```

### 1.3 Autoload (Singleton) chính
| Tên Autoload          | Trách nhiệm chính                              |
|-----------------------|------------------------------------------------|
| GameManager           | Vòng đời game, pause, time scale, global state |
| EventBus              | Hệ thống sự kiện toàn cục                      |
| SaveManager           | Save / Load / Auto-save / Cloud foundation     |
| DataManager           | Load & cache Resource, Database access         |
| AudioManager          | SFX, BGM, volume control                       |
| SceneManager          | Chuyển scene, loading screen, transition       |
| InputManager          | Input mapping, rebind support                  |
| LocalizationManager   | Đa ngôn ngữ                                    |

---

## 2. Folder Structure

```
res://
├── addons/                          # Plugin bên thứ 3 (nếu có)
├── assets/
│   ├── audio/
│   │   ├── bgm/
│   │   ├── sfx/
│   │   └── voice/
│   ├── fonts/
│   ├── shaders/
│   ├── sprites/
│   │   ├── characters/
│   │   ├── gu/
│   │   ├── items/
│   │   ├── tilesets/
│   │   ├── ui/
│   │   └── effects/
│   └── tilesets/
├── data/                            # Data-driven content
│   ├── gu/                          # Cổ Trùng definitions
│   ├── items/
│   ├── skills/
│   ├── quests/
│   ├── npcs/
│   ├── factions/
│   ├── maps/
│   └── localization/
├── database/                        # SQLite schema + seed (nếu dùng)
├── resources/                       # .tres / .res custom resources
│   ├── gu/
│   ├── items/
│   ├── player/
│   └── ...
├── scenes/
│   ├── main/
│   ├── ui/
│   │   ├── hud/
│   │   ├── menus/
│   │   ├── inventory/
│   │   ├── dialogue/
│   │   └── cultivation/
│   ├── world/
│   │   ├── maps/
│   │   ├── dungeons/
│   │   └── interiors/
│   ├── entities/
│   │   ├── player/
│   │   ├── npcs/
│   │   ├── enemies/
│   │   └── gu/
│   └── effects/
├── scripts/
│   ├── autoload/
│   ├── core/
│   │   ├── architecture/
│   │   ├── events/
│   │   ├── save/
│   │   └── utils/
│   ├── systems/
│   │   ├── combat/
│   │   ├── cultivation/
│   │   ├── inventory/
│   │   ├── quest/
│   │   ├── economy/
│   │   ├── ai/
│   │   └── world/
│   ├── entities/
│   │   ├── player/
│   │   ├── gu/
│   │   ├── npc/
│   │   └── enemy/
│   ├── ui/
│   └── data/
├── saves/                           # Runtime save folder (user://)
└── tests/                           # Unit / Integration tests (GUT hoặc custom)
```

---

## 3. Core Systems & Managers

### 3.1 GameManager
- Quản lý trạng thái toàn cục: Playing, Paused, Loading, Cutscene, Combat…
- Time scale, day/night cycle foundation.
- Global references (Player, CurrentMap…).

### 3.2 SceneManager
- Asynchronous scene loading với loading screen.
- Transition effects (fade, wipe…).
- Keep-alive cho persistent nodes (UI, Managers).

### 3.3 DataManager
- Load Resource từ `res://data/` và `res://resources/`.
- Cache Resource theo ID.
- Hỗ trợ hot-reload trong editor (dev mode).
- Interface thống nhất để lấy GuData, ItemData, SkillData, NpcData…

### 3.4 Các System chính (Composition)
Mỗi system là một Node hoặc Autoload phụ trách một domain:

| System              | Trách nhiệm |
|---------------------|-------------|
| CultivationSystem   | Không Khiếu, Chân Nguyên, Tư chất, Thăng Tiên, Nhân Khí |
| GuSystem            | Thu phục, nuôi, luyện, tiến hóa, triệu hồi Cổ Trùng |
| CombatSystem        | Realtime combat, combo, buff/debuff, hitbox |
| InventorySystem     | Túi, kho, trang bị, stack |
| QuestSystem         | Main / Side / Hidden quest, tracking |
| EconomySystem       | Tiền tệ, chợ, đấu giá, thuế |
| WorldSystem         | Thời tiết, linh khí, sự kiện thế giới, simulation |
| RelationshipSystem  | Quan hệ NPC, danh vọng, gia đình |
| AISystem            | Behavior Tree cho NPC & Boss |

---

## 4. Data Layer & Database Design

### 4.1 Chiến lược dữ liệu
Godot 4 ưu tiên **Resource (.tres)** cho data-driven.  
SQLite chỉ dùng khi cần query phức tạp, quan hệ nhiều-nhiều, hoặc save runtime lớn.

**Khuyến nghị Phase 2:**
- Định nghĩa tĩnh (Cổ Trùng, Skill, Item, Quest template…) → Custom Resource
- Runtime dynamic (quan hệ NPC, inventory player, quest progress, world state…) → Dictionary / JSON trong Save + optional SQLite

### 4.2 Custom Resource chính

```gdscript
# Ví dụ cấu trúc (không viết full code ở Phase này)
class_name GuData extends Resource
@export var id: StringName
@export var name: String
@export var rank: GuRank          # Phàm / Tiên
@export var dao: DaoType          # Lưu Phái / Đại Đạo
@export var attributes: Dictionary
@export var energy_cost: float
@export var cooldown: float
@export var evolution_paths: Array[StringName]
@export var skills: Array[SkillData]
@export var icon: Texture2D
@export var animation_data: Resource
```

Tương tự cho:
- `ItemData`
- `SkillData`
- `QuestData`
- `NpcData`
- `FactionData`
- `MapData`
- `CultivationRealmData`

### 4.3 Database Schema (SQLite – Foundation)

Nếu dùng SQLite (đặc biệt cho quan hệ phức tạp và save):

**Bảng chính đề xuất:**

| Bảng                | Mục đích chính |
|---------------------|----------------|
| players             | Dữ liệu nhân vật chính |
| player_stats        | Thuộc tính, tư chất, nhân khí |
| player_inventory    | Túi đồ |
| player_gu           | Cổ Trùng đang sở hữu |
| player_cultivation  | Cảnh giới, Không Khiếu / Tiên Khiếu |
| npcs                | NPC runtime state |
| npc_relationships   | Quan hệ với player & giữa NPC |
| quests_progress     | Tiến độ nhiệm vụ |
| world_state         | Sự kiện thế giới, thời gian, flags |
| factions            | Trạng thái thế lực |
| economy             | Giá cả, kho thương hội |
| saves_meta          | Metadata slot save |

**Quan hệ quan trọng:**
- Player 1 — N Gu
- Player 1 — N QuestProgress
- NPC N — N Relationship
- Gu N — N Skill (qua bảng trung gian hoặc JSON)

### 4.4 ID System
- Mọi entity dùng `StringName` hoặc `int` unique ID.
- Convention: `gu_fire_001`, `item_herb_023`, `npc_trungchau_001`…

---

## 5. Save System

### 5.1 Yêu cầu
- Nhiều slot (ít nhất 10 slot + Auto-save)
- Auto-save định kỳ + khi quan trọng (thăng cấp, thăng tiên, chết…)
- Cloud Save foundation (Steam / Google Play sau này)
- Versioning (migrate save khi update game)
- Backup (giữ 2–3 bản gần nhất)

### 5.2 Kiến trúc Save

```
SaveManager
├── SaveSlot (metadata)
├── Serializer (Resource → Dictionary / JSON / Binary)
├── StorageBackend
│   ├── LocalFileBackend (user://saves/)
│   └── CloudBackend (placeholder)
└── MigrationSystem
```

### 5.3 Dữ liệu cần lưu
- Player (stats, inventory, Gu list, cultivation, relationships)
- World state (flags, events, time, weather)
- Quest progress
- Map discovery / fog of war (nếu có)
- Settings (audio, keybind, language)

### 5.4 Format
- Phase đầu: JSON (dễ debug)
- Production: Binary (Godot Resource hoặc custom) + compression
- Metadata riêng (slot name, playtime, realm, thumbnail)

### 5.5 Auto-save Strategy
- Mỗi 5–10 phút (có thể config)
- Khi vào/ra bí cảnh
- Khi thăng cấp / thăng tiên
- Khi chết (death save)
- Manual save bất kỳ lúc nào (trừ combat nếu muốn)

---

## 6. Event System

### 6.1 EventBus (Autoload)
- Global signal bus hoặc custom EventBus class.
- Hỗ trợ typed events để tránh magic string.

Ví dụ events quan trọng:
- `player_realm_changed`
- `gu_obtained` / `gu_evolved` / `gu_died`
- `combat_started` / `combat_ended`
- `quest_accepted` / `quest_completed`
- `npc_died` / `npc_relationship_changed`
- `day_night_changed`
- `world_event_triggered`
- `tiên_khiếu_opened`

### 6.2 Lợi ích
- Hệ thống không cần biết nhau trực tiếp.
- Dễ mở rộng (UI chỉ lắng nghe event để cập nhật).
- Hỗ trợ mod sau này (mod có thể lắng nghe / phát event).

---

## 7. Design Patterns chính

| Pattern              | Ứng dụng chính |
|----------------------|----------------|
| Singleton (Autoload) | Managers toàn cục |
| Observer / Event Bus | Giao tiếp giữa hệ thống |
| State Machine        | Player state, Combat state, NPC AI, Cultivation process |
| Object Pooling       | Projectile, Effect, Enemy spawn, Gu summon |
| Component            | HealthComponent, MovementComponent, GuContainer… |
| Factory              | Tạo Gu instance, Enemy, Item từ Data |
| Command              | Input buffering, Undo (nếu cần), Skill execution |
| Strategy             | AI behavior, Evolution path, Dao interaction |
| Dependency Injection | Inject system references thay vì hard Autoload (khi test) |

---

## 8. Scene Architecture

### 8.1 Main Scene Hierarchy (ví dụ)
```
Main
├── World
│   ├── MapContainer
│   ├── EntityContainer (Player, NPCs, Enemies)
│   ├── GuContainer (summoned)
│   └── EffectContainer
├── UI
│   ├── HUD
│   ├── InventoryUI
│   ├── CultivationUI
│   ├── DialogueUI
│   └── PauseMenu
├── Systems (persistent)
│   ├── CombatSystem
│   ├── CultivationSystem
│   └── ...
└── Managers (Autoload)
```

### 8.2 Persistent vs Transient
- **Persistent**: UI canvas, Managers, Player (khi chuyển map nội bộ)
- **Transient**: Map hiện tại, Enemy, temporary effects

### 8.3 Multi-map strategy
- Mỗi châu / vùng lớn là một Scene riêng hoặc PackedScene được load async.
- Streaming foundation (load/unload vùng xung quanh player) sẽ thiết kế ở Phase sau.

---

## 9. Performance & Optimization Foundations

- **Object Pooling** bắt buộc cho:
  - Projectile / Skill effect
  - Enemy spawn thường xuyên
  - Gu triệu hồi / dismiss
- **Node pooling** thay vì queue_instance liên tục.
- **Visibility / Distance culling** cho NPC & Entity xa.
- **Resource preloading** cho data quan trọng.
- **Threaded loading** cho map lớn và asset.
- **Profile early**: dùng Godot Profiler + custom metrics.

---

## 10. Localization & Mod Support (Foundation)

### Localization
- Tất cả text qua `tr("key")`.
- File `.csv` hoặc `.json` trong `data/localization/`.
- Hỗ trợ tiếng Việt + tiếng Anh trước, mở rộng sau.

### Mod Support (Foundation)
- Thư mục `user://mods/`
- Load thêm Resource từ mod folder.
- EventBus + DataManager được thiết kế để mod có thể inject data mới.
- Không hard-code danh sách Cổ Trùng / Item.

---

## 11. Roadmap kỹ thuật ngắn hạn

**Phase 2 hoàn thành khi có:**
1. Folder structure chuẩn
2. Autoload Managers skeleton
3. EventBus hoạt động
4. DataManager + vài Resource mẫu (GuData, ItemData)
5. SaveSystem cơ bản (JSON local, multi-slot)
6. Scene chuyển đổi cơ bản
7. Document này được approve

**Tiếp theo (Phase 3 – Gameplay Systems):**
- CultivationSystem chi tiết
- GuSystem
- CombatSystem foundation
- InventorySystem
- Player Controller

---

**Kết thúc Phase 2 – Technical Design Document (Version 1.0)**

File này là nền tảng kỹ thuật.  
Sau khi bạn xác nhận, chúng ta sẽ chuyển sang Phase 3 (Gameplay Systems Design) hoặc đi sâu hơn bất kỳ phần nào trong Phase 2 (ví dụ viết chi tiết ERD SQLite, hoặc skeleton code structure).

---

*Sẵn sàng nhận xác nhận hoặc yêu cầu chỉnh sửa.*
