# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt` cho baseline và mọi vòng train. Các vòng train dùng 50 epoch, ảnh 640 px và `freeze=23`.
- **Bộ test:** 30 ảnh từ ba đoạn ghi (R04, R05, R06; mỗi đoạn 10 ảnh), gồm 85 box: 73 `car`, 5 `truck`, 7 `pedestrian`.
- **Cách chọn 20 ảnh vòng 0 và lý do:** danh sách hiện có phân bố trên 7 đoạn ghi: R01, R02, R03, R07, R08, R09 và R10; mỗi đoạn có 2–3 ảnh. Danh sách tuân thủ khoảng cách tối thiểu 3 giây giữa các ảnh cùng đoạn. Lý do lựa chọn cá nhân cụ thể không được ghi lại (N/A).
- **Quy ước tự thêm khi gán nhãn:** N/A — không tìm thấy quy ước riêng ngoài hướng dẫn gán nhãn chung.
- **Vòng 0:** đã duyệt 20 ảnh, 51 box (41 `car`, 7 `truck`, 3 `pedestrian`).

## 2. Kết quả từng phase

AP50 và mAP50 được làm tròn 3 chữ số thập phân. Các vòng dùng cùng 30 ảnh test và cùng mã băm nhãn test.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.333 | 0.469 | 0.541 | 0.503 | 0.433 | 0.286 | 0.279 |
| round0 | 20 | 0.352 | 0.500 | 0.541 | 0.520 | 0.460 | 0.275 | 0.321 |
| round1 | 35 | 0.335 | 0.521 | 0.588 | 0.552 | 0.492 | 0.133 | 0.379 |
| round2 | 50 | 0.363 | 0.521 | 0.588 | 0.552 | 0.481 | 0.367 | 0.243 |

## 3. Từng vòng active learning

Đã duyệt đủ số ảnh model chọn ở cả hai vòng. `edits.json` thống kê thay đổi box so với pre-label, không phải tổng số box cuối cùng của mỗi vòng.

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 59 / 5 / 2 / 7 / 7 | `d19_129.jpg` (uncertainty 0.9614; 10 box dự đoán), `d19_243.jpg` (0.9364; 8 box): điểm bất định cao theo confidence của các box. |
| round2 | 15 / 15 | 46 / 0 / 0 / 3 / 3 | `d19_271.jpg` (0.8040; 5 box dự đoán), `d19_015.jpg` (0.8005; 5 box): vẫn có nhiều box confidence chưa chắc chắn. |

Round2 đã sinh danh sách 15 ảnh cho round3, nhưng chưa có nhãn hoặc kết quả train round3 nên chưa tính là một vòng đã hoàn thành.

## 4. Phân tích

- **So sánh model sau train với baseline COCO:** round2 đạt mAP50 0.363, tăng 0.031 so với baseline 0.333. AP50 `car` tăng 0.433 → 0.481; `truck` tăng 0.286 → 0.367; `pedestrian` giảm 0.279 → 0.243.
- **Lớp cải thiện nhiều nhất / kém nhất:** `truck` tăng nhiều nhất (+0.081 AP50). `pedestrian` kém nhất ở round2, giảm 0.036 so với baseline; lớp này từng đạt 0.379 ở round1 rồi giảm còn 0.243. Bộ test chỉ có 5 box truck và 7 box pedestrian, nên mỗi lỗi có thể làm AP thay đổi đáng kể; đây là một nguyên nhân có thể, không đủ dữ liệu để kết luận chắc chắn.
- **Lỗi theo ID ảnh ở round2:**
  - Bỏ sót: `d19_024.jpg`, box `truck` nhãn thật là (113, 122)–(143, 169). Model dự đoán (115.6, 121.3)–(164.7, 165.6); box dự đoán rộng hơn và IoU nằm sát nhưng dưới ngưỡng 0.50. Giả thuyết: localization của xe tải nhỏ bị lệch/rộng, dù model đã nhận ra lớp.
  - Nhận nhầm: `d19_070.jpg`, model dự đoán `car` confidence 0.909 tại (214.4, 157.8)–(241.9, 178.7), nhưng không có box `car` tương ứng trong nhãn test. Giả thuyết: đây có thể là xe ở xa không đạt ngưỡng chiều cao 16 px theo quy ước gán nhãn, nhưng model vẫn dự đoán.
- **Ảnh model chọn so với vòng 0:** vòng 0 được chọn thủ công và phân bố 2–3 ảnh trên mỗi đoạn trong 7 đoạn ghi. Các vòng sau xếp hạng ảnh theo độ bất định dự đoán, lọc ảnh quá gần hoặc gần trùng; ví dụ round1 ưu tiên `d19_129.jpg` và `d19_243.jpg` có uncertainty cao. Vì vậy lựa chọn sau tập trung vào ảnh model kém chắc chắn thay vì chỉ theo phân bố ban đầu.

CSV dự đoán và preview chỉ hiển thị confidence từ 0.25; AP50 vẫn tính cả dự đoán dưới ngưỡng này.

## 5. Giới hạn

- Bộ test chỉ có 30 ảnh từ ba đoạn ghi R04–R06, trong khi ảnh pool đến từ các đoạn khác. Kết quả phản ánh hiệu năng trên tập test nhỏ, cố định này; không đại diện chắc chắn cho các đoạn ghi hoặc điều kiện khác. Số box truck và pedestrian ít cũng làm so sánh theo lớp kém ổn định.
- **Dừng ở round2:** repo có nhãn và kết quả đến round2; round3 mới có danh sách ảnh chọn, chưa có nhãn hoặc kết quả train. Lý do cá nhân dừng ở đây không được ghi lại. Nếu có thêm hai giờ, tôi sẽ duyệt 15 ảnh round3, train và so sánh trên cùng bộ test; đồng thời rà các lỗi pedestrian và truck.
