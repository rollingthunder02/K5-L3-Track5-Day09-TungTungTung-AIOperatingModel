# Đánh giá tác động · T1 BonusFit · Lab 9 bước 5

> Bản rút gọn theo cấu trúc trong `du-lieu/tom-tat-danh-gia-tac-dong.md`. Thay mọi “…” bằng nội dung của nhóm.
> Mức nghiêm trọng và khả năng: 1 thấp, 2 vừa, 3 cao. Đảo ngược được: `CO`, `KHONG` hoặc `MOT_PHAN`.
> Chạy `python3 scripts/kiem_danh_gia.py`.

## 1. Hệ thống và bối cảnh

- Mục đích và quyết định hệ thống đưa ra: dự báo độ nhạy của từng tài xế với tiền thưởng, rồi tự đặt mục tiêu số chuyến và mức thưởng tuần riêng cho người đó. Đây là quyết định về thu nhập của một người cụ thể.
- Ai dùng kết quả, có người duyệt trước không: hệ thống thưởng gửi mục tiêu thẳng vào app tài xế mỗi thứ Hai. Không ai duyệt từng mức. Chủ hệ thống là Giám đốc Vận hành tài xế.
- Ai bị ảnh hưởng, bao nhiêu người, ở đâu: khoảng 42.000 tài xế ở Việt Nam, sau đó là tài xế ở Ba Lan khi mở dịch vụ. Gián tiếp là khách hàng và người đi đường, nếu tài xế lái quá sức để kịp mục tiêu.

## 2. Dùng lại từ DPIA

- Phần lấy từ DPIA Ngày 6 (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu): DPIA Ngày 6 của SafeScore đã có luồng dữ liệu chuyến từ app tài xế về kho tài xế ở TP.HCM, và chặng sao lưu hằng đêm sang Singapore cần hồ sơ chuyển dữ liệu ra nước ngoài. Cơ sở pháp lý cho việc xét thưởng là hợp đồng tài xế, với điều kiện hợp đồng ghi rõ chính sách thưởng. Biện pháp dùng lại: chỉ ghi GPS khi có chuyến, có thời hạn lưu, tài xế xem được từng khoản bị trừ và khiếu nại được với người thật.
- Phần DPIA không trả lời được, nên phải đánh giá thêm ở đây: DPIA chỉ hỏi dữ liệu có được xử lý đúng không. Nó không hỏi mô hình đặt thưởng có công bằng không, có đẩy tài xế lái quá giờ không, và tài xế có hiểu vì sao mình bị đặt mục tiêu khác người bên cạnh không. BonusFit còn dùng thu nhập tuần và giờ trực tuyến cho một mục đích mới là cá nhân hóa thưởng, nên DPO phải cập nhật DPIA chứ không dùng nguyên bản cũ.

## 3. Tác hại

| Tác hại | Ai chịu | Nghiêm trọng (1–3) | Khả năng (1–3) | Đảo ngược được |
|---|---|---|---|---|
| Tài xế bị mô hình đoán là "ít nhạy" hoặc đang cần tiền thì bị đặt mục tiêu cao và thưởng thấp, nên thu nhập tuần giảm | Tài xế phụ thuộc hoàn toàn vào thu nhập từ CaseCo | 3 | 2 | MOT_PHAN |
| Mục tiêu cá nhân đặt quá cao làm tài xế lái quá giờ an toàn để kịp, dẫn tới mệt và tai nạn | Tài xế, khách hàng, người đi đường | 3 | 2 | KHONG |
| Phân biệt gián tiếp: tài xế nữ, tài xế lớn tuổi, người ít giờ trực tuyến vì chăm con bị đặt mức khó hơn hoặc thưởng thấp hơn | Tài xế nữ, tài xế trên 50 tuổi | 2 | 2 | MOT_PHAN |
| Tài xế không biết vì sao mục tiêu của mình khác người khác, không có ai để khiếu nại | Mọi tài xế nhận mục tiêu | 2 | 3 | CO |

## 4. Quyền và lợi ích bị chạm tới

- Thu nhập và điều kiện làm việc: mức thưởng là một phần lớn thu nhập tuần của tài xế.
- Không bị phân biệt đối xử: Bộ luật Lao động 2019 cấm phân biệt theo giới tính, độ tuổi.
- An toàn tính mạng của tài xế và người khác trên đường.
- Được giải thích và được khiếu nại khi một quyết định tự động ảnh hưởng tới mình.
- Riêng tư: thu nhập và giờ trực tuyến bị dùng để suy ra hoàn cảnh tài chính của từng người.

## 5. Biện pháp

| Cho tác hại | Biện pháp | Người chịu trách nhiệm |
|---|---|---|
| Thu nhập giảm | Có sàn chung: không ai bị đặt mức thưởng thấp hơn mức chung của khu vực hay mục tiêu cao hơn mức chung (Cấm 1). Mô hình chỉ được dùng để cộng thêm thưởng | Giám đốc Vận hành tài xế |
| Lái quá giờ | Mục tiêu tuần không được vượt số chuyến làm được trong giới hạn giờ lái an toàn. App tự tắt nhận cuốc khi quá giờ, dù chưa đạt mục tiêu | Giám đốc Vận hành tài xế |
| Phân biệt gián tiếp | Kiểm định công bằng trước khi chạy: so mức thưởng và mục tiêu theo giới, nhóm tuổi; tỷ số dưới 0,8 thì không phát hành. Không dùng giới, tuổi hay biến thay thế làm đặc trưng | Trưởng bộ phận Thưởng và kỷ luật tài xế |
| Không giải thích, không khiếu nại được | App ghi mục tiêu tính từ những gì và có nút khiếu nại. Nhân viên trả lời trong 5 ngày làm việc và được sửa mục tiêu bằng tay | Trưởng nhóm Xử lý khiếu nại tài xế |

## 6. Rủi ro còn lại và đề xuất

- Rủi ro còn lại sau biện pháp: tác hại lái quá giờ vẫn ở mức nghiêm trọng 3 và không đảo ngược được, dù khả năng giảm còn 1 khi có giới hạn giờ. Sàn chung làm giảm tác hại thu nhập, nhưng tài xế được cộng thưởng ít vẫn có thể thấy bất công so với người bên cạnh.
- Đề xuất: CHAP_NHAN_CO_DIEU_KIEN
- Điều kiện hoặc lý do: BonusFit là cấp 3 (quyết định về thu nhập của từng người; ở EU là quản lý người lao động). Ủy ban Quản trị AI chỉ duyệt khi đủ năm điều: (1) có báo cáo kiểm định độc lập; (2) kiểm định công bằng đạt tỷ số ≥ 0,8; (3) DPO đã duyệt bản DPIA cập nhật; (4) sàn chung và giới hạn giờ đã chạy trong hệ thống; (5) chạy thử ba tháng ở một thành phố trước khi mở cho cả 42.000 tài xế. Ở Ba Lan chỉ chạy sau khi Pháp chế có ý kiến về nghĩa vụ rủi ro cao. Người ký đánh giá này: Giám đốc Vận hành tài xế. Trưởng phòng Rủi ro AI ký phần thách thức.
