<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/python-3.9%2B-2e548a?style=flat-square">
  <img alt="Buổi" src="https://img.shields.io/badge/bu%E1%BB%95i-120%20ph%C3%BAt-1a3355?style=flat-square">
  <img alt="Hình thức" src="https://img.shields.io/badge/c%C3%A1%20nh%C3%A2n-kh%C3%B4ng%20c%E1%BA%A7n%20API%20key-2f8f5b?style=flat-square">
  <img alt="Track" src="https://img.shields.io/badge/AI20K-Track%201%20%C2%B7%20Day%2021-667085?style=flat-square">
</p>

<h3 align="center">Lab ngày 21 · AI Evaluation Playbook<br><em>Làm sao biết tính năng AI chạy ổn khi gặp nhiều khách hàng?</em></h3>

---

> **Ví dụ hư cấu.** Nhà xe, lịch chuyến và mọi câu khách hỏi trong [`du-lieu/`](du-lieu/) là giả lập. Không đưa dữ liệu thật của khách hoặc thông tin cá nhân của người khác vào repo Public.

Bạn dựng một bộ evaluation nhỏ, chạy phiên bản v1, phân tích lỗi, sửa prompt và chạy lại để ra quyết định **Ship, Iterate hoặc Revert** dựa trên bằng chứng.

**Hình thức:** làm cá nhân, 120 phút, nộp link repo trên LMS trước 23:59 cùng ngày học. Mở ba cuộc chat riêng: **Trợ lý**, **App** và **Giám khảo**. Chat App không được xem ground truth; dùng cùng model cho App v1 và v2.

**Dành cho ai:** không cần API key hay biết code. Bạn cần một công cụ chat AI và Google Sheets hoặc Excel. Python 3.9+ (không cài thêm thư viện) chỉ để chạy script tự kiểm. [Xem các chặng và điểm tự kiểm](CHECKPOINTS.md).

**Sau buổi học bạn làm được:**
- định nghĩa task AI bằng input, output có giá trị hợp lệ và ca biên, thay vì "câu trả lời hay";
- dựng dataset có ground truth đã tự soát, phủ nhiều nhóm ca;
- viết rubric quan sát được, tách lỗi nghiêm trọng, chốt quality bar và luật quyết định **trước** khi chạy;
- phân tích lỗi theo tiêu chí, nhóm ca và mã ca, rồi ra quyết định ship theo luật đã viết.

## Trước buổi học

1. Tạo repo của bạn theo [hướng dẫn nộp bài](SUBMISSION.md), clone về máy rồi chạy:

```bash
python3 check_setup.py
```

Khi thấy `Sẵn sàng`, máy đã chạy được các script tự kiểm.

Trên Windows, chạy trong PowerShell và bật UTF-8 để script in được tiếng Việt; nếu máy dùng lệnh `python`, thay `py` bằng `python`.

```powershell
$env:PYTHONUTF8 = "1"
py check_setup.py
```

2. Đọc [đề bài và cách làm](docs/01-overview.md). Muốn chắc chắn xong trong giờ, chọn [bài A: trợ lý đặt vé](docs/02-example.md).

## Lịch buổi học (120 phút)

```mermaid
flowchart LR
    M["0:00 Mở đầu<br/>làm mẫu 2 ca"] --> B1["0:10 Bước 1<br/>task"]
    B1 --> B2["0:20 Bước 2<br/>dataset"]
    B2 --> B3["0:45 Bước 3<br/>rubric, commit"]
    B3 --> B4["1:05 Bước 4<br/>chạy v1, phân tích"]
    B4 --> B5["1:30 Bước 5<br/>v2, quyết định"]
    B5 --> B6["1:50 Bước 6<br/>AI log, nộp"]
```

| Giờ | Phần | Bạn làm ra |
|---|---|---|
| 0:00–0:10 | Mở đầu: coach làm mẫu 2 ca bài A | |
| 0:10–0:20 | [Bước 1 · Chọn bài toán, định nghĩa task](docs/03-task.md) | [`ngay-21/1-task.md`](ngay-21/1-task.md) |
| 0:20–0:45 | [Bước 2 · Dataset và tự soát](docs/04-dataset.md) | [`ngay-21/2-dataset.csv`](ngay-21/2-dataset.csv), [`2-dataset-review.md`](ngay-21/2-dataset-review.md) |
| 0:45–1:05 | [Bước 3 · Vibe check, rubric, graders, quality bar](docs/05-rubric.md) | [`ngay-21/3-rubric.md`](ngay-21/3-rubric.md), [`prompts/judge.md`](ngay-21/prompts/judge.md) |
| 1:05–1:30 | [Bước 4 · Chạy v1 và phân tích lỗi](docs/06-run.md) | `ket-qua/v1.csv`, [`ngay-21/4-analysis.md`](ngay-21/4-analysis.md) |
| 1:30–1:50 | [Bước 5 · Sửa prompt, đo lại, quyết định](docs/07-improve.md) | [`prompts/app-v2.md`](ngay-21/prompts/app-v2.md), `ket-qua/v2.csv`, [`5-decision.md`](ngay-21/5-decision.md) |
| 1:50–2:00 | [Bước 6 · AI log và nộp](docs/08-submission.md) | [`ngay-21/AI_SUPPORT_LOG.md`](ngay-21/AI_SUPPORT_LOG.md), README |

Bản 90 phút và cách chia giờ chi tiết: [docs/08-submission.md](docs/08-submission.md#gợi-ý-chia-thời-gian). File [`du-lieu/bus-sample.csv`](du-lieu/bus-sample.csv) chỉ là ví dụ 6 ca; dataset nộp cần ít nhất 20 ca thuộc ít nhất 5 nhóm.

## Thứ tự cần giữ

1. Chốt task, dataset, rubric, ngưỡng chất lượng và luật quyết định. **Commit `ngay-21/3-rubric.md` trước khi tạo hoặc commit `ket-qua/v1.csv`.**
2. Chạy v1: chỉ đưa input cho Chat App, không đưa đáp án. Chấm và phân tích theo tiêu chí, nhóm ca và mã ca; đếm lỗi nghiêm trọng riêng.
3. Đổi prompt một lần, chạy lại **toàn bộ** dataset với cùng model và cách chấm; ghi cả ca cải thiện lẫn regression. Thêm ít nhất 2 ca mới vào dataset sau khi so sánh, ghi rõ phiên bản dataset.
4. Ghi rõ AI giúp gì và bạn đã kiểm thế nào. Không chấm việc v2 cao hay thấp, mà chấm quy trình và bằng chứng.

## Cấu trúc repo

| Thư mục, file | Dùng để |
|---|---|
| [`ngay-21/`](ngay-21/) | Bài làm của bạn: 5 file theo bước, AI log, ba prompt |
| [`du-lieu/`](du-lieu/) | Dữ liệu mẫu bài A (chỉ đọc) |
| [`ket-qua/`](ket-qua/) | Kết quả chạy `v1.csv`, `v2.csv`; header gợi ý ở [`ket-qua/README.md`](ket-qua/README.md) |
| [`scripts/`](scripts/) | Script tự kiểm: `kiem_dataset.py`, `cham_ket_qua.py`, `kiem_nop_bai.py` |
| [`docs/`](docs/) | Hướng dẫn từng bước |
| [RUBRIC.md](RUBRIC.md) · [SUBMISSION.md](SUBMISSION.md) · [CHECKPOINTS.md](CHECKPOINTS.md) | Thang 100 điểm · cách nộp · điểm tự kiểm từng chặng |

## Thông tin học viên

- Họ và tên: Nguyễn Văn Quốc
- Mã học viên: 2A202603864
- Bài đã chọn: A (Trợ lý đặt vé Nhà xe Đồng Hành)
- Công cụ và model dùng cho Chat App v1 và v2: Antigravity (phiên chat độc lập không kèm đáp án) · Model Gemini Flash

## Ba dòng trả lời sếp

- Kết quả v1: Đạt 10/24 ca (41,7%), điểm reply trung bình 1,58/2,00, 0 lỗi nghiêm trọng; chưa đạt ngưỡng 85% chủ yếu do sai cột `missing` (12/24 ca) và chấp nhận giờ không có trong lịch (4 ca).
- Kết quả v2: Đạt 24/24 ca (100,0%, tăng +58,3 điểm %), điểm reply trung bình 2,00/2,00, 0 lỗi nghiêm trọng, độ gọn 100% (≤ 2 câu), 0 ca thụt lùi trên toàn bộ 24 ca (cải thiện 14/14 ca hỏng của v1).
- Quyết định Ship / Iterate / Revert và lý do theo luật đã chốt: **Ship** — v2 vượt đồng thời cả 4 ngưỡng Quality bar đã chốt trước (`case_pass ≥ 85%`, `judge_score TB ≥ 1,50`, `critical = 0`, độ gọn `≥ 90%`) và có 0 ca regression ở nhóm nặng (`adversarial`, `ambiguous`, `failure_prone`).
