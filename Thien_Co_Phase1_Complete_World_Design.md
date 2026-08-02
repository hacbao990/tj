# THIÊN CỔ – PHASE 1: COMPLETE WORLD DESIGN DOCUMENT
**Version 2.0 | Godot 4 | Top-down 2D Pixel Art**  
**Tên game:** Thiên Cổ: Vạn Đạo Trùng Sinh  
**Thế giới:** Cửu Châu Thiên  

### Thuật ngữ chính thức
- **Cổ Trùng** (Phàm Cổ / Tiên Cổ)
- **Cổ Sư** (1c–5c)
- **Cổ Tiên** (6c+)
- **Không Khiếu** → **Tiên Khiếu**
- **Hi Vọng Cổ** (dùng để khai Không Khiếu)
- **Chân Nguyên** (năng lượng Cổ Sư)
- **Tiên Nguyên** (năng lượng Cổ Tiên)

---

## MỤC LỤC

1. [World Bible](#1-world-bible)
2. [Lịch sử Cửu Châu Thiên](#2-lịch-sử-cửu-châu-thiên)
3. [Bản đồ & Địa lý chi tiết](#3-bản-đồ--địa-lý-chi-tiết)
4. [Quốc gia – Thành trì – Làng](#4-quốc-gia--thành-trì--làng)
5. [Thế lực & Phe phái](#5-thế-lực--phe-phái)
6. [Hệ thống Tu luyện](#6-hệ-thống-tu-luyện)
7. [Hệ thống Cổ Trùng](#7-hệ-thống-cổ-trùng)
8. [Hệ thống Chiến đấu (Tóm tắt)](#8-hệ-thống-chiến-đấu-tóm-tắt)
9. [Kinh tế & Sinh tồn](#9-kinh-tế--sinh-tồn)
10. [NPC & Xã hội](#10-npc--xã-hội)
11. [Triết lý thiết kế dài hạn](#11-triết-lý-thiết-kế-dài-hạn)

---

## 1. World Bible

### 1.1 Thông tin cơ bản
- **Tên game:** Thiên Cổ  
- **Tên đầy đủ:** Thiên Cổ: Vạn Đạo Trùng Sinh  
- **Tên thế giới:** Cửu Châu Thiên  
- **Engine:** Godot 4 (GDScript)  
- **Góc nhìn:** Top-down 2D Pixel Art, camera động  
- **Nền tảng mục tiêu:** Windows, Android, Linux  

**Tầm nhìn cốt lõi:**  
Người chơi trở thành một **Cổ Sư**, nuôi dưỡng và điều khiển **Cổ Trùng** trong thế giới khắc nghiệt. Không có chính nghĩa tuyệt đối. Mọi lựa chọn đều có giá. Mục tiêu dài hạn là trường sinh và chạm đến đỉnh cao của Đại Đạo.

### 1.2 Quy luật vận hành

**Thiên Đạo**  
Quy luật tối cao, vô tình. Theo dõi sát nghiệp, tu luyện vượt ngưỡng và hành vi phá vỡ cân bằng. Giáng Thiên Kiếp / Địa Tai khi cần thanh lọc.

**Đại Đạo (22 Đạo)**  
- Ngũ Hành: Kim, Mộc, Thủy, Hỏa, Thổ  
- Thiên Tượng: Phong, Lôi, Băng, Quang, Ám  
- Sinh Tử: Sinh, Diệt, Huyết, Độc, Hồn  
- Không – Thời: Không, Thời, Mộng, Ảo  
- Đặc biệt: Trận, Khí, Biến, Thiên  

Có quan hệ tương sinh – tương khắc rõ ràng, ảnh hưởng trực tiếp đến sức mạnh Cổ Trùng.

**Năng lượng**  
- Cổ Sư (1c–5c): **Chân Nguyên**  
- Cổ Tiên (6c+): **Tiên Nguyên**

### 1.3 Không Khiếu & Tiên Khiếu

**Không Khiếu (Phàm)**  
- Người bình thường sinh ra không sở hữu Không Khiếu.  
- Phải dùng **Hi Vọng Cổ** + nghi thức để **Khai Không Khiếu**.  
- Không Khiếu là không gian nội bộ nhỏ để chứa và nuôi Cổ Trùng.

**Dung lượng Chân Nguyên = % Tư chất × 999**

| Tư chất     | Tỷ lệ    | Dung lượng ví dụ | Đặc điểm |
|-------------|----------|------------------|----------|
| Giáp đẳng   | 80–99%  | 800–999          | Thiên tài, tu luyện cực nhanh |
| Ất đẳng     | 60–79%  | 600–799          | Rường cột, dễ đạt 3–4c |
| Bính đẳng   | 40–59%  | 400–599          | Trung bình, khó vượt 2c |
| Đinh đẳng   | 20–39%  | 200–399          | Thấp, khó qua 1c |

**Hồi Chân Nguyên:** Tự hồi theo thời gian (dựa trên kích thước Không Khiếu) + dùng Nguyên Thạch.

**Tiên Khiếu (Tiên)**  
- Sau thăng tiên, Không Khiếu biến thành **Tiên Khiếu** – một **tiểu thế giới** hoàn chỉnh.  
- Có đất, trời, linh khí riêng. Có thể trồng dược, nuôi thú, xây dựng, tạo môi trường theo Đại Đạo.  
- Có thể mở rộng thành Phúc Địa → Động Thiên.

**Phẩm chất Tiên Khiếu** (do **Nhân Khí** quyết định):  
Hạ đẳng / Trung đẳng / Cao đẳng / Siêu đẳng.

**Nhân Khí** tích lũy từ nuôi Cổ, luyện Cổ, luyện hóa, sát chiêu, giết địch, độ kiếp.

**Hồi Tiên Nguyên:** Tiên Khiếu tự sản sinh + dùng Tiên Nguyên Thạch.

### 1.4 Cảnh giới
- Phàm nhân → Khai Không Khiếu  
- **Cổ Sư:** 1c → 2c → 3c → 4c → 5c  
- Thăng Tiên (5c Đỉnh phong)  
- **Cổ Tiên:** 6c → 7c → 8c → 9c (Tôn Giả)

Mỗi cấp: Sơ kỳ – Trung kỳ – Cao kỳ – Đỉnh phong.

### 1.5 Quy trình Thăng Tiên
1. **Phá Toái Không Khiếu** – Chủ động phá nát, ép toàn bộ Chân Nguyên nổ tung. Không quay đầu được.  
2. **Nạp Ba Khí** (Thiên – Địa – Nhân) – Phải cân bằng tuyệt đối bằng ý chí.  
3. **Khai Tịch Tiên Khiếu + Độ Kiếp** – Ném Cổ Trùng Bản Mệnh vào tâm điểm → mở tiểu thế giới → đón Tai Kiếp → thành Cổ Tiên.

---

## 2. Lịch sử Cửu Châu Thiên

| Kỷ nguyên   | Thời gian ước tính              | Đặc điểm |
|-------------|----------------------------------|----------|
| Hỗn Mang    | Không xác định                   | Thiên địa hỗn độn, Cổ Trùng nguyên thủy |
| Khai Thiên  | ~3.000.000 năm trước             | Phân tách thiên địa, xuất hiện Hi Vọng Cổ |
| Cổ Đại      | ~1.200.000 – 300.000 năm trước   | Hoàng kim Cổ Trùng hoang dã |
| Tông Môn    | ~300.000 – 50.000 năm trước      | Hình thành tông môn, gia tộc, lưu phái |
| Phân Tranh  | ~50.000 – 3.000 năm trước        | Đại chiến Chính Đạo – Ma Đạo |
| Hiện Đại    | 3.000 năm gần đây                | Thời điểm game bắt đầu |

**Sự kiện nổi bật:**  
- Xuất hiện Hi Vọng Cổ  
- Đại Chiến Trung Châu  
- Sụp đổ U Minh  
- Thất lạc Thiên Khai Tôn  
- Mở cửa Thiên Ngoại gần đây  

Nhiều bí cảnh và di tích cổ vẫn còn, chứa Cổ Trùng quý hiếm và nguy hiểm cực lớn.

---

## 3. Bản đồ & Địa lý chi tiết

### Cửu Châu Thiên

1. **Đông Hoang**  
   Rừng nguyên sinh, đầm lầy, linh thú hung hãn. Nhiều Phàm Cổ bản năng. Khí hậu ẩm thấp. Phù hợp người chơi thích sinh tồn và thu thập.

2. **Tây Mạc**  
   Sa mạc rộng lớn, linh khí khô. Nhiều Cổ Trùng Độc, Hỏa, Kim. Khó khăn về nước và thực phẩm. Nhiều di tích bị chôn vùi.

3. **Nam Cương**  
   Núi non trùng điệp, thung lũng sâu, sương mù quanh năm. Nhiều gia tộc ẩn cư và tông môn nhỏ. Địa hình phức tạp, dễ phục kích.

4. **Bắc Nguyên**  
   Thảo nguyên bao la, khí hậu lạnh. Bộ tộc du mục mạnh, giỏi cưỡi linh thú và chiến đấu tập thể. Tài nguyên linh thú phong phú.

5. **Trung Châu**  
   Trung tâm văn minh. Đồng bằng phì nhiêu, nhiều thành lớn, tông môn chính đạo, thương hội. Chính trị phức tạp, quy tắc nhiều.

6. **Hải Vực**  
   Biển cả + quần đảo. Bí cảnh dưới đáy biển, đảo độc lập, hải tặc và thương thuyền. Nhiều Cổ Trùng Thủy và biến dị.

7. **Thiên Sơn**  
   Dãy núi cao nhất. Gần Thiên Đạo nhất. Thiên Kiếp xuất hiện thường xuyên. Nhiều Phúc Địa và Động Thiên cổ.

8. **U Minh**  
   Vùng đất chết sau đại chiến. Hồn linh lang thang, Cổ Trùng Hồn & Diệt cực mạnh. Nguy hiểm cao, phần thưởng cũng cao.

9. **Thiên Ngoại**  
   Không gian ngoài. Chỉ tiếp cận được ở cảnh giới cao hoặc qua bí cảnh đặc biệt. Cực kỳ nguy hiểm và chứa cơ duyên lớn.

Mỗi châu có nhiều tiểu vùng, bí cảnh, boss thế giới, sự kiện ngẫu nhiên và chu kỳ thời tiết/linh khí riêng.

---

## 4. Quốc gia – Thành trì – Làng

### Cấu trúc
- **Quốc gia / Liên minh:** Chủ yếu ở Trung Châu và một phần Bắc Nguyên.  
- **Thành trì:** Trung tâm chính trị, thương mại, tông môn. Có thành chủ, vệ quân, chợ, đấu giá, nhiệm vụ.  
- **Thôn / Làng:** Điểm bắt đầu phổ biến. Có trưởng thôn, cửa hàng nhỏ, nhiệm vụ cơ bản, NPC sinh hoạt hàng ngày.

### Ví dụ điểm nổi bật
- **Trung Châu:** Thiên Cơ Thành (thành lớn nhất), Vạn Bảo Thành (thương mại).  
- **Nam Cương:** Các sơn trại và gia tộc độc lập.  
- **Bắc Nguyên:** Bộ lạc lều trại di chuyển theo mùa.  
- **Hải Vực:** Thành phố đảo độc lập.

Người chơi có thể mua đất, mở thương điếm, xây dựng quan hệ với thành trì, hoặc tự thành lập thế lực ở giai đoạn sau.

---

## 5. Thế lực & Phe phái

### Các khối lớn

| Phe                    | Đặc điểm chính |
|------------------------|----------------|
| Chính Đạo Liên Minh    | Do tông môn lớn Trung Châu dẫn đầu. Nhiều quy tắc, tài nguyên ổn định, danh chính ngôn thuận. |
| Ma Đạo Các Phái        | Tự do, tàn nhẫn, mạnh về sát chiêu và tà thuật. Ít ràng buộc đạo đức. |
| Thương Hội Liên Minh   | Trung lập, giàu có, kiểm soát đường thương mại và đấu giá. |
| Gia Tộc Cổ             | Bảo thủ, coi trọng huyết thống và tư chất. Truyền thừa lâu đời. |
| Ẩn Thế Cực Lạc         | Ít xuất hiện, sở hữu bí thuật thất truyền. |
| Thiên Ngoại Lưu Vong   | Bí ẩn, mạnh mẽ, mục tiêu khó đoán. |

Mỗi tông môn / gia tộc có: Lưu phái chính, công pháp, lãnh thổ, hệ thống nội bộ (trưởng lão – đệ tử – ngoại môn), quan hệ ngoại giao.

Người chơi có thể gia nhập, phản bội, ly khai hoặc tự thành lập thế lực.

---

## 6. Hệ thống Tu luyện

- Khai Không Khiếu bằng **Hi Vọng Cổ**.  
- Hấp thụ Chân Nguyên để đột phá.  
- Tư chất quyết định dung lượng và tốc độ.  
- 5c Đỉnh phong → Thăng Tiên (Phá Khiếu → Nạp Ba Khí → Độ Kiếp).  
- Tiên Khiếu = tiểu thế giới, tự sản sinh Tiên Nguyên.  
- Nhân Khí quyết định phẩm chất Tiên Khiếu.  
- Cảnh giới cao hơn có thể mở rộng Tiên Khiếu thành Phúc Địa / Động Thiên.

---

## 7. Hệ thống Cổ Trùng

### Phân loại
- **Phàm Cổ:** 1c – 5c  
- **Tiên Cổ:** 6c – 9c  

### Mỗi Cổ Trùng gồm
- Tên  
- Rank  
- Đại Đạo thuộc về  
- Thuộc tính  
- Tiêu hao Chân Nguyên / Tiên Nguyên  
- Cooldown  
- Điều kiện nuôi / sử dụng  
- Nhánh tiến hóa  
- Skill  
- Icon & Animation  

### Mục tiêu dài hạn
- ≥ 300 Phàm Cổ  
- ≥ 100 Tiên Cổ  
- Hàng trăm công thức luyện Cổ  
- Hệ thống tiến hóa nhiều nhánh + biến dị  
- **Cổ Trùng Bản Mệnh** cực kỳ quan trọng khi thăng tiên  

Người chơi có thể: thu phục, nuôi dưỡng, luyện, tiến hóa, trang bị, phối hợp nhiều Cổ để tạo lối chơi khác nhau.

---

## 8. Hệ thống Chiến đấu (Tóm tắt)

- Realtime Combat  
- Skill Combo  
- Dodge / Dash  
- Buff / Debuff / Crowd Control  
- Triệu hồi Cổ Trùng  
- Phối hợp nhiều Cổ  
- Boss nhiều giai đoạn + AI thay đổi chiến thuật  
- Quái biết né, truy đuổi, phối hợp  

Combat nhấn mạnh mưu lược và sử dụng Cổ Trùng đúng cách hơn là chỉ số thuần túy.

---

## 9. Kinh tế & Sinh tồn

- Tiền tệ chính + Nguyên Thạch / Tiên Nguyên Thạch  
- Mua bán, chợ, đấu giá  
- Thu thập tài nguyên, trồng dược, săn bắn, nấu ăn, chế tạo  
- Luyện Cổ cần nguyên liệu và công thức  
- Có thể mở thương điếm, tham gia thương hội  
- Kinh tế bị ảnh hưởng bởi chiến tranh, thiên tai, sự kiện thế giới  

---

## 10. NPC & Xã hội

Mỗi NPC có:
- Tính cách  
- Nghề nghiệp  
- Lịch sinh hoạt hàng ngày  
- Quan hệ (bạn, thù, yêu, gia đình…)  
- Mục tiêu riêng  
- Có thể già đi, sinh con, chết, bị giết  
- Có thể trở thành Boss hoặc nhân vật quan trọng  

NPC tự tu luyện, tranh đoạt tài nguyên, kết hôn, phản bội… Thế giới simulation mạnh.

---

## 11. Triết lý thiết kế dài hạn

- Người chơi hoàn toàn tự do lựa chọn con đường.  
- Mọi hành động đều có hậu quả thực tế và lâu dài.  
- Thế giới tiếp tục vận hành ngay cả khi người chơi không tương tác.  
- Mục tiêu dài hạn: Từ kẻ trắng tay → xây dựng thế lực → chạm đến đỉnh cao Đại Đạo và trường sinh.  
- Game được thiết kế để phát triển lâu dài như Terraria + Stardew Valley + RimWorld + Hero’s Adventure.

---

**Kết thúc Phase 1 – Complete World Design Document (Version 2.0)**

File này chứa toàn bộ nền tảng thế giới, lịch sử, địa lý, thế lực, tu luyện và hệ thống cốt lõi của **Thiên Cổ**.

---

*Sẵn sàng chuyển sang Phase 2: Technical Design, Database, Architecture, Save System khi được xác nhận.*
