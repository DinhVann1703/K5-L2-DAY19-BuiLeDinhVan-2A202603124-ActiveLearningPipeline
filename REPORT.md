# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt` (khởi tạo từ trọng số COCO pretrained, đóng băng `freeze = 23` lớp backbone khi fine-tune)[cite: 36, 37].
- **Số ảnh test và số box theo từng lớp** (`car`, `truck`, `pedestrian`): Bộ test gồm **30 ảnh** với tổng cộng **100 ground-truth box**, phân bổ theo từng lớp là: `car`: **83** box, `truck`: **10** box, `pedestrian`: **7** box[cite: 36].
- **Cách tôi chọn 20 ảnh vòng 0 và lý do:** Chọn thủ công 20 ảnh đa dạng từ pool (bao gồm các khung hình đường phố ban ngày, đoạn có nhiều xe `car` ở nhiều khoảng cách khác nhau, đoạn xuất hiện xe tải `truck` kích thước lớn/nhỏ và các giao lộ có người đi bộ `pedestrian`) để tạo tập hạt giống (seed set) cân bằng các lớp mục tiêu và bao phủ nhiều bối cảnh ánh sáng, góc nhìn ngay từ pha huấn luyện đầu tiên.
- **Quy ước tôi tự thêm khi gán nhãn** (kèm ID ảnh nếu có):
  - Bỏ qua các đối tượng quá nhỏ ở xa có chiều cao dưới ngưỡng $16\text{ px}$ (ví dụ: xe con ở mép trái xa trong `d19_117.jpg`, `d19_237.jpg`).
  - Không gán nhãn xe buýt khớp nối (`bus` trong COCO) vào lớp `truck` (ví dụ: xe buýt trắng-xanh bên phải trong `d19_093.jpg`), chỉ gán `truck` cho xe tải thùng và xe kéo/rơ-moóc chở khung (`d19_007.jpg`, `d19_030.jpg`, `d19_119.jpg`, `d19_163.jpg`, `d19_191.jpg`, `d19_234.jpg`).
  - Với xe bị che khuất một phần ở rìa ảnh (`d19_012.jpg`, `d19_093.jpg`, `d19_234.jpg`), chỉ vẽ box bao phần thân xe nhìn thấy được khi xác định rõ loại phương tiện; các trường hợp người đi bộ bị hòa lẫn hoàn toàn vào bóng râm tối không đủ cơ sở nhận diện (`d19_177.jpg`) thì không gán để tránh nhiễu nhãn.

## 2. Kết quả từng phase

**AP50** đo chất lượng phát hiện của từng lớp ở ngưỡng [IoU](docs/GUIDELINE.md#2-cách-vẽ-box) 0,50. **mAP50** là trung bình AP50 của các lớp có nhãn trong bộ test. Dấu `–` nghĩa là chỉ số chưa xác định, chẳng hạn AP50 của một lớp không có nhãn test.

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.668 | 0.776 | 0.760 | 0.768 | 0.862 | 0.399 | 0.742 |
| round0 | 20 | 0.734 | 0.857 | 0.840 | 0.848 | 0.926 | 0.467 | 0.810 |
| round1 | 35 | 0.795 | 0.857 | 0.840 | 0.848 | 0.942 | 0.593 | 0.850 |
| round2 | 50 | 0.811 | 0.869 | 0.860 | 0.864 | 0.936 | 0.671 | 0.827 |

*(Nguồn dữ liệu từ `results/summary.md` và các tệp `metrics.json` qua từng phase[cite: 35, 36, 37, 38, 39]).*

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15 / 15 | 53 / 8 / 1 / 6 / 10 | **`d19_030.jpg`** và **`d19_093.jpg`**: Model gán chồng chéo cả hai nhãn `car` và `truck` lên cùng một phương tiện (xe bán tải trắng trong `d19_030.jpg`, xe SUV đen ở rìa trái `d19_093.jpg`) hoặc nhận nhầm xe buýt sang `truck`; **`d19_012.jpg`** và **`d19_121.jpg`**: Bóng đổ đậm trên mặt đường và thùng rác ven đường làm model sinh nhiều box `car` giả với độ tin cậy không ổn định. |
| round2 | 15 / 15 | 33 / 2 / 1 / 2 / 7 | **`d19_122.jpg`** và **`d19_226.jpg`**: Model vẫn phân vân giữa `car` và `truck` trên cùng một box (đuôi xe van trắng sát mép phải `d19_122.jpg` và xe kéo khung đen ở `d19_226.jpg`); **`d19_101.jpg`** và **`d19_205.jpg`**: Ánh sáng ngược nắng buổi chiều tạo lóa và bóng râm khiến model nhận nhầm tán cây/mái nhà thành `truck` và thùng rác góc tối thành `car`. |

*(Tổng hợp từ `selections/round1.txt`, `selections/round2.txt`, `labels/round1.edits.json` và `labels/round2.edits.json`[cite: 1, 18, 40, 41]).*

## 4. Phân tích

- **So sánh model sau train với baseline COCO:** Sau 2 vòng Active Learning (tổng 50 ảnh train), **mAP50** tăng đều từ **0.668** (`baseline`) lên **0.734** (`round0`), **0.795** (`round1`) và đạt **0.811** (`round2`, tăng **+0.143** so với baseline). **Precision** tăng từ **0.776** lên **0.869**, **Recall** tăng từ **0.760** lên **0.860**, kéo **F1** tăng từ **0.768** lên **0.864**. Xét theo từng lớp ở `round2` so với `baseline`: `car` tăng từ **0.862** lên **0.936**, `truck` tăng từ **0.399** lên **0.671**, và `pedestrian` tăng từ **0.742** lên **0.827**[cite: 35, 36, 37, 38, 39].
- **Lớp nào cải thiện nhiều nhất, lớp nào kém nhất và vì sao?**
  - **Cải thiện nhiều nhất:** Lớp **`truck`** tăng mạnh nhất (**+0.272** AP50, từ `0.399` lên `0.671`), đồng thời giảm số lượng False Positive từ **9** xuống còn **0** (`Precision = 1.000` ở `round2`)[cite: 36, 39]. Nguyên nhân là baseline COCO thường nhận nhầm xe bán tải, SUV cỡ lớn hoặc xe buýt thành `truck`; qua hai vòng AL, chiến lược lấy mẫu bất định liên tục chọn các ảnh chứa xe tải/xe kéo khung đen (`d19_007`, `d19_030`, `d19_047`, `d19_119`, `d19_157`, `d19_191`, `d19_226`, `d19_234`) giúp model học đúng đặc trưng hình học của `truck` trong bộ dữ liệu này.
  - **Cải thiện kém nhất:** Lớp **`car`** tăng ít nhất về mặt biên độ (**+0.074** AP50, từ `0.862` lên `0.936`) vì ngay ở `baseline` COCO lớp `car` đã có hiệu năng nền rất cao (`0.862`) nên dư địa tăng không lớn bằng hai lớp còn lại. Tuy nhiên, xét về giá trị tuyệt đối ở `round2`, **`truck`** vẫn là lớp có AP50 thấp nhất (`0.671`, `Recall = 0.500`, còn bỏ sót 5/10 đối tượng test) do số mẫu `truck` thực tế trong pool ít và hình dạng xe tải thùng/rơ-moóc khung lưới đa dạng, khó khái quát hóa hết chỉ với 50 ảnh train[cite: 36, 39].
- **Lỗi theo ID ảnh:**
  - **Ví dụ bỏ sót (False Negative):** Ở `round2`, lớp `truck` còn 5 FN và lớp `car` còn 7 FN[cite: 39]. Tiêu biểu là các xe nằm ở khoảng cách xa hoặc bị che khuất một phần trong vùng bóng râm dưới hàng cây (các đoạn đường rợp bóng cây trong bộ test), kích thước box chỉ nhỉnh hơn ngưỡng $16\text{ px}$ một chút nên đặc trưng biên bị mờ và điểm tin cậy rơi dưới ngưỡng đánh giá.
  - **Ví dụ nhận nhầm (False Positive):** Ở `round2`, lớp `truck` có **0 FP** (`N/A` cho FP của `truck`), trong khi lớp `car` còn **11 FP** và `pedestrian` còn **2 FP**[cite: 39]. Lỗi FP của `car` thường xuất hiện ở các ảnh có bóng đổ gắt trên mặt đường hoặc cụm vật thể ven lề (thùng rác tối màu, bốt điện) có tỷ lệ khung hình gần giống đầu/đuôi xe bị che khuất.
- **Ảnh model chọn khác gì so với ảnh tôi tự chọn ở vòng 0?**
  - Ở **vòng 0**, 20 ảnh được chọn thủ công theo tiêu chí trực quan của con người: ưu tiên ảnh rõ nét, đầy đủ bối cảnh và phân bố đều các lớp.
  - Ở **vòng 1 và vòng 2**, thuật toán Active Learning tự động chọn các ảnh nằm sát ranh giới quyết định của model (uncertainty sampling): nhiều ảnh có điều kiện ánh sáng khó (ngược nắng hoàng hôn gây lóa kính ở `d19_166`, `d19_205`; bóng râm cây loang lổ ở `d19_012`, `d19_122`), hoặc chứa các đối tượng gây nhập nhằng ranh giới giữa `car` và `truck` (xe bán tải, xe kéo khung lưới, xe đỗ sát mép khung hình). Nhờ tập trung ngân sách gán nhãn vào các ca khó này, số lượng edit cần sửa giảm rõ rệt từ vòng 1 (25 thao tác sửa/thêm/xóa) xuống vòng 2 (12 thao tác) và mAP50 tiếp tục cải thiện dù chỉ thêm 15 ảnh mỗi vòng[cite: 40, 41].

## 5. Giới hạn

- **Bộ test 30 ảnh từ ba đoạn ghi giới hạn cách tôi diễn giải kết quả như thế nào?**
  - Kích thước mẫu nhỏ và mất cân bằng lớp nghiêm trọng: chỉ có **10 box `truck`** và **7 box `pedestrian`** trên toàn bộ 30 ảnh test[cite: 36]. Chỉ cần model nhận đúng thêm hoặc bỏ sót **1 box** ở hai lớp này cũng làm Recall/Precision nhảy **10% – 14.3%** (ví dụ ở `truck`, 1 TP tương ứng 10% Recall), dẫn đến dao động ngẫu nhiên lớn giữa các vòng (như AP50 `pedestrian` từ `0.850` ở `round1` xuống `0.827` ở `round2` chỉ vì chênh 1 FP)[cite: 38, 39].
  - Vì 30 ảnh test được trích từ **ba đoạn ghi hành trình** liên tiếp, các khung hình có độ tương quan cao về bối cảnh đường phố, góc camera và thời tiết; do đó kết quả mAP50 = `0.811` phản ánh tốt khả năng thích nghi trên cùng tuyến đường/miền dữ liệu này nhưng chưa đủ cơ sở để khẳng định khả năng tổng quát hóa sang điều kiện ban đêm, trời mưa hoặc đô thị khác.
- **Tôi dừng ở vòng nào, vì sao và sẽ làm gì nếu có thêm hai giờ?**
  - **Dừng ở `round2` (50 ảnh train):** Tốc độ tăng trưởng mAP50 đã bắt đầu bão hòa dần qua các vòng (`+0.066` ở `round0` $\rightarrow$ `+0.061` ở `round1` $\rightarrow$ `+0.016` ở `round2`), đồng thời số lỗi prelabel cần con người chỉnh sửa đã giảm hơn một nửa (từ 25 xuống 12)[cite: 35, 40, 41], cho thấy model đã khai thác phần lớn thông tin hữu ích từ các mẫu bất định trong pool hiện tại.
  - **Nếu có thêm hai giờ:** Tôi sẽ: (1) mở rộng pool bằng các đoạn ghi có nhiều `truck` và `pedestrian` hơn, sau đó chạy thêm **round3** với chiến lược kết hợp **uncertainty + diversity sampling** (tránh chọn các khung hình liền kề trùng bối cảnh); (2) tinh chỉnh siêu tham số huấn luyện (mở khóa thêm một phần backbone `freeze < 23` khi dữ liệu đã đạt 65–80 ảnh và áp dụng augmentation chuyên biệt cho bóng râm/ngược sáng) để nâng Recall của lớp `truck` từ `0.500` lên trên `0.750`.