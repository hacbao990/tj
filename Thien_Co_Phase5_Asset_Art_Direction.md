# THIÊN CỔ – PHASE 5: ASSET & ART DIRECTION
**Version 1.0 | Godot 4 | Top-down 2D Pixel Art**  
**Tên game:** Thiên Cổ: Vạn Đạo Trùng Sinh  

---

## MỤC LỤC

1. [Tầm nhìn nghệ thuật tổng thể](#1-tầm-nhìn-nghệ-thuật-tổng-thể)
2. [Pixel Art Specifications](#2-pixel-art-specifications)
3. [Bảng màu chính (Color Palette)](#3-bảng-màu-chính-color-palette)
4. [Character & NPC Art](#4-character--npc-art)
5. [Cổ Trùng (Gu) Art](#5-cổ-trùng-gu-art)
6. [Tileset & Environment](#6-tileset--environment)
7. [UI Assets](#7-ui-assets)
8. [Effects & VFX](#8-effects--vfx)
9. [Animation Guidelines](#9-animation-guidelines)
10. [Iconography](#10-iconography)
11. [Asset Pipeline & Naming Convention](#11-asset-pipeline--naming-convention)
12. [Priority Production List](#12-priority-production-list)

---

## 1. Tầm nhìn nghệ thuật tổng thể

**Phong cách:**  
Top-down 2D Pixel Art kết hợp thẩm mỹ tu tiên / huyền huyễn Á Đông với cảm giác “cổ xưa – khắc nghiệt – thần bí”.

**Cảm xúc chính:**
- Huyền ảo nhưng không quá sáng sủa
- Có chiều sâu và trọng lượng (không “cute” quá mức)
- Thế giới sống động, nguy hiểm, đầy linh khí
- Mỗi châu có bản sắc màu sắc và khí hậu riêng rõ rệt

**Tham chiếu cảm hứng (không copy):**
- Pixel art của games như Eastward, Sea of Stars, Hyper Light Drifter (về ánh sáng & atmosphere)
- Thẩm mỹ tu tiên cổ trang + ink wash painting (thủy mặc) được pixel hóa
- Cổ Trùng mang cảm giác “sinh vật thần bí + ký sinh + pháp bảo sống”

---

## 2. Pixel Art Specifications

| Hạng mục              | Thông số khuyến nghị                  | Ghi chú |
|-----------------------|---------------------------------------|-------|
| Base Tile Size        | 16×16 hoặc 32×32                      | Ưu tiên 16×16 cho performance + mobile |
| Character Sprite      | 32×32 hoặc 48×48 (chính)              | Có thể có phiên bản 16×16 cho xa |
| Cổ Trùng              | 16×16 → 64×64 (tùy rank)              | Tiên Cổ lớn hơn và phức tạp hơn |
| Tileset               | 16×16                                 | Auto-tile hỗ trợ |
| UI Scale              | Integer scale (1x, 2x, 3x, 4x)        | Không scale fractional |
| Animation Frame Rate  | 8–12 FPS (nhân vật), 12–24 FPS (FX)   | Giữ cảm giác pixel cổ điển |
| Color Depth           | Giới hạn palette per asset (max 16–32 màu chính) | Dễ thống nhất |

**Quy tắc cứng:**
- Không anti-aliasing trên sprite chính (giữ sharp pixel)
- Outline rõ ràng (1px đen hoặc màu tối)
- Lighting & shading theo hướng nhất quán (góc trên-trái hoặc trên)

---

## 3. Bảng màu chính (Color Palette)

### 3.1 Palette cốt lõi (toàn game)
- Đen huyền / Xám than (nền, outline)
- Trắng bạc / Xám nhạt (highlight)
- Đỏ son / Đỏ máu (sát khí, Ma Đạo, HP)
- Vàng kim / Vàng cổ (Chính Đạo, rank cao, tiền)
- Xanh ngọc / Xanh lục (Sinh mệnh, Mộc, hồi phục)
- Xanh dương đậm / Tím huyền (Tiên, Không, Thời, linh khí)
- Nâu đất / Be (Thổ, kiến trúc cổ)

### 3.2 Palette theo Châu (Atmosphere)
| Châu        | Màu chủ đạo              | Cảm xúc |
|-------------|--------------------------|-------|
| Đông Hoang  | Xanh lục đậm, nâu ẩm     | Rừng nguyên sinh, nguy hiểm |
| Tây Mạc     | Vàng cát, cam cháy, đỏ   | Khô hạn, độc, lửa |
| Nam Cương   | Xanh xám, sương mù       | Núi non, ẩn dật |
| Bắc Nguyên  | Xanh lạnh, trắng tuyết   | Rộng lớn, du mục |
| Trung Châu  | Vàng son, đỏ, trắng      | Văn minh, chính thống |
| Hải Vực     | Xanh biển, trắng sóng    | Bao la, bí ẩn |
| Thiên Sơn   | Trắng, tím nhạt, vàng    | Cao quý, gần Thiên Đạo |
| U Minh      | Đen, tím than, xanh lạ   | Chết chóc, hồn linh |
| Thiên Ngoại | Tím đậm, đen vũ trụ, sáng dị thường | Siêu nhiên |

---

## 4. Character & NPC Art

### 4.1 Player
- 4 hướng chính (hoặc 8 hướng nếu budget cho phép)
- Idle, Walk/Run, Attack, Cast, Dodge, Hit, Death
- Có biến thể trang phục theo cảnh giới / tông môn
- Tóc và phụ kiện có thể đổi màu nhẹ theo Đạo

### 4.2 NPC
- Phân loại rõ:
  - Dân thường (đơn giản)
  - Thương nhân
  - Đệ tử tông môn
  - Trưởng lão / Tông chủ
  - Bộ tộc (Bắc Nguyên, Nam Cương…)
- Mỗi NPC quan trọng có chân dung (portrait) 64×64 hoặc 96×96 cho dialogue
- Cảm xúc cơ bản: Bình thường, Vui, Giận, Sợ, Nghiêm túc

### 4.3 Enemy / Boss
- Enemy thường: 3–4 hướng, animation ngắn
- Elite & Boss: Nhiều frame hơn, có phase visual rõ (thay đổi màu / hình dạng / aura)

---

## 5. Cổ Trùng (Gu) Art

### 5.1 Nguyên tắc thiết kế
- Mỗi Cổ phải đọc được **Đại Đạo / Lưu Phái** chỉ bằng hình ảnh (màu + hình dạng)
- Phàm Cổ: Đơn giản, mang tính bản năng hơn
- Tiên Cổ: Phức tạp, có aura, chi tiết cao hơn, kích thước lớn hơn
- Tránh quá “dễ thương” nếu không thuộc Đạo Sinh / Mộng…  
  Nhiều Cổ nên mang cảm giác kỳ dị, nguy hiểm, hoặc thần thánh lạnh lẽo

### 5.2 Ví dụ hướng thiết kế theo nhóm
- Kim / Kiếm / Đao: Góc cạnh, kim loại, sắc bén
- Mộc: Cành cây, hoa, rễ
- Thủy / Băng: Chảy, trong suốt, tinh thể
- Viêm / Hỏa: Ngọn lửa, dung nham
- Độc / Huyết: Sủi bọt, màu độc, mạch máu
- Hồn / Ám / U Minh: Bán trong suốt, khói, mắt phát sáng
- Trận / Luật: Hình học, rune, kết cấu

### 5.3 Animation Cổ
- Idle (bay / leo / đập cánh / xoay nhẹ)
- Attack / Skill cast
- Summon / Dismiss
- Evolution transformation (có thể cinematic ngắn)

---

## 6. Tileset & Environment

### 6.1 Tileset cơ bản
- Đất, cỏ, đá, nước, tường, mái nhà, cầu, đường
- Auto-tiling mạnh (Godot Terrain hoặc custom)
- Biến thể theo châu (màu + chi tiết)

### 6.2 Props
- Cây cối, đá, xác chết, bệ thờ, đèn lồng, xe ngựa, lều trại…
- Có thể phá hủy một phần (cho combat / sandbox)

### 6.3 Interior
- Nhà dân, thương điếm, đại điện tông môn, bí cảnh cổ
- Ánh sáng nguồn (đèn, cửa sổ, linh thạch phát sáng)

### 6.4 Parallax & Atmosphere
- Lớp mây, sương, lá bay, cát bay, tuyết
- Lighting 2D (Godot Light2D + occlusion) cho đêm và bí cảnh

---

## 7. UI Assets

- Khung hội thoại, khung inventory, thanh máu, nút bấm
- Icon 16×16 và 32×32 cho item, skill, Đạo, trạng thái
- Portrait frame
- Cursor (PC) và touch feedback (mobile)
- Progress bar, slider, checkbox theo phong cách cổ

**Quy tắc:** UI phải đọc được rõ ở 1x scale trên mobile.

---

## 8. Effects & VFX

### 8.1 Combat VFX
- Slash, impact, magic circle, projectile trail
- Hit spark, blood (tùy chọn tắt), heal particles
- Dodge afterimage
- Screen shake + hit-stop nhẹ

### 8.2 Cultivation & System VFX
- Hấp thụ Chân Nguyên (linh khí bay vào người)
- Đột phá (vòng sáng + nổ nhẹ)
- Thăng Tiên (cinematic lớn: phá khiếu, ba khí, thiên kiếp, khai khiếu)
- Nuôi Cổ / Tiến hóa (hào quang, biến hình)

### 8.3 World VFX
- Thời tiết (mưa, tuyết, bão linh khí)
- Aura Cổ Trùng và người chơi mạnh
- Cổng bí cảnh, truyền tống

**Kỹ thuật:** Ưu tiên AnimatedSprite2D + CPUParticles2D / GPUParticles2D. Một số effect dùng shader đơn giản (outline, dissolve, glow).

---

## 9. Animation Guidelines

| Đối tượng       | Idle     | Di chuyển     | Attack     | Đặc biệt |
|-----------------|----------|---------------|------------|----------|
| Player          | 4–6 frame| 6–8 frame     | 4–8 frame  | Dodge 3–5, Cast 6–10 |
| NPC thường      | 2–4 frame| 4–6 frame     | Tùy        | — |
| Enemy           | 2–4 frame| 4–6 frame     | 3–6 frame  | — |
| Boss            | 4–8 frame| 6–10 frame    | Nhiều set  | Phase change |
| Cổ Trùng nhỏ    | 4–6 frame| Bay/leo 4–8   | 4–6 frame  | Summon/Dismiss |
| Cổ Trùng lớn    | 6–10 frame| 6–12 frame   | 6–12 frame | Evolution |

- Ưu tiên cảm giác “nặng” và có anticipation hơn là quá mượt
- Attack có recovery rõ để người chơi đọc được

---

## 10. Iconography

- Mỗi **Lưu Phái / Đại Đạo** có icon riêng (dễ nhận biết)
- Rank Cổ: Khung màu + số sao hoặc chữ
- Trạng thái: Buff/Debuff icon thống nhất
- Item: Viền màu theo độ hiếm (Trắng → Xanh → Tím → Vàng → Đỏ…)

---

## 11. Asset Pipeline & Naming Convention

### 11.1 Cấu trúc thư mục (nhắc lại)
```
assets/
├── sprites/
│   ├── characters/
│   ├── enemies/
│   ├── gu/
│   ├── items/
│   ├── tilesets/
│   ├── ui/
│   └── effects/
├── fonts/
├── audio/
└── shaders/
```

### 11.2 Naming Convention
```
gu_<dao>_<name>_<rank>.png
char_player_idle_down.png
tileset_donghoang_ground.png
ui_icon_dao_kiem.png
fx_slash_01.png
```

- Dùng chữ thường, gạch dưới
- Có version nếu cần ( _v2 )
- Tách layer nếu dùng Aseprite / LibreSprite (export đúng)

### 11.3 Tool khuyến nghị
- Aseprite (chính)
- LibreSprite / Piskel (thay thế)
- Godot import settings: Filter = Off, Mipmaps = Off với pixel art

---

## 12. Priority Production List

### Phase Alpha (ưu tiên cao nhất)
1. Player sprite đầy đủ animation cơ bản
2. 1 tileset hoàn chỉnh (Trung Châu hoặc Đông Hoang)
3. 20–30 Cổ Trùng đầu tiên (đa dạng Đạo)
4. UI cơ bản (HUD, Inventory, Dialogue)
5. 10–15 enemy + 2 Boss
6. Effect combat cơ bản + đột phá

### Phase Beta
- Đầy đủ 9 châu atmosphere
- 100+ Cổ Trùng
- Portrait NPC quan trọng
- Tiên Khiếu visual
- Thiên Kiếp VFX
- Nhiều tileset biến thể

### Polish
- Animation nâng cao
- Shader đặc biệt
- Cinematic Thăng Tiên
- Particle tối ưu

---

**Kết thúc Phase 5 – Asset & Art Direction (Version 1.0)**

Tài liệu này là kim chỉ nam cho toàn bộ sản xuất hình ảnh của game.

Sau khi bạn xác nhận, chúng ta có thể:
- Đi sâu thiết kế cụ thể 1 nhóm Cổ Trùng hoặc 1 châu
- Hoặc chuyển sang **Phase 6 – Implementation / Skeleton Code & Systems**

---

*Sẵn sàng nhận xác nhận hoặc yêu cầu chỉnh sửa.*
