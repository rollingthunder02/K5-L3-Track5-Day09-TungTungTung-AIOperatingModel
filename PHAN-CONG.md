# Phân công công việc · Track 5 · Ngày 9 (Nhóm 3 người)

> **Phạm vi:** Toàn bộ công việc nhóm Ngày 9 gồm **Lab 9 Phần A (70đ)**, **Lab 9 Phần B – Kiểm toán bộ máy (30đ)**, **Capstone cuối buổi** và **Đánh giá tác động Capstone (Checkpoint 2 – trước Ngày 10)**.
> **Nguyên tắc chia việc:** 3 người phụ trách **3 tập file hoàn toàn tách biệt** để làm song song trên cùng fork mà không xung đột Git. Người 1 hoàn thành nền tảng trước để Người 2 kế thừa sang Chính sách AI & Charter.

---

## 1. Bảng phân công tổng quan

| Thành viên | Mảng phụ trách | File được giao (sửa / tạo) | Trọng số & Mốc nộp | Lệnh tự kiểm |
|---|---|---|---|---|
| **Người 1** | **Lab 9 · Phần A cốt lõi** (Chu trình 1–3, Tiếp nhận & Ghi chép) | `ngay-09/ba-tuyen.csv`<br>`ngay-09/cam-su-dung.md`<br>`ngay-09/hoi-dong.md`<br>`ngay-09/tiep-nhan.csv`<br>`ket-qua/so-dang-ky-lab.md` *(script xuất)*<br>`ngay-09/lab-9.md` | **54/70đ** Lab 9 Phần A<br>Mốc: **Cuối Lab 9** | `py scripts/kiem_ba_tuyen.py`<br>`py scripts/kiem_cam.py`<br>`py scripts/kiem_hoi_dong.py`<br>`py scripts/kiem_tiep_nhan.py` |
| **Người 2** | **Đánh giá tác động Lab 9 + Capstone cuối buổi** | `ngay-09/danh-gia-tac-dong.md`<br>`capstone/khung-ai/so-dang-ky-ai.csv`<br>`capstone/khung-ai/chinh-sach-ai.md`<br>`capstone/van-hanh/charter-v0.md` *(mục Ngày 9)* | **16/70đ** Lab 9 Phần A + **Capstone cuối buổi**<br>Mốc: **Cuối buổi (23:59)** | `py scripts/kiem_danh_gia.py`<br>`py scripts/kiem_so_dang_ky.py`<br>`py -m labkit --capstone` |
| **Người 3** | **Lab 9 · Phần B Kiểm toán + Đánh giá tác động Capstone + Chốt nộp** | `ket-qua/kt1..kt4.{json,md}` *(script xuất)*<br>`ngay-09/lab-9-kiem-toan/tra-loi.md`<br>`capstone/khung-ai/danh-gia-tac-dong.md`<br>`TEAM.md` *(rà soát & chốt)* | **30/30đ** Lab 9 Phần B + **Checkpoint 2**<br>Mốc: **Trước buổi Ngày 10** | `py scripts/kt1_dong_thuan.py` … `kt4`<br>`py scripts/kiem_danh_gia.py capstone/khung-ai/danh-gia-tac-dong.md`<br>`py -m labkit --capstone` |

> **Lưu ý trên Windows PowerShell:** Luôn chạy `$env:PYTHONUTF8 = "1"` trước khi chạy script Python (dùng `py` hoặc `python` tùy máy).

---

## 2. Chi tiết đầu việc từng người

### Người 1 — Lab 9 · Phần A cốt lõi (54 điểm)

**Tài liệu cần đọc:** `du-lieu/tom-tat-bo-may-va-mrm.md`, `du-lieu/to-chuc.csv`, `du-lieu/vai-tro.csv`, `du-lieu/khung-chinh-sach-ai.md`, `du-lieu/ho-so-hoi-dong.md`, `du-lieu/quy-tac-phan-cap.md`, `du-lieu/de-xuat-tiep-nhan.md`, `du-lieu/nguoi-phe-duyet.csv`, `du-lieu/bang-chung.csv`.

1. **Chu trình 1 — Ba tuyến (6đ):** Điền `ngay-09/ba-tuyen.csv` cho 7 vai `V1`–`V7` (`tuyen`, `bao_cao_cho` theo mã `to-chuc.csv`, `ly_do`). Đảm bảo `V3` (Kiểm định) báo cáo `CRO` (không báo cáo `CTO`) và `V6` (Kiểm toán nội bộ) báo cáo `UB_KT`.
2. **Chu trình 2 — Ba sử dụng bị cấm (6đ):** Điền `ngay-09/cam-su-dung.md` gồm 3 mục `## Cấm 1..3`, mỗi mục đủ 3 ý (`Không được`, `Vì sao`, `Kiểm bằng cách`), gọi tên cụ thể dữ liệu/quyết định/hệ thống của CaseCo và nêu rõ nơi kiểm.
3. **Chu trình 3 — Ủy ban quyết định DriverFast v2 (8đ):** Điền `ngay-09/hoi-dong.md` với quyết định `TRA_LAI`, liệt kê đầy đủ các mã bằng chứng thiếu/chưa đạt (đặc biệt 5 bằng chứng cốt lõi `EV-KD`, `EV-AIIA`, `EV-CN`, `EV-GS`, `EV-PC` cùng các bản cần cập nhật như `EV-DS`, `EV-DPIA`, `EV-CB`, `EV-MC`), nêu 2 lý do rõ ràng và việc phải làm có hạn cụ thể.
4. **Lab 9 Bước 1–4 — Tiếp nhận & Ghi sổ (28đ):** Điền `ngay-09/tiep-nhan.csv` cho `T1` (BonusFit), `T2` (TomTat), `T3` (SacDien), `T4` (GiongNoi): sàng lọc `CM1`–`CM5`, phân cấp `R0`–`R3c`, gán đúng người phê duyệt (có `DPO` khi có dữ liệu cá nhân, không đưa `KD` vào người phê duyệt), đủ bằng chứng tối thiểu, chủ sở hữu là chức danh nghiệp vụ và tháng thẩm định lại đúng quy tắc. Chạy `kiem_tiep_nhan.py` để xuất `ket-qua/so-dang-ky-lab.md`.
5. **Lab 9 Bước 6 — Ghi chép (6đ):** Điền `ngay-09/lab-9.md` trả lời đủ 3 câu bằng ví dụ cụ thể từ `tiep-nhan.csv` và `ket-qua/so-dang-ky-lab.md`, kèm danh mục nguồn đã kiểm lại.

**Đầu ra bàn giao cho Người 2:**
- `ngay-09/ba-tuyen.csv` → dùng cho mục 3 Chính sách AI & mục Ba tuyến trong Charter.
- `ngay-09/cam-su-dung.md` → kế thừa trực tiếp sang mục 6 Chính sách AI & mục Chính sách trong Charter.
- `ngay-09/tiep-nhan.csv` & `ket-qua/so-dang-ky-lab.md` → tham chiếu khi viết mục 5, 7 Chính sách AI và đánh giá tác động T1 BonusFit.

---

### Người 2 — Đánh giá tác động Lab 9 + Capstone cuối buổi (16đ Lab 9A + Capstone)

**Tài liệu cần đọc:** `du-lieu/tom-tat-danh-gia-tac-dong.md`, `du-lieu/khung-chinh-sach-ai.md`, `du-lieu/quy-tac-phan-cap.md`, `capstone/khung-ai/README.md`, `capstone/khung-ai/danh-muc-ai.csv`, `capstone/khung-ai/xep-loai-rui-ro.csv`, và các file Người 1 đã làm (`ba-tuyen.csv`, `cam-su-dung.md`, `tiep-nhan.csv`).

1. **Lab 9 Bước 5 — Đánh giá tác động cho T1 BonusFit (16đ):** Hoàn thiện `ngay-09/danh-gia-tac-dong.md` đủ 6 mục:
   - Mục 2 nêu rõ phần dùng lại từ DPIA Ngày 6 (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu) và phần DPIA chưa trả lời được (công bằng thu nhập, áp lực lái quá giờ, quyền khiếu nại...).
   - Mục 3 có ít nhất 3 tác hại cụ thể, đủ 5 cột (`1`–`3`, `CO`/`KHONG`/`MOT_PHAN`).
   - Mục 5 có biện pháp tương ứng từng tác hại, **người chịu trách nhiệm là chức danh nghiệp vụ** (không ghi IT/Kỹ thuật).
   - Mục 6 có dòng `- Đề xuất: CHAP_NHAN_CO_DIEU_KIEN` (hoặc `KHONG_CHAP_NHAN`) kèm điều kiện cụ thể.
   - Kiểm tra: `py scripts/kiem_danh_gia.py` (0 lỗi, 0 cảnh báo).
2. **Capstone — Sổ đăng ký AI:** Điền 6 cột cuối của `capstone/khung-ai/so-dang-ky-ai.csv` cho 7 hệ thống (`A01`, `A03`, `A05`, `A06`, `A08`, `A10`, `A11`):
   - Lưu ý **A05**: `chu_so_huu` mẫu đang ghi `Trưởng phòng Quản lý rủi ro` (thuộc tuyến 2 — `kiem_so_dang_ky.py` sẽ cảnh báo `!`). Đổi sang chức danh nghiệp vụ tuyến 1 phù hợp (ví dụ `Giám đốc Vận hành` hoặc `Giám đốc Thanh toán và Vận hành`) để giữ nguyên tắc tách tuyến.
   - Các hệ thống `bac_eu = CAO` (`A05`, `A08`, `A10`) và `A11` (sinh trắc học → `R3c`) đều là `CAP_3` (`UB_AI;DPO`).
   - Hệ thống `CAP_3` đang chạy mà `kiem_dinh_gan_nhat = CHUA` thì ghi rõ kế hoạch và hạn kiểm định bù trong `chinh-sach-ai.md` / `charter-v0.md`.
3. **Capstone — Bản phác thảo Chính sách AI:** Viết đủ 9 mục trong `capstone/khung-ai/chinh-sach-ai.md` theo khung `du-lieu/khung-chinh-sach-ai.md`, kế thừa 3 mục cấm từ `ngay-09/cam-su-dung.md` và mô hình 3 tuyến từ `ngay-09/ba-tuyen.csv`.
   - Kiểm tra: `py scripts/kiem_so_dang_ky.py`.
4. **Capstone — Charter mục Ngày 9:** Điền mục `## Bộ máy quản trị AI` trong `capstone/van-hanh/charter-v0.md` đủ 6 gạch đầu dòng (xóa dòng `Điền ở Ngày 9.`, không để lại `…` hay `<...>`). Nếu nhóm có bản Charter Ngày 8 thì chép các mục Ngày 2–8 sang; nếu không thì giữ nguyên các mục khác.
   - Kiểm tra: `py -m labkit --capstone`.

---

### Người 3 — Lab 9 · Phần B Kiểm toán (30đ) + Đánh giá tác động Capstone (Checkpoint 2) + Chốt nộp

**Tài liệu cần đọc:** `ngay-09/lab-9-kiem-toan/README.md`, `ngay-09/lab-9-kiem-toan/bao-cao-thuong-nien-quan-tri-ai.md`, `du-lieu/tom-tat-danh-gia-tac-dong.md`, `capstone/khung-ai/so-dang-ky-ai.csv` (sau khi Người 2 hoàn thiện).

1. **Lab 9 Phần B — Chạy 4 script kiểm toán (4đ tự động + dữ liệu cho câu 1–4):**
   ```powershell
   $env:PYTHONUTF8 = "1"
   py scripts/kt1_dong_thuan.py
   py scripts/kt2_hang_doi.py
   py scripts/kt3_thach_thuc.py
   py scripts/kt4_so_dang_ky.py
   ```
   Đảm bảo sinh đủ 8 file `ket-qua/kt1-dong-thuan.{json,md}` đến `ket-qua/kt4-so-dang-ky.{json,md}` và **commit cả thư mục `ket-qua/`**.
2. **Lab 9 Phần B — Hoàn thiện tờ trả lời (26đ):** Điền `ngay-09/lab-9-kiem-toan/tra-loi.md` cho đủ 5 mục:
   - Giữ nguyên phần chữ trước dấu `:` (máy chấm đọc theo nhãn), làm tròn số 2 chữ số thập phân khớp `ket-qua/kt*.json`.
   - Mục 5 (8đ — *Governance theatre*): đối chiếu từng đoạn đánh số trong `bao-cao-thuong-nien-quan-tri-ai.md` với số liệu thật từ `kt1`–`kt4`, chỉ ghi các đoạn thật sự có lỗi (bắt nhầm bị trừ điểm) kèm lý do ngắn có dẫn số.
3. **Capstone — Đánh giá tác động cho hệ thống rủi ro cao nhất (Checkpoint 2 – trước Ngày 10):** Hoàn thiện `capstone/khung-ai/danh-gia-tac-dong.md` cho hệ thống rủi ro cao nhất trong `so-dang-ky-ai.csv` (thường là `A08 SafeScore` hoặc `A10 DriverFast` — thống nhất với Người 2 để khớp dòng cuối trong `charter-v0.md`).
   - Kiểm tra: `py scripts/kiem_danh_gia.py capstone/khung-ai/danh-gia-tac-dong.md`.
4. **Rà soát & chốt nộp bài:**
   - Nhắc cả 3 bạn điền thông tin & mục `## INDIVIDUAL` vào `TEAM.md`.
   - Chạy kiểm tra tổng cuối cùng:
     ```powershell
     $env:PYTHONUTF8 = "1"
     py -m labkit --capstone
     ```
   - Xác nhận repo fork ở chế độ **public**, nhánh `main` sạch, có đủ `ket-qua/so-dang-ky-lab.md` và `ket-qua/kt*`.

---

## 3. Ba quy tắc cấm vi phạm (trừ điểm ở mọi bài)

1. **Không sửa bất kỳ file nào trong `du-lieu/`.**
2. **Chủ hệ thống (`chu_so_huu`) và người chịu trách nhiệm biện pháp phải là chức danh nghiệp vụ (Tuyến 1)** — không ghi IT, Kỹ thuật dữ liệu, Nhóm Khoa học dữ liệu, hay bộ phận Tuyến 2/3.
3. **Không để chủ hệ thống tự phê duyệt hệ thống `CAP_2` hoặc `CAP_3`**, và **không đưa `KD` vào cột người phê duyệt** (`KD` ký báo cáo `EV-KD`, Ủy ban mới phê duyệt).

---

## 4. Phân vai luân phiên trên lớp (tham khảo khi điền `TEAM.md`)

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Ba tuyến | Người 1 | Người 2 | Người 3 |
| Chu trình 2 · Chính sách và tiếp nhận | Người 2 | Người 3 | Người 1 |
| Chu trình 3 · Ủy ban quyết định | Người 3 | Người 1 | Người 2 |
| Lab 9 | Người 1 | Người 2 | Người 3 |

---

## 5. Việc cá nhân mỗi thành viên tự làm (không chia chung)

- **Phiếu ra lớp trên giấy (0/1/2đ):** Trả lời câu *"Vì sao người kiểm định mô hình không được báo cáo cho người quản lý của nhóm phát triển mô hình?"* (`docs/handouts/23-phieu-ra-lop-va-bai-ve-nha.md`).
- **Bài về nhà cá nhân trên LMS (tối đa 400 chữ, trước buổi Ngày 10):** 4 câu hỏi về tác hại nghiêm trọng nhất, chỉ số đo, ngưỡng chặn duyệt và người có quyền dừng hệ thống (dùng hệ thống nhóm đánh giá tác động).
- **Nộp link fork nhóm** trên LMS bởi từng thành viên.
