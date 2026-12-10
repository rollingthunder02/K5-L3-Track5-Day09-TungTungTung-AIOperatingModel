# Ba sử dụng bị cấm cho chính sách AI của CaseCo · chu trình 2

> Mỗi mục trả lời ba câu: không được làm gì, vì sao, kiểm bằng cách nào. Gọi tên dữ liệu, quyết định hay hệ thống cụ thể của CaseCo.
> Xem ví dụ “chưa dùng được” và “dùng được” trong `du-lieu/khung-chinh-sach-ai.md`. Chạy `python3 scripts/kiem_cam.py`.

## Cấm 1

- Không được: Sử dụng dữ liệu giọng nói từ cuộc gọi tổng đài hoặc ảnh khuôn mặt từ hệ thống FaceCheck để suy luận cảm xúc, thái độ hay mức hài lòng của tài xế và nhân viên nhằm xếp ưu tiên cuốc xe, chấm điểm kỷ luật hoặc đánh giá hiệu suất (ngoại lệ duy nhất là phát hiện buồn ngủ vì an toàn giao thông đã được Ủy ban Quản trị AI duyệt riêng).
- Vì sao: Suy luận cảm xúc tại nơi làm việc bị cấm theo EU AI Act Điều 5(1)(f) khi CaseCo mở dịch vụ sang Ba Lan, đồng thời dữ liệu sinh trắc giọng nói và khuôn mặt thiếu độ tin cậy khoa học để đánh giá thái độ và xâm phạm nghiêm trọng quyền riêng tư của tài xế.
- Kiểm bằng cách: Phòng Rủi ro AI sàng lọc bắt buộc trên phiếu tiếp nhận (`EV-HS`) và sổ đăng ký AI; Nhóm Kiểm định mô hình rà soát danh sách biến và mục tiêu huấn luyện trong báo cáo kiểm định (`EV-KD`); DPO cùng Kiểm toán nội bộ đối chiếu nhật ký truy cập dữ liệu ghi âm tổng đài và kho ảnh FaceCheck định kỳ mỗi quý.

## Cấm 2

- Không được: Đưa trực tiếp các thuộc tính dân tộc, tôn giáo, quốc tịch hoặc biến thay thế cho chúng (như quê quán, họ, nơi cấp giấy tờ tùy thân) vào tập dữ liệu huấn luyện hay suy luận của DriverFast, SafeScore, hệ thống phát hiện cuốc xe gian lận và mọi mô hình ra quyết định về tuyển dụng, thưởng, khóa tài khoản hoặc hạn mức PayLater.
- Vì sao: Ngăn ngừa phân biệt đối xử hệ thống và tránh lặp lại bài học từ vụ trợ cấp chăm sóc trẻ ở Hà Lan (dùng quốc tịch làm dấu hiệu rủi ro); CaseCo chủ động đặt quy tắc nội bộ chặt hơn sàn pháp luật để bảo đảm công bằng cho tài xế và khách hàng.
- Kiểm bằng cách: Phòng Rủi ro AI kiểm tra danh mục dữ liệu đầu vào ngay tại phiếu tiếp nhận (`EV-HS`); Nhóm Kiểm định mô hình kiểm tra danh sách biến trong Datasheet (`EV-DS`), mã tiền xử lý và kết quả kiểm định công bằng (`EV-CB`) trước khi trình Ủy ban; thuộc tính nhạy cảm chỉ được lưu tách riêng để đo công bằng và bị kiểm toán nhật ký truy cập hằng năm.

## Cấm 3

- Không được: Dùng điểm số của mô hình SafeScore, mô hình phát hiện cuốc xe gian lận hoặc dữ liệu thu thập từ mạng xã hội, danh bạ ngoài nền tảng CaseCo để tự động khóa tài khoản tài xế, cắt quyền nhận cuốc hoặc tự động từ chối hồ sơ ứng tuyển trên DriverFast khi chưa có nhân viên nghiệp vụ xem lại trong 24 giờ và chưa có kênh khiếu nại.
- Vì sao: Chấm điểm từ hành vi ngoài nền tảng vi phạm lệnh cấm chấm điểm xã hội theo EU AI Act Điều 5(1)(c), còn việc để mô hình tự động tước cơ hội việc làm hay thu nhập mà không có con người rà soát sẽ gây thiệt hại sinh kế khó đảo ngược khi mô hình dự đoán sai.
- Kiểm bằng cách: Phòng Rủi ro AI kiểm tra nguồn dữ liệu và tài liệu thiết kế giám sát của con người (`EV-CN`) ở bước tiếp nhận và trước khi phê duyệt; Kiểm toán nội bộ lấy mẫu đối chiếu nhật ký khóa tài khoản và nhật ký xử lý hồ sơ hằng quý để xác nhận mọi quyết định bất lợi đều có mã nhân viên xem lại trong hạn 24 giờ.
