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

## Công cụ và phiên bản
| Công cụ | Phiên bản |
|---|---|
| SUMO | 1.29.0, Windows 64-bit (.msi), tick `SUMO_HOME` khi cài |
| Python | 3.12, 64-bit |
| Docker | Thêm sau khi mã nguồn ổn định |

Kiểm tra sau khi cài: mở cửa sổ lệnh mới, gõ `sumo --version`, phải hiện 1.29.0. Không tự nâng cấp giữa chừng.

## Giai đoạn 1: đường, xe và đèn chưa cảm biến
| Phần | Người làm | File chính |
|---|---|---|
| 1. Ngã tư | [điền tên] | `sumo/nga_tu/`, `sumo/build_net.py` |
| 2. Ngã ba và mạng | [điền tên] | `sumo/mang_10_nut/` |
| 3. Loại xe | [điền tên] | `config/loai_xe.yaml` |
| 4. Spawn xe | [điền tên] | `config/khung_gio.yaml`, `sumo/tao_luong_xe.py` |
| 5. Đèn P1, P2 | Duy | `config/den.yaml`, `controller/` |

Mốc:
- Tuần 1: từng phần chạy riêng được.
- Tuần 2: ngã tư ghép xong, có đủ xe và đèn (mốc quan trọng nhất).
- Tuần 3: xe chạy xuyên suốt mạng ~10 nút.

Giai đoạn 2: cảm biến giả lập, P3, P4, P5, đo 4 chỉ số. Cảm biến AI và Godot 3D do Duy phụ trách.

## Quy ước kỹ thuật
| Mục | Quy ước |
|---|---|
| Tên nút | Ngã tư đơn: `C` ở giữa; `N`, `S`, `E`, `W` là 4 đầu đường |
| Tên đoạn đường | Từ nút A đến nút B là `A2B`, ví dụ `W2C` là từ Tây vào ngã tư |
| Làn | 3 làn mỗi hướng, đánh số từ lề phải: 0 rẽ phải và thẳng, 1 thẳng, 2 chỉ rẽ trái |
| Trục | Đông–Tây là trục chính; Bắc–Nam là trục phụ, lưu lượng bằng 0,6 trục chính |
| Lưu lượng trục chính | Vắng 300, bình thường 800, cao điểm 1.500 xe/giờ mỗi hướng vào |
| Tỉ lệ loại xe | Xe máy 75%, ô tô 18%, xe tải 5%, xe buýt 2% |
| Đơn vị | mét, giây, m/s, xe/giờ |
| Seed | Chạy thử dùng seed 1 |
| Kẹt xe | Chạy SUMO với `--time-to-teleport -1` |
| Đường dẫn | Dùng đường dẫn tương đối, không ghi `C:\Users\...` |

## Quy trình làm việc
- Mỗi thành viên một nhánh, chỉ sửa file thuộc phần mình.
- Trước khi làm: `git pull origin main`.
- Xong một phần nhỏ, khoảng 2 ngày một lần: mở pull request vào `main`, ghi đã làm gì và kèm ảnh sumo-gui.
- Duy duyệt rồi mới gộp. Không commit thẳng lên `main`.

## Cấu trúc thư mục
| Thư mục | Nội dung |
|---|---|
| `config/` | Tham số: khung giờ, loại xe, đèn, cảm biến |
| `sumo/` | Mạng đường, luồng xe, cảm biến |
| `controller/` | Thuật toán đèn P1–P5 |
| `experiments/` | Chạy kịch bản, đo chỉ số, xuất dữ liệu phát lại |
| `analysis/` | Biểu đồ so sánh |
| `tests/` | Kiểm thử |
| `docs/` | Kế hoạch, bảng nhiệm vụ, báo cáo, slide |
| `ai/` | Cảm biến AI (Duy) |
| `godot/` | Trình phát lại 3D (phần riêng của Duy) |
| `results/` | Kết quả chạy, không đẩy lên Git |

## Giới hạn
- Lưu lượng là giả định, chưa đối chiếu số liệu thực.
- Xe máy trong SUMO đi theo làn, không lách như thực tế.
- Kết quả là quy trình đánh giá phương án đèn, áp dụng được cho nút thực tế khi có số liệu đếm xe.

## Tài liệu
- Kế hoạch đồ án: `docs/ke-hoach.docx`
- Bảng nhiệm vụ giai đoạn 1: `docs/nhiem-vu-giai-doan-1.docx`
