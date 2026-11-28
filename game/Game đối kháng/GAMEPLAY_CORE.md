# ARENA LEGENDS – Gameplay Core v0.5 (Giai đoạn 1–5: Prototype, Combat System, Content, Progression, Multiplayer)

Bản này là bước tiếp theo của tài liệu nghiên cứu: biến concept thành số liệu cụ thể để chơi thử.
Mọi con số dưới đây **đã được cài vào `prototype/index.html`** (các hằng `R`, `CHARS`, `WEAPONS`). Khi chỉnh cân bằng, sửa ở code rồi cập nhật lại bảng này.

Đơn vị thời gian: **frame (60 frame = 1 giây)**. Tầm đánh: pixel, tính từ mép thân nhân vật.

## 1. Phạm vi prototype

| Hạng mục | Đã có (GĐ 1–5) | Để sau |
|---|---|---|
| Nhân vật | Warrior, Guardian, Mage, Assassin, Monk, Ranger | Awakening, skin |
| Vũ khí | Kiếm, Rìu, Thương, Song đao, Trượng, Quyền giáp | Biến thể đòn của từng vũ khí, Weapon Evolution |
| Kỹ năng | 3 kỹ năng / vũ khí (tấn công, phòng thủ, chiến thuật) + 1 Ultimate | Tự chọn bộ kỹ năng trước trận, nội tại |
| Phòng thủ | Đỡ, Parry, Né, Phá thủ, Counter Hit, **Combo Breaker** | Feint, Grab |
| Đấu trường | 4 đấu trường: cơ bản, nguy hiểm, biến đổi, đặc biệt | Đấu trường tương tác (vật thể phá hủy, công tắc) |
| Hiệu ứng | Tia lửa khi trúng/đỡ/parry, rung màn hình, hitstop | Âm thanh, animation thật |
| Tiến trình | Cấp/XP, xu, mở khóa theo cấp, nhiệm vụ, trang phục; lưu trên máy | Thành thạo theo nhân vật/vũ khí, biến thể kỹ năng |
| Chế độ | 2 người cùng máy, đấu CPU, **xếp hạng** (Elo, đấu CPU), **trực tuyến 1v1** (P2P) | Ghép trận tự động, bảng xếp hạng chung, phần thưởng mùa – cần máy chủ |
| Chế độ | 2 người cùng máy, hoặc đấu với CPU | Online, xếp hạng |

## 2. Điều khiển

| Hành động | P1 | P2 |
|---|---|---|
| Di chuyển / Nhảy | A D / W | ← → / ↑ |
| Tấn công | F | Numpad1 hoặc `.` |
| Kỹ năng 1 (tấn công) | G | Numpad2 hoặc `/` |
| Kỹ năng 2 (phòng thủ) | lùi + G | lùi + Kỹ năng |
| Kỹ năng 3 (chiến thuật) | S + G | ↓ + Kỹ năng |
| Combo Breaker | H khi đang bị combo | Phòng thủ khi đang bị combo |
| Phòng thủ (giữ = đỡ, chạm đúng lúc = parry) | H | Numpad3 hoặc Shift phải |
| Chiêu cuối | T | Numpad5 hoặc `'` |
| Phá thủ | S + F | ↓ + Tấn công |
| Né (lăn lùi) | S + H | ↓ + Phòng thủ |

Phím chung: `B` bật/tắt CPU cho P2, `N` đổi đấu trường, `P` mở hồ sơ, `M` bật/tắt xếp hạng, `O` đấu trực tuyến (ở màn chọn), `` ` `` hiện hitbox và frame, `Esc` về màn chọn.

## 3. Quy tắc chung (`R`)

| Thông số | Giá trị | Ghi chú |
|---|---|---|
| Máu | 1.000 HP | như nhau mọi nhân vật |
| Thời gian hiệp | 60 s | hết giờ: ai còn nhiều máu hơn thắng |
| Thể thức | Best of 3 | |
| Năng lượng | 0–100 | Ultimate tốn 100 |
| Năng lượng nhận | trúng đòn +8, bị trúng +5, đỡ +3 (cả hai), parry thành công +20 | |
| Cửa sổ parry | 8 frame đầu khi bấm Phòng thủ | |
| Khóa parry | 40 frame giữa hai lần parry | chống spam: bấm lại sớm chỉ ra đỡ thường |
| Thả đỡ | 10 frame hồi | cái giá của việc đoán sai |
| Parry thành công | kẻ tấn công choáng 34 frame | đủ để trừng phạt bằng combo |
| Né | 24 frame, bất tử frame 3–16, lùi 6 px/frame | |
| Combo Breaker | 50 năng lượng, từ hit thứ 2 của combo | bất tử 20 frame; đối thủ trong 220 px bị đẩy văng, choáng 24 frame |
| Giáp (Iron Skin) | nhận 70% sát thương, không bị choáng | Ultimate xuyên giáp |

## 4. Combat Trinity – bảng xử lý va chạm

Khi một đòn chạm đối thủ, kết quả được quyết định theo thứ tự sau:

| Đòn của A | Trạng thái của B | Kết quả |
|---|---|---|
| Phá thủ | Đang đỡ / đang parry / đang thả đỡ / Counter Stance | **PHÁ THỦ**: B mất máu, choáng 45–60 frame |
| Phá thủ | Đứng tự do | Đòn yếu: 60% sát thương, choáng 20 frame |
| Đòn cận chiến (không phải Ultimate) | Đang Counter Stance, quay mặt về A | **PHẢN KÍCH**: A trúng 100 dmg, bị hất tung; B hành động được ngay |
| Đòn thường / kỹ năng / đạn | Trong cửa sổ parry, quay mặt về A | **PHẢN ĐÒN**: A choáng 34 frame (đạn thì chỉ bị hủy), hitstop 14 frame |
| Đòn bất kỳ (trừ Ultimate) | Đang có Giáp | Nhận 70% sát thương, không bị choáng |
| Đòn bất kỳ | Đang đỡ, quay mặt về A | Bị chặn: blockstun, không mất máu (Ultimate gây 25%) |
| Đòn bất kỳ | Đang ở frame khởi động của một đòn | **COUNTER HIT**: +30% sát thương, +8 frame choáng |
| Đòn bất kỳ | Còn lại | Trúng đòn thường |

Kết quả là vòng khắc chế:
- **Tấn công nhanh thắng Phá thủ**: phá thủ khởi động 13–16 frame, đòn nhẹ (5–9 frame) ngắt được nó và ăn Counter.
- **Phá thủ thắng Phản đòn / Đỡ**.
- **Phản đòn thắng Tấn công**.
- **Né** vượt qua mọi thứ trong các frame bất tử, nhưng 8 frame cuối bị trừng phạt được.
- **Ultimate** không parry được, nhưng đỡ hoặc né được.
- **Counter Stance** là parry dài hơn nhưng có hồi: thua Phá thủ và đạn, đặt sai thì mất 20 frame hồi.
- **Đạn** (Blade Wave, Chain Hook) xuyên Counter Stance, nhưng parry hoặc đỡ được.

## 5. Combo và giới hạn

| Cấp | Cách thực hiện |
|---|---|
| 1 – Basic | Đánh → Đánh → Đánh (Kiếm 3 nhát, Rìu 2 nhát). Chỉ nối tiếp được khi nhát trước đã chạm. |
| 2 – Launcher | Nhát cuối chuỗi hất tung → nhảy → đánh trên không |
| 3 – Skill | Một đòn thường đã chạm → hủy vào Kỹ năng |
| 4 – Ultimate | Một đòn đã chạm → hủy vào Ultimate (khi đủ 100 năng lượng) |

Giới hạn chống combo vô hạn:
- **Damage scaling**: nhát thứ n chỉ gây `max(30%, 100% − 12%·(n−1))` sát thương.
- **Hitstun giảm dần**: `max(6, hitstun − 2·(n−1))` frame.
- **Trần combo**: đến hit thứ 8, đối thủ bị đánh văng và không trúng thêm đòn nào cho đến khi đứng dậy.
- Bị đánh trên không: nảy lên nhẹ, chỉ hồi lại khi chạm đất.
- **Combo Breaker (Bứt phá)**: từ hit thứ 2, bấm Phòng thủ và tốn 50 năng lượng để thoát combo. Năng lượng dùng chung với Ultimate, nên mỗi lần thoát combo là một lựa chọn đánh đổi.

## 6. Nhân vật

| Nhân vật | Tốc độ đi | Nhảy | Nội tại |
|---|---|---|---|
| Warrior | 4,2 | 13 | +15% năng lượng khi đánh trúng |
| Guardian | 3,4 | 11,5 | −12% sát thương nhận |
| Mage | 3,6 | 12 | +20% sát thương đạn; nhận +5% sát thương |
| Assassin | 5,0 | 13,5 | Né chỉ 18 frame (thường 24); nhận +10% sát thương |
| Monk | 4,4 | 13 | Cửa sổ parry 11 frame (thường 8) |
| Ranger | 4,0 | 12,5 | Hồi kỹ năng nhanh hơn 20% |

Nhân vật và vũ khí chọn độc lập (36 tổ hợp). Nội tại được thiết kế để hợp với một số vũ khí (Mage + Trượng, Ranger + Song đao…) nhưng không bắt buộc.

## 7. Frame data vũ khí

Cột: khởi động / đánh trúng / hồi (frame) · sát thương · tầm · choáng khi trúng / khi bị đỡ · đẩy lùi.

### Kiếm: nhanh, combo dài

| Đòn | Frame | Dmg | Tầm | Choáng / Đỡ | Ghi chú |
|---|---|---|---|---|---|
| Đánh 1 | 5 / 3 / 10 | 45 | 70 | 17 / 10 | |
| Đánh 2 | 5 / 3 / 12 | 50 | 70 | 18 / 10 | |
| Đánh 3 | 7 / 4 / 20 | 80 | 80 | 26 / 14 | hất tung |
| Trên không | 4 / 6 / 8 | 50 | 65 | 18 / 10 | |
| Phá thủ | 16 / 4 / 22 | 60 | 60 | phá thủ 45 | |
| KN1 Sword Dash | 8 / 10 / 18 | 90 | 60 | 24 / 12 | lao 13 px/frame, hồi 5 s |
| KN2 Counter Stance | 3 / 30 / 20 | 100 | – | 30 / – | thế phản kích 30 frame, hất tung, hồi 7 s |
| KN3 Blade Wave | 12 / – / 18 | 60 | ~560 | 18 / 10 | đạn 8 px/frame, sống 70 frame, hồi 6 s |
| Ult: Blade Storm | 6 / 8 / 30 | 260 | 120 | 50 / 24 | hất tung |

### Rìu: chậm, nặng, phá thủ mạnh

| Đòn | Frame | Dmg | Tầm | Choáng / Đỡ | Ghi chú |
|---|---|---|---|---|---|
| Đánh 1 | 9 / 4 / 16 | 75 | 85 | 20 / 14 | |
| Đánh 2 | 11 / 5 / 24 | 110 | 90 | 28 / 18 | hất tung |
| Trên không | 7 / 6 / 12 | 80 | 75 | 20 / 14 | |
| Phá thủ | 13 / 5 / 20 | 90 | 75 | phá thủ 60 | nhanh và mạnh hơn kiếm |
| KN1 Earth Splitter | 16 / 6 / 22 | 130 | 160 | 30 / 16 | đập đất tầm xa, hồi 6 s |
| KN2 Iron Skin | 10 / – / 12 | – | – | – | giáp 3 s, hồi 12 s |
| KN3 Chain Hook | 14 / – / 24 | 40 | ~330 | 26 / 12 | móc 11 px/frame, kéo đối thủ về trước mặt, hồi 8 s |
| Ult: Berserk Smash | 8 / 8 / 34 | 320 | 130 | 50 / 28 | hất tung |

### Thương: tầm xa nhất, kiểm soát khoảng cách

| Đòn | Frame | Dmg | Tầm | Choáng / Đỡ | Ghi chú |
|---|---|---|---|---|---|
| Đánh 1 | 7 / 3 / 13 | 50 | 105 | 17 / 11 | |
| Đánh 2 | 8 / 3 / 20 | 70 | 110 | 24 / 14 | hất tung |
| Trên không | 6 / 5 / 10 | 55 | 90 | 18 / 10 | |
| Phá thủ | 15 / 4 / 22 | 60 | 90 | phá thủ 45 | |
| KN1 Piercing Thrust | 10 / 8 / 20 | 85 | 110 | 22 / 12 | lao 10 px/frame, hồi 5,5 s |
| KN2 Sweep Guard | 3 / 26 / 22 | 80 | – | 26 / – | thế phản kích, đẩy văng xa, hồi 7 s |
| KN3 Spear Barrage | 12 / 14 / 22 | 110 | 120 | 28 / 16 | hồi 7 s |
| Ult: Dragon Lance | 8 / 8 / 32 | 270 | 170 | 50 / 24 | hất tung |

### Song đao: nhanh nhất, combo dài, sát thương mỗi nhát thấp

| Đòn | Frame | Dmg | Tầm | Choáng / Đỡ | Ghi chú |
|---|---|---|---|---|---|
| Đánh 1–3 | 3–4 / 2 / 7–8 | 28 / 30 / 32 | 50 | 14–15 / 8 | |
| Đánh 4 | 5 / 3 / 16 | 55 | 55 | 22 / 12 | hất tung |
| Trên không | 3 / 5 / 6 | 35 | 50 | 16 / 8 | |
| Phá thủ | 17 / 4 / 24 | 45 | 50 | phá thủ 40 | yếu nhất |
| KN1 Shadow Rush | 6 / 10 / 14 | 70 | 50 | 22 / 10 | lao 15 px/frame, hồi 4,5 s |
| KN2 Phantom Step | 6 / – / 10 | – | – | – | dịch chuyển ra sau lưng đối thủ, hồi 7 s |
| KN3 Throwing Knives | 8 / – / 12 | 40 | ~585 | 14 / 8 | đạn 13 px/frame, hồi 5 s |
| Ult: Phantom Slash | 5 / 10 / 28 | 240 | 90 | 50 / 22 | hất tung |

### Trượng phép: đánh tầm xa, giữ khoảng cách

| Đòn | Frame | Dmg | Tầm | Choáng / Đỡ | Ghi chú |
|---|---|---|---|---|---|
| Đánh 1 | 7 / 4 / 14 | 45 | 80 | 17 / 11 | |
| Đánh 2 | 9 / 4 / 20 | 60 | 85 | 22 / 14 | đẩy lùi xa, không hất tung |
| Trên không | 6 / 6 / 10 | 45 | 70 | 16 / 10 | |
| Phá thủ | 16 / 4 / 24 | 55 | 70 | phá thủ 45 | |
| KN1 Arcane Bolt | 10 / – / 16 | 70 | ~800 | 20 / 12 | đạn 10 px/frame, hồi 4 s |
| KN2 Frost Shield | 8 / – / 10 | – | – | – | giáp 2,5 s, hồi 12 s |
| KN3 Energy Nova | 14 / 6 / 24 | 90 | 120 | 26 / 14 | đẩy văng mạnh, hồi 7 s |
| Ult: Meteor Strike | 12 / 10 / 30 | 280 | 220 | 50 / 26 | tầm xa nhất, khởi động chậm nhất |

### Quyền giáp: áp sát, hất tung, phá thủ mạnh

| Đòn | Frame | Dmg | Tầm | Choáng / Đỡ | Ghi chú |
|---|---|---|---|---|---|
| Đánh 1–2 | 4 / 3 / 8–9 | 38 / 40 | 45 | 16 / 9 | |
| Đánh 3 | 6 / 4 / 18 | 70 | 50 | 26 / 13 | hất tung |
| Trên không | 4 / 5 / 8 | 45 | 45 | 18 / 10 | |
| Phá thủ | 12 / 5 / 18 | 75 | 55 | phá thủ 55 | phá thủ nhanh nhất |
| KN1 Meteor Punch | 9 / 8 / 18 | 95 | 50 | 28 / 14 | lao 12 px/frame, hất tung, hồi 5,5 s |
| KN2 Palm Counter | 2 / 24 / 18 | 90 | – | 30 / – | thế phản kích nhanh, hất tung, hồi 6 s |
| KN3 Ground Slam | 15 / 6 / 22 | 110 | 130 | 30 / 16 | hồi 7 s |
| Ult: Dragon Fist | 6 / 8 / 30 | 300 | 70 | 55 / 26 | hất tung |

## 8. Đấu trường

| Đấu trường | Dạng | Quy tắc |
|---|---|---|
| Training Grounds | Cơ bản | Sàn phẳng, không bẫy. Dùng cho xếp hạng. |
| Lava Forge | Nguy hiểm | Hai mép rộng 120 px là dung nham: đứng trên đó mất 25 HP/giây. Bị dồn vào góc trở nên rất nguy hiểm. |
| Collapsing Bridge | Biến đổi | Từ giây 20, hai đầu cầu sụp dần trong 20 giây. Biên mỗi bên lùi từ x=30 vào x=170, nên sân hẹp từ 900 px còn 620 px. |
| Sky Temple | Đặc biệt | Trọng lực 0,38 (thường 0,6), combo trên không dài hơn. Năng lượng tự hồi 4/giây. |

Đấu trường tương tác (cột đá phá được, công tắc bẫy) để sau, vì cần thêm hệ thống vật thể.

## 9. Tiến trình

Nguyên tắc từ tài liệu nghiên cứu: **tiến trình tạo sự đa dạng, không tạo khoảng cách sức mạnh**. Vì vậy không có nâng cấp máu, sát thương hay phòng thủ. Người chơi lâu năm chỉ có nhiều lựa chọn hơn, không mạnh hơn.

Hồ sơ thuộc về P1 và được lưu trong trình duyệt (`localStorage`, khóa `arenaLegends.profile.v1`). Dữ liệu lưu được kiểm tra khi tải; nếu hỏng hoặc sai thì dùng hồ sơ mới. Ở màn chọn bấm `P` để mở hồ sơ.

### Thưởng cuối trận

| | XP | Xu |
|---|---|---|
| Thắng trận | 100 | 50 |
| Thua trận | 40 | 20 |
| Mỗi hiệp thắng | +10 | – |
| Mỗi nhiệm vụ hoàn thành | +50 | +60 |

Lên cấp cần `100 × cấp hiện tại` XP: cấp 1→2 cần 100, cấp 2→3 cần 200…

### Mở khóa theo cấp

| Cấp | Nhân vật | Vũ khí |
|---|---|---|
| 1 | Warrior, Guardian | Kiếm, Rìu |
| 2 | | Thương |
| 3 | Mage | |
| 4 | | Song đao |
| 5 | Assassin | |
| 6 | | Trượng |
| 7 | Monk | |
| 8 | | Quyền giáp |
| 9 | Ranger | |

Màn chọn bỏ qua nội dung chưa mở. CPU vẫn có thể dùng nội dung bị khóa, để người chơi thấy trước thứ mình sắp mở. Cả 4 đấu trường đều mở sẵn.

### Nhiệm vụ

Luôn có 3 nhiệm vụ đang mở. Tiến độ cộng dồn qua nhiều trận. Nhiệm vụ nào xong thì được thay bằng nhiệm vụ tiếp theo trong vòng, không trùng nhiệm vụ đang mở.

Thắng 1 trận · Phản đòn 5 lần · Gây 3 Counter Hit · Phá thủ 3 lần · Dùng Bứt phá 2 lần · Đạt combo 5 hit (tính combo dài nhất, không cộng dồn) · Đánh trúng chiêu cuối 2 lần · Chơi 3 trận.

### Trang phục

Trang phục chỉ đổi màu nhân vật của P1. Đã mua thì dùng được cho mọi nhân vật.

| Trang phục | Giá |
|---|---|
| Mặc định | 0 |
| Hoàng kim, Bóng đêm | 150 xu |
| Băng giá, Hồng ngọc | 200 xu |

## 10. Xếp hạng và trực tuyến

### Xếp hạng (phím `M`)

- Đấu với CPU, luôn ở **Training Grounds**, vì tài liệu yêu cầu xếp hạng dùng sân cân bằng.
- Điểm Elo bắt đầu từ 1000. Mỗi trận cộng hoặc trừ theo công thức `32 × (kết quả − kỳ vọng)`. CPU xếp hạng mang cùng số điểm với người chơi, nên mỗi trận là ±16.
- Độ khó CPU tăng theo điểm, từ 0% ở 900 điểm lên 100% ở 1600 điểm. CPU khó hơn ra quyết định nhanh hơn (cứ 2–10 frame một lần, thay vì 10–18) và parry nhiều hơn (55% thay vì 15% khi thấy đòn).
- Trận xếp hạng vẫn có thưởng XP, xu và nhiệm vụ như trận thường.

| Bậc | Điểm |
|---|---|
| Đồng | < 1100 |
| Bạc | 1100 |
| Vàng | 1250 |
| Bạch kim | 1400 |
| Kim cương | 1550 |

### Đấu trực tuyến 1v1 (phím `O`)

- **Kết nối:** WebRTC nối thẳng hai máy, không cần máy chủ game. Hai người trao đổi "mã kết nối" bằng tay qua tin nhắn: chủ phòng tạo mã, khách dán mã rồi gửi lại mã trả lời, chủ phòng dán mã trả lời.
- **Mô phỏng lockstep:** mỗi máy tự chạy cùng một trận. Qua mạng chỉ gửi phím bấm (1 byte mỗi frame). Phím có độ trễ 3 frame (50 ms) để chịu được độ trễ mạng; nếu chưa nhận được phím của đối thủ thì game chờ.
- **Điều khiển:** mỗi người dùng bộ phím của P1 trên máy mình. Chủ phòng là P1 và chọn đấu trường; khách là P2.
- **Chống gian lận:**
  - Cứ 60 frame (1 giây), hai máy so mã băm trạng thái trận (vị trí, máu, năng lượng, trạng thái, đồng hồ, tỉ số). Nếu khác nhau, trận bị hủy và không ai được tính thắng.
  - Mọi tin nhắn mạng và mã kết nối đều được kiểm tra đúng dạng, đúng phạm vi trước khi dùng.
- **Giới hạn hiện tại:**
  - Chỉ có máy chủ STUN công cộng, chưa có TURN: hai mạng NAT chặt có thể không nối được.
  - Chưa có ghép trận tự động hay bảng xếp hạng chung, vì cả hai đều cần máy chủ.
  - Mỗi máy đọc phím theo nhịp màn hình riêng, nên khi một bên bị giật thì cả trận chậm theo.

### Hiệu suất

- Vòng lặp mô phỏng cố định 60 bước mỗi giây, tách khỏi tốc độ vẽ.
- Giới hạn 300 hạt hiệu ứng cùng lúc.

## 11. Trận đấu mẫu (kịch bản thử nghiệm)

Warrior/Kiếm (P1) đấu Guardian/Rìu (P2):

1. **Thăm dò**: P1 giữ khoảng cách ngoài tầm 85 của rìu. P2 đánh nhát 1 (9 frame khởi động); P1 thấy và parry → P2 choáng 34 frame.
2. **Trừng phạt**: P1 đánh 1 → 2 → 3 (hất tung) → nhảy → đánh trên không. Khoảng 45 + 44 + 61 + 32 ≈ **180 dmg** sau scaling, Guardian còn giảm thêm 12%.
3. **Đổi nhịp**: P2 học được, chuyển sang giữ đỡ. P1 dùng Phá thủ (S+F) → P2 choáng 45 frame → P1 nối Sword Dash.
4. **Đáp trả**: P2 đoán P1 sẽ Phá thủ tiếp, đánh nhát 1 vào frame khởi động → **Counter Hit** → hủy sang Earth Splitter.
5. **Cao trào**: P2 đầy năng lượng. P1 đã quen parry nhưng Ultimate không parry được, nên phải đỡ (mất 25%) hoặc né đúng lúc.

Mục tiêu đo khi chơi thử: một chuỗi trừng phạt tối đa không vượt ~30% máu; một hiệp kéo dài 30–60 s; người mới hiểu vòng khắc chế trong vòng 5 phút.

## 12. Câu hỏi cần trả lời sau khi chơi thử

- Cửa sổ parry 8 frame quá dễ hay quá khó? Có nên giảm còn 6?
- Rìu có quá chậm so với kiếm không (đánh 1: 9 so với 5 frame)?
- Trần combo 8 hit có tạo cảm giác bị cắt ngang không?
- Combo Breaker 50 năng lượng có quá rẻ không? Người bị combo hay dùng nó trước khi đủ 100 để tung Ultimate?
- Chain Hook + combo rìu có khiến Rìu khắc chế Kiếm (Blade Wave) quá mạnh ở tầm xa không?
- Iron Skin 3 s có khiến Rìu chỉ cần đánh đổi đòn thay vì đọc đối thủ không?
- Monk + Song đao có quá khó bị đánh trúng (parry 11 frame, Phantom Step)?
- Mage + Trượng (Arcane Bolt 84 dmg, hồi 4 s) có quá mạnh khi bắn từ xa không?
- Lava Forge 25 HP/giây có đủ để người chơi sợ bị dồn vào góc không?
- Mở hết nội dung (cấp 9) mất khoảng 15–20 trận. Như vậy là quá nhanh hay quá chậm?
- Nhiệm vụ có khiến người chơi chơi lệch đi (chỉ chờ parry để làm nhiệm vụ) không?
- Độ trễ phím 3 frame khi chơi trực tuyến có làm cửa sổ parry 8 frame quá khó không? Có cần rollback netcode không?
- CPU ở mức khó nhất (1600 điểm) có đủ thử thách cho người chơi giỏi không?
