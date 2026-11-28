# Báo cáo Day 14 — Trần Thành Hùng — 2A202603247

- Mã học viên đúng: `2A202603247`

- `seed_tag` trong `d14_2A202630247/frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi trước lần chạy sweep dưới đây. Dự đoán được lập sau khi xem số đo cấu hình gốc trên Terminal; không có commit/push làm bằng chứng thời điểm ghi.

- Tham số tôi nghĩ giảm công sửa nhiều nhất: tăng `score_thr` và thử `min_points=5`.
- Vì sao: cấu hình gốc cần xóa 35 box nhưng chỉ cần thêm 8 box trên 3 frame, nên lỗi box thừa đang nhiều hơn lỗi bỏ sót. Tăng ngưỡng có thể loại bớt box yếu và giảm công xóa; nếu ngưỡng quá cao, box đúng có thể bị lọc mất, làm tăng công thêm.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 35 | 8 | 7 | 22.0 |
| `best_config.json` | 8 | 13 | 4 | 17.4 |

- Tham số đã đổi trong `best_config.json`: `score_thr` tăng từ `0.1` lên `0.5`; `min_points` giữ ở `0`. Sweep cho cùng chi phí với `min_points` bằng 0, 5 hoặc 10 ở ngưỡng 0.5.
- Kết quả leave-one-out:
  - `s01f08`: chọn `score_thr=0.5, min_points=0` → chi phí `7.3` (tốt nhất có thể `7.3`).
  - `s04f28`: chọn `score_thr=0.4, min_points=0` → chi phí `4.2` (tốt nhất có thể `3.2`).
  - `s05f45`: chọn `score_thr=0.5, min_points=0` → chi phí `6.8` (tốt nhất có thể `6.4`).
- Độ ổn định: leave-one-out chọn ngưỡng `0.4–0.5`, nhưng kết quả trên `s04f28` và `s05f45` chưa đạt mức tốt nhất có thể. Chỉ có 3 frame nên chưa đủ bằng chứng để kết luận cấu hình sẽ tổng quát tốt; vẫn chọn cấu hình sweep có tổng chi phí thấp nhất là `score_thr=0.5, min_points=0`.

## 3. Trước/sau (bước 8)

![So sánh cấu hình gốc và cấu hình đã tune trên s01f08](../../d14_2A202630247/compare/s01f08.jpg)

- `scripts/pp_compare.py` báo giảm **21%** công sửa trên 3 frame tập A (chi phí từ `22.0` xuống `17.4`).
- Dự đoán ở mục 1 đúng một phần: chi phí giảm và số box phải xóa giảm mạnh (`35` xuống `8`), nhưng số box phải thêm tăng (`8` lên `13`). Số box cần sửa giảm từ `7` xuống `4`; tổng chi phí vẫn giảm do lợi ích từ việc bớt xóa và bớt sửa lớn hơn phần công thêm tăng.


## 4. Tập B

Đánh giá cấu hình `best_config.json` trên 12 frame tập B cho thấy có 109 box trong nhãn tham chiếu và 150 box dự đoán. Script ghép được 102 box; cần xóa 48 box thừa, thêm 7 box bị bỏ sót và sửa 4 box.

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 48 | 7 | 4 | 23.4 |

- Thao tác chiếm nhiều chi phí nhất là **xóa box thừa**: 48 box, tương đương 14.4 điểm chi phí. Thêm 7 box tốn 7.0 điểm, còn sửa 4 box tốn 2.0 điểm.
- Chi phí tổng được tính theo công thức `0.3 × xóa + 1.0 × thêm + 0.5 × sửa`. Kết quả cho thấy cấu hình đã tune vẫn tạo nhiều box thừa trên tập B; pre-label giúp giảm công vẽ box bị bỏ sót nhưng vẫn cần kiểm tra và xóa box sai.

## 5. Giới hạn

- Tập A chỉ có 3 frame để tune. Số mẫu nhỏ nên cấu hình có chi phí thấp nhất trên tập A có thể chưa khái quát tốt sang các frame hoặc bối cảnh khác.
- Model được huấn luyện trên KITTI, khác dữ liệu và cảm biến VF; model gốc cũng không có lớp Truck/Bus tương ứng. Các quy tắc hậu xử lý dựa trên kích thước không thể thay thế việc người gán nhãn kiểm tra lớp và hình học của từng box.
- Chi phí là thước đo theo trọng số quy ước, không phải thời gian thao tác thực tế. Đánh giá cũng chỉ xét box trong bán kính 50 m và phụ thuộc ngưỡng ghép BEV IoU; sai khác ngoài phạm vi hoặc cách ghép này không được phản ánh đầy đủ.
