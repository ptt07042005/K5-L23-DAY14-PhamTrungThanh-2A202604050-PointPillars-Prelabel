# Báo cáo Day 14 — Phạm Trung Thành — 2A202604050

- Mã học viên dùng với `--student`: `2A202604050`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: Tăng `score_thr` lên khoảng `0.4–0.5` (chủ yếu lọc theo độ tin cậy).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Trên 3 frame tập A (`s02f41`, `s03f42`, `s05f06`), cấu hình gốc sinh tới `102` hộp nhưng nhãn tham chiếu chỉ có `28` vật thật (`77` hộp thừa phải xóa, chiếm `23.1 / 33.6` điểm chi phí, trong khi chỉ sót `3` vật = `3.0` điểm). Quan sát ảnh BEV `png_A/` và trên CVAT thấy phần lớn hộp thừa nằm ở bụi cây, tán cây và hàng rào hai bên đường với điểm tin cậy thấp (khoảng `0.2–0.4`), nên tôi dự đoán tăng `score_thr` lên khoảng `0.4–0.5` sẽ loại mạnh nhóm hộp rác này và giảm mạnh tổng công sửa.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 77 | 3 | 15 | 33.6 |
| `best_config.json` | 7 | 7 | 12 | 15.1 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.5`, `min_points: 0 -> 5`.
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):
  ```text
  Leave-one-out (chọn trên các frame còn lại, chấm trên frame bỏ ra):
    s02f41: cấu hình chọn {'score_thr': '0.5', 'min_points': '5'} → 5.5 (tốt nhất có thể 5.5)
    s03f42: cấu hình chọn {'score_thr': '0.5', 'min_points': '5'} → 2.8 (tốt nhất có thể 2.8)
    s05f06: cấu hình chọn {'score_thr': '0.5', 'min_points': '5'} → 6.8 (tốt nhất có thể 6.8)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Trên cả 3 lượt leave-one-out, cấu hình chọn trên 2 frame còn lại đều đồng nhất là `score_thr=0.5, min_points=5` và đạt đúng bằng mức `oracle` trên frame bỏ ra (`5.5`, `2.8`, `6.8`). Tôi chọn giữ `best_config.json` này để chạy pre-label Tập B vì nó cắt bỏ lượng hộp rác rất lớn trên cả 3 sequence khác nhau, tuy nhiên vẫn nhận thức rằng 3 frame Tập A là cỡ mẫu rất nhỏ nên cần kiểm chứng thực tế trên 12 frame Tập B.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202604050/compare/s03f42.jpg)

- `scripts/pp_compare.py` báo giảm **55%** công sửa trên tập A (`33.6 → 15.1`; riêng trên `s03f42` giảm từ `13.7 → 2.8`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: **Dự đoán ở Mục 1 đúng hướng.** Tăng `score_thr` từ `0.1` lên `0.5` là yếu tố quyết định: tổng số hộp thừa phải **xóa** giảm mạnh từ `77` xuống `7` (giảm `70 × 0.3 = 21.0` điểm chi phí) và hộp phải **sửa** giảm từ `15` xuống `12` (giảm `1.5` điểm). Đổi lại, ngưỡng lọc cao hơn làm số vật bị sót phải **thêm** tăng từ `3` lên `7` (tăng `4 × 1.0 = 4.0` điểm, ví dụ trên `s03f42` xuất hiện thêm 1 hộp xanh dương bị che phía trước xe đen, còn trên `s05f06` mất thêm xe tải có `score=0.45`). Ngoài ra `min_points=5` chỉ đóng góp phụ (`15.4 → 15.1`), nên phần lớn mức giảm chi phí (`33.6 → 15.1`) đến trực tiếp từ `score_thr=0.5`.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202604050/frames_B.txt --config d14_2A202604050/best_config.json --gt d14_2A202604050/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 33 | 22 | 82 | 72.9 |

*(Tổng trên 12 frame Tập B: `146` hộp tham chiếu trong phạm vi `50 m`, `157` hộp dự đoán từ `best_config.json`, khớp `124` hộp; chi phí trung bình `6.08` điểm/frame, cao hơn mức `5.03` điểm/frame trên 3 frame Tập A do Tập B có nhiều cảnh ngã tư đông xe và nhiều xe lớn/người đi bộ hơn.)*

- Loại box tốn công sửa nhất ở tập B:
  - **Xét theo nhóm thao tác**, nhóm **Sửa (`82` hộp = `41.0` điểm, chiếm `56.2%` tổng chi phí)** tốn công nhất, tập trung chủ yếu ở lớp `Car` (`79/82` hộp sửa, đặc biệt tại 2 cảnh giao lộ đông xe `s04f22` với `18` hộp sửa và `s04f02` với `10` hộp sửa). Nguyên nhân phổ biến là box dự đoán lệch kích thước `> 0.2 m` (`72` hộp — thường bị hụt thân xe do che khuất một phần hoặc lệch chiều cao/đáy hộp) và lệch tâm `> 0.3 m` (`33` hộp); ngoài ra có `17` hộp bị ngược đầu 180° cần xoay lại trên CVAT.
  - **Xét theo loại đối tượng bị bỏ sót phải Thêm mới (`22` hộp = `22.0` điểm, chiếm `30.2%`, trọng số cao nhất `1.0`/hộp)**, tốn công nhất là các lớp ngoài miền KITTI và đối tượng nhỏ: **`Bus` bị sót `3/3` (100%)** (`s02f01`, `s03f31`, `s03f53`), **`Truck` bị sót `4/5`** (và 1 xe tải còn lại ở `s03f04` bị dự đoán nhầm sang `Car`), cùng **`Cyclist` sót `6/10`** và **`Pedestrian` sót `6/7`** (điển hình là 4 người đi bộ sang đường ở `s04f02`).
  - Nhóm **Xóa (`33` hộp = `9.9` điểm, chiếm `13.6%`)** chủ yếu là hộp `Car` (`16`) và `Cyclist` (`13`) giả sinh ra trên bụi cây, dải phân cách, tường rào hoặc xe máy đỗ trống không có người lái.

## 5. Giới hạn

- **Cỡ mẫu tune rất nhỏ (`3` frame Tập A):** Việc chọn `score_thr=0.5, min_points=5` trên chỉ 3 frame (tổng 28 hộp thật, không có `Bus` và ít `Pedestrian`) dù ổn định theo leave-one-out (`3/3` khớp oracle trên Tập A) vẫn dễ lọc quá tay các đối tượng nhỏ/ít điểm trên 12 frame Tập B (`Pedestrian` sót `6/7`, `Cyclist` sót `6/10`) do dùng chung một ngưỡng `score_thr=0.5` cho cả 3 lớp thay vì tune riêng `thr_car`, `thr_cyc`, `thr_ped`.
- **Giới hạn của mô hình PointPillars pre-trained trên KITTI:** Trọng số KITTI chỉ học 3 lớp (`Car`, `Cyclist`, `Pedestrian`), không có lớp `Truck` và `Bus`. Luật hậu xử lý `vf_class` đổi nhãn dựa trên kích thước box không khắc phục được các xe buýt 11–12 m hoặc xe tải thùng vì mô hình thường không sinh box lớn (hoặc tách mảnh/bỏ sót hoàn toàn, dẫn tới sót `3/3` `Bus` và `4/5` `Truck` trên Tập B). Ngoài ra sự khác biệt về độ cao gắn LiDAR, mật độ điểm và ngữ cảnh giao thông đô thị VF so với KITTI khiến nhiều box vẫn lệch kích thước/tâm, ngược đầu 180°, hoặc nhận nhầm bụi cây/dải phân cách.
- **Bản chất của thước đo `correction_cost`:** Con số giảm `55%` trên Tập A (`33.6 → 15.1`) và chi phí `72.9` trên Tập B chỉ phản ánh hàm trọng số quy ước (`0.3 × xóa + 1.0 × thêm + 0.5 × sửa`) dựa trên ngưỡng hình học (`pos_tol=0.3 m`, `size_tol=0.2 m`, góc so theo modulo π), **không tương đương trực tiếp với số giờ công thực tế** của người gán nhãn (ví dụ lỗi ngược đầu 180° hay thời gian kiểm tra đối chiếu 7 camera cho các vật bị che khuất không được tính trọn vẹn trong công thức).
- **Minh bạch công cụ hỗ trợ (theo quy định mục Dùng AI):** Ngoài bước pre-label PointPillars của lab, quá trình rà soát và tinh chỉnh hộp 3D có sử dụng thêm script Python tự kiểm tra nội bộ (đối chiếu cụm điểm LiDAR, chiếu hộp lên 7 ảnh camera bằng `scripts/vf_qa.py` để phát hiện hộp lơ lửng/hộp giả/vật bị sót và hỗ trợ nạp bản đề xuất ở trạng thái chưa lưu lên CVAT). Toàn bộ các frame Tập A và Tập B đều đã được tự kiểm tra trực quan và tự tay bấm **Save** trên CVAT trước khi xuất `ref_A.json` và `ref_B.json`.
