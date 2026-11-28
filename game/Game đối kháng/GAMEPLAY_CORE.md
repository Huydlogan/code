# ARENA LEGENDS – Gameplay Core v0.2 (Giai đoạn 1–2: Combat Prototype + Combat System)

Bản này là bước tiếp theo của tài liệu nghiên cứu: biến concept thành số liệu cụ thể để chơi thử.
Mọi con số dưới đây **đã được cài vào `prototype/index.html`** (các hằng `R`, `CHARS`, `WEAPONS`). Khi chỉnh cân bằng, sửa ở code rồi cập nhật lại bảng này.

Đơn vị thời gian: **frame (60 frame = 1 giây)**. Tầm đánh: pixel, tính từ mép thân nhân vật.

## 1. Phạm vi prototype

| Hạng mục | Đã có (GĐ 1–2) | Để sau |
|---|---|---|
| Nhân vật | Warrior, Guardian | 4 lớp còn lại |
| Vũ khí | Kiếm, Rìu | Thương, Song đao, Trượng, Quyền giáp |
| Kỹ năng | 3 kỹ năng / vũ khí (tấn công, phòng thủ, chiến thuật) + 1 Ultimate | Tự chọn bộ kỹ năng trước trận, nội tại |
| Phòng thủ | Đỡ, Parry, Né, Phá thủ, Counter Hit, **Combo Breaker** | Feint, Grab |
| Đấu trường | 1 sàn phẳng có tường | Hazard, tương tác, biến đổi |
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

Phím chung: `B` bật/tắt CPU cho P2 (ở màn chọn), `` ` `` hiện hitbox và frame, `Esc` về màn chọn.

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

| | Warrior | Guardian |
|---|---|---|
| Tốc độ đi | 4,2 px/frame | 3,4 px/frame |
| Lực nhảy | 13 | 11,5 |
| Nội tại | +15% năng lượng khi đánh trúng | −12% sát thương nhận |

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

## 8. Trận đấu mẫu (kịch bản thử nghiệm)

Warrior/Kiếm (P1) đấu Guardian/Rìu (P2):

1. **Thăm dò**: P1 giữ khoảng cách ngoài tầm 85 của rìu. P2 đánh nhát 1 (9 frame khởi động); P1 thấy và parry → P2 choáng 34 frame.
2. **Trừng phạt**: P1 đánh 1 → 2 → 3 (hất tung) → nhảy → đánh trên không. Khoảng 45 + 44 + 61 + 32 ≈ **180 dmg** sau scaling, Guardian còn giảm thêm 12%.
3. **Đổi nhịp**: P2 học được, chuyển sang giữ đỡ. P1 dùng Phá thủ (S+F) → P2 choáng 45 frame → P1 nối Sword Dash.
4. **Đáp trả**: P2 đoán P1 sẽ Phá thủ tiếp, đánh nhát 1 vào frame khởi động → **Counter Hit** → hủy sang Earth Splitter.
5. **Cao trào**: P2 đầy năng lượng. P1 đã quen parry nhưng Ultimate không parry được, nên phải đỡ (mất 25%) hoặc né đúng lúc.

Mục tiêu đo khi chơi thử: một chuỗi trừng phạt tối đa không vượt ~30% máu; một hiệp kéo dài 30–60 s; người mới hiểu vòng khắc chế trong vòng 5 phút.

## 9. Câu hỏi cần trả lời sau khi chơi thử

- Cửa sổ parry 8 frame quá dễ hay quá khó? Có nên giảm còn 6?
- Rìu có quá chậm so với kiếm không (đánh 1: 9 so với 5 frame)?
- Trần combo 8 hit có tạo cảm giác bị cắt ngang không?
- Combo Breaker 50 năng lượng có quá rẻ không? Người bị combo hay dùng nó trước khi đủ 100 để tung Ultimate?
- Chain Hook + combo rìu có khiến Rìu khắc chế Kiếm (Blade Wave) quá mạnh ở tầm xa không?
- Iron Skin 3 s có khiến Rìu chỉ cần đánh đổi đòn thay vì đọc đối thủ không?
