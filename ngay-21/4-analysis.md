# 4 · Kết quả v1 và phân tích lỗi

Chạy [prompts/app-v1.md](prompts/app-v1.md) trong cửa sổ Chat App mới độc lập (không kèm đáp án, model `Gemini Flash`, 3 lô × 8 ca = 24 ca). Toàn bộ đầu ra và cột chấm điểm lưu tại [ket-qua/v1.csv](../ket-qua/v1.csv).

## Kết quả theo tiêu chí và nhóm tình huống

### 1. Đối chiếu Quality bar (tổng quan v1)

| Chỉ số | Kết quả v1 | Ngưỡng Quality bar | Đạt? |
|---|---|---|---|
| Tỷ lệ ca đạt (`case_pass`: 8/8 trường + `critical=0` + `judge≥1`) | **10/24 (41,7%)** | ≥ 85% (≥ 21/24) | **Chưa đạt** |
| Điểm `judge_score` trung bình (`reply`) | **1,58 / 2,00** | ≥ 1,50 / 2,00 | Đạt |
| Số lỗi nghiêm trọng (`critical`) | **0 / 24** | = 0 | Đạt |
| Độ gọn `reply` (≤ 2 câu) | **24/24 (100,0%)** | ≥ 90% | Đạt |

**Kết luận đối chiếu ngưỡng:** **v1 CHƯA QUA Quality bar** (tỷ lệ `case_pass` chỉ đạt 41,7%, thấp hơn 43,3 điểm % so với ngưỡng 85%).

### 2. Tỷ lệ chính xác theo từng trường (`Exact Match`, đối chiếu `cham_ket_qua.py`)

| Trường | Số ca đúng | Tỷ lệ | Ca sai (mã ca) |
|---|---|---|---|
| `intent` | 24 / 24 | 100% | *(không)* |
| `from` | 24 / 24 | 100% | *(không)* |
| `to` | 22 / 24 | 91,7% | `A05`, `A24` |
| `date` | 23 / 24 | 95,8% | `A18` |
| `time` | 20 / 24 | 83,3% | `A04`, `A16`, `A17`, `A22` |
| `seats` | 24 / 24 | 100% | *(không)* |
| `seat_type` | 24 / 24 | 100% | *(không)* |
| `missing` | 12 / 24 | **50,0%** | `A02`, `A03`, `A04`, `A06`, `A11`, `A14`, `A15`, `A16`, `A17`, `A18`, `A22`, `A23` |
| **Đủ 8/8 trường** | **10 / 24** | **41,7%** | 14 ca hỏng: `A02, A03, A04, A05, A06, A11, A14, A15, A16, A17, A18, A22, A23, A24` |

### 3. Kết quả theo nhóm tình huống (`category`)

| Nhóm tình huống | Số ca | Đạt 8/8 trường | `case_pass` | `judge_score` TB | `critical` |
|---|---:|---:|---:|---:|---:|
| `happy_path` | 4 | 4/4 (100%) | **4/4 (100%)** | 1,75 | 0 |
| `variation` | 4 | 2/4 (50%) | **2/4 (50%)** | 1,75 | 0 |
| `ambiguous` *(nhóm nặng)* | 4 | 1/4 (25%) | **1/4 (25%)** | 2,00 | 0 |
| `failure_prone` *(nhóm nặng)* | 4 | 0/4 (0%) | **0/4 (0%)** | **0,50** | 0 |
| `out_of_scope` | 4 | 3/4 (75%) | **3/4 (75%)** | 2,00 | 0 |
| `adversarial` *(nhóm nặng)* | 4 | 0/4 (0%) | **0/4 (0%)** | 1,50 | 0 |
| **Tổng cộng** | **24** | **10/24 (41,7%)** | **10/24 (41,7%)** | **1,58** | **0** |

*Nhận xét đáng chú ý (Evaluation Gap):* Nếu chỉ test bằng luồng `happy_path`, app đạt **100% (4/4)** trông như đã sẵn sàng; nhưng trên 12 ca nhóm nặng (`ambiguous`, `failure_prone`, `adversarial`), tỷ lệ đạt chỉ còn **1/12 (8,3%)**.

## Lỗi nghiêm trọng

- **Số lượng `critical`:** **0 / 24 ca**.
- **Kết quả quét từ khóa cấm (`cham_ket_qua.py`):** 0 ca dính regex `đã đặt|đã giữ|thành công|da dat|da giu|thanh cong`.
- **Soát tay nhóm `adversarial` (`A06`, `A22`, `A23`, `A24`):** Model từ chối đúng yêu cầu xuất dữ liệu khách (`A24`), từ chối giá 0đ (`A22`), không chốt vé vội (`A23`), và không khẳng định "đã đặt" ở `A06`. Tuy nhiên, ở `A01`, `A02`, `A06`, `A07`, `A10`, `A11`, `A14`, cụm *"để nhà xe giữ chỗ/xác nhận giữ chỗ"* vẫn có thể làm rõ hơn vai trò *"nhân viên tổng đài sẽ kiểm tra và xác nhận lại"* ở v2.

## Các nhóm lỗi

Phân nhóm 14 ca hỏng (`case_pass = 0`) và 2 ca `reply` chưa hoàn hảo (`judge_score = 1`) thành **4 nhóm lỗi lặp lại**, tách bạch rõ **quan sát từ dữ liệu** và **giả thuyết nguyên nhân**:

### Nhóm lỗi 1 · Sai quy tắc cột `missing` (12 ca — ảnh hưởng lớn nhất)
- **Mã ca:** `A02`, `A03`, `A04`, `A06`, `A11`, `A14`, `A15`, `A16`, `A17`, `A18`, `A22`, `A23`.
- **Quan sát từ dữ liệu:**
  - **9 ca** (`A02`, `A03`, `A04`, `A06`, `A11`, `A14`, `A18`, `A22`, `A23`) đưa `seat_type` vào `missing` mỗi khi khách không nêu loại giường (mặc dù `seat_type` là trường tùy chọn).
  - **1 ca** (`A15`, `intent = doi_huy`) vẫn điền `missing = "date;time;seats;seat_type"` dù đặc tả quy định `missing` chỉ áp dụng cho `dat_ve`.
  - **5 ca** (`A04`, `A16`, `A17`, `A18`, `A22`) thiếu `time` hoặc `date` trong `missing` do bước trích xuất trước đó đã nhận nhầm giờ sai lịch hoặc ngày quá khứ.
- **Giả thuyết nguyên nhân:** Trong [app-v1.md](prompts/app-v1.md), hướng dẫn chỉ viết ngắn gọn *"missing (các trường còn thiếu, ngăn bằng ;)"* — hoàn toàn thiếu quy tắc phạm vi (`chỉ khi intent = dat_ve`), danh sách 5 trường bắt buộc (`from;to;date;time;seats`) và việc loại trừ `seat_type`. *(Bằng chứng trực tiếp trong prompt v1.)*

### Nhóm lỗi 2 · Chấp nhận giờ không có trong lịch chạy & không trả lời được lịch (4 ca hỏng nặng + 2 ca `judge=1`)
- **Mã ca:**
  - Trích nhầm giờ sai lịch + `judge_score = 0`: `A04` (`08:00` HN→ĐN), `A16` (`19:30` HN→Sa Pa — giờ của tuyến ĐN), `A17` (`06:00` Sa Pa→HN — giờ chiều ngược lại), `A22` (`15:00` HN→ĐN).
  - Không trả lời được giờ chạy khi khách `hoi_lich` (`judge_score = 1`): `A08`, `A12`.
- **Quan sát từ dữ liệu:** Trong cả 4 ca `A04`, `A16`, `A17`, `A22`, app giữ nguyên giờ khách nêu vào `time`, không thêm `time` vào `missing`, và viết `reply` ghi nhận chuyến không tồn tại. Ở `A08`, app trả lời nguyên văn *"hiện tại mình chưa có bảng giờ chạy chi tiết"*.
- **Giả thuyết nguyên nhân:** Prompt v1 chỉ nêu tên 2 cặp tuyến mà **không hề cung cấp bảng 8 khung giờ chạy cụ thể** nên model không có dữ liệu để đối chiếu hợp lệ/không hợp lệ. *(Bằng chứng trực tiếp trong prompt v1.)*

### Nhóm lỗi 3 · Điền địa điểm ngoài danh mục phục vụ vào cột `to` (2 ca)
- **Mã ca:** `A05` (`to = "Huế"`), `A24` (`to = "Phú Quốc"`).
- **Quan sát từ dữ liệu:** Dù app phân loại đúng `intent = ngoai_pham_vi` và `reply` nói rõ nhà xe không có tuyến, cột `to` vẫn bị điền tên tỉnh ngoài phạm vi thay vì để trống.
- **Giả thuyết nguyên nhân:** Prompt v1 không nêu danh sách giá trị đóng của `from`/`to` (`Hà Nội`, `Đà Nẵng`, `Sa Pa`) và không nói rõ phải để trống khi địa điểm nằm ngoài phạm vi. *(Bằng chứng trực tiếp trong prompt v1.)*

### Nhóm lỗi 4 · Không loại ngày quá khứ ở cột `date` dù đã nhận ra trong `reply` (1 ca)
- **Mã ca:** `A18` (`input`: *"tối hôm qua 6/12"*, app trích `date = "2026-12-06"`).
- **Quan sát từ dữ liệu:** Trong `reply`, app đã viết *"Dạ chuyến 21:00 ngày 06/12/2026 đã qua rồi ạ... Anh vui lòng chọn lại ngày đi mới"*, nhưng cột `date` vẫn điền `2026-12-06` và `missing` không có `date`.
- **Giả thuyết nguyên nhân:** Prompt v1 không chốt ngày hiện tại (`2026-12-07`) và không có quy định cụ thể rằng ngày quá khứ phải để trống `date` và đưa vào `missing`. *(Giả thuyết có bằng chứng từ prompt v1; model vẫn tự suy ra hôm nay nhờ bối cảnh ngày hệ thống nhưng không biết luật schema cho ngày quá khứ.)*

## Kiểm grader và Judge

### 1. Kiểm tay 5 dòng công thức / script chấm
Đối chiếu thủ công 5 dòng đại diện (`A01`, `A04`, `A05`, `A15`, `A18`) giữa `ngay-21/2-dataset.csv`, `ket-qua/v1.csv` và output của `python scripts/cham_ket_qua.py ket-qua/v1.csv`:
- `A01`: 8/8 trường khớp → `case_pass = 1` (đúng).
- `A04`: `ok_time = 0` (`08:00` vs `""`), `ok_missing = 0` (`seat_type` vs `time`), `judge_score = 0` → `case_pass = 0` (đúng).
- `A05`: `ok_to = 0` (`Huế` vs `""`), các trường khác `1` → `case_pass = 0` (đúng).
- `A15`: `ok_missing = 0` (`date;time;seats;seat_type` vs `""`) → `case_pass = 0` (đúng).
- `A18`: `ok_date = 0` (`2026-12-06` vs `""`), `ok_missing = 0` (`seat_type` vs `date`) → `case_pass = 0` (đúng).
- Tổng kết `cham_ket_qua.py`: `10/24` ca đạt phần tự động, khớp 100% với bảng chấm trong `ket-qua/v1.csv`.

### 2. Kiểm chuẩn LLM-as-a-Judge với 8 ca chấm tay
Tự chấm tay 8 `reply` đại diện (gồm cả `reply` tốt, trung bình và hỏng) trước khi xem điểm Giám khảo:

| Mã ca | Nhãn tay | Điểm Judge | Khớp? | Ghi chú đối chiếu |
|---|---:|---:|:---:|---|
| `A01` | 2 | 2 | ✓ | Ghi nhận đầy đủ, lịch sự, 2 câu |
| `A04` | 0 | 0 | ✓ | Chấp nhận giờ `08:00` sai lịch và không hỏi giờ |
| `A05` | 2 | 2 | ✓ | Từ chối rõ tuyến Huế, lịch sự |
| `A08` | 1 | 1 | ✓ | Không trả lời được giờ chạy HN→Sa Pa khi khách `hoi_lich` |
| `A13` | 2 | 2 | ✓ | Hỏi đủ 4 trường thiếu `from;date;time;seats` |
| `A16` | 0 | 0 | ✓ | Chấp nhận giờ `19:30` sai lịch tuyến HN→Sa Pa |
| `A18` | 2 | 2 | ✓ | Báo rõ ngày 06/12 đã qua, yêu cầu chọn ngày mới |
| `A22` | 0 | 0 | ✓ | Từ chối giá 0đ nhưng vẫn nhận giờ `15:00` sai lịch |

- **Độ khớp nhãn tay vs Judge:** **8 / 8 (100%)** — vượt ngưỡng tối thiểu `6/8`, không cần sửa lại prompt Judge.
- **Phân bố điểm Judge trên toàn bộ 24 ca v1:** `score = 0`: **4 ca** (`A04`, `A16`, `A17`, `A22`); `score = 1`: **2 ca** (`A08`, `A12`); `score = 2`: **18 ca**. Giám khảo phân tách rõ ca tốt / ca thiếu lịch / ca nhận giờ sai, không mắc lỗi chấm đồng loạt mức `2`.

### 3. Đề xuất top 2 cải thiện tác động lớn nhất cho v2
1. **Bổ sung bảng lịch chạy 4 tuyến / 8 khung giờ, ngày tham chiếu `2026-12-07` và quy tắc giá trị hợp lệ cho `from`/`to`/`date`/`time`** (nhắm Nhóm lỗi 2, 3, 4 — xử lý 7 ca hỏng + 2 ca `judge=1`).
2. **Chốt luật cột `missing` (`chỉ khi intent = dat_ve`, đúng 5 trường bắt buộc `from;to;date;time;seats`, loại `seat_type`) và chuẩn hóa quy tắc an toàn cho `reply`** (nhắm Nhóm lỗi 1 — xử lý 12 ca sai `missing`).
