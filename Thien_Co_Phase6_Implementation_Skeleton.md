# THIÊN CỔ – PHASE 6: IMPLEMENTATION SKELETON
**Version 1.0 | Godot 4.x | GDScript**

---

## Tổng quan

Phase 6 đã khởi tạo **project Godot 4 hoàn chỉnh** với skeleton theo đúng kiến trúc đã thiết kế ở Phase 2.

**Đường dẫn project:**
`/home/workdir/artifacts/ThienCo_GodotProject/`

---

## Đã hoàn thành

### 1. Project Setup
- `project.godot` cấu hình đầy đủ
- Autoload đăng ký sẵn
- Input map cơ bản (WASD + mũi tên, Dodge, Interact, Inventory, Gu, Cultivation, Pause)
- Pixel art friendly rendering settings

### 2. Folder Structure
Đúng 100% với Phase 2 Technical Design.

### 3. Core Autoloads (Skeleton)

| Autoload              | Trạng thái | Chức năng chính |
|-----------------------|------------|-----------------|
| GameManager           | Hoạt động  | State machine toàn cục, pause, time scale |
| EventBus              | Hoạt động  | Hàng chục signal đã định nghĩa sẵn |
| SaveManager           | Foundation | Multi-slot JSON, auto-save timer, meta |
| DataManager           | Foundation | Cache + load Resource / JSON |
| SceneManager          | Stub       | Đổi scene |
| AudioManager          | Stub       | — |
| InputManager          | Stub       | — |
| LocalizationManager   | Stub       | — |

### 4. Data Classes
- `GuData` (Resource) – đầy đủ field theo thiết kế
- `ItemData` (Resource)

### 5. Entry Point
- `scenes/main/main.tscn` + `scripts/main.gd`

---

## Cách sử dụng ngay

1. Mở Godot 4.3+ 
2. Import project `ThienCo_GodotProject`
3. Chạy → Console sẽ in:
   ```
   === Thiên Cổ: Vạn Đạo Trùng Sinh ===
   Phase 6 Skeleton loaded successfully.
   [GameManager] Initialized
   [EventBus] ...
   ```

---

## Roadmap Implementation tiếp theo (đề xuất thứ tự)

**Sprint 1 – Foundation sống**
1. Player scene + movement (top-down)
2. Camera follow
3. Basic HUD (HP + Chân Nguyên)
4. Save/Load thật với player data giả

**Sprint 2 – Cultivation + Gu**
1. CultivationSystem
2. GuSystem + Gu instance
3. Không Khiếu visualization đơn giản
4. 10 Cổ Trùng data mẫu

**Sprint 3 – Combat foundation**
1. Hitbox / Hurtbox
2. Skill base
3. 1 enemy + 1 boss test

**Sprint 4 – Inventory + UI**
1. InventorySystem
2. Inventory UI
3. Item use

---

## File liên quan

- Phase 1: `Thien_Co_Phase1_Complete_World_Design.md`
- Phase 2: `Thien_Co_Phase2_Technical_Design.md`
- Phase 3: `Thien_Co_Phase3_Gameplay_Systems.md`
- Phase 4: `Thien_Co_Phase4_UI_UX_Design.md`
- Phase 5: `Thien_Co_Phase5_Asset_Art_Direction.md`
- Phase 6: Project thực tế tại `ThienCo_GodotProject/`

---

**Kết thúc Phase 6 – Implementation Skeleton**

Project đã sẵn sàng để phát triển tiếp.
Bạn muốn ưu tiên implement hệ thống nào tiếp theo?
