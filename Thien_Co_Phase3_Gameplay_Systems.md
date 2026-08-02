# THIÊN CỔ – PHASE 3: GAMEPLAY SYSTEMS DESIGN
**Version 1.0 | Godot 4 | Top-down 2D**  
**Tên game:** Thiên Cổ: Vạn Đạo Trùng Sinh  

---

## MỤC LỤC

1. [Vòng lặp Gameplay chính](#1-vòng-lặp-gameplay-chính)
2. [Hệ thống Nhân vật (Player)](#2-hệ-thống-nhân-vật-player)
3. [Hệ thống Tu luyện (Cultivation)](#3-hệ-thống-tu-luyện-cultivation)
4. [Hệ thống Cổ Trùng (Gu System)](#4-hệ-thống-cổ-trùng-gu-system)
5. [Hệ thống Chiến đấu (Combat)](#5-hệ-thống-chiến-đấu-combat)
6. [Hệ thống Inventory & Trang bị](#6-hệ-thống-inventory--trang-bị)
7. [Hệ thống Kinh tế & Sinh tồn](#7-hệ-thống-kinh-tế--sinh-tồn)
8. [Hệ thống Quest](#8-hệ-thống-quest)
9. [Hệ thống Quan hệ & Danh vọng](#9-hệ-thống-quan-hệ--danh-vọng)
10. [Hệ thống Thế giới & Sự kiện](#10-hệ-thống-thế-giới--sự-kiện)
11. [Tích hợp giữa các hệ thống](#11-tích-hợp-giữa-các-hệ-thống)

---

## 1. Vòng lặp Gameplay chính

### Core Loop (ngắn hạn)
```
Khám phá → Thu thập tài nguyên / Cổ Trùng
      ↓
Nuôi / Luyện / Tiến hóa Cổ Trùng
      ↓
Chiến đấu (PVE / Boss / PvP foundation)
      ↓
Nhận phần thưởng (Chân Nguyên, Item, Kinh nghiệm)
      ↓
Đột phá cảnh giới / Mở rộng Không Khiếu
      ↓
Quay lại khám phá vùng mới / bí cảnh
```

### Long-term Loop
```
Xây dựng sức mạnh cá nhân
      ↓
Xây dựng quan hệ / thế lực
      ↓
Thăng Tiên → Tiên Khiếu (tiểu thế giới)
      ↓
Mở rộng Phúc Địa / Động Thiên
      ↓
Theo đuổi Đại Đạo & Trường sinh
```

### Secondary Loops
- Kinh tế: Thu thập → Chế tạo → Bán / Đấu giá → Mua nguyên liệu cao cấp
- Xã hội: Kết bạn / Kết thù → Kết hôn / Liên minh → Tranh đoạt tài nguyên
- Simulation: NPC tự tu luyện, tranh đoạt, chết, sinh con → Thế giới thay đổi

---

## 2. Hệ thống Nhân vật (Player)

### 2.1 Thuộc tính cơ bản
| Thuộc tính       | Mô tả                                      | Ảnh hưởng |
|------------------|--------------------------------------------|---------|
| Sinh Lực (HP)    | Máu                                        | Sống/chết |
| Chân Nguyên / Tiên Nguyên | Năng lượng chính                  | Skill, nuôi Cổ, đột phá |
| Thể Lực          | Dùng cho chạy, né, hành động nặng          | Hạn chế spam action |
| Sức Mạnh         | Sát thương vật lý / cận chiến              | Damage |
| Phòng Thủ        | Giảm sát thương nhận vào                   | Survival |
| Tốc Độ           | Di chuyển + tốc độ ra đòn                  | Mobility |
| May Mắn          | Tỷ lệ crit, drop, biến dị                  | RNG |
| Tư Chất          | % dung lượng Không Khiếu (cố định lúc tạo) | Dung lượng năng lượng + tốc độ tu luyện |
| Nhân Khí         | Tích lũy từ hành động                      | Phẩm chất Tiên Khiếu |

### 2.2 Tạo nhân vật
- Chọn giới tính / ngoại hình cơ bản (pixel art variants)
- Chọn Tư chất (hoặc random có trọng số)
- Chọn Lưu Phái khởi đầu (ảnh hưởng skill ban đầu và Cổ Trùng dễ thu phục)
- Bắt đầu tại một thôn/làng ở một trong các châu (có thể chọn hoặc random)

### 2.3 Cảnh giới & Tiến triển
- Phàm nhân → Khai Không Khiếu (dùng Hi Vọng Cổ)
- 1c → 2c → 3c → 4c → 5c (mỗi cấp: Sơ – Trung – Cao – Đỉnh)
- Thăng Tiên (5c Đỉnh) → 6c → 7c → 8c → 9c (Tôn Giả)

Mỗi lần đột phá cần:
- Đủ Chân Nguyên / Tiên Nguyên
- Tài nguyên cụ thể
- Tỷ lệ thành công (ảnh hưởng bởi Tư chất + Nhân Khí + Item hỗ trợ)
- Có thể thất bại (mất tài nguyên, bị thương, hoặc nặng hơn)

---

## 3. Hệ thống Tu luyện (Cultivation)

### 3.1 Không Khiếu
- Không gian nội bộ chứa Cổ Trùng
- Dung lượng Chân Nguyên = % Tư chất × 999
- Hồi Chân Nguyên: Tự hồi theo thời gian (tốc độ dựa trên kích thước Không Khiếu) + Nguyên Thạch

### 3.2 Tiên Khiếu
- Tiểu thế giới hoàn chỉnh sau Thăng Tiên
- Có đất, trời, linh khí riêng
- Tự sản sinh Tiên Nguyên
- Có thể trồng dược, nuôi thú, xây dựng, tạo môi trường theo Đại Đạo
- Phẩm chất (Hạ / Trung / Cao / Siêu) quyết định bởi Nhân Khí lúc thăng tiên
- Có thể mở rộng thành Phúc Địa → Động Thiên

### 3.3 Quy trình Thăng Tiên (chi tiết gameplay)
1. **Phá Toái Không Khiếu**  
   - Người chơi chủ động kích hoạt  
   - Toàn bộ Chân Nguyên bị ép nổ  
   - Không thể hủy  
   - UI cảnh báo rõ ràng + confirmation

2. **Nạp Ba Khí (Thiên – Địa – Nhân)**  
   - Mini-game hoặc QTE + quản lý thanh cân bằng  
   - Người chơi phải giữ 3 thanh khí cân bằng trong thời gian nhất định  
   - Thất bại → chết hoặc phế (có thể có item cứu mạng hiếm)

3. **Khai Tịch Tiên Khiếu + Độ Kiếp**  
   - Ném Cổ Trùng Bản Mệnh vào tâm điểm  
   - Boss-like Thiên Kiếp (nhiều giai đoạn)  
   - Sống sót → Tiên Khiếu mở + bắt đầu sản sinh Tiên Nguyên

### 3.4 Nhân Khí
Tích lũy từ:
- Nuôi Cổ thành công
- Luyện Cổ / Luyện hóa
- Giết địch (đặc biệt địch mạnh)
- Độ kiếp
- Thi triển sát chiêu quan trọng

Ảnh hưởng trực tiếp đến phẩm chất Tiên Khiếu và một số đột phá cao cấp.

---

## 4. Hệ thống Cổ Trùng (Gu System)

### 4.1 Phân loại
- **Phàm Cổ**: 1c – 5c
- **Tiên Cổ**: 6c – 9c

### 4.2 Thuộc tính mỗi Cổ Trùng
- ID, Tên, Rank
- Đại Đạo / Lưu Phái thuộc về
- Thuộc tính (ATK, DEF, SPD, hiệu ứng đặc biệt…)
- Tiêu hao Chân Nguyên / Tiên Nguyên
- Cooldown
- Điều kiện nuôi / sử dụng
- Nhánh tiến hóa (nhiều nhánh + biến dị)
- Skill list
- Icon + Animation data

### 4.3 Hành động chính của người chơi
| Hành động       | Mô tả |
|-----------------|-------|
| Thu phục        | Chiến đấu hoặc dùng item đặc biệt |
| Nuôi dưỡng      | Cho ăn tài nguyên, tăng rank / thuộc tính |
| Luyện Cổ        | Kết hợp nguyên liệu + công thức → Cổ mới |
| Tiến hóa        | Đạt điều kiện → chuyển nhánh |
| Trang bị / Triệu hồi | Mang theo hoặc triệu hồi trong combat |
| Luyện hóa       | Hấp thụ Cổ khác để tăng sức mạnh |
| Bản Mệnh        | Chọn 1 Cổ làm Bản Mệnh (quan trọng khi thăng tiên) |

### 4.4 Mục tiêu số lượng (dài hạn)
- ≥ 300 Phàm Cổ
- ≥ 100 Tiên Cổ
- Hàng trăm công thức luyện
- Hệ thống tiến hóa nhiều nhánh + biến dị (RNG + điều kiện)

### 4.5 Tương tác Đại Đạo
- Cổ thuộc Đạo A mạnh hơn khi gặp tương sinh, yếu hơn khi tương khắc
- Một số kỹ năng chỉ phát huy tối đa khi người chơi và Cổ cùng Đạo

---

## 5. Hệ thống Chiến đấu (Combat)

### 5.1 Phong cách
- Realtime (không turn-based)
- Top-down
- Nhấn mạnh mưu lược + sử dụng Cổ Trùng đúng lúc hơn là chỉ số thuần

### 5.2 Cơ chế cốt lõi
- Di chuyển tự do + Dodge / Dash (tiêu hao Thể Lực)
- Skill cá nhân + Skill Cổ Trùng
- Combo (chuỗi skill có bonus)
- Buff / Debuff / Crowd Control
- Triệu hồi nhiều Cổ cùng lúc (giới hạn theo cảnh giới + Không Khiếu)
- Phối hợp Cổ (synergy theo Đạo hoặc skill)

### 5.3 Hitbox & Hurtbox
- Chính xác, có i-frame khi dodge
- Một số skill có hitbox lớn / kéo dài

### 5.4 Boss Design
- Nhiều giai đoạn (phase)
- AI thay đổi chiến thuật theo % HP hoặc trigger
- Có thể triệu hồi quái / dùng môi trường
- Một số Boss có cơ chế “phá điểm yếu” bằng Cổ cụ thể

### 5.5 AI cơ bản
- Quái thường: Patrol → Detect → Chase → Attack → Flee (nếu yếu)
- Biết né skill rõ ràng
- Biết phối hợp (flank, focus fire)
- Boss: Behavior Tree phức tạp hơn

---

## 6. Hệ thống Inventory & Trang bị

### 6.1 Phân loại túi
- **Túi hành trang** (giới hạn ô)
- **Kho cá nhân** (ở nhà / tông môn)
- **Kho Cổ Trùng** (riêng cho Cổ đang nuôi)
- **Trang bị** (vũ khí, giáp, phụ kiện, Cổ đang mang)

### 6.2 Item Types
- Nguyên liệu (thảo dược, khoáng, linh thú…)
- Đan dược / Phù
- Trang bị
- Công thức luyện Cổ
- Nguyên Thạch / Tiên Nguyên Thạch
- Quest item
- Đặc biệt (Hi Vọng Cổ, item thăng tiên…)

### 6.3 Stack & Weight
- Phần lớn item stack được
- Một số item nặng (ảnh hưởng tốc độ di chuyển nếu quá tải – tùy chọn)

### 6.4 Trang bị
- Có rank và yêu cầu cảnh giới
- Có thể cường hóa / luyện hóa bằng Cổ hoặc nguyên liệu
- Set bonus theo Đạo hoặc tông môn

---

## 7. Hệ thống Kinh tế & Sinh tồn

### 7.1 Tiền tệ
- Tiền tệ phổ thông (lưu thông)
- Nguyên Thạch / Tiên Nguyên Thạch (cao cấp)

### 7.2 Nguồn thu
- Bán tài nguyên / Cổ dư
- Nhiệm vụ
- Đấu giá
- Thương điếm tự mở
- Cướp bóc / chiến tranh (hậu quả lớn)

### 7.3 Sinh tồn
- Ăn uống (tùy chọn độ khó)
- Ngủ / nghỉ để hồi phục
- Thời tiết & linh khí ảnh hưởng thu thập và combat
- Thiên tai / sự kiện thế giới làm thay đổi giá cả và tài nguyên

### 7.4 Chế tạo
- Luyện Cổ (quan trọng nhất)
- Luyện đan
- Luyện khí (trang bị)
- Nấu ăn / thuốc

---

## 8. Hệ thống Quest

### 8.1 Phân loại
- **Main Quest**: Cốt truyện chính (tùy chọn theo hướng đi)
- **Side Quest**: Nhiệm vụ phụ, thế lực, cá nhân
- **Hidden Quest**: Điều kiện ẩn, khám phá
- **World Quest**: Sự kiện thế giới, chiến tranh, thiên kiếp lớn
- **Daily / Repeatable**: Nuôi Cổ, thu thập, hộ tống…

### 8.2 Tracking
- Journal rõ ràng
- Đánh dấu bản đồ
- Điều kiện hoàn thành linh hoạt (không chỉ “giết X con”)

### 8.3 Hậu quả
- Một số quest thay đổi quan hệ, danh vọng, thậm chí khóa/mở đường tu luyện

---

## 9. Hệ thống Quan hệ & Danh vọng

### 9.1 Quan hệ NPC
- Thang điểm (Thù → Ghét → Trung lập → Thân → Yêu / Trung thành)
- Ảnh hưởng bởi hành động, quà, nhiệm vụ, giết người thân…
- NPC có thể kết hôn, sinh con, phản bội, trở thành Boss

### 9.2 Danh vọng
- Theo vùng / theo thế lực / toàn cục
- Ảnh hưởng giá cả, nhiệm vụ mở, thái độ NPC, khả năng gia nhập tông môn

### 9.3 Thế lực
- Người chơi có thể gia nhập, ly khai, phản bội hoặc tự lập thế lực (giai đoạn sau)

---

## 10. Hệ thống Thế giới & Sự kiện

### 10.1 Simulation
- NPC tự tu luyện, di chuyển, tranh đoạt tài nguyên
- Thời gian chảy độc lập (day/night, mùa)
- Sự kiện ngẫu nhiên (thiên tai, thú điên, thương nhân đến…)

### 10.2 Bí cảnh & Di tích
- Vào được theo điều kiện (cảnh giới, item, thời gian)
- Có thể one-time hoặc reset
- Chứa Cổ quý, công thức, Boss, lore

### 10.3 Thiên Kiếp & Sự kiện lớn
- Cá nhân (khi đột phá)
- Khu vực / toàn châu (ảnh hưởng nhiều người chơi nếu multi sau này)

---

## 11. Tích hợp giữa các hệ thống

```
Cultivation ←→ Gu System          (nuôi Cổ tốn năng lượng, Cổ giúp đột phá)
Combat ←→ Gu System               (triệu hồi & phối hợp)
Combat ←→ Cultivation             (độ kiếp, sát nghiệp → Nhân Khí)
Inventory ←→ Economy              (mua bán, chế tạo)
Quest ←→ Relationship             (hậu quả xã hội)
World Events ←→ Economy & Quest   (giá cả thay đổi, nhiệm vụ mới)
Tiên Khiếu ←→ Tất cả              (tiểu thế giới trở thành hub cá nhân)
```

Mọi hệ thống đều có thể ảnh hưởng lẫn nhau và để lại hậu quả lâu dài.

---

**Kết thúc Phase 3 – Gameplay Systems Design (Version 1.0)**

Tài liệu này định nghĩa rõ ràng cách các hệ thống vận hành và tương tác với nhau.

Sau khi bạn xác nhận, chúng ta có thể:
- Đi sâu hơn bất kỳ hệ thống nào (ví dụ viết chi tiết 50 Cổ Trùng mẫu, hoặc Combat state machine)
- Hoặc chuyển sang **Phase 4 – UI/UX Design**

---

*Sẵn sàng nhận xác nhận hoặc yêu cầu chỉnh sửa.*
