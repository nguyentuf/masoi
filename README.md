# 🐺 Ma Sói: Làng Huyền Bí (12 người, có NPC)

Game Ma Sói (Werewolf) chạy trong **một file HTML duy nhất**. Bạn chơi cùng 11 NPC có tính cách, trí nhớ và chiến thuật riêng. Không cần cài đặt, không cần mạng.

- **Phiên bản hiện tại:** `MaSoi_NPC_v31.html`
- **Cách chạy:** mở file bằng Chrome, Edge, Firefox hoặc Safari. Bật âm thanh để có trải nghiệm đủ nhất.

---

## 🎮 Cách chơi

Mỗi ván gồm các vòng **Đêm → Sáng → Thảo luận → Bỏ phiếu treo cổ**, lặp lại cho đến khi một phe thắng.

- **Đêm:** quản trò gọi lần lượt từng vai. Nếu bạn có chức năng đêm, màn hình hiện nút để bạn chọn.
- **Sáng:** thông báo ai chết đêm qua, NPC báo cáo, lộ vai hoặc nhận vai (có thể là nhận giả).
- **Thảo luận:** NPC tranh luận, tố cáo, bênh vực nhau. Bạn có thể chat để suy luận, nhận vai hoặc tố cáo.
- **Bỏ phiếu:** cả làng chọn 1 người để treo cổ.

---

## 🧙 Các vai trò

### Phe Sói
| Vai | Năng lực |
|---|---|
| 🐺 Sói thường | Cùng bầy chọn nạn nhân. Biết đồng đội, giả bất kỳ vai nào, bảo kê cho nhau, có thể liều cắn đồng đội làm vật tế. |
| 🧿 Sói nguyền | 1 lần nguyền nạn nhân thành Ma Sói thay vì giết (không nguyền được khi bầy đã có từ 4 Sói). Biết vai cũ của nạn nhân và có thể giả vai đó. |
| 🌫️ Sói sương mù | 1 lần (từ đêm 2) phủ sương mù: Tiên tri không soi ra, Cô bé không thấy gì. Thêm 1 lần tung sương để làng bỏ qua lượt treo khi một Sói sắp bị treo. |

### Phe Dân
| Vai | Năng lực |
|---|---|
| 🔮 Tiên tri | Mỗi đêm soi 1 người xem có phải Sói không. |
| 🧙‍♀️ Phù thủy | 1 bình Cứu, 1 bình Độc. |
| 🛡️ Bảo vệ | Mỗi đêm che 1 người khỏi bị Sói cắn (không trùng 2 đêm liền). |
| ⚔️ Hiệp sĩ | Cả ván có 1 lần dùng khiên che 1 người. Nếu bị Sói cắn chết, gươm rỉ sét đâm 1 Sói ngẫu nhiên, Sói đó chết vào sáng hôm sau nữa. |
| 🏹 Thợ săn | Khi chết (bị cắn hoặc bị treo) được bắn kéo theo 1 người. |
| 👧 Cô bé ti hí | Mỗi đêm hé nhẹ, nhìn kỹ hoặc ngủ để lén xem Sói. Bị phát hiện thì thành con mồi. |
| 🐕 Chó | Đêm 1 chọn 1 người làm "chủ". Chủ sống qua hết **đêm 3** thì Chó thành Già làng. Chủ chết trước đó thì Chó thành Ma Sói. |
| 👴 Già làng | Không được chia sẵn, chỉ có khi Chó thành công. Phiếu treo tính 2, cả làng biết là phe Dân. Chịu được 1 cú cắn đầu tiên. |
| 🧑‍🌾 Dân làng | Không có năng lực đêm, dựa vào suy luận. |

### Phe thứ ba (thắng một mình)
| Vai | Năng lực và điều kiện thắng |
|---|---|
| 🔥 Kẻ tẩm dầu | Mỗi đêm tẩm dầu 1 người hoặc châm lửa đốt tất cả người dính dầu. Dầu có 40% loang sang người bên cạnh mỗi đêm. Thắng khi cả làng dính dầu, hoặc còn tối đa 2 người và Sát thủ đã chết. |
| 🗡️ Sát thủ | Từ đêm 2, chọn 1 người và đoán vai. Đúng thì người đó chết, sai thì bị phản đòn (trừ lần sai đầu tiên). Sói cắn không giết được. Cứ 2 đêm phải ra tay ít nhất 1 lần. |
| 🤡 Kẻ ngốc | Thắng nếu bị cả làng treo cổ, chỉ tính từ Ngày 3 trở đi. |

---

## 👑 Các cơ chế đặc biệt

### Bầu Sói thủ lĩnh (đêm 1)
- Bầy Sói họp và **bỏ phiếu bầu 1 thủ lĩnh**. NPC bầu theo trí tuệ, độ gan và tính cách "Lãnh đạo". Hòa phiếu thì rút xăm.
- Nếu bạn là Sói, bạn thấy NPC nêu lý do bầu rồi tự chọn người bạn bầu (kể cả tự bầu mình).
- **Hiệu ứng thủ lĩnh:** còn sống thì mỗi đêm bầy có 30% cơ hội cắn chết 2 người.

### Sói cắn sói
- Bầy có thể hy sinh một đồng đội đang bị làng nghi nặng để làng rối loạn, rồi nhận công giả Phù thủy.
- Thủ lĩnh gần như không bao giờ bị hy sinh. Sói chỉ liều khi còn đường nhận công giả Phù thủy, và rất ngại khi chỉ còn 2 Sói.
- Sói bày mưu đêm đó là người đứng ra nhận công sáng hôm sau, đồng bọn bảo kê. Nếu Phù thủy thật đã lộ thì họ ép Phù thủy khai độc dược dùng vào ai.

### Fake role và nói đỡ
- Sói và Sói nguyền có thể nhận giả Tiên tri, Phù thủy, Bảo vệ, Thợ săn hoặc Cô bé ti hí, cùng lúc tối đa 2 Sói giả.
- Thủ lĩnh ít ra mặt giả vai hơn để tránh bị lộ rồi bị treo.
- Đồng đội Sói nói đỡ, bảo kê nhau. Dân làng cũng bênh người mình tin.
- Người bị bắt nói dối sẽ bị đánh dấu và mất uy tín.

### Sự kiện ngẫu nhiên
Tin đồn, Mất tích, Lời khai bí mật, Khủng hoảng, Đêm không trăng, Đêm trăng máu (Sói cắn 2 người) và Ánh trăng minh oan.

---

## 😱 Hiệu ứng kinh dị

Góc trái dưới có nút **😱 Kinh dị** để đổi giữa **Cực hạn, Vừa, Tắt** (lựa chọn được nhớ cho lần sau).

- **Có người chết:** máu bắn và ở lại màn hình, chữ máu chảy, bàn tay máu, nhiễu TV, màn hình đổi đen trắng.
- **Sói cắn:** vết cào, bóng sói lao qua, tiếng hú.
- **Ban đêm:** tiếng ù trầm, mắt trong bóng tối dõi theo con trỏ, bóng đen đứng ở rìa màn hình, mất điện, mặt ma áp sát.
- **Bỏ phiếu:** tim đập.
- **Sói thắng:** máu dâng ngập màn hình.

> ⚠️ Mức Cực hạn có nhiễu nhấp nháy, giật mình và âm thanh lớn. Nếu bạn nhạy cảm với ánh sáng hoặc âm thanh mạnh, hãy chọn **Tắt**. Trình duyệt đặt giảm chuyển động thì mặc định là Tắt.

---

## 📝 Lịch sử cập nhật gần đây

**v31**
- Chó chỉ thành Già làng sau **đêm 3** (trước đây là đêm 2).
- Kẻ tẩm dầu mạnh hơn (dầu loang 40%/đêm) và khó bị phát hiện hơn (để lại ít dấu vết, NPC ít nghi hơn nhiều).

**v30**
- Bầu Sói thủ lĩnh ở đêm 1 (hiệu ứng thủ lĩnh giữ nguyên).
- Nâng cấp Sói cắn sói và fake role: bảo vệ thủ lĩnh, kẻ bày mưu ra mặt, đồng bọn bảo kê mạnh hơn.
- **Sửa lỗi Hiệp sĩ:** trước đây nếu Bảo vệ đã chết hoặc ván không có Bảo vệ, lượt Hiệp sĩ bị bỏ qua. NPC suy luận đêm bình yên cũng tính đến khiên Hiệp sĩ, và Sói ngại cắn Hiệp sĩ đúng theo mô tả vai.
- Thêm lớp hiệu ứng kinh dị mới.

---

## 🔧 Ghi chú kỹ thuật

- Toàn bộ game nằm trong một file HTML (HTML + CSS + JavaScript), không cần máy chủ.
- Âm thanh được tổng hợp bằng Web Audio, không dùng file âm thanh ngoài.
- Cài đặt mức hiệu ứng kinh dị lưu bằng `localStorage` của trình duyệt.
