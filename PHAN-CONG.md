# Phân công công việc · Track 5 · Ngày 9 (Nhóm 3 người)

> **Cập nhật sau commit `5e2a769` của `@Hung-341` (Người 2).**
> **Phạm vi:** Toàn bộ công việc nhóm Ngày 9 gồm **Lab 9 Phần A (70đ)**, **Lab 9 Phần B – Kiểm toán bộ máy (30đ)**, **Capstone cuối buổi** và **Đánh giá tác động Capstone (Checkpoint 2 – trước Ngày 10)**.
> **Nguyên tắc phối hợp:** Mỗi file chỉ có một người sửa tại một thời điểm để tránh xung đột Git; không sửa bất kỳ file nào trong `du-lieu/`.

---

## 1. Bảng phân công & tiến độ hiện tại

| Thành viên | Mảng phụ trách | File được giao (sửa / tạo) | Trạng thái | Lệnh tự kiểm |
|---|---|---|---|---|
| **Người 1** | **Lab 9 Phần A (Chu trình 1, 3, Tiếp nhận & Ghi chép câu 1–2) + Capstone Sổ đăng ký & Charter** | **Đã xong:**<br>- `ngay-09/ba-tuyen.csv`<br>- `ngay-09/hoi-dong.md`<br>- `ngay-09/tiep-nhan.csv`<br>- `ket-qua/so-dang-ky-lab.md`<br>- `ngay-09/lab-9.md` *(câu 1–2)*<br>**Còn lại (Capstone cuối buổi):**<br>- `capstone/khung-ai/so-dang-ky-ai.csv`<br>- `capstone/van-hanh/charter-v0.md` *(mục Ngày 9)* | Lab 9A: **Xong**<br>Capstone: **Đang chờ** | `py scripts/kiem_ba_tuyen.py`<br>`py scripts/kiem_hoi_dong.py`<br>`py scripts/kiem_tiep_nhan.py`<br>`py scripts/kiem_so_dang_ky.py` |
| **Người 2 (`@Hung-341`)** | **Chu trình 2 + Đánh giá tác động (BonusFit & SafeScore) + Chính sách AI** | - `ngay-09/cam-su-dung.md`<br>- `ngay-09/danh-gia-tac-dong.md`<br>- `ngay-09/lab-9.md` *(câu 3 & nguồn)*<br>- `capstone/khung-ai/chinh-sach-ai.md`<br>- `capstone/khung-ai/danh-gia-tac-dong.md` *(SafeScore)*<br>- `TEAM.md` *(đã ghi phần Người 2)* | **Đã xong & push** (`5e2a769`) | `py scripts/kiem_cam.py`<br>`py scripts/kiem_danh_gia.py`<br>`py scripts/kiem_danh_gia.py capstone/khung-ai/danh-gia-tac-dong.md` |
| **Người 3** | **Lab 9 Phần B – Kiểm toán bộ máy (30đ) + Rà soát & Chốt nộp** | - Chạy `kt1`–`kt4` → sinh & commit `ket-qua/kt1..kt4.{json,md}`<br>- `ngay-09/lab-9-kiem-toan/tra-loi.md` *(Câu 1–5)*<br>- Hỗ trợ rà soát `so-dang-ky-ai.csv` / `charter-v0.md` nếu cần<br>- Cập nhật `TEAM.md` & chạy kiểm tổng cuối cùng | **Chưa làm** (hạn trước Ngày 10) | `py scripts/kt1_dong_thuan.py` … `kt4`<br>`py -m labkit --capstone` |

> **Lưu ý trên Windows PowerShell:** Luôn chạy `$env:PYTHONUTF8 = "1"` trước khi chạy script Python (dùng `py` hoặc `python` tùy máy).

---

## 2. Việc còn lại cần hoàn thành

### A. Phần Capstone còn lại (hạn cuối buổi 23:59 — Người 1 chủ trì, đồng bộ với Người 2)
1. **`capstone/khung-ai/so-dang-ky-ai.csv`:** Điền 6 cột cuối cho 7 hệ thống (`A01`, `A03`, `A05`, `A06`, `A08`, `A10`, `A11`).
   - Chú ý `A05`: đổi `chu_so_huu` khỏi `Trưởng phòng Quản lý rủi ro` (tuyến 2) sang chức danh nghiệp vụ tuyến 1 để không bị cảnh báo `!`.
   - `A05`, `A08`, `A10` (`bac_eu = CAO`) và `A11` (sinh trắc học `R3c`) đều là `CAP_3` (`UB_AI;DPO`).
   - Đối chiếu khớp với `capstone/khung-ai/chinh-sach-ai.md` và `danh-gia-tac-dong.md` (SafeScore) mà `@Hung-341` đã viết.
2. **`capstone/van-hanh/charter-v0.md` (mục `## Bộ máy quản trị AI`):** Điền đủ 6 gạch đầu dòng, xóa dòng `Điền ở Ngày 9.`, dẫn đúng link tới `ngay-09/ba-tuyen.csv`, `capstone/khung-ai/chinh-sach-ai.md`, `capstone/khung-ai/so-dang-ky-ai.csv` và `capstone/khung-ai/danh-gia-tac-dong.md` (SafeScore).
3. Chạy kiểm tra: `py -m labkit --capstone`.

### B. Phần Lab 9B – Kiểm toán bộ máy (30 điểm, hạn trước buổi Ngày 10 — Người 3)
1. Chạy 4 script kiểm toán và commit toàn bộ file xuất ra trong `ket-qua/`:
   ```powershell
   $env:PYTHONUTF8 = "1"
   py scripts/kt1_dong_thuan.py
   py scripts/kt2_hang_doi.py
   py scripts/kt3_thach_thuc.py
   py scripts/kt4_so_dang_ky.py
   ```
2. Đọc `ngay-09/lab-9-kiem-toan/README.md` và `ngay-09/lab-9-kiem-toan/bao-cao-thuong-nien-quan-tri-ai.md`, hoàn thiện đủ 5 mục trong `ngay-09/lab-9-kiem-toan/tra-loi.md` (giữ nguyên nhãn trước dấu `:`, số làm tròn 2 chữ số thập phân từ `ket-qua/kt*.json`, mục 5 chỉ ghi các đoạn thực sự có lỗi *governance theatre*).
3. Hoàn thiện `TEAM.md` (bổ sung dòng STT 3 và mục `## INDIVIDUAL` của Người 1 & Người 3) rồi chạy chốt `py -m labkit --capstone`.

---

## 3. Ba quy tắc cấm vi phạm (trừ điểm ở mọi bài)

1. **Không sửa bất kỳ file nào trong `du-lieu/`.**
2. **Chủ hệ thống (`chu_so_huu`) và người chịu trách nhiệm biện pháp phải là chức danh nghiệp vụ (Tuyến 1)** — không ghi IT, Kỹ thuật dữ liệu, Nhóm Khoa học dữ liệu, hay bộ phận Tuyến 2/3.
3. **Không để chủ hệ thống tự phê duyệt hệ thống `CAP_2` hoặc `CAP_3`**, và **không đưa `KD` vào cột người phê duyệt** (`KD` ký báo cáo `EV-KD`, Ủy ban mới phê duyệt).

---

## 4. Việc cá nhân mỗi thành viên tự làm

- **Phiếu ra lớp trên giấy (0/1/2đ):** *"Vì sao người kiểm định mô hình không được báo cáo cho người quản lý của nhóm phát triển mô hình?"* (`docs/handouts/23-phieu-ra-lop-va-bai-ve-nha.md`).
- **Bài cá nhân trên LMS (tối đa 400 chữ, trước buổi Ngày 10):** 4 câu hỏi theo Handout 23 dựa trên hệ thống nhóm đánh giá tác động (`SafeScore` / `BonusFit`).
- **Nộp link fork nhóm** trên LMS bởi từng thành viên.
