# Đánh giá tác động · A08 Điểm an toàn lái xe (SafeScore) · capstone

> Bản rút gọn theo cấu trúc trong `du-lieu/tom-tat-danh-gia-tac-dong.md`. Thay mọi “…” bằng nội dung của nhóm.
> Mức nghiêm trọng và khả năng: 1 thấp, 2 vừa, 3 cao. Đảo ngược được: `CO`, `KHONG` hoặc `MOT_PHAN`.
> Nộp trước Checkpoint 2 (Ngày 10). Chạy `python3 scripts/kiem_danh_gia.py capstone/khung-ai/danh-gia-tac-dong.md`.

## 1. Hệ thống và bối cảnh

- Mục đích và quyết định hệ thống đưa ra: SafeScore chấm điểm an toàn lái xe hằng tuần cho từng tài xế, từ tốc độ, gia tốc và phanh gấp ghi qua app tài xế. Điểm dùng để xét thưởng và kỷ luật. Theo luồng dữ liệu ở Ngày 6, điểm thấp còn làm tài xế nhận ít cuốc hơn.
- Ai dùng kết quả, có người duyệt trước không: chủ hệ thống là Giám đốc Vận hành tài xế. Bộ phận Thưởng và kỷ luật tài xế xem điểm trước khi xét thưởng và kỷ luật, nhưng hệ thống xếp chuyến dùng điểm thẳng mà không có người duyệt.
- Ai bị ảnh hưởng, bao nhiêu người, ở đâu: toàn bộ tài xế đang hoạt động ở Việt Nam (khoảng 42.000 người, theo số tài xế ở phiếu BonusFit), và tài xế ở Ba Lan khi mở dịch vụ. Gián tiếp là khách hàng: điểm sai làm đẩy cuốc khỏi tài xế lái tốt.
- Vì sao chọn hệ thống này: trong sổ đăng ký, SafeScore là hệ thống cấp 3 (R3a: rủi ro cao ở EU theo Phụ lục III điểm 4(b); R3b: quyết định về thu nhập) ảnh hưởng tới nhiều người nhất mà chưa có kiểm định độc lập.

## 2. Dùng lại từ DPIA

- Phần lấy từ DPIA Ngày 6 (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu): DPIA Ngày 6 làm chung cho FaceCheck và SafeScore, kết luận chấp nhận có điều kiện. Dùng lại các phần sau:
  - Luồng dữ liệu: app tài xế ghi GPS, tốc độ, gia tốc về kho tài xế ở TP.HCM; mô hình tính điểm hằng tuần; điểm đi tới hệ thống xếp chuyến và bộ phận Thưởng và kỷ luật; kho sao lưu hằng đêm sang Singapore.
  - Cơ sở pháp lý: hợp đồng tài xế, với điều kiện hợp đồng ghi rõ chính sách thưởng theo điểm. Chỉ chạy mục đích xét thưởng. Giảm cuốc theo điểm và kỷ luật theo điểm dừng lại cho tới khi có cơ sở pháp lý.
  - Biện pháp bảo vệ dữ liệu: chỉ ghi GPS khi có chuyến; GPS thô lưu 6 tháng rồi xóa; có hồ sơ chuyển dữ liệu ra nước ngoài cho chặng sao lưu; tài xế xem được từng lần bị trừ điểm.
- Phần DPIA không trả lời được, nên phải đánh giá thêm ở đây: DPIA hỏi dữ liệu có được xử lý đúng không, còn ở đây phải hỏi điểm có đúng không và sai với ai. Cụ thể là: mô hình có nhầm phanh tránh người đi đường thành lái ẩu không, có chấm thấp hơn một cách có hệ thống những tài xế chạy đường xấu hay chạy ca đêm không, và tài xế có thay đổi cách lái theo hướng nguy hiểm hơn để giữ điểm không. DPIA đã ghi R4 (điểm an toàn sai) là rủi ro còn lại cao nhất, nhưng chưa đo nó.

## 3. Tác hại

| Tác hại | Ai chịu | Nghiêm trọng (1–3) | Khả năng (1–3) | Đảo ngược được |
|---|---|---|---|---|
| Điểm sai vì GPS lỗi hay phanh gấp để tránh tai nạn, làm tài xế mất thưởng, nhận ít cuốc hoặc bị kỷ luật | Tài xế lái an toàn nhưng gặp tình huống bất thường | 3 | 2 | MOT_PHAN |
| Điểm thấp có hệ thống cho tài xế chạy khu đường xấu, ngoại thành, ca đêm hay xe cũ, không phải vì họ lái ẩu | Tài xế ở ngoại thành, tài xế ca đêm, tài xế thu nhập thấp | 2 | 3 | MOT_PHAN |
| Tài xế tránh phanh gấp để giữ điểm, kể cả khi cần phanh, nên tai nạn tăng | Tài xế, khách hàng, người đi đường | 3 | 1 | KHONG |
| Tài xế không biết vì sao bị trừ điểm, và khiếu nại không ai trả lời | Mọi tài xế bị trừ điểm | 2 | 3 | CO |

## 4. Quyền và lợi ích bị chạm tới

- Thu nhập: thưởng và số cuốc nhận được phụ thuộc vào điểm.
- Không bị phân biệt đối xử: điểm không được thấp hơn chỉ vì khu vực hay ca làm.
- An toàn tính mạng của tài xế, khách hàng và người đi đường.
- Được giải thích và được khiếu nại khi bị trừ điểm hay bị kỷ luật.
- Riêng tư: vị trí và cách lái của tài xế bị theo dõi liên tục trong chuyến (phần này đã xử lý ở DPIA).

## 5. Biện pháp

| Cho tác hại | Biện pháp | Người chịu trách nhiệm |
|---|---|---|
| Điểm sai | Bỏ các sự kiện phanh gấp có va chạm tránh được hoặc có báo cáo sự cố; tài xế gửi video hành trình để xóa một lần trừ điểm. Không dùng điểm để giảm cuốc hay kỷ luật khi chưa có người xem lại (Cấm 2) | Giám đốc Vận hành tài xế |
| Lệch theo khu vực, ca làm | Kiểm định độc lập trước khi chạy ở Ba Lan: so điểm trung bình theo khu vực, ca làm, tuổi xe; chuẩn hóa điểm theo loại đường. Tỷ số giữa nhóm thấp nhất và cao nhất dưới 0,8 thì không phát hành | Trưởng bộ phận Thưởng và kỷ luật tài xế |
| Né phanh để giữ điểm | Theo dõi số vụ va chạm mỗi 1.000 chuyến trước và sau khi chạy SafeScore; tăng thì tạm dừng phần trừ điểm phanh gấp | Giám đốc Vận hành tài xế |
| Không giải thích, không khiếu nại được | App ghi từng lần bị trừ điểm, lúc nào, ở đâu, vì sao. Nút khiếu nại; nhân viên trả lời trong 5 ngày làm việc và được sửa điểm bằng tay | Trưởng nhóm Xử lý khiếu nại tài xế |

## 6. Rủi ro còn lại và đề xuất

- Rủi ro còn lại sau biện pháp: tác hại né phanh vẫn ở mức nghiêm trọng 3 và không đảo ngược được; ta chỉ biết nó xảy ra khi số va chạm đã tăng. Lệch theo khu vực giảm nhưng chưa biết giảm bao nhiêu cho tới khi kiểm định công bằng ở Ngày 10.
- Đề xuất: CHAP_NHAN_CO_DIEU_KIEN
- Điều kiện hoặc lý do: (1) ở Việt Nam, SafeScore chỉ dùng để xét thưởng như DPIA Ngày 6 đã giới hạn; phần giảm cuốc theo điểm trong hệ thống xếp chuyến phải tắt trước 2027-03; (2) Nhóm Kiểm định ký báo cáo kiểm định độc lập trước 2027-06, gồm kiểm định công bằng theo khu vực và ca làm; (3) chỉ mở ở Ba Lan khi Ủy ban Quản trị AI đã duyệt với đủ bằng chứng cấp 3 và Pháp chế đã có ý kiến về nghĩa vụ rủi ro cao trước 2/12/2027. Người ký: Giám đốc Vận hành tài xế. DPO ký phần dữ liệu, Trưởng phòng Rủi ro AI ký phần thách thức.
