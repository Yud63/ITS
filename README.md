# Đồ án ITS – Đề 8: Mô phỏng giao thông tại nút giao

Mô phỏng một ngã tư và mạng ~10 nút giao liên kết bằng SUMO, so sánh 5 phương án điều khiển đèn tín hiệu để giảm ùn tắc, đặc biệt ở giờ cao điểm.

## Mục tiêu
- So sánh đèn cố định (P1, P2) với đèn thích ứng (P3, P4) trên 1 ngã tư 4 pha.
- Mở rộng lên mạng ~10 nút (6 ngã tư + 4 ngã ba), thêm P5: các nút phối hợp qua cảm biến đặt trên đoạn đường.
- Lưu lượng giả định theo 3 khung giờ (vắng, bình thường, cao điểm), 4 loại xe (xe máy, ô tô, xe tải, xe buýt).
- Đo 4 chỉ số: thời gian chờ trung bình, độ dài hàng chờ, số lần dừng, thông lượng.

## Các phương án đèn
| Mã | Tên | Ý tưởng |
|---|---|---|
| P1 | Cố định chia đều | Mọi pha xanh bằng nhau |
| P2 | Cố định theo Webster | Chia xanh theo lưu lượng từng hướng |
| P3 | Thích ứng kéo dài xanh | Còn xe tới thì kéo dài xanh, trong giới hạn min/max |
| P4 | Thích ứng theo hàng chờ | Ưu tiên pha có nhiều xe chờ |
| P5 | Phối hợp qua cảm biến đoạn đường | Như P4, thêm số xe đang tới từ nút lân cận và tránh kẹt lan ngược |

## Cấu trúc thư mục
| Thư mục | Nội dung | Phần việc |
|---|---|---|
| `config/` | Tham số chỉnh được: khung giờ, loại xe, đèn, cảm biến | Chung |
| `sumo/` | Mạng đường, luồng xe, cảm biến | 1. Mạng lưới và lưu lượng |
| `controller/` | Thuật toán đèn P1–P5 | 2. Điều khiển đèn |
| `experiments/` | Chạy kịch bản, đo chỉ số, xuất dữ liệu phát lại | 3. Đo lường và thực nghiệm |
| `analysis/` | Biểu đồ so sánh | 3. Đo lường và thực nghiệm |
| `tests/` | Kiểm thử | 5. Kiểm thử và demo |
| `docs/` | Kế hoạch, báo cáo, slide | 4. Tài liệu và báo cáo |
| `ai/` | Cảm biến AI, trợ lý AI (nếu dư thời gian) | Mở rộng |
| `godot/` | Trình phát lại 3D | Phần riêng của trưởng nhóm |
| `results/` | Kết quả chạy (không đẩy lên Git) | |

## Công cụ
- SUMO + Python (TraCI/libsumo). Cài đặt chi tiết sẽ bổ sung khi bắt đầu code.
- Docker (tuỳ chọn) để cả nhóm chạy cùng môi trường.

## Quy ước làm việc
- Mỗi việc là một issue trên GitHub, có người nhận và hạn.
- Mỗi việc một nhánh, gộp vào `main` qua pull request, cần 1 người khác xem trước khi gộp.
- Không commit thẳng lên `main`.
- Đơn vị thống nhất: giây, mét, xe/giờ.
- Mốc rà soát: cuối tuần 2, 4, 6.

## Giới hạn
- Lưu lượng là giả định, chưa đối chiếu số liệu thực.
- Xe máy trong SUMO đi theo làn, không lách như thực tế.
- Kết quả là quy trình đánh giá phương án đèn, áp dụng được cho nút thực tế khi có số liệu đếm xe.

## Tài liệu
- Kế hoạch đồ án: `docs/ke-hoach.docx`
