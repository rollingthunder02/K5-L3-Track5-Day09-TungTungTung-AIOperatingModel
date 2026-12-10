# Tờ trả lời Lab 9 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

Nhóm: TungTungTung

## 1 · Đồng thuận

- Fleiss kappa: 0.49
- Khoảng tin cậy 95% (thấp, cao): 0.34, 0.60
- Đề xuất đồng thuận thấp nhất (mã): P05
- Cặp cấp hay bị nhầm nhất: CAP_2–CAP_1
- Sửa quy tắc nào, sửa câu chữ ra sao để các nhóm bớt lệch nhau: Làm rõ R2a–R2c và R1 bằng checklist bắt buộc. “Nếu không khớp cấp 3, chỉ cần có dữ liệu cá nhân, kết quả AI hiển thị cho khách hàng hoặc tài xế, tương tác với họ, hoặc sử dụng mô hình hay dịch vụ AI bên thứ ba thì xếp CAP_2. Công cụ dùng nội bộ vẫn phải kiểm tra từng tiêu chí. Chỉ xếp CAP_1 sau khi tất cả tiêu chí cấp cao hơn đã được kiểm tra và đều không khớp.” Bổ sung ví dụ cho R3b từ P05 XepCa (P_i = 0.32). “Gợi ý ca mà việc chấp nhận làm thay đổi thứ tự ưu tiên nhận cuốc của từng tài xế được coi là hỗ trợ quyết định ảnh hưởng thu nhập, kể cả khi tài xế có thể từ chối.”

## 2 · Hàng chờ

- Quá SLA khi một cửa (%): 96.67
- Quá SLA khi phân tầng (%): 0.00
- Hồ sơ còn tồn cuối năm khi một cửa: 48
- Sức chứa phiên Ủy ban tối thiểu để quá SLA dưới 10% (số, hoặc "không đạt"): không đạt
- Vì sao thêm sức chứa không cứu được mô hình một cửa: Tăng từ 6 lên 14 hồ sơ mỗi phiên giảm tồn đọng, nhưng mức quá SLA tốt nhất trong dải thử vẫn là 42.50%. Chu kỳ họp 30 ngày giữ nguyên, nên một hồ sơ cấp 1 nộp ngay sau phiên họp có thể chờ gần 30 ngày dù phiên sau còn chỗ, vượt SLA 7 ngày.

## 3 · Thách thức

- Tỷ lệ duyệt nửa đầu và nửa sau (%): 72.00, 100.00
- Câu hỏi trên mỗi hồ sơ giảm bao nhiêu lần: 10.93
- Số lần chấp nhận rủi ro sai thẩm quyền: 11
- Tỷ lệ phát hiện dẫn tới đổi mô hình (%): 15.00
- Thách thức thật hay đóng dấu, dựa vào số nào: Nửa cuối năm có dấu hiệu đóng dấu. Tỷ lệ duyệt lên 100.00% trong khi thời gian xem xét giảm từ 17.40 xuống 4.05 phút/hồ sơ và số câu hỏi giảm từ 3.28 xuống 0.30/hồ sơ. Cả năm, 6/40 phát hiện dẫn tới đổi mô hình và 11 lần chấp nhận rủi ro sai thẩm quyền, gồm 8 lần do chủ hệ thống và 3 lần do Phòng Rủi ro AI. Các chỉ số này đặt nghi vấn về chất lượng phản biện và quyền buộc khắc phục.

## 4 · Sổ và production

- Hệ thống quá hạn thẩm định lại (mã, cách nhau dấu phẩy): A03, A08, A13
- Hệ thống lệch phiên bản (mã): A05, A06, A11
- Hệ thống chạy production ngoài sổ (mã): A14, A15
- Phần sổ còn đúng (%): 33.33

Hai hệ thống đổi mục đích chưa thẩm định lại là A05 và A13. Sau khi gộp các loại sai lệch theo mã hệ thống, 6/9 mục trong sổ có ít nhất một sai lệch và 3/9 mục còn đúng.

## 5 · Governance theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 2, 4, 5, 6, 7, 8, 9, 12, 13
- Lý do ngắn cho từng đoạn:
  - **[2]** Nhật ký triển khai có hai hệ thống ngoài sổ (A14, A15) và chỉ 3/9 mục trong sổ còn đúng khi đối chiếu phiên bản, mục đích và hạn thẩm định lại. [Kết quả KT4](../../ket-qua/kt4-so-dang-ky.md)
  - **[4]** Tỷ lệ duyệt tăng và thời gian xét giảm đúng như biên bản, nhưng số câu hỏi cũng giảm từ 3.28 xuống 0.30/hồ sơ. Biên bản thiếu bằng chứng cho kết luận rằng chất lượng hồ sơ đã cải thiện. [Kết quả KT3](../../ket-qua/kt3-thach-thuc.md)
  - **[5]** Con số 40 đo lượng phát hiện. Chỉ 6/40 dẫn tới đổi mô hình, trong khi có 11 lần chấp nhận rủi ro sai thẩm quyền. Cần xét cả cách xử lý và quyền buộc khắc phục khi đánh giá hiệu quả kiểm định. [Kết quả KT3](../../ket-qua/kt3-thach-thuc.md)
  - **[6]** Phát hiện mức CAO F13 vẫn chưa xử lý. Trong 14 phát hiện mức CAO, 8 được chấp nhận rủi ro và 5 trong số 8 trường hợp đó có người chấp nhận sai thẩm quyền. [Dữ liệu phát hiện kiểm định](../../du-lieu/kiem-toan/phat-hien-kiem-dinh.csv) · [Kết quả KT3](../../ket-qua/kt3-thach-thuc.md)
  - **[7]** Quy trình tự điền làm mất bước Phòng Rủi ro AI phản biện EV-AIIA. EV-TDG là tự đánh giá rủi ro, còn EV-AIIA phải xem xét tác động tới con người và xã hội. [Danh mục bằng chứng](../../du-lieu/bang-chung.csv)
  - **[8]** Cho Nhóm Kiểm định báo cáo lên Giám đốc Công nghệ đặt bên kiểm định và bên xây mô hình dưới cùng người quản lý, trái quy tắc tách nhiệm vụ. [Quy tắc phân cấp](../../du-lieu/quy-tac-phan-cap.md)
  - **[9]** Kênh tiếp nhận dành cho nhân viên, khách hàng và tài xế chưa vận hành trong năm 2026. Số sự cố ghi nhận bằng 0 vì thế chưa đủ để kết luận về số sự cố thực tế.
  - **[12]** Hội đồng Đạo đức chưa họp trong năm. Việc thành lập chưa cho thấy Hội đồng đã xem xét hồ sơ, đưa ra khuyến nghị hay theo dõi việc thực hiện.
  - **[13]** A05 có chủ sở hữu là Trưởng phòng Quản lý rủi ro, một phòng thuộc Giám đốc Rủi ro. Đây là ngoại lệ đối với khẳng định cả năm hệ thống cấp 3 đều có chủ sở hữu nghiệp vụ ở tuyến 1. Sơ đồ cũng đặt Phòng Rủi ro AI và Nhóm Kiểm định dưới cùng Giám đốc Rủi ro, nên cần làm rõ cách bảo đảm giám sát độc lập cho A05. [Sổ đăng ký](../../du-lieu/kiem-toan/so-dang-ky-hien-hanh.csv) · [Sơ đồ tổ chức](../../du-lieu/to-chuc.csv)
