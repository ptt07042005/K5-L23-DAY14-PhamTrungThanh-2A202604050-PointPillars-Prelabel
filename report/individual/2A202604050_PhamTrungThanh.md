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
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202604050/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202604050/frames_B.txt --config d14_2A202604050/best_config.json --gt d14_2A202604050/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- ...
