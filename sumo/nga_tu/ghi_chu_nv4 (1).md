# NV4: Ghi chú chạy thử

SUMO 1.29.0, seed 1. Chạy trên nga_tu.net.xml của NV3 (ngã tư vuông góc), đèn mặc định trong file mạng.
Cần chạy lại khi NV3 thay tọa độ thật.

## 12 xe thử
- 12/12 xe xuất hiện và ra đúng nhánh, mô phỏng kết thúc ở giây 121.
- Ở vạch dừng: xe rẽ phải ở làn 0, xe rẽ trái ở làn 2.
- Thời gian chờ lâu nhất 36 s (N_W).
- Xe đi thẳng (ví dụ W_E) có lúc chuyển sang làn 0 rồi quay lại làn 1. Làn 0 cũng được đi thẳng nên không sai.

## Thử chuyển làn (W_N, departLane="0")
| Giây | Vị trí trên W2C | Làn |
|---|---|---|
| 10 | 4,6 m | 0 (xuất hiện) |
| 11 | 17 m | 0 sang 1 |
| 12 | 30 m | 1 sang 2 |

Nhận xét: xe đổi làn ngay sau khi vào đường, mỗi giây một làn. SUMO ghi lý do là "strategic|urgent"
(phải vào đúng làn để rẽ trái). Đường vắng nên không phải chờ khoảng trống; khi đông xe cần thử lại.
File nộp đã để lại departLane="best".
