# THIÊN CỔ – PHASE 4: UI / UX DESIGN
**Version 1.0 | Godot 4 | Top-down 2D Pixel Art**  
**Tên game:** Thiên Cổ: Vạn Đạo Trùng Sinh  
**Nền tảng:** Windows, Android, Linux  

---

## MỤC LỤC

1. [Nguyên tắc thiết kế UI/UX](#1-nguyên-tắc-thiết-kế-uiux)
2. [Hệ thống Menu chính](#2-hệ-thống-menu-chính)
3. [HUD (Heads-Up Display)](#3-hud-heads-up-display)
4. [Inventory & Trang bị UI](#4-inventory--trang-bị-ui)
5. [Cultivation / Không Khiếu / Tiên Khiếu UI](#5-cultivation--không-khiếu--tiên-khiếu-ui)
6. [Cổ Trùng Management UI](#6-cổ-trùng-management-ui)
7. [Combat UI](#7-combat-ui)
8. [Dialogue & Quest UI](#8-dialogue--quest-ui)
9. [Map & World UI](#9-map--world-ui)
10. [Settings & Accessibility](#10-settings--accessibility)
11. [Mobile (Android) Considerations](#11-mobile-android-considerations)
12. [Visual Style & Feedback](#12-visual-style--feedback)
13. [Flow chính & Screen Hierarchy](#13-flow-chính--screen-hierarchy)

---

## 1. Nguyên tắc thiết kế UI/UX

### 1.1 Mục tiêu chính
- Rõ ràng, dễ đọc ở độ phân giải pixel art
- Thông tin quan trọng luôn dễ tiếp cận (không giấu quá sâu)
- Hỗ trợ tốt cả chuột + bàn phím (PC) và cảm ứng (Android)
- Giảm tải nhận thức: nhóm thông tin hợp lý, dùng icon + màu sắc nhất quán
- Phản hồi tức thì (visual + audio + haptic trên mobile)

### 1.2 Phong cách thị giác
- Pixel art UI (không anti-aliasing cứng, scale integer)
- Bảng màu Á Đông huyền huyễn (đỏ son, vàng kim, đen huyền, xanh ngọc, trắng bạc)
- Khung viền kiểu cổ (hoa văn đơn giản, không quá rối)
- Font: Pixel font rõ nét (hỗ trợ tiếng Việt đầy đủ)
- Icon nhất quán cho Đại Đạo / Lưu Phái, Rank Cổ, trạng thái

### 1.3 Nguyên tắc tương tác
- Mọi hành động quan trọng có confirmation (đặc biệt Thăng Tiên, phá Không Khiếu)
- Tooltip chi tiết khi hover / long-press
- Drag & drop hỗ trợ tốt (Inventory, Cổ Trùng)
- Hotkey đầy đủ trên PC
- Gesture thân thiện trên mobile (swipe, pinch, long-press)

---

## 2. Hệ thống Menu chính

### 2.1 Title Screen
- Logo game + tên đầy đủ
- Background động nhẹ (linh khí, Cổ Trùng bay)
- Các nút:
  - Tiếp tục (nếu có save)
  - Game mới
  - Tải game
  - Cài đặt
  - Thoát
- Có thể có trailer / slideshow lore ngắn

### 2.2 Main Menu (trong game – Pause)
- Tiếp tục
- Nhân vật / Trạng thái
- Inventory
- Cổ Trùng
- Tu luyện
- Quest Journal
- Bản đồ
- Quan hệ / Danh vọng
- Cài đặt
- Lưu / Tải
- Thoát về Title

### 2.3 Character Creation
- Chọn ngoại hình (sprite variants)
- Chọn giới tính
- Xem / chọn Tư chất (hoặc random có preview dung lượng)
- Chọn Lưu Phái khởi đầu (hiển thị mô tả ngắn + bonus)
- Chọn điểm xuất phát (thôn/làng)
- Xác nhận + đặt tên

---

## 3. HUD (Heads-Up Display)

### 3.1 Bố cục mặc định (PC)
```
┌────────────────────────────────────────────────────────────┐
│ [HP Bar]  [Chân/Tiên Nguyên Bar]  [Thể Lực]     [Mini-map] │
│                                                            │
│                                                            │
│                                                            │
│                                                            │
│ [Skill Bar / Cổ nhanh]                          [Quest]   │
│ [Hotbar 1-8]                                    [Time]     │
└────────────────────────────────────────────────────────────┘
```

### 3.2 Thành phần chính
- **HP Bar**: Màu đỏ, có số + % 
- **Năng lượng (Chân Nguyên / Tiên Nguyên)**: Màu xanh dương / tím (đổi theo cảnh giới)
- **Thể Lực**: Màu vàng / cam
- **Mini-map**: Góc phải trên, có thể phóng to
- **Hotbar**: 8–12 ô skill / item / Cổ triệu hồi nhanh
- **Buff / Debuff icons**: Dưới thanh máu, có timer
- **Quest tracker**: Góc phải, thu gọn được
- **Thời gian / Ngày / Mùa**: Nhỏ gọn
- **Cảnh giới hiện tại**: Icon nhỏ + text (1c Sơ kỳ…)

### 3.3 Combat HUD bổ sung
- Target HP bar (Boss / Elite)
- Phase indicator (Boss)
- Combo counter
- Dodged / Perfect dodge feedback
- Cổ đang triệu hồi (icon + HP / cooldown)

### 3.4 Ẩn / Hiện
- Có thể ẩn HUD gần như hoàn toàn (photo mode / cinematic)
- Tự động làm mờ khi không combat / không di chuyển

---

## 4. Inventory & Trang bị UI

### 4.1 Bố cục
- Bên trái: Túi hành trang (grid)
- Bên phải: Nhân vật 2D + ô trang bị
- Tab: Hành trang / Kho / Cổ Trùng / Công thức / Quest Item

### 4.2 Tính năng
- Drag & drop
- Sort (theo loại, rank, tên, mới nhất)
- Filter (nguyên liệu, trang bị, đan dược…)
- Stack split
- So sánh trang bị (khi hover)
- Nút “Sử dụng”, “Trang bị”, “Vứt”, “Khóa”
- Weight / Slot indicator rõ ràng

### 4.3 Trang bị
- Ô rõ ràng: Vũ khí, Giáp, Phụ kiện 1–3, Cổ Bản Mệnh, Cổ mang theo
- Preview chỉ số thay đổi khi hover
- Set bonus hiển thị khi đủ

---

## 5. Cultivation / Không Khiếu / Tiên Khiếu UI

### 5.1 Màn hình Tu luyện chính
- Hiển thị Cảnh giới hiện tại (lớn, đẹp)
- Thanh tiến độ đến đột phá tiếp theo
- Dung lượng Chân Nguyên / Tiên Nguyên hiện tại / tối đa
- Nút “Đột phá” (có điều kiện + tỷ lệ thành công)
- Lịch sử đột phá / Nhân Khí hiện tại

### 5.2 Không Khiếu View
- Visualization không gian nội bộ (slot Cổ Trùng đang nuôi)
- Drag Cổ vào / ra
- Thông tin dung lượng + tốc độ hồi

### 5.3 Tiên Khiếu View (sau thăng tiên)
- Bản đồ nhỏ của tiểu thế giới
- Có thể zoom, đặt công trình, trồng dược, nuôi thú
- Thanh sản sinh Tiên Nguyên
- Nút mở rộng / nâng cấp phẩm chất (nếu có)

### 5.4 Thăng Tiên Flow (đặc biệt)
- Màn hình cinematic + UI hướng dẫn từng bước
- Thanh cân bằng 3 khí (Thiên – Địa – Nhân) – gameplay chính
- Cảnh báo đỏ rõ ràng trước khi Phá Toái
- Progress + feedback mạnh mẽ khi thành công / thất bại

---

## 6. Cổ Trùng Management UI

### 6.1 Danh sách Cổ
- Grid hoặc List view (chuyển đổi được)
- Filter theo Rank, Đạo, Rank sao, đang mang…
- Sort
- Search

### 6.2 Chi tiết từng Cổ
- Sprite / Animation preview
- Thuộc tính đầy đủ
- Skill list (có thể gắn hotkey)
- Nhánh tiến hóa (cây tiến hóa visual)
- Điều kiện nuôi / tiến hóa
- Nút: Nuôi, Luyện, Tiến hóa, Đặt Bản Mệnh, Triệu hồi, Luyện hóa

### 6.3 Luyện Cổ UI
- Ô nguyên liệu (drag)
- Công thức gợi ý / đã học
- Tỷ lệ thành công + biến dị
- Preview kết quả có thể

---

## 7. Combat UI

### 7.1 Trong chiến đấu
- Hotbar skill + Cổ luôn hiện
- Nút Dodge / Dash rõ (hoặc hiện cooldown)
- Target lock (soft lock + hard lock)
- Damage number (crit khác màu, heal xanh…)
- Boss bar lớn ở trên (tên + phase)

### 7.2 Pause trong combat
- Có thể hạn chế (chỉ xem, không dùng item tùy độ khó)
- Hoặc cho phép dùng item / đổi Cổ (trade-off balance)

### 7.3 Kết thúc combat
- Màn hình kết quả (EXP, item, Cổ thu phục…)
- Có thể bỏ qua nhanh

---

## 8. Dialogue & Quest UI

### 8.1 Dialogue
- Hộp thoại pixel art cổ điển
- Chân dung NPC (có cảm xúc)
- Tên + quan hệ hiện tại
- Lựa chọn hội thoại (ảnh hưởng quan hệ)
- Log hội thoại

### 8.2 Quest Journal
- Tab: Đang làm / Hoàn thành / Thất bại / Ẩn
- Chi tiết mục tiêu + tiến độ
- Đánh dấu trên bản đồ
- Phần thưởng preview

### 8.3 Notification
- Toast nhỏ khi nhận / hoàn thành quest
- Không che HUD quá nhiều

---

## 9. Map & World UI

### 9.1 Bản đồ thế giới
- 9 Châu rõ ràng
- Fog of war / chưa khám phá
- Icon thành, thôn, bí cảnh, Boss, sự kiện
- Filter (thế lực, tài nguyên, quest…)

### 9.2 Mini-map
- Zoom được
- Có thể ghim
- Hiển thị đồng đội / Cổ đang triệu hồi / enemy gần (tùy)

### 9.3 Fast Travel
- Chỉ giữa các điểm đã mở (thành, tông môn, Phúc Địa…)
- Có thể tốn tài nguyên hoặc thời gian

---

## 10. Settings & Accessibility

### 10.1 Settings categories
- Đồ họa (resolution, fullscreen, VSync, quality)
- Âm thanh (BGM, SFX, Voice, Master)
- Điều khiển (rebind đầy đủ)
- Gameplay (độ khó, auto-save interval, combat assist…)
- Ngôn ngữ
- Accessibility (cỡ chữ, độ tương phản, colorblind, giảm flash, hold-to-toggle…)

### 10.2 Accessibility quan trọng
- Scale UI
- Font size
- High contrast mode
- Screen reader foundation (nếu có thể)
- Remappable keys + controller support

---

## 11. Mobile (Android) Considerations

- **Virtual Joystick** + nút skill (có thể tùy chỉnh vị trí)
- Auto-attack toggle (tùy chọn)
- Larger touch targets
- Swipe để mở inventory / map
- Long-press = tooltip / context menu
- Pinch zoom bản đồ & Tiên Khiếu
- Haptic feedback cho dodge, crit, đột phá, thăng tiên
- UI scale tự động theo DPI
- Tránh hover-only interaction

---

## 12. Visual Style & Feedback

### 12.1 Feedback mạnh
- Đột phá / Thăng Tiên: Cinematic + particle + screen shake + âm thanh mạnh
- Thu phục Cổ thành công: Hiệu ứng đặc biệt
- Crit / Perfect dodge: Hit-stop nhẹ + flash
- Chết: Màn hình đỏ + lựa chọn Load / Title

### 12.2 Màu sắc trạng thái
- Xanh lá: Hồi phục / Buff
- Đỏ: Sát thương / Debuff nguy hiểm
- Vàng: EXP / May mắn
- Tím: Tiên / Cao cấp
- Xám: Không dùng được / Khóa

### 12.3 Animation UI
- Mở/đóng panel mượt (tween)
- Số chạy (number counting)
- Progress bar mượt
- Không animation quá lâu gây chậm cảm giác

---

## 13. Flow chính & Screen Hierarchy

```
Title Screen
├── New Game → Character Creation → Intro → Game World
├── Continue → Game World
├── Load Game → Slot Select → Game World
└── Settings

Game World (HUD luôn có)
├── Pause Menu
│   ├── Character
│   ├── Inventory
│   ├── Gu Management
│   ├── Cultivation
│   ├── Quest Journal
│   ├── Map
│   ├── Relationships
│   ├── Settings
│   ├── Save / Load
│   └── Exit
├── Dialogue Overlay
├── Combat (HUD thay đổi)
├── Thăng Tiên Sequence (full screen special)
└── Tiên Khiếu Management (khi đã thăng tiên)
```

---

**Kết thúc Phase 4 – UI / UX Design (Version 1.0)**

Tài liệu này định nghĩa rõ ràng cách người chơi tương tác với toàn bộ hệ thống.

Sau khi bạn xác nhận, chúng ta có thể:
- Đi sâu wireframe chi tiết hơn cho từng màn hình
- Hoặc chuyển sang **Phase 5 – Asset & Art Direction**
- Hoặc bắt đầu skeleton implementation (Phase 6)

---

*Sẵn sàng nhận xác nhận hoặc yêu cầu chỉnh sửa.*
