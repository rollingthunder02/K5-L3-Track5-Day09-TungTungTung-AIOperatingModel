# Ghi chép Lab 9

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng ví dụ từ `ngay-09/tiep-nhan.csv` hoặc `ket-qua/so-dang-ky-lab.md`.

## Ba câu

- Đề xuất nào nhóm phân cấp khác nhau lúc đầu, và quy tắc nào giải quyết: Lúc đầu nhóm có hai phương án khác nhau cho `T1 (BonusFit)` và `T2 (TomTat)`: với `T1`, có ý kiến băn khoăn giữa việc xếp `CAM` theo `CM5` (lo ngại thao túng tài xế) hoặc `CAP_2` theo luật Việt Nam; với `T2`, có ý kiến muốn nâng lên `CAP_3` vì dùng LLM bên ngoài có máy chủ tại Singapore. Quy tắc trong `du-lieu/quy-tac-phan-cap.md` giải quyết dứt điểm cả hai: `T1` không dùng kỹ thuật ẩn ép lái quá giờ nên không khớp `CM5`, nhưng khớp cả `R3a` (tài xế ở Ba Lan là người lao động theo EU AI Act Phụ lục III điểm 4(b)) và `R3b` (tự động quyết định mức thưởng/thu nhập), nên xếp `CAP_3` (`UB_AI;DPO`); còn `T2` chỉ tóm tắt để nhân viên chăm sóc khách hàng tự quyết nên không chạm `R3a`–`R3c`, chỉ khớp `R2a;R2c` nên xếp `CAP_2` với `RR_AI;DPO` đồng phê duyệt kèm `EV-DPIA` và `EV-NCC`.
- Nếu Ủy ban Quản trị AI chỉ có 30 phút mỗi tháng, sổ đăng ký và quy tắc phân cấp giúp Ủy ban thế nào: Theo `ket-qua/so-dang-ky-lab.md`, trong 4 đề xuất chỉ có đúng 1 hệ thống là `T1 (BonusFit, CAP_3)` phải trình Ủy ban Quản trị AI phê duyệt; `T3 (SacDien, CAP_1)` do chủ hệ thống (`CHU_HT`) tự duyệt, `T2 (TomTat, CAP_2)` do `RR_AI;DPO` duyệt, còn `T4 (GiongNoi, CAM)` bị `RR_AI` chặn ngay ở bước tiếp nhận (`TU_CHOI`) và chỉ báo cáo tóm tắt lên Ủy ban. Nhờ lọc bỏ 3/4 hồ sơ không cần lên cấp cao nhất, Ủy ban dùng trọn 30 phút để thách thức sâu hồ sơ có tác động lớn nhất tới thu nhập của 42.000 tài xế (`T1 BonusFit`). Ngoài ra, sổ đăng ký ghi rõ chủ sở hữu nghiệp vụ và mốc thẩm định lại (`2028-03` cho `T1`, `2029-02` cho `T2`) giúp Ủy ban theo dõi rủi ro suốt vòng đời thay vì chỉ duyệt một lần.
- Với BonusFit, bằng chứng nào khó có nhất, và vì sao: báo cáo kiểm định độc lập (`EV-KD`), kèm kiểm định công bằng. BonusFit hứa đoán được "độ nhạy với tiền thưởng" của từng tài xế, nhưng con số này không có sẵn trong dữ liệu: chỉ biết được sau khi đã trả mức thưởng khác nhau cho từng người. Muốn kiểm định thì phải chạy thử trên tài xế thật, tức là tác hại có thể xảy ra ngay lúc kiểm định. Vì vậy nhóm đề xuất chạy thử ba tháng ở một thành phố, có sàn thưởng chung.

## Nguồn đã kiểm lại

- Mô hình Ba tuyến (IIA 2020), SR 11-7 / SR 26-2, Thông tư 83/2025/TT-NHNN và hồ sơ DriverFast v2: đối chiếu với `du-lieu/tom-tat-bo-may-va-mrm.md`, `du-lieu/to-chuc.csv`, `du-lieu/vai-tro.csv`, `du-lieu/ho-so-hoi-dong.md`.
- CM1–CM5, quy tắc R0–R3c, bảng người phê duyệt và bằng chứng tối thiểu: đối chiếu với `du-lieu/quy-tac-phan-cap.md`, `du-lieu/nguoi-phe-duyet.csv`, `du-lieu/bang-chung.csv`.
- Cấu trúc sáu mục của đánh giá tác động, ISO/IEC 42005:2025 và EU AI Act Điều 27: theo `du-lieu/tom-tat-danh-gia-tac-dong.md`. Nhóm chưa đọc văn bản gốc của ISO/IEC 42005.
- Luồng dữ liệu, cơ sở pháp lý và giới hạn mục đích của SafeScore: lấy từ DPIA Ngày 6 (`ngay-06/dpia.md`, `ngay-06/luong-du-lieu.csv` của fork Ngày 6).
- Số 42.000 tài xế lấy từ phiếu T1 trong `du-lieu/de-xuat-tiep-nhan.md`; DPIA Ngày 6 không có số tài xế nên đánh giá tác động SafeScore dùng tạm số này.
