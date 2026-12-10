# Ghi chép Lab 9

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng ví dụ từ `ngay-09/tiep-nhan.csv` hoặc `ket-qua/so-dang-ky-lab.md`.

## Ba câu

- Đề xuất nào nhóm phân cấp khác nhau lúc đầu, và quy tắc nào giải quyết: Lúc đầu nhóm có hai phương án khác nhau cho `T1 (BonusFit)` và `T2 (TomTat)`: với `T1`, có ý kiến băn khoăn giữa việc xếp `CAM` theo `CM5` (lo ngại thao túng tài xế) hoặc `CAP_2` theo luật Việt Nam; với `T2`, có ý kiến muốn nâng lên `CAP_3` vì dùng LLM bên ngoài có máy chủ tại Singapore. Quy tắc trong `du-lieu/quy-tac-phan-cap.md` giải quyết dứt điểm cả hai: `T1` không dùng kỹ thuật ẩn ép lái quá giờ nên không khớp `CM5`, nhưng khớp cả `R3a` (tài xế ở Ba Lan là người lao động theo EU AI Act Phụ lục III điểm 4(b)) và `R3b` (tự động quyết định mức thưởng/thu nhập), nên xếp `CAP_3` (`UB_AI;DPO`); còn `T2` chỉ tóm tắt để nhân viên chăm sóc khách hàng tự quyết nên không chạm `R3a`–`R3c`, chỉ khớp `R2a;R2c` nên xếp `CAP_2` với `RR_AI;DPO` đồng phê duyệt kèm `EV-DPIA` và `EV-NCC`.
- Nếu Ủy ban Quản trị AI chỉ có 30 phút mỗi tháng, sổ đăng ký và quy tắc phân cấp giúp Ủy ban thế nào: Theo `ket-qua/so-dang-ky-lab.md`, trong 4 đề xuất chỉ có đúng 1 hệ thống là `T1 (BonusFit, CAP_3)` phải trình Ủy ban Quản trị AI phê duyệt; `T3 (SacDien, CAP_1)` do chủ hệ thống (`CHU_HT`) tự duyệt, `T2 (TomTat, CAP_2)` do `RR_AI;DPO` duyệt, còn `T4 (GiongNoi, CAM)` bị `RR_AI` chặn ngay ở bước tiếp nhận (`TU_CHOI`) và chỉ báo cáo tóm tắt lên Ủy ban. Nhờ lọc bỏ 3/4 hồ sơ không cần lên cấp cao nhất, Ủy ban dùng trọn 30 phút để thách thức sâu hồ sơ có tác động lớn nhất tới thu nhập của 42.000 tài xế (`T1 BonusFit`). Ngoài ra, sổ đăng ký ghi rõ chủ sở hữu nghiệp vụ và mốc thẩm định lại (`2028-03` cho `T1`, `2029-02` cho `T2`) giúp Ủy ban theo dõi rủi ro suốt vòng đời thay vì chỉ duyệt một lần.
- Với BonusFit, bằng chứng nào khó có nhất, và vì sao: Với `T1 (BonusFit)`, khó hoàn thiện nhất là bộ **Báo cáo kiểm định độc lập (`EV-KD`) kèm kiểm định công bằng (`EV-CB`)** và **Đánh giá tác động của hệ thống AI (`EV-AIIA`)** (đi cùng thiết kế giám sát con người `EV-CN`). Nguyên nhân là hệ thống dự kiến gửi tự động mục tiêu và mức thưởng riêng cho khoảng 42.000 tài xế Việt Nam cùng tài xế Ba Lan mỗi thứ Hai mà không có bước duyệt từng mức, nên rất khó chứng minh trước khi triển khai rằng mô hình tối ưu "độ nhạy tiền thưởng" sẽ không gây phân biệt thu nhập bất công giữa các nhóm tài xế hay kích thích lái quá giờ an toàn. Hơn nữa CaseCo chưa có dữ liệu vận hành tại Ba Lan, nên Nhóm Kiểm định mô hình khó xác thực tính khái quát của mô hình nếu thiếu giai đoạn chạy thử có kiểm soát và cơ chế dừng khẩn cấp.

## Nguồn đã kiểm lại

- `du-lieu/tom-tat-bo-may-va-mrm.md` (Mô hình Ba tuyến IIA 2020, SR 11-7 và SR 26-2, Thông tư 83/2025/TT-NHNN, bài học vụ trợ cấp chăm sóc trẻ ở Hà Lan).
- `du-lieu/to-chuc.csv`, `du-lieu/vai-tro.csv`, `du-lieu/nguoi-phe-duyet.csv`, `du-lieu/bang-chung.csv`.
- `du-lieu/khung-chinh-sach-ai.md` và `du-lieu/ho-so-hoi-dong.md` (hồ sơ DriverFast v2).
- `du-lieu/quy-tac-phan-cap.md`, `du-lieu/de-xuat-tiep-nhan.md` và kết quả sinh tự động tại `ket-qua/so-dang-ky-lab.md`.
