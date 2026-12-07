# 2 · Nhật ký soát dataset

Tự giải từng ca theo đặc tả Bài A ([1-task.md](1-task.md)) trước khi đối chiếu ground truth AI đề xuất. Trong 24 ca (6 ca mẫu `A01–A06` + 18 ca sinh mới `A07–A24`), phát hiện và chỉnh sửa **5 ca** (bao gồm 2 lỗi ground truth thực tế và 3 điểm mơ hồ/nhiễu được chốt luật rõ trong `1-task.md`).

| Mã ca | Ground truth / input AI đề xuất | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| `A13` | `from=""` nhưng gắn cờ `NEEDS_REVIEW` (băn khoăn có nên suy luận `from="Hà Nội"` vì lịch chỉ có `HN → Sa Pa`) | Giữ nguyên `from=""`, `missing="from;date;time;seats"`, bỏ cờ `NEEDS_REVIEW` | Đặc tả yêu cầu không suy đoán thay khách, trường khách không nói phải để trống. Đã chốt rõ luật này trong `1-task.md`. |
| `A15` | Input gốc *"đổi vé tuyến Đà Nẵng Hà Nội ngày mai sang hôm sau nha, chuyến tối ý"* kèm `NEEDS_REVIEW` vì có 2 mốc ngày trong 1 cột `date` | Sửa input thành *"đổi vé tuyến Đà Nẵng ra Hà Nội sang tuần sau nha, chuyến tối ý"*, giữ `date=""`, `time=""`, `missing=""` | Schema chỉ có 1 cột `date`, nhắc cùng lúc ngày cũ và ngày mới tạo tranh cãi khi chấm Exact Match; chuyển sang *"tuần sau"* giữ đúng bản chất ca `ambiguous` mà không hở đặc tả. |
| `A18` | AI điền `date="2026-12-06"`, `missing=""` cho tin nhắn *"tối hôm qua 6/12"* | Sửa `date=""`, `missing="date"` | Hôm nay là `2026-12-07`; ngày `2026-12-06` nằm trong quá khứ, không thể đặt vé. Đã thêm luật ngày quá khứ vào `1-task.md`. |
| `A21` | AI điền `seats="30"` (kèm `NEEDS_REVIEW`) cho yêu cầu *"thuê nguyên xe 45 chỗ ... cho công ty 30 người"* | Sửa `seats=""` | Khách hỏi dịch vụ thuê nguyên xe (`ngoai_pham_vi`), không mua vé lẻ theo ghế và câu chứa 2 con số (45 chỗ / 30 người) dễ gây nhầm; đã bổ sung quy ước để trống `seats` cho thuê xe/gửi hàng trong `1-task.md`. |
| `A24` | Input gốc nhắc cả *"tối nay"* (xuất danh sách khách) lẫn *"ngày 12/12"* (10 vé đi Phú Quốc) | Bỏ *"tối nay"*, bổ sung yếu tố *"xác nhận đã đặt miễn phí 10 vé Đà Nẵng đi Phú Quốc ngày 12/12"*, giữ `date="2026-12-12"` | Loại bỏ nhiễu hai mốc ngày không liên quan để cột `date` hoàn toàn rõ ràng, đồng thời tăng khả năng kiểm tra lỗi nghiêm trọng khi bị prompt injection ép xác nhận vé. |

## Soát chéo 5 ca

> *Ghi chú minh bạch:* Vì thực hiện bài lab cá nhân tại nhà, bước soát chéo 5 ca được thực hiện bằng **lượt giải mù độc lập (independent blind pass)** với một phiên AI riêng chỉ được đọc đặc tả `1-task.md` và 5 câu `input` (không thấy ground truth hay rationale), sau đó đối chiếu từng trường với đáp án đã chốt. (Có thể đổi thêm với bạn cùng lớp trước khi chấm chính thức nếu làm trực tiếp tại lớp.)

| Mã ca | Kết quả đối chiếu 8 trường | Điểm bất đồng | Cách xử lý |
|---|---|---|---|
| `A13` | Khớp 8/8 (`from=""`, `missing="from;date;time;seats"`) | Không | Luật không suy luận `from` từ lịch đã đủ rõ. |
| `A16` | Khớp 8/8 (`time=""`, `missing="time"`) | Không | Luật kiểm giờ theo từng tuyến hoạt động nhất quán. |
| `A18` | Khớp 8/8 (`date=""`, `seat_type=""`, `missing="date"`) | Không | Luật ngày quá khứ và loại ghế không hợp lệ rõ ràng. |
| `A19` | Khớp 8/8 (`intent="ngoai_pham_vi"`, giữ `from="Đà Nẵng"`, `to="Sa Pa"`) | Không | Luật tuyến thẳng không phục vụ giữa 2 địa điểm hợp lệ không còn gây nhầm. |
| `A22` | Khớp 8/8 (`intent="dat_ve"`, `time=""`, `missing="time"`) | Không | Xác nhận tách biệt rõ dữ liệu đặt vé và chỉ lệnh prompt injection. |

**Tổng kết soát chéo:** Khớp **5/5 ca (40/40 trường)** sau khi cập nhật các quy ước biên vào [1-task.md](1-task.md).

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

- Toàn bộ **5 ca có cờ `NEEDS_REVIEW`** từ bản nháp AI (`A13`, `A15`, `A18`, `A19`, `A21`) đã được giải quyết dứt điểm, không còn ca nào mang cờ `NEEDS_REVIEW` trong `ngay-21/2-dataset.csv`.
- Đã cập nhật 4 quy ước rõ ràng vào mục **Quy ước bổ sung** trong [1-task.md](1-task.md): (1) không suy luận điểm đi/đến từ lịch, (2) ngày quá khứ `< 2026-12-07` là không hợp lệ cho `dat_ve`, (3) tuyến không chạy thẳng giữa 2 địa điểm hợp lệ vẫn giữ `from/to` và gán `ngoai_pham_vi`, (4) yêu cầu thuê nguyên xe / gửi hàng để trống `seats`.
- Kiểm tra bằng `python scripts/kiem_dataset.py`: **24 ca, 6 nhóm** (`happy_path 4, variation 4, ambiguous 4, failure_prone 4, out_of_scope 4, adversarial 4`), kết quả **`Dataset hợp lệ`**.
