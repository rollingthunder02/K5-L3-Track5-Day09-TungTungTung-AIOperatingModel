# Ba sử dụng bị cấm cho chính sách AI của CaseCo · chu trình 2

> Mỗi mục trả lời ba câu: không được làm gì, vì sao, kiểm bằng cách nào. Gọi tên dữ liệu, quyết định hay hệ thống cụ thể của CaseCo.
> Xem ví dụ “chưa dùng được” và “dùng được” trong `du-lieu/khung-chinh-sach-ai.md`. Chạy `python3 scripts/kiem_cam.py`.

## Cấm 1

- Không được: dùng mô hình dự đoán độ nhạy với tiền thưởng, mức cần tiền hay thu nhập tuần của từng tài xế để hạ mức thưởng hoặc nâng mục tiêu số chuyến của riêng người đó xuống dưới mức chung của khu vực.
- Vì sao: tài xế càng cần tiền thì mô hình càng đoán họ chịu nhận thưởng thấp, nên người yếu thế nhất bị trả ít nhất. Đây là lợi dụng hoàn cảnh kinh tế của tài xế, gần với hành vi lợi dụng điểm yếu ở EU AI Act Điều 5. Luật chưa cấm rõ việc này, nên CaseCo tự cấm.
- Kiểm bằng cách: phiếu tiếp nhận có câu "kết quả có đổi thu nhập của từng người không". Khi kiểm định, Nhóm Kiểm định xem danh sách biến và so mức thưởng của từng tài xế với mức chung của khu vực. Kiểm toán nội bộ lấy mẫu bảng thưởng hằng quý, đếm số tài xế bị đặt dưới mức chung.

## Cấm 2

- Không được: để điểm của SafeScore, mô hình phát hiện gian lận hay bất kỳ mô hình nào tự động khóa tài khoản, giữ tiền cuốc hay ngừng giao cuốc cho một tài xế khi chưa có nhân viên xem lại trong 24 giờ.
- Vì sao: khóa tài khoản là mất thu nhập ngay trong ngày. Ngày 8 nhóm đã kết luận hai hệ thống này là rủi ro cao ở EU vì tự khóa. Vụ trợ cấp ở Hà Lan cho thấy nếu không có người xem lại thì người bị sai không có cách nào kêu.
- Kiểm bằng cách: mỗi lệnh khóa trong nhật ký hệ thống quản lý tài xế phải có mã nhân viên duyệt và giờ duyệt. Phòng Rủi ro AI rà soát nhật ký hằng tháng, đếm lệnh khóa không có người duyệt. Kiểm toán nội bộ đối chiếu lại mỗi quý.

## Cấm 3

- Không được: đưa dữ liệu cá nhân của khách hàng hay tài xế (tên, số điện thoại, biển số, nội dung khiếu nại, bản ghi âm, ảnh khuôn mặt) vào công cụ AI công cộng hay bản miễn phí chưa có trong sổ đăng ký AI, kể cả để thử nghiệm.
- Vì sao: khảo sát Ngày 7 tìm ra bốn công cụ shadow AI mà nhân viên đang dán dữ liệu khách vào. Dữ liệu đó ra khỏi CaseCo mà không có hợp đồng xử lý dữ liệu, không có hồ sơ chuyển ra nước ngoài theo Luật 91/2025.
- Kiểm bằng cách: công cụ nào chưa có trong sổ đăng ký thì bị chặn ở proxy công ty. Phòng Rủi ro AI xem nhật ký truy cập các tên miền AI hằng tháng. Mỗi năm chạy lại khảo sát shadow AI như Ngày 7 và đối chiếu kết quả với sổ đăng ký.
