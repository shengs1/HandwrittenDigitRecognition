# BÁO CÁO ĐỒ ÁN CUỐI KỲ

---

## 1. Trang bìa

**TRƯỜNG ĐẠI HỌC HÙNG VƯƠNG TP. HỒ CHÍ MINH**  
**KHOA KỸ THUẬT CÔNG NGHỆ**

**Học phần:** Lập trình cho Trí tuệ nhân tạo và Khoa học dữ liệu (Mã HP: `04224`)  
**Học kỳ:** Học kỳ I — Năm học 2026–2027  
**Hình thức:** Báo cáo nhóm

### ĐỀ TÀI 13: PHÂN LOẠI CHỮ SỐ VIẾT TAY (DIGITS / MNIST)

| Thông tin | Nội dung |
|---|---|
| Lớp | CT07PM |
| Giảng viên hướng dẫn | ThS. TRẦN TRƯƠNG TUẤN PHÁT |
| Ngày nộp báo cáo | 12/10/2026 |
| Kho mã nguồn (Git) | `https://github.com/shengs1/HandwrittenDigitRecognition` |

**Danh sách thành viên nhóm:**

| STT | Họ và tên | MSSV | Vai trò chính |
|---:|---|---|---|
| 1 | Trần Quốc Anh Dũng | 2305CT2048 | Data Analyst |
| 2 | Nguyễn Đức Thịnh | 2305CT2084 | Backend Developer |
| 3 | Đoàn Quang Khang | 2305CT2326 | Tester / QA Engineer |
| 4 | Đặng Đinh Đức Độ | 2305CT8100 | Report Writing |
| 5 | Trịnh Gia Hưng | 2305CT7673 | Frontend Developer |

---

## 2. Giới thiệu bài toán và mục tiêu

### 2.1. Xác định bài toán

Bài toán **phân loại chữ số viết tay** là một bài toán **học có giám sát — phân lớp đa lớp (multi-class classification)** với 10 lớp rời rạc. Đầu vào là một hình ảnh chứa một chữ số viết tay được biểu diễn dưới dạng vector đặc trưng cường độ điểm ảnh; đầu ra là **biến mục tiêu (nhãn)** $y \in \{0, 1, 2, 3, 4, 5, 6, 7, 8, 9\}$.

Dự án được tổ chức thành hai phần tách biệt và minh bạch nhằm vừa đáp ứng trọn vẹn yêu cầu cốt lõi của học phần, vừa khảo sát sâu hơn khả năng áp dụng thực tế khi nhận ảnh viết tay từ bên ngoài:

| Phần | Phạm vi dữ liệu và mô hình | Mục đích |
|---|---|---|
| **Phần A — Thực nghiệm chính** | Bộ dữ liệu **Digits** (`sklearn.datasets.load_digits`, 1.797 ảnh $8 \times 8$, 64 đặc trưng); so sánh đường cơ sở **Logistic Regression** (điểm ảnh thô) với **K-Nearest Neighbors (KNN)** và **Multilayer Perceptron (MLP)** trong `Pipeline`. | Thực hiện trọn vẹn quy trình khoa học dữ liệu (làm sạch, EDA, Pipeline chống rò rỉ, CV/tuning, phân tích lỗi, đường cong học, chi phí) và trả lời 5 câu hỏi định hướng của Đề tài 13. |
| **Phần B — Mở rộng nhận diện ảnh ngoài** | Giữ nguyên 03 `Pipeline` Phần A; so sánh 07 biến thể tiền xử lý ảnh tải lên trên 600 ảnh viết tay từ 03 nguồn mở (BHMSDS, Bitmap Numbers, HwD-1000) và huấn luyện riêng 01 mô hình **MLP — MNIST** trên tập MNIST $28 \times 28$ (784 đặc trưng). | Cải thiện khả năng xử lý ảnh ngoài Digits cho ứng dụng demo mà **không làm thay đổi** dữ liệu, kết quả hay quyết định chọn mô hình của Phần A. |

### 2.2. Mục tiêu phân tích cụ thể

1. **Khảo sát biểu diễn ảnh và vai trò của chuẩn hóa đặc trưng:** Phân tích cấu trúc dữ liệu ảnh số dạng vector điểm ảnh, kiểm tra chất lượng dữ liệu có ghi chép lý do và định lượng tác động của chuẩn hóa (`StandardScaler`) lên hiệu năng mạng nơ-ron MLP qua kiểm định chéo.
2. **Xây dựng đường cơ sở và so sánh có kiểm soát các họ mô hình:** Thiết lập đường cơ sở tuyến tính (`Logistic Regression` trên điểm ảnh thô), so sánh với mô hình dựa trên khoảng cách (`KNN`) và mạng nơ-ron (`MLP`) bằng cùng tập huấn luyện, cùng 5-fold Stratified CV, đảm bảo không rò rỉ dữ liệu.
3. **Phân tích lỗi, độ ổn định học và đánh đổi chi phí — độ chính xác:** Xác định các cặp chữ số dễ nhầm lẫn từ ma trận nhầm lẫn, phân tích đường cong học (learning curve) và lịch sử huấn luyện MLP để đánh giá dấu hiệu quá khớp, đồng thời đo lường thời gian huấn luyện, thời gian suy luận, thời gian tinh chỉnh và dung lượng mô hình.
4. **Đánh giá khả năng tổng quát hóa sang ảnh viết tay ngoài miền và triển khai demo:** Kiểm chứng mức độ suy giảm độ chính xác khi chuyển từ Digits sang ảnh ngoài, lựa chọn tiền xử lý và mô hình mở rộng một cách có kỷ luật (khóa theo tập validation trước khi chạm tập test), và đóng gói thành ứng dụng web Streamlit chỉ chạy suy luận từ `Pipeline` đã lưu.

### 2.3. Đường cơ sở và tiêu chí thành công

- **Đường cơ sở (Baseline):** `Pipeline([('scale', 'passthrough'), ('clf', LogisticRegression(C=1.0, solver='lbfgs', max_iter=3000, random_state=42))])` chạy trực tiếp trên 64 điểm ảnh thô (miền $0\text{–}16$). Việc giữ điểm ảnh thô cho baseline nhằm đúng mục đích đối chứng theo câu hỏi định hướng của Đề tài 13, không hàm ý rằng hồi quy logistic không hưởng lợi từ chuẩn hóa.
- **Độ đo chọn mô hình chính — Macro F1 trên kiểm định chéo 5-fold (CV Macro F1):**
  - *Lý do lựa chọn:* Bài toán gồm 10 lớp chữ số có vai trò ngang nhau — sai ở chữ số ít xuất hiện hơn hay dễ nhầm hơn (như số `8` hoặc số `1`) đều đáng chú ý như nhau. **Macro F1** tính trung bình điều hòa giữa Precision và Recall trên từng lớp rồi lấy trung bình cộng không trọng số qua cả 10 lớp, giúp tránh trường hợp một vài lớp dễ che khuất lỗi ở lớp khó.
  - *Độ đo bổ trợ:* **Accuracy** (tỷ lệ ảnh dự đoán đúng, trực quan và dễ báo cáo vì dữ liệu gần cân bằng), **Macro Precision**, **Macro Recall** và **Classification Report** chi tiết từng lớp $0\text{–}9$.
- **Quy tắc khóa lựa chọn mô hình trước khi xem tập kiểm tra:** Chọn mô hình có giá trị trung bình Macro F1 qua 5-fold CV cao nhất; nếu bằng nhau tuyệt đối thì ưu tiên theo tên mô hình tăng dần (`highest_cv_f1_macro_mean_then_name_ascending`). Không ép mạng nơ-ron phải thắng và tuyệt đối không đổi mô hình sau khi đã xem kết quả tập kiểm tra.
- **Tiêu chí kỹ thuật và tái lập:** Không rò rỉ dữ liệu (`fit` chỉ nằm trong `Pipeline` trên tập huấn luyện/từng fold); cố định `random_state = 42`; lưu đầy đủ cấu hình, phiên bản thư viện, mã băm SHA256 và bộ kiểm thử tự động xác minh tính nhất quán của toàn bộ số liệu.

---

## 3. Dữ liệu và làm sạch

### 3.1. Phần A — Bộ dữ liệu Digits (thực nghiệm chính)

#### Nguồn gốc và cấu trúc dữ liệu

- **Nguồn:** Hàm `sklearn.datasets.load_digits()` trong thư viện `scikit-learn 1.7.2`, xuất phát từ bộ dữ liệu công khai *Optical Recognition of Handwritten Digits* trên UCI Machine Learning Repository (nguồn gốc ảnh viết tay thu thập từ NIST, mỗi ảnh nhị phân $32 \times 32$ được chia thành lưới $8 \times 8$ khối không chồng lấn kích thước $4 \times 4$ và đếm số điểm ảnh nét trong mỗi khối để thu được giá trị nguyên trong đoạn $0\text{–}16$).
- **Quy mô và kiểu dữ liệu:**
  - Tổng số mẫu: **1.797 ảnh**; kích thước ảnh $8 \times 8$; số đặc trưng: **64 cột** (`pixel_0_0` đến `pixel_7_7`) cùng 01 cột nhãn `target`.
  - Kích thước mảng: `X.shape = (1797, 64)` (kiểu lưu trữ `float64`), `images.shape = (1797, 8, 8)`, `y.shape = (1797,)` (kiểu `int64`).
  - Miền giá trị thực tế: mọi điểm ảnh đều là số nguyên hữu hạn thuộc $[0, 16]$ (`values == np.floor(values)` đúng 100%); nhãn thuộc $\{0, 1, \dots, 9\}$.
  - Tỷ lệ giá trị thiếu theo từng cột: **0% (0/1.797)** trên toàn bộ **65 cột** (64 cột pixel + cột `target`).
  - Mã kiểm tra toàn vẹn dữ liệu (SHA256 của `X` nối `y`): `f6d9e39f37dc45d327f6db33428ee58970ccceabb2535a5c179de35886b70443`.
  - Nguồn kiểm chứng: `outputs/20261117T081201Z_fd32180f/data_summary.json`, `column_schema.csv`, `dataset_description.txt`.

#### Kiểm tra chất lượng và nhật ký quyết định làm sạch

Toàn bộ kiểm tra chất lượng được chạy tự động trong Mục 3 của notebook `digit_classification.ipynb` và lưu tại `data_quality.json`, `quality_flags.csv` và `train_image_diagnostics.csv`.

| Hạng mục kiểm tra | Kết quả thực tế | Quyết định xử lý | Lý do kỹ thuật |
|---|---:|---|---|
| Ô dữ liệu thiếu (`missing_cells`) | 0 / 116.805 | Giữ nguyên, không thêm `SimpleImputer` | Cả 65 cột đều thiếu 0%; không có cơ sở điền thiếu. |
| Giá trị không phải số (`nonnumeric_pixels`) | 0 | Giữ nguyên | Toàn bộ 64 đặc trưng đều là số hữu hạn. |
| Pixel ngoài miền $[0, 16]$ hoặc không nguyên | 0 | Giữ nguyên | Dù lưu `float64` theo chuẩn scikit-learn, toàn bộ giá trị đều là số nguyên thuộc $[0, 16]$; khớp hoàn toàn với `digits.images` khi reshape $8 \times 8$. |
| Nhãn không hợp lệ (`invalid_labels`) | 0 | Giữ nguyên | 100% nhãn là số nguyên trong $\{0, \dots, 9\}$. |
| Ảnh hằng (mọi pixel bằng nhau) | 0 | Giữ nguyên | Không có ảnh trống hoặc phẳng màu. |
| Ảnh trùng chính xác toàn bộ 64 pixel | 0 | Giữ nguyên 1.797 mẫu | Không có dòng trùng lặp hoàn toàn hay nhóm ảnh giống nhau khác nhãn (`conflicting_image_groups = 0`). |
| Ngoại lai độ sáng theo quy tắc IQR (chỉ tính trên tập train, $n = 1.437$) | 3 mẫu gắn cờ (`id = 1747, 818, 1766`) | **Giữ nguyên cả 3 mẫu** | Ba ảnh có cường độ pixel trung bình lần lượt là `6,6719`, `6,7656`, `6,5469` và có `36`, `39`, `39` pixel khác 0. Kiểm tra trực tiếp cho thấy cả ba đều là **chữ số 1 nét đậm hợp lệ**, không sai miền hay hỏng ảnh. Cờ thống kê IQR không đủ bằng chứng để loại mẫu viết thật. |

#### Chiến lược chia dữ liệu (Train/Test và 5-Fold Stratified CV)

- **Chia tập huấn luyện và tập kiểm tra:** Tỷ lệ **80% / 20%** với `train_test_split(..., test_size=0.2, stratify=y, random_state=42)` thu được **1.437 mẫu huấn luyện** và **360 mẫu kiểm tra**.
- **Kiểm tra chống trùng xuyên tập:** So sánh khóa chính xác toàn bộ 64 pixel giữa tập train và tập test cho kết quả **0 ảnh trùng** (`overlap_images = 0`).
- **Kiểm định chéo:** `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)` trên tập train (`cv_fold_audit.csv`):

| Fold | Số mẫu fit (`fit_n`) | Số mẫu validation (`validation_n`) | Số lớp xuất hiện | Số ảnh trùng xuyên fold |
|---:|---:|---:|---:|---:|
| 1 | 1.149 | 288 | 10 / 10 | 0 |
| 2 | 1.149 | 288 | 10 / 10 | 0 |
| 3 | 1.150 | 287 | 10 / 10 | 0 |
| 4 | 1.150 | 287 | 10 / 10 | 0 |
| 5 | 1.150 | 287 | 10 / 10 | 0 |

### 3.2. Phần B — Dữ liệu mở rộng (MNIST và 600 ảnh chữ viết tay 3 nguồn)

Nhằm đánh giá khách quan khả năng tổng quát hóa khi người dùng tải ảnh ngoài Digits lên ứng dụng demo, dự án thu thập và khóa hai tập dữ liệu ngoài hoàn toàn tách biệt với Phần A:

1. **Bộ dữ liệu MNIST (tải từ CVDF mirror, đối chiếu MD5 khớp mã nguồn `torchvision`, giấy phép CC BY-SA 3.0):**
   - **Tập huấn luyện gốc (60.000 ảnh $28 \times 28$):** Chia phân tầng `stratify`, `random_state = 42` thành **54.000 ảnh huấn luyện** và **6.000 ảnh validation ngoài** (đã xác minh 0 giao pixel giữa hai tập). Không áp dụng tăng cường dữ liệu (augmentation).
   - **Tập kiểm tra độc lập (9.890 ảnh):** Từ 10.000 ảnh MNIST test gốc, loại bỏ toàn bộ **110 ảnh đã từng xem** trong các đợt đánh giá lịch sử trước đó (10 ảnh fixture đầu tiên + 100 ảnh lượt kiểm tra trung gian) cùng các ảnh trùng nội dung pixel; còn lại **9.890 ảnh** không giao pixel với tập huấn luyện, được giữ kín đến sau khi khóa toàn bộ mô hình và tiền xử lý.

2. **Bộ 600 ảnh chữ viết tay từ 03 nguồn mở (không dùng để huấn luyện mô hình):**
   - Từ tổng kho ứng viên 31.200 ảnh (15.000 BHMSDS, 15.200 Bitmap Numbers, 1.000 HwD-1000) đã kiểm tra 0 ảnh hỏng, 0 trùng pixel, 0 nhãn mâu thuẫn, lấy mẫu ngẫu nhiên cố định (`default_rng`, `seed = 42`) đúng **20 ảnh / chữ số / nguồn** (200 ảnh / nguồn, tổng **600 ảnh**), chia cân bằng thành **300 ảnh validation** (10/lớp/nguồn) và **300 ảnh test** (10/lớp/nguồn). Toàn bộ đường dẫn, nhãn tác giả, kích thước và SHA256 byte/pixel được khóa tại `data/external_handwriting/manifest.csv` và `sample_lock.json`.

| Nguồn dữ liệu | Giấy phép | Bản chất ảnh | Cỡ mẫu chọn (Val / Test) | Lưu ý giới hạn nguồn gốc |
|---|---|---|---:|---|
| **BHMSDS** | MIT | Ảnh giấy viết tay đã được tác giả chụp, cắt khung và resize về $28 \times 28$. | 100 / 100 | Là ảnh giấy đã qua xử lý cắt khung, không phải ảnh chụp điện thoại nguyên bản; không có mã người viết (writer ID). |
| **Bitmap Numbers** | Dẫn xuất từ `kensanata/numbers` (CC0-1.0) | Ảnh scan giấy chuyển đổi PDF → PNG → BMP $128 \times 128$ RGB. | 100 / 100 | Có sẵn nhiễu nén/lề/méo tỷ lệ; bản dẫn xuất làm mất ánh xạ từng ảnh về nguồn gốc/người viết ở kho gốc. |
| **HwD-1000** | MIT | Chữ số do người vẽ thủ công bằng bút kỹ thuật số trên nền trắng $28 \times 28$. | 100 / 100 | Không phải ảnh chụp giấy/camera; không có mã người viết đáng tin để chia theo nhóm người viết. |

> **Lưu ý tính trung thực dữ liệu:** Vì cả 03 nguồn mở đều không cung cấp mã người viết đáng tin cậy, phép chia 300/300 bảo đảm không trùng lặp ở mức điểm ảnh nhưng **không khẳng định độc lập hoàn toàn theo người viết (writer-independent)**, và không đồng nhất bộ 600 ảnh này với ảnh chụp điện thoại thực tế nguyên bản.

---

## 4. Khám phá và trực quan hóa dữ liệu (EDA)

Toàn bộ 06 biểu đồ EDA Phần A được thực hiện **duy nhất trên tập huấn luyện (`n = 1.437`)** nhằm bảo đảm không rò rỉ thông tin từ tập kiểm tra sang quá trình khám phá dữ liệu.

### 4.1. Phân bố nhãn chữ số trên tập huấn luyện (EDA 1)

![EDA 1 — Phân bố chữ số trên tập train](../outputs/20261117T081201Z_fd32180f/figures/eda_01_class_distribution.png)

| Chữ số | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | Tổng |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Số mẫu train | 142 | 146 | 142 | 146 | 145 | 145 | 145 | 143 | 139 | 144 | **1.437** |
| Tỷ lệ (%) | 9,88% | 10,16% | 9,88% | 10,16% | 10,09% | 10,09% | 10,09% | 9,95% | 9,67% | 10,02% | **100%** |

- **Nhận định:** Các lớp chữ số phân bố rất đồng đều, dao động từ **139 mẫu** (lớp `8`) đến **146 mẫu** (lớp `1` và `3`), độ chênh lệch cực đại chỉ 7 mẫu ($\approx 0{,}49$ điểm phần trăm). Do dữ liệu không bị mất cân bằng lớp, không cần áp dụng các kỹ thuật tái lấy mẫu (SMOTE/oversampling). Tuy nhiên, việc sử dụng **Macro F1** vẫn giúp đánh giá công bằng hiệu năng trên từng chữ số cụ thể.

### 4.2. Ảnh mẫu đại diện từng chữ số (EDA 2)

![EDA 2 — Một ảnh mẫu mỗi lớp trên tập train](../outputs/20261117T081201Z_fd32180f/figures/eda_02_sample_images.png)

- **Nhận định:** Mỗi vector 64 đặc trưng khi định hình lại theo thứ tự hàng (`reshape(8, 8)`) khôi phục chính xác hình ảnh chữ số viết tay trên thang cường độ $0$ (nền tối/trắng khi đảo màu hiển thị `gray_r`) đến $16$ (nét đậm nhất). Có thể thấy độ nghiêng và độ dày nét thay đổi khá rõ giữa các chữ số (ví dụ số `1` `id=151` nghiêng phải; số `8` `id=18` có hai vòng khép kín bị mờ ranh giới ở lưới $8 \times 8$). Độ phân giải rất thấp (64 ô) khiến các chi tiết nét mảnh hoặc khe hở nhỏ dễ bị mất đi, đây là nguồn gốc trực quan giải thích các nhầm lẫn sau này.

### 4.3. Phân bố cường độ điểm ảnh (EDA 3)

![EDA 3 — Histogram cường độ pixel trên tập train](../outputs/20261117T081201Z_fd32180f/figures/eda_03_pixel_histogram.png)

- **Nhận định:** Trên tổng số $1.437 \times 64 = 91.968$ giá trị điểm ảnh của tập huấn luyện, giá trị $0$ chiếm khoảng **48,86%** — phản ánh vùng nền hợp lệ xung quanh nét chữ, **không phải giá trị thiếu (missing)**. Các giá trị còn lại trải đều từ $1$ đến $16$ với mật độ tăng lên ở mức cực đại $16$ (tâm nét chữ đậm). Vì phân bố cường độ lệch mạnh về 0 và khác nhau giữa các vị trí ảnh, việc đưa `StandardScaler` vào bên trong `Pipeline` sẽ giúp đưa các đặc trưng về cùng thang đo phương sai đơn vị cho các mô hình nhạy khoảng cách và gradient (KNN, MLP).

### 4.4. Ảnh trung bình theo từng lớp chữ số (EDA 4)

![EDA 4 — Ảnh trung bình theo lớp trên tập train](../outputs/20261117T081201Z_fd32180f/figures/eda_04_class_mean_images.png)

- **Nhận định:** Ảnh trung bình cho thấy cấu trúc hình học đặc trưng của từng chữ số: số `0` nổi bật với khoảng rỗng rõ rệt ở tâm; số `1` tập trung cường độ thành một dải dọc ở giữa; số `8` có vùng nét dày ở cả nửa trên và nửa dưới. Nét trung bình mờ hơn từng ảnh đơn lẻ do sự biến thiên vị trí và độ nghiêng giữa các người viết. Đáng chú ý, dải nét trục dọc của số `1` có sự giao thoa hình học đáng kể với phần thân giữa của số `8` ở độ phân giải $8 \times 8$ — một gợi ý trực quan phù hợp với cặp lỗi phổ biến `8 → 1` sẽ thấy ở Phần 7.

### 4.5. Bản đồ độ lệch chuẩn theo vị trí điểm ảnh (EDA 5)

![EDA 5 — Biến thiên từng vị trí pixel trên tập train](../outputs/20261117T081201Z_fd32180f/figures/eda_05_pixel_std_heatmap.png)

- **Nhận định:** Biến thiên cường độ tập trung mạnh ở vùng trung tâm ảnh nơi nét chữ giao cắt giữa các chữ số, đạt độ lệch chuẩn lớn nhất **6,5311** tại vị trí hàng 5, cột 2 (đánh số từ 0). Ngược lại, hai cột mép trái/phải có độ lệch chuẩn rất thấp, trong đó **3 đặc trưng tại chỉ số vector `0`, `32`, `39`** có độ lệch chuẩn bằng `0` trên tập train (luôn mang giá trị 0). Nhóm giữ nguyên toàn bộ 64 đặc trưng để bảo toàn cấu trúc không gian ảnh $8 \times 8$ thống nhất giữa các mô hình (`StandardScaler` của scikit-learn tự động xử lý an toàn cột có phương sai bằng 0 mà không gây chia cho 0). Lưu ý rằng độ lệch chuẩn chỉ đo mức độ dao động cường độ, không trực tiếp là tầm quan trọng đặc trưng (feature importance).

### 4.6. Chiếu giảm chiều PCA 2D trên tập huấn luyện (EDA 6)

![EDA 6 — PCA 2D trên tập train](../outputs/20261117T081201Z_fd32180f/figures/eda_06_pca_2d.png)

- **Nhận định:** Hai thành phần chính đầu tiên giữ lại tổng cộng **28,5019%** phương sai tập huấn luyện (`PC1 = 14,7592%`, `PC2 = 13,7427%`). Một số lớp như `0`, `4`, `6` tạo thành các cụm tương đối tách biệt ở vùng ngoại vi, trong khi nhiều lớp khác (`1`, `8`, `9`, `3`, `5`) chồng lấn mạnh ở trung tâm. Do còn tới **71,50%** phương sai nằm ngoài mặt phẳng 2D này, sự chồng lấn trên biểu đồ 2D **không** có nghĩa là các mô hình ở không gian gốc 64 chiều sẽ phân loại kém. Phép chiếu PCA chỉ được `fit` trên `X_train` phục vụ trực quan hóa EDA và **không đưa vào `Pipeline` huấn luyện**.

### 4.7. Khám phá dịch chuyển phân phối trên ảnh ngoài Digits (Phần B — tập validation)

Để lý giải vì sao các mô hình huấn luyện trên Digits thường suy giảm khi gặp ảnh viết tay từ bên ngoài, nhóm thống kê các đặc trưng mô tả hình học và độ sáng trên 300 ảnh validation ngoài so với 1.437 ảnh train Digits (tất cả đưa về cùng thang $0\text{–}16$ để so sánh):

![Phân phối đặc trưng ảnh ngoài vs Digits trên tập validation](../outputs/external_optimization_20261118T175401Z_4ca3a08f/analysis/figures/validation_distributions.png)

| Chỉ số mô tả trung bình (thang $0\text{–}16$) | Digits train ($n = 1.437$) | Ngoài validation — xử lý cũ ($n = 300$) | Ngoài validation — `gray_bbox` ($n = 300$) |
|---|---:|---:|---:|
| Độ sáng pixel trung bình | 4,8951 | 1,9805 | 2,1279 |
| Tỷ lệ pixel đúng bằng 0 (%) | 48,855% | 47,714% | 53,031% |
| Tỷ lệ vùng nét $\ge 20\%$ đỉnh sáng (%) | 42,213% | 31,693% | 31,307% |
| Tỷ lệ rộng / cao vùng nét | 0,6964 | 0,7307 | 0,7277 |
| Chiều cao vùng nét / chiều cao ảnh | 1,0000 | 0,9513 | 0,9513 |
| Tâm nét chuẩn hóa $(x / y)$ | 0,5087 / 0,4975 | 0,5002 / 0,4874 | 0,5013 / 0,4804 |

- **Nhận định:** Ảnh viết tay bên ngoài sau khi thu nhỏ về $8 \times 8$ có **độ sáng trung bình thấp hơn hơn 2 lần** (`1,98–2,13` so với `4,90`) và **diện tích vùng nét hẹp hơn rõ rệt** (`~31%` so với `42,2%`). Điều này cho thấy tồn tại sự dịch chuyển phân phối (distribution shift) mạnh về độ dày nét, mật độ điểm ảnh và bố cục khung hình giữa dữ liệu chuẩn hóa của UCI Digits và ảnh viết tay bên ngoài — là cơ sở kỹ thuật dẫn đến thí nghiệm mở rộng ở Phần B.

---

## 5. Phương pháp (Đặc trưng, Mô hình, Cách đánh giá)

### 5.1. Biểu diễn đặc trưng và vai trò của chuẩn hóa

- **Phần A (Digits):** Ảnh $8 \times 8$ được duỗi phẳng theo thứ tự hàng (`row-major`, `reshape(1, 64)`) thành vector 64 chiều với giá trị nguyên trong $[0, 16]$.
- **Vì sao cần chuẩn hóa điểm ảnh?** Mặc dù mọi điểm ảnh đều cùng đơn vị đo $[0, 16]$, phân phối thực tế giữa các vị trí pixel rất khác nhau (nhiều vị trí ở biên có phương sai gần 0, trong khi vùng trung tâm có độ lệch chuẩn tới `6,53`). Với **KNN** (tính khoảng cách Euclid $L_2$), các vị trí có phương sai lớn dễ chi phối khoảng cách. Với **MLP** (tối ưu gradient bằng Adam), chuẩn hóa về trung bình 0 và phương sai 1 (`StandardScaler`) giúp hàm mất mát điều hòa hơn, tối ưu hội tụ ổn định hơn và giảm nhạy cảm với trọng số khởi tạo.
- **Phần B (MLP — MNIST):** Ảnh $28 \times 28$ được duỗi phẳng thành vector 784 chiều (`float32`, miền $[0, 255]$) và chuẩn hóa tuyến tính vào đoạn $[0, 1]$ bằng `MinMaxScaler()` đặt bên trong `Pipeline`.

### 5.2. Kiến trúc Pipeline và cơ chế chống rò rỉ dữ liệu (Data Leakage)

Dự án áp dụng nghiêm ngặt 04 lớp bảo vệ chống rò rỉ dữ liệu:

1. **Đóng gói mọi bước chuẩn hóa trong `sklearn.pipeline.Pipeline`:** Không bao giờ gọi `scaler.fit(X)` trên toàn bộ tập dữ liệu trước khi chia train/test hoặc trước khi chạy kiểm định chéo. Trong `GridSearchCV` và `cross_validate`, scikit-learn tự động nhân bản (`clone`) `Pipeline` và chỉ `fit` bộ chuẩn hóa trên phần train của từng fold, sau đó `transform` trên phần validation.
2. **EDA và PCA cô lập trên tập train:** Toàn bộ 6 biểu đồ EDA và phép chiếu PCA 2D chỉ được tính trên `X_train` (`n = 1.437`).
3. **Khóa lựa chọn trước khi đánh giá tập kiểm tra (`selection_lock.json`):** Hàm `choose_model_by_cv(cv_summary)` không nhận `X_test` hay `y_test` làm tham số. Mọi lựa chọn siêu tham số và mô hình thắng cuộc đều được ghi vào `selection_lock.json` trước khi gọi `predict` trên tập kiểm tra 360 ảnh.
4. **Ghi nhận minh bạch về validation nội bộ của MLP:** Khi bật `early_stopping=True` (`validation_fraction=0.1`), `MLPClassifier` tự tách 10% mẫu trong tập đầu vào của bước `clf` làm tập dừng sớm nội bộ. Vì bước `scale` (`StandardScaler` ở Phần A, `MinMaxScaler` ở Phần B) nằm trước bước `clf` trong `Pipeline`, scaler có nhìn thấy đặc trưng của phần validation nội bộ này — tuy nhiên scaler **hoàn toàn không nhìn thấy outer validation fold của 5-fold CV, tập 6.000 validation ngoài của MNIST hay bất kỳ mẫu nào trong tập test**.

### 5.3. Cấu hình các mô hình và không gian tinh chỉnh (Phần A)

| Mô hình | Tiền xử lý trong `Pipeline` | Cấu hình cố định / Khởi đầu | Không gian tìm kiếm (`GridSearchCV`, 5-fold Stratified CV, `scoring='f1_macro'`) |
|---|---|---|---|
| **Logistic Regression** *(Baseline)* | `passthrough` (điểm ảnh thô) | `C=1.0`, `penalty='l2'`, `solver='lbfgs'`, `max_iter=3000`, `random_state=42` | Không tinh chỉnh (đánh giá 5-fold CV trực tiếp để làm mốc so sánh). |
| **K-Nearest Neighbors (KNN)** | `StandardScaler()` | `metric='minkowski'`, `p=2`, `n_jobs=1` | 6 cấu hình: `n_neighbors ∈ {3, 5, 7}` × `weights ∈ {'uniform', 'distance'}`. |
| **Multilayer Perceptron (MLP)** | `StandardScaler()` *(chọn qua đối chứng CV)* | `activation='relu'`, `solver='adam'`, `early_stopping=True`, `validation_fraction=0.1`, `n_iter_no_change=15`, `max_iter=300`, `random_state=42` | 4 cấu hình: `hidden_layer_sizes ∈ {(64,), (64, 32)}` × `alpha ∈ {0.0001, 0.001}`. |

- **Thí nghiệm đối chứng chuẩn hóa trên MLP:** Chạy cùng kiến trúc `MLP_INITIAL` (`(64, 32)`), cùng `cv_splits` (5 fold) và `random_state=42` trong hai điều kiện `raw` (`passthrough`) và `standard` (`StandardScaler()`) để định lượng trực tiếp lợi ích của chuẩn hóa.
- **Đo chi phí công bằng (`measure_final_pipeline`):**
  - Thực hiện dưới ngữ cảnh `threadpool_limits(limits=1)` (1 luồng tính toán trên cùng máy) để tránh nhiễu đa luồng.
  - Thời gian tinh chỉnh (`tuning_time_s`) được đo riêng bằng `GridSearchCV(..., refit=False)`.
  - Thời gian huấn luyện cuối (`final_fit_time_s`) đo trên bản `clone` mới `fit` 1 lần duy nhất trên toàn bộ 1.437 mẫu train.
  - Thời gian suy luận (`predict_median_time_s`) lấy **trung vị (median) của 5 lần gọi `predict(X_test)`** (360 ảnh) sau 1 lần chạy làm nóng (warm-up).
  - Dung lượng mô hình (`pipeline_bytes`) là kích thước tệp `.joblib` của toàn bộ `Pipeline` lưu với mức nén `compress=3`.

### 5.4. Thiết kế phương pháp mở rộng ảnh ngoài (Phần B)

- **Giai đoạn 1 — So sánh 07 biến thể tiền xử lý ảnh tải lên cho 3 `Pipeline` Digits cố định** (trong `external_preprocessing.py`):
  - Chuỗi đọc ảnh chung (`read_ink`): kiểm tra định dạng hợp lệ (PNG/JPEG/BMP/WebP), giới hạn 10 MB / 16 triệu pixel, xoay theo thông tin EXIF, ghép nền tương phản cho kênh alpha trong suốt, ước lượng màu nền từ viền ảnh (hoặc theo chế độ người dùng chọn), tách nét theo ngưỡng tương phản $\ge \max(12, 0{,}2 \times \text{contrast})$ và cắt sát vùng nét (bounding box).
  - 07 biến thể cố định: `baseline` (hàm cũ trên canvas $64 \times 64$ căn trọng tâm, thu nhỏ `BOX`), `gray_bbox` (thu nhỏ giữ tỷ lệ vào khung tối đa $24 \times 32$ trên canvas $32 \times 32$, căn giữa bounding box rồi cộng gộp khối $4 \times 4$ mô phỏng cấu trúc UCI tạo ảnh $8 \times 8$ trong $[0, 16]$), `gray_com` (như `gray_bbox` nhưng dịch theo trọng tâm), `binary35`, `binary50`, `binary35_thick` (nhị phân hóa rồi gộp khối $4 \times 4$), và `gray_wide` (khung nét rộng tối đa $28 \times 32$).
  - Quy tắc lựa chọn khóa trước (`protocol.json`): chọn biến thể có **mean Macro F1 trung bình của 3 mô hình Digits trên 300 ảnh validation ngoài** cao nhất, chỉ tích hợp nếu tăng $\ge 0{,}02$ so với `baseline` và Macro F1 của `KNN` không giảm.
- **Giai đoạn 2 — Huấn luyện đúng 01 mô hình mở rộng `Multilayer Perceptron (MLP) — MNIST`:**
  - Do các phương án $8 \times 8$ vẫn dưới ngưỡng tham khảo 90% accuracy trên MNIST validation (6.000 ảnh), thực hiện đúng phương án dự phòng đã chốt trước: tiền xử lý `mnist28` (thu nhỏ vùng nét vào hộp tối đa $20 \times 20$ trên canvas $28 \times 28$, căn trọng tâm có chặn cắt biên, `float32`, miền $[0, 255]$) kết hợp `Pipeline([('scale', MinMaxScaler()), ('clf', MLPClassifier(hidden_layer_sizes=(128, 64), activation='relu', solver='adam', alpha=0.0001, batch_size=256, early_stopping=True, validation_fraction=0.1, n_iter_no_change=8, max_iter=60, random_state=42))])`.
  - Mô hình học trên 54.000 ảnh train MNIST (trong đó 5.400 ảnh tách làm validation nội bộ, 48.600 ảnh cập nhật gradient), kiểm tra điều kiện tích hợp trên 6.000 validation ngoài ($\ge 90\%$ accuracy) và 300 validation chữ viết tay (hơn mô hình $8 \times 8$ tốt nhất $\ge 0{,}02$ Macro F1), rồi khóa toàn bộ trọng số và mã nguồn (`selection_lock.json`) trước khi chạy đánh giá cuối trên 9.890 ảnh MNIST test và 300 ảnh viết tay test.

---

## 6. Kết quả và so sánh với Baseline

### 6.1. Phần A — Thực nghiệm chính trên bộ dữ liệu Digits

*(Nguồn: Run chính thức `20261117T081201Z_fd32180f` tại `outputs/20261117T081201Z_fd32180f/`)*

#### A. Tác động của chuẩn hóa dữ liệu lên MLP (Đối chứng 5-fold CV)

| Điều kiện tiền xử lý | Fold 1 | Fold 2 | Fold 3 | Fold 4 | Fold 5 | Mean Macro F1 | Std Macro F1 (`ddof=0`) |
|---|---:|---:|---:|---:|---:|---:|---:|
| `raw` (điểm ảnh thô) | 0,9232 | 0,9369 | 0,9304 | 0,9513 | 0,9754 | **0,943452** | 0,018458 |
| `standard` (`StandardScaler`) | 0,9583 | 0,9578 | 0,9583 | 0,9585 | 0,9790 | **0,962365** | **0,008314** |
| **Chênh lệch (`standard − raw`)** | +0,0351 | +0,0209 | +0,0278 | +0,0071 | +0,0036 | **+0,018913 (+1,89 điểm %)** | **−0,010144 (giảm 55%)** |

- **Nhận xét:** Chuẩn hóa bằng `StandardScaler` cải thiện rõ rệt MLP ở cả 5 fold, nâng Macro F1 kiểm định chéo từ **94,3452%** lên **96,2365%** (**+1,8913 điểm phần trăm**, tương đương $\approx 2{,}00\%$ tăng tương đối) và cắt giảm độ lệch chuẩn giữa các fold từ `1,85` xuống `0,83` điểm phần trăm. Lưu ý đây là kết quả kiểm định chéo cho bước chuẩn hóa, tách biệt với độ chính xác kiểm tra `96,1111%`.

#### B. Kết quả tinh chỉnh siêu tham số (`GridSearchCV`, 5-fold CV trên train)

| Mô hình | Cấu hình thử nghiệm | Mean CV Macro F1 | Std CV (`ddof=0`) | Xếp hạng |
|---|---|---:|---:|---:|
| **KNN** | **`k = 3`, `weights = uniform`** | **0,976170** | **0,007575** | **1 (Chọn)** |
| KNN | `k = 5`, `weights = uniform` | 0,975589 | 0,009839 | 2 |
| KNN | `k = 5`, `weights = distance` | 0,975571 | 0,007350 | 3 |
| KNN | `k = 3`, `weights = distance` | 0,974753 | 0,008760 | 4 |
| KNN | `k = 7`, `weights = uniform` | 0,972750 | 0,006029 | 5 |
| KNN | `k = 7`, `weights = distance` | 0,972747 | 0,006006 | 6 |
| **MLP** | **`hidden = (64, 32)`, `alpha = 0.0001`** | **0,962365** | **0,008314** | **1 (Chọn)** |
| MLP | `hidden = (64, 32)`, `alpha = 0.001` | 0,962365 | 0,008314 | 1 (hòa; chọn cấu hình đầu) |
| MLP | `hidden = (64,)`, `alpha = 0.0001` | 0,954452 | 0,016975 | 3 |
| MLP | `hidden = (64,)`, `alpha = 0.001` | 0,954452 | 0,016975 | 3 |

Theo quy tắc khóa trước (`selection_lock.json`), **K-Nearest Neighbors (`k=3, weights='uniform', StandardScaler`)** được chọn làm mô hình chính thức với **CV Macro F1 = 0,976170 ± 0,007575**. *(Ghi chú: điểm CV của cấu hình thắng sau GridSearch mang thiên lệch lựa chọn nhẹ, không thay thế đánh giá độc lập trên tập kiểm tra.)*

#### C. So sánh hiệu năng trên tập kiểm tra (360 ảnh Digits độc lập)

![So sánh Accuracy và Macro F1 trên tập test sau khi khóa lựa chọn bằng CV](../outputs/20261117T081201Z_fd32180f/figures/model_comparison.png)

| Mô hình | Cấu hình đã khóa | CV Macro F1 (Mean ± Std) | Test Accuracy | Test Precision (Macro) | Test Recall (Macro) | Test Macro F1 | Số ảnh đúng / 360 |
|---|---|---:|---:|---:|---:|---:|---:|
| **Logistic Regression** *(Baseline)* | `passthrough`, `C=1.0`, `lbfgs` | 0,963687 ± 0,007866 | 95,8333% | 0,958731 | 0,958012 | 0,958075 | 345 / 360 |
| **K-Nearest Neighbors (KNN)** *(Được chọn)* | `StandardScaler`, `k=3`, `uniform` | **0,976170 ± 0,007575** | **96,6667%** | **0,967759** | **0,966424** | **0,966304** | **348 / 360** |
| **Multilayer Perceptron (MLP)** | `StandardScaler`, `(64, 32)`, `alpha=0.0001` | 0,962365 ± 0,008314 | 96,1111% | 0,961798 | 0,960944 | 0,960888 | 346 / 360 |

**So sánh chi tiết theo từng chữ số của mô hình được chọn (`KNN`) trên tập kiểm tra 360 ảnh:**

| Chữ số | Support | Precision (KNN) | Recall (KNN) | F1-score (KNN) | F1-score (LR Baseline) | F1-score (MLP) |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 36 | 1,0000 | 1,0000 | **1,0000** | 0,9859 | 0,9859 |
| 1 | 36 | 0,9211 | 0,9722 | **0,9459** | 0,8889 | 0,9041 |
| 2 | 35 | 0,8974 | 1,0000 | 0,9459 | **0,9859** | 0,9589 |
| 3 | 37 | 1,0000 | 0,9730 | **0,9863** | 0,9737 | 0,9589 |
| 4 | 36 | 0,9714 | 0,9444 | 0,9577 | **0,9730** | **0,9730** |
| 5 | 37 | 1,0000 | 1,0000 | **1,0000** | 0,9730 | 0,9867 |
| 6 | 36 | 0,9730 | 1,0000 | **0,9863** | 0,9859 | 0,9714 |
| 7 | 36 | 0,9459 | 0,9722 | 0,9589 | 0,9859 | **1,0000** |
| 8 | 35 | 0,9688 | 0,8857 | **0,9254** | 0,8571 | 0,8986 |
| 9 | 36 | 1,0000 | 0,9167 | 0,9565 | **0,9714** | **0,9714** |
| **Macro avg** | **360** | **0,9678** | **0,9664** | **0,9663** | **0,9581** | **0,9609** |

**Phân tích so sánh với Baseline:**
- **KNN vượt baseline nhất quán** trên cả CV (`+1,2483` điểm phần trăm Macro F1) lẫn tập kiểm tra (`+0,8333` điểm phần trăm Accuracy và `+0,8229` điểm phần trăm Macro F1, đúng thêm 3/360 ảnh), đặc biệt cải thiện mạnh ở hai lớp khó nhất là chữ số `8` (F1 tăng từ `0,8571` lên `0,9254`) và chữ số `1` (`0,8889` lên `0,9459`), đồng thời đạt tuyệt đối `1,0000` ở chữ số `0` và `5`.
- **MLP so với baseline:** Trên tập kiểm tra, MLP nhỉnh hơn baseline `+0,2778` điểm phần trăm Accuracy (346/360 so với 345/360 — đúng hơn đúng 1 ảnh) và `+0,2813` điểm phần trăm Macro F1. Tuy nhiên, trên CV 5-fold, trung bình Macro F1 của MLP (`0,962365`) lại **thấp hơn** baseline (`0,963687`) `0,1322` điểm phần trăm. Chênh lệch 1 mẫu trên một lần chia tập kiểm tra chưa đủ cơ sở để khẳng định MLP vượt trội chắc chắn so với Logistic Regression trên bộ dữ liệu Digits nhỏ ($n = 1.437$).

#### D. So sánh chi phí tính toán và dung lượng lưu trữ (Phần A)

*(Đo trên cùng máy, 1 luồng BLAS/OpenMP qua `threadpool_limits(1)`)*

| Mô hình | Thời gian fit cuối (s) | Thời gian predict median / 360 ảnh (s) | Thời gian tuning GridSearch (s) | Dung lượng `Pipeline` nén mức 3 (byte) |
|---|---:|---:|---:|---:|
| **Logistic Regression** *(Baseline)* | 0,098705 | **0,000798** | 0,000000 *(không grid; CV riêng 0,442s)* | **5.935** (~5,8 KB) |
| **K-Nearest Neighbors (KNN)** | **0,003107** | 0,004730 | 0,635378 | 140.738 (~137,4 KB) |
| **Multilayer Perceptron (MLP)** | 0,279319 | 0,001538 | 4,231378 | 159.039 (~155,3 KB) |

- **Đánh đổi chi phí — độ chính xác:**
  - **Logistic Regression** gọn nhẹ nhất (chỉ `5,8 KB`, nhỏ hơn KNN và MLP khoảng 24–27 lần) và suy luận nhanh nhất (`0,80 ms` cho 360 ảnh) vì chỉ cần một phép nhân ma trận trọng số $64 \times 10$.
  - **KNN** huấn luyện nhanh nhất (`3,1 ms`, chủ yếu lưu trữ ma trận 1.437 mẫu đã chuẩn hóa) nhưng suy luận chậm nhất (`4,73 ms`, chậm gấp $\approx 5{,}9$ lần LR) do phải tính khoảng cách tới toàn bộ mẫu huấn luyện; đổi lại đạt độ chính xác và Macro F1 cao nhất trên Digits.
  - **MLP** tốn chi phí huấn luyện (`279 ms`, gấp $\approx 90$ lần KNN), tinh chỉnh (`4,23 s`, gấp $\approx 6{,}7$ lần KNN) và dung lượng lớn nhất (`155,3 KB`), nhưng trên bộ dữ liệu nhỏ 64 chiều này chưa mang lại lợi thế vượt trội về độ chính xác.

---

### 6.2. Phần B — Kết quả mở rộng trên ảnh viết tay ngoài Digits

*(Nguồn: Run mở rộng `external_optimization_20261118T175401Z_4ca3a08f`)*

#### A. Kết quả chọn tiền xử lý trên tập Validation (300 ảnh ngoài + 6.000 MNIST)

| Biến thể tiền xử lý | Macro F1 LR (Ngoài 300) | Macro F1 KNN (Ngoài 300) | Macro F1 MLP (Ngoài 300) | **Mean Macro F1 ngoài (Tiêu chí chọn)** | Mean Accuracy MNIST Val (6.000) |
|---|---:|---:|---:|---:|---:|
| `baseline` (hàm cũ) | 0,5867 | 0,4784 | 0,4042 | 0,48980 | 39,694% |
| **`gray_bbox` (Được chọn)** | **0,6394** | **0,5998** | **0,5385** | **0,59260** | **43,722%** |
| `binary35` | 0,5849 | 0,4844 | 0,4551 | 0,50816 | 40,217% |
| `gray_com` | 0,5993 | 0,4906 | 0,4300 | 0,50661 | 40,178% |
| `binary50` | 0,5906 | 0,4855 | 0,4410 | 0,50569 | 40,511% |
| `gray_wide` | 0,6366 | 0,4361 | 0,4115 | 0,49473 | 41,061% |
| `binary35_thick` | 0,6123 | 0,3473 | 0,3502 | 0,43660 | 34,611% |

- `gray_bbox` vượt `baseline` **`+0,10280`** Mean Macro F1 trên tập validation ngoài (thỏa điều kiện $\ge 0{,}02$), đồng thời cải thiện KNN từ `0,4784` lên `0,5998`.
- Mô hình mở rộng `MLP MNIST28` đạt **97,3167% Accuracy** (Macro F1 `0,972961`) trên 6.000 ảnh MNIST validation và **90,0000% Accuracy** (Macro F1 `0,896684`) trên 300 ảnh viết tay validation (BHMSDS 86%, Bitmap 85%, HwD-1000 99%), thỏa mãn cả hai điều kiện tích hợp đã chốt trước khi mở khóa tập kiểm tra.

#### B. Kết quả đánh giá cuối cùng trên hai tập kiểm tra độc lập (báo cáo riêng từng bộ dữ liệu)

| Hệ thống đã khóa trước test | MNIST Test ($n = 9.890$) Accuracy | MNIST Test Macro F1 | Ảnh viết tay ngoài ($n = 300$) Accuracy | Ảnh viết tay ngoài Macro F1 | BHMSDS ($n = 100$) | Bitmap ($n = 100$) | HwD-1000 ($n = 100$) |
|---|---:|---:|---:|---:|---:|---:|---:|
| LR + xử lý cũ | 46,4105% | 0,473055 | 63,3333% | 0,642764 | 54% | 55% | 81% |
| KNN + xử lý cũ | 41,9312% | 0,427209 | 48,0000% | 0,490304 | 44% | 38% | 62% |
| MLP Digits + xử lý cũ | 36,8049% | 0,380337 | 49,6667% | 0,489448 | 49% | 35% | 65% |
| LR + `gray_bbox` | 49,4944% | 0,502436 | 64,6667% | 0,651633 | 57% | 55% | 82% |
| KNN + `gray_bbox` | 47,0677% | 0,471308 | 58,0000% | 0,573268 | 55% | 48% | 71% |
| MLP Digits + `gray_bbox` | 42,0829% | 0,434002 | 53,3333% | 0,538202 | 54% | 41% | 65% |
| **MLP MNIST28 (`mnist28`)** | **97,3913%** *(9.632/9.890)* | **0,973773** | **87,3333%** *(262/300)* | **0,871326** | **82%** | **82%** | **98%** |

#### C. Chi phí của mô hình mở rộng (Phần B)

- `MLP MNIST28` huấn luyện trên 54.000 ảnh trong **23,8956 giây** (30 iterations, dừng sớm không có cảnh báo hội tụ), dung lượng toàn bộ `Pipeline` nén mức 3 là **1.221.502 byte ($\approx 1{,}16\text{ MB}$)**.
- Thời gian suy luận batch gồm cả `predict + predict_proba` (2 luồng, 1 lần đo batch — không so trực tiếp với benchmark 1 luồng median 5 lần của Phần A):

| Hệ thống | Dung lượng `Pipeline` (byte) | Suy luận 9.890 ảnh MNIST (s) | Suy luận 300 ảnh ngoài (s) |
|---|---:|---:|---:|
| LR + `gray_bbox` | 5.935 | 0,010063 | 0,003444 |
| KNN + `gray_bbox` | 140.738 | 0,134679 | 0,012868 |
| MLP Digits + `gray_bbox` | 159.039 | 0,028096 | 0,004562 |
| **MLP MNIST28** | **1.221.502** | **0,090078** | **0,004740** |

**Nhận xét quan trọng cho Phần B:**
- Chỉ đổi tiền xử lý sang `gray_bbox` đã giúp ba mô hình Digits tăng đều trên ảnh viết tay ngoài (KNN tăng **+10,00 điểm phần trăm**, từ 48% lên 58%; MLP tăng +3,67 điểm; LR tăng +1,33 điểm), nhưng vẫn bị giới hạn bởi không gian $8 \times 8$ và cỡ tập train nhỏ (1.437 ảnh).
- `MLP MNIST28` nâng mạnh độ chính xác lên **97,39%** trên 9.890 ảnh MNIST và **87,33%** (262/300 đúng, còn 38 sai) trên 300 ảnh viết tay ngoài. Sự cải thiện này là kết quả tổng hợp của việc thay đổi **tập dữ liệu huấn luyện (MNIST 54.000 ảnh), độ phân giải ($28 \times 28$), kiến trúc mạng `(128, 64)` và tiền xử lý `mnist28`** — không quy toàn bộ mức tăng cho riêng một yếu tố đơn lẻ và không gộp chung với điểm Digits Phần A.

---

## 7. Phân tích lỗi, đường cong học và giới hạn

### 7.1. Ma trận nhầm lẫn và các cặp chữ số hay bị nhầm (Phần A)

| ![Ma trận nhầm lẫn Logistic Regression](../outputs/20261117T081201Z_fd32180f/figures/confusion_matrix_logreg_raw.png) | ![Ma trận nhầm lẫn KNN](../outputs/20261117T081201Z_fd32180f/figures/confusion_matrix_knn.png) | ![Ma trận nhầm lẫn MLP](../outputs/20261117T081201Z_fd32180f/figures/confusion_matrix_mlp.png) |
|---|---|---|

**Tổng hợp số ảnh sai và các cặp nhầm có hướng (`Nhãn thật → Nhãn dự đoán`) nổi bật trên 360 ảnh test Digits:**

| Mô hình | Tổng ảnh sai / 360 | Cặp nhầm phổ biến nhất | Các cặp nhầm khác (số lần) |
|---|---:|---|---|
| **Logistic Regression** | 15 | **`8 → 1` (4 lần)**, **`1 → 8` (3 lần)** | `0→2`, `1→3`, `5→3`, `6→8`, `7→4`, `8→5`, `9→4`, `9→8` (mỗi cặp 1 lần) |
| **K-Nearest Neighbors (KNN)** | **12** | **`8 → 1` (3 lần)**, **`4 → 7` (2 lần)** | `1→2`, `3→2`, `7→2`, `8→2`, `9→4`, `9→6`, `9→8` (mỗi cặp 1 lần) |
| **Multilayer Perceptron (MLP)** | 14 | **`8 → 1` (3 lần)**, **`9 → 8` (2 lần)** | `0→4`, `1→2`, `1→3`, `1→8`, `3→2`, `3→5`, `6→1`, `6→4`, `8→2` (mỗi cặp 1 lần) |

#### Phân tích các mẫu bị dự đoán sai điển hình

![Ảnh dự đoán sai — KNN (12 ảnh trên tập test)](../outputs/20261117T081201Z_fd32180f/figures/misclassified_knn.png)

*(Chi tiết thêm cho hai mô hình còn lại nằm tại `misclassified_logreg_raw.png` và `misclassified_mlp.png`.)*

- **Mẫu lỗi chung của cả 3 mô hình:** Có **5 mẫu kiểm tra** bị cả LR, KNN và MLP dự đoán sai gồm `id = 69, 129, 1264, 1553, 1790`; trong đó `id = 129, 1553, 1790` đều là trường hợp **`8 → 1`**. Điều này cho thấy cặp `8 → 1` là mẫu lỗi chung có tính hệ thống trên tập kiểm tra này, không phải sai sót riêng của một thuật toán. Tuy vậy, không nên khái quát hóa rằng mọi chữ số `8` đều khó: KNN vẫn nhận đúng **31/35** ảnh chữ số `8` (Recall `88,57%`).
- **Quan sát trực quan trên một số ảnh sai tiêu biểu của KNN:**
  - `id = 1553` (`8 → 1`): nét dọc trung tâm đậm và thẳng, trong khi hai vòng cong trên/dưới của số `8` mờ và bị nén chặt ở lưới $8 \times 8$, tạo cảm giác gần giống nét thẳng của số `1`.
  - `id = 1022` (`4 → 7`): phần nét ngang trên và nét xiên xuống rất nổi bật trong khi nhánh khép trái của số `4` nhạt, dễ trùng dáng với số `7`.
  - `id = 1100` (`9 → 8`): phần đuôi dưới của số `9` uốn cong sâu, tạo hình dáng gần vòng khép dưới của số `8`.
- **Thận trọng diễn giải:** Các nhận xét hình học trên là **giả thuyết trực quan** giúp lý giải giới hạn độ phân giải $8 \times 8$, không phải bằng chứng nhân quả tuyệt đối về cơ chế quyết định của từng mô hình. Nhóm **giữ nguyên toàn bộ nhãn gốc và mẫu khó**, không loại bỏ ảnh sai hay tinh chỉnh lại mô hình theo kết quả test.

### 7.2. Đường cong học (Learning Curve) và bằng chứng quá khớp

![Learning curves trên train/CV của 3 mô hình Phần A](../outputs/20261117T081201Z_fd32180f/figures/learning_curves.png)

| Số mẫu train / fold | LR Train / Val Macro F1 | KNN Train / Val Macro F1 | MLP Train / Val Macro F1 |
|---:|---:|---:|---:|
| 229 | 1,0000 / 0,9313 | 0,9478 / 0,9173 | 0,8901 / 0,8009 (±0,1035) |
| 459 | 1,0000 / 0,9444 | 0,9745 / 0,9415 | 0,9228 / 0,8725 (±0,0895) |
| 689 | 1,0000 / 0,9519 | 0,9785 / 0,9685 | 0,9604 / 0,9232 (±0,0379) |
| 919 | 1,0000 / 0,9547 | 0,9842 / 0,9713 | 0,9906 / 0,9483 (±0,0132) |
| **1.149 (cuối)** | **1,0000 / 0,9630** *(gap 3,70 đ%)* | **0,9876 / 0,9762** *(gap 1,15 đ%)* | **0,9817 / 0,9505** *(gap 3,11 đ%)* |

![Lịch sử huấn luyện MLP trên Digits (loss train và validation accuracy nội bộ)](../outputs/20261117T081201Z_fd32180f/figures/mlp_training_history.png)

- **Phân tích đường cong học theo cỡ mẫu:** Khi tăng lượng mẫu huấn luyện mỗi fold từ 229 lên 1.149, điểm validation của cả 3 mô hình đều cải thiện đều đặn và thu hẹp khoảng cách tổng quát hóa (generalization gap). Ở mốc 1.149 mẫu:
  - **KNN** có khoảng cách train–validation nhỏ nhất (**1,15 điểm phần trăm**) và validation cao nhất (`97,62%`), cho thấy tổng quát hóa cân bằng tốt.
  - **Logistic Regression** luôn đạt `100%` trên train ở mọi cỡ mẫu nhưng validation dừng ở `96,30%` (gap **3,70 điểm phần trăm**): đây là dấu hiệu có khoảng cách tổng quát hóa nhẹ (do dữ liệu 64 chiều gần tách tuyến tính trên tập nhỏ), chưa đủ nghiêm trọng để kết luận quá khớp nặng.
  - **MLP** dao động mạnh nhất khi dữ liệu ít (std validation lên tới `10,35` điểm phần trăm ở 229 mẫu) và ổn định dần khi tăng cỡ mẫu (gap cuối **3,11 điểm phần trăm**), phản ánh bản chất mạng nơ-ron cần nhiều dữ liệu hơn để ổn định.
- **Có xác định được chính xác epoch bắt đầu quá khớp không?**
  - **Câu trả lời trung thực là CHƯA đủ bằng chứng để chỉ ra một epoch quá khớp cụ thể.** Trên mô hình MLP cuối của Phần A, huấn luyện dừng sớm sau **52 iterations**, hàm mất mát train (`loss`) giảm liên tục từ `2,3952` xuống `0,0208`, trong khi `validation_scores_` (accuracy nội bộ trên 10% train) tăng lên rồi đi ngang bão hòa ở đỉnh **`97,9167%`** (giá trị cuối đường cong cũng là `97,9167%`, không xuất hiện xu hướng sụt giảm kéo dài).
  - Tương tự ở Phần B (`mlp_mnist_training.png`), `MLP MNIST28` chạy **30 iterations** (loss `0,4793 → 0,00075`, accuracy nội bộ tốt nhất `97,7593%` tại iteration 21, dừng sớm với `n_iter_no_change=8` mà không có suy giảm liên tục sâu). Cần lưu ý rằng **loss train** (cross-entropy) và **validation accuracy nội bộ** có đơn vị khác nhau nên không đặt chung trên một trục tung để so sánh trực tiếp.

### 7.3. Phân tích lỗi trên ảnh viết tay bên ngoài (Phần B)

![Ma trận nhầm lẫn trên 300 ảnh viết tay ngoài của 7 hệ thống](../outputs/external_optimization_20261118T175401Z_4ca3a08f/analysis/figures/handwriting_test_confusion_annotated.png)

![Minh họa 8 lỗi KNN cũ trước/sau tiền xử lý và MLP MNIST28](../outputs/external_optimization_20261118T175401Z_4ca3a08f/analysis/figures/handwriting_test_errors_before_after.png)

- **Ghi nhận lịch sử trước tối ưu (không gộp vào bảng Phần B):** Khi mới đưa 3 mô hình Digits ra thử nghiệm sơ bộ trên 10 ảnh fixture MNIST đầu tiên, cả 3 mô hình chỉ đạt `3/10`; mở rộng lên 100 ảnh MNIST test độc lập (`external_evaluation_20261118T165317Z_7e5a90dc`), độ chính xác của LR / KNN / MLP lần lượt là `46% / 40% / 37%` (mẫu ngoài rất hay bị đoán nhầm thành số `4`). Đây là bằng chứng lịch sử thúc đẩy nghiên cứu Phần B.
- **Phân tích 38/300 lỗi còn lại của `MLP MNIST28` trên tập kiểm tra ngoài:**
  - *Phân bố theo nguồn:* **18 lỗi** thuộc BHMSDS (`82/100`), **18 lỗi** thuộc Bitmap Numbers (`82/100`) và chỉ **2 lỗi** thuộc HwD-1000 (`98/100`). Sự chênh lệch rõ giữa nét vẽ kỹ thuật số sạch (HwD-1000) và ảnh scan/giấy (Bitmap, BHMSDS) cho thấy nhiễu nền, độ tương phản không đều và biến dạng hình học vẫn là thách thức lớn nhất.
  - *Các cặp nhầm có hướng nhiều nhất:* **`1 → 4` (6 lần)**, **`1 → 7` (4 lần)**, **`8 → 3` (3 lần)**, **`9 → 3` (3 lần)** và **`1 → 2` (2 lần)**; riêng nhãn thật `1` chiếm **12/38 lỗi** (nhiều nét số `1` có gạch chân ngang hoặc móc đầu dài theo lối viết châu Âu/giấy khác với nét thẳng đơn giản phổ biến trong MNIST).
  - *Vấn đề xác suất quá tự tin (overconfidence):* Trong 38 mẫu bị dự đoán sai, có tới **15 ảnh (39,5%)** mang xác suất dự đoán $\ge 90\%$ (trung bình `77,82%`, trung vị `84,49%`). Điều này khẳng định xác suất softmax chưa qua hiệu chỉnh **không thể dùng như cam kết chắc chắn đúng** trên dữ liệu ngoài miền huấn luyện.

### 7.4. Tổng hợp giới hạn và hướng cải tiến

| Hạn chế hiện tại | Phân tích nguyên nhân & tác động | Hướng cải tiến đề xuất |
|---|---|---|
| **Cỡ dữ liệu nhỏ và độ phân giải thấp ($8 \times 8$) ở Phần A** | 1.797 ảnh ($1.437$ train) khiến mô hình học sâu chưa phát huy ưu thế và dễ mất chi tiết nét nhỏ (`8 → 1`, `4 → 7`). | Thử nghiệm mở rộng trên tập chữ viết tay độ phân giải cao hơn (như MNIST/EMNIST) ở các nhánh nghiên cứu riêng mà vẫn giữ đối chứng rõ ràng. |
| **Chưa bảo đảm tách người viết (writer-independent)** | Cả Digits lẫn 3 nguồn mở 600 ảnh không cung cấp mã người viết đầy đủ để chia theo nhóm (`GroupKFold` / `GroupShuffleSplit`). | Thu thập bộ ảnh viết tay có gắn mã người viết/tờ giấy để đánh giá khả năng tổng quát hóa xuyên người viết thực sự. |
| **Chưa có tập ảnh chụp điện thoại thực tế có nhãn của nhóm** | 600 ảnh Phần B gồm giấy đã cắt, scan và vẽ số; chưa đại diện đầy đủ cho điều kiện ánh sáng, bóng đổ, góc nghiêng của camera điện thoại. | Nhóm tự thu thập tập ảnh điện thoại có nhãn (giữ ảnh gốc trước suy luận), đánh giá tách biệt trên ứng dụng đã chốt mà không dùng tập này để tinh chỉnh lại mô hình cũ. |
| **Xác suất dự đoán chưa hiệu chỉnh & chưa phát hiện ảnh ngoài miền (OOD)** | 15/38 lỗi của `MLP MNIST28` vẫn có xác suất $\ge 90\%$; ảnh chứa chữ cái, nhiều chữ số hoặc cảnh vật vẫn buộc phải gán vào 1 trong 10 lớp $0\text{–}9$. | Áp dụng hiệu chỉnh xác suất (Temperature Scaling / CalibratedClassifierCV trên tập validation riêng) và bổ sung bước phát hiện ngoài miền / phân đoạn nhiều chữ số. |
| **Kiến trúc MLP phẳng nhạy cảm với dịch chuyển & xoay góc** | Duỗi phẳng ảnh thành vector làm mất tính bất biến tịnh tiến cục bộ; chưa dùng tăng cường dữ liệu (rotation/affine/blur). | Sử dụng mạng tích chập **CNN** kết hợp data augmentation (chỉ áp dụng trên tập train) và tiền xử lý thích nghi ánh sáng cục bộ (adaptive thresholding) cho ảnh chụp giấy. |

---

## 8. Triển khai ứng dụng minh họa (Streamlit Demo)

### 8.1. Kiến trúc và nguyên tắc vận hành

Ứng dụng minh họa được xây dựng bằng **Streamlit** (`app.py`, module tiền xử lý `external_preprocessing.py`, cấu hình giao diện tối `.streamlit/config.toml`) tuân thủ nghiêm ngặt các nguyên tắc triển khai học máy an toàn:

- **Chỉ tải mô hình đã lưu, tuyệt đối không huấn luyện trong app:** Khi khởi động và suy luận, `app.py` đọc danh mục cố định từ `models/registry.json` (3 `Pipeline` Digits) và `models/external_registry.json` (1 `Pipeline` `MLP — MNIST` cùng cấu hình tiền xử lý `gray_bbox`). Mỗi tệp `.joblib` trước khi giải tuần tự đều được xác minh **mã băm SHA256**, kiểm tra đường dẫn nằm trong thư mục `models/` (chống path traversal), kiểm tra tương thích phiên bản `scikit-learn` (`InconsistentVersionWarning` chuyển thành lỗi rõ ràng), kiểm tra đã `fit`, đúng số đặc trưng (`64` hoặc `784`) và đủ 10 lớp `0–9`. Ứng dụng không tải lại MNIST và không gọi `Pipeline.fit()`.
- **Đồng nhất tiền xử lý và không chuẩn hóa hai lần:**
  - Nguồn **Ảnh kiểm tra Digits** *(mặc định)*: đọc đúng 360 mã ảnh từ `outputs/20261117T081201Z_fd32180f/split_indices.csv`, không tự chia lại tập kiểm tra; giữ nguyên 64 điểm ảnh gốc ($0\text{–}16$).
  - Nguồn **Ảnh mẫu Digits**: cho phép xem toàn bộ 1.797 ảnh Digits (có ghi chú rõ gồm cả tập huấn luyện và kiểm tra); giữ nguyên điểm ảnh gốc.
  - Nguồn **Tải ảnh từ máy**: hỗ trợ PNG, JPEG, BMP, WebP (tối đa 10 MB và 16 triệu pixel). Ba mô hình Digits dùng `gray_bbox` ($8 \times 8$, miền $0\text{–}16$); người dùng có thể chọn rõ tùy chọn **Multilayer Perceptron (MLP) — MNIST** (chỉ xuất hiện ở nguồn tải ảnh) để dùng `mnist28` ($28 \times 28$, 784 đặc trưng, miền $0\text{–}255$). Mọi bước `StandardScaler` / `MinMaxScaler` chỉ chạy **bên trong `Pipeline`** đã lưu, bảo đảm không chuẩn hóa hai lần.
- **Minh bạch giao diện và an toàn trạng thái:**
  - Ba thẻ tổng quan trên cùng (**Bộ dữ liệu Digits: 1.797 ảnh**, **Tốt nhất qua kiểm định chéo: KNN**, **Độ chính xác kiểm tra · KNN: 96,67%**) luôn phản ánh số liệu cố định của Phần A, tránh nhầm lẫn với xác suất dự đoán của từng ảnh tải lên.
  - Khung **Thông tin mô hình và quy trình xử lý ảnh** đọc động tham số thực tế trực tiếp từ `estimator.get_params()` và bước `scale` của `Pipeline` đang chọn.
  - Mọi thay đổi về mô hình, nguồn ảnh, mã ảnh, chế độ màu nền hoặc tệp tải lên đều lập tức xóa kết quả dự đoán cũ (qua băm ngữ cảnh `prediction_context`); ứng dụng không tự động chuyển đổi mô hình theo mức xác suất.
  - Ảnh trống, trong suốt, hỏng định dạng, độ tương phản quá thấp hoặc thiếu tệp mô hình/split đều hiển thị thông báo lỗi rõ ràng và vô hiệu hóa nút dự đoán thay vì làm sập ứng dụng.

![Giao diện ứng dụng Streamlit khi tải ảnh ngoài và chạy MLP — MNIST](../outputs/optimization_freeze_20261119T045133Z_728f35c1/clean_upload_1366x768.jpg)

### 8.2. Kiểm thử tự động và tái lập

Bộ kiểm thử tự động trong `tests/` gồm **53 unit test** (`test_contracts.py`, `test_artifacts.py`, `test_demo.py`, `test_external_optimization.py`), bao phủ toàn diện:
- **Hợp đồng notebook & chống rò rỉ dữ liệu:** xác thực cấu trúc JSON notebook 16 mục, cú pháp Python, không có lời gọi `fit`/`predict` trên mô hình trước mục khóa lựa chọn (ngoại trừ `pca_eda.fit_transform(X_train)`), chữ ký hàm `choose_model_by_cv` không nhận dữ liệu test, không có ảnh trùng xuyên train/test hay CV.
- **Tính nhất quán số liệu:** tái tính độc lập Accuracy, Macro Precision/Recall/F1, Classification Report, ma trận nhầm lẫn, cặp nhầm, danh sách ảnh sai, CV summary, learning curve và lịch sử MLP từ tệp dự đoán và đối chiếu khớp với toàn bộ CSV/JSON đã xuất.
- **Tiền xử lý ảnh & luồng Streamlit (`AppTest`):** kiểm tra tính bất biến đảo màu nền, kênh alpha trong suốt, xoay EXIF, căn giữa không méo tỷ lệ, xử lý file hỏng/trống/vượt dung lượng, kiểm tra `Pipeline.fit` bị chặn hoàn toàn khi chạy app, xóa kết quả cũ khi đổi lựa chọn, và xác minh kết quả dự đoán trên app khớp 100% với kết quả batch đã khóa của cả 4 mô hình.
- **Toàn vẹn dữ liệu 600 ảnh & khóa mở rộng:** xác minh SHA256 của toàn bộ 600 ảnh, cân bằng 10/lớp/nguồn/split và ràng buộc `external_registry.json` với `selection_lock.json`.

Toàn bộ **53/53 unit test đều đạt (OK)**, cùng với tệp `.gitattributes` bảo toàn đúng byte LF/CRLF khi sao chép kho mã nguồn giữa các máy Windows/Linux.

---

## 9. Kết luận và tổng hợp trả lời câu hỏi định hướng

### 9.1. Kết luận chung

Đồ án đã hoàn thành trọn vẹn quy trình khoa học dữ liệu từ xác định bài toán, kiểm tra và làm sạch dữ liệu có lý do, khám phá 06 biểu đồ EDA trên tập train, thiết kế `Pipeline` chống rò rỉ, kiểm định chéo và tinh chỉnh siêu tham số, phân tích lỗi sâu sắc, đánh giá chi phí đến triển khai ứng dụng minh họa Streamlit:

- Trong **thực nghiệm chính trên Digits (Phần A)**, **K-Nearest Neighbors (`k=3, weights='uniform', StandardScaler`)** đạt hiệu năng tốt nhất ở kiểm định chéo (**CV Macro F1 = 0,9762 ± 0,0076**) và được khóa trước khi đánh giá tập kiểm tra (**Test Accuracy = 96,67%**, **Macro F1 = 0,9663**, 348/360 ảnh đúng), vượt baseline Logistic Regression (`95,83%`) và MLP (`96,11%`). Chuẩn hóa `StandardScaler` chứng minh rõ lợi ích cho MLP (`+1,89` điểm phần trăm CV Macro F1 và giảm hơn nửa phương sai giữa các fold).
- Trong **nghiên cứu mở rộng ảnh ngoài (Phần B)**, việc chuyển tiền xử lý upload sang `gray_bbox` giúp cải thiện KNN trên 300 ảnh viết tay ngoài từ `48%` lên `58%`; đồng thời mô hình mở rộng **MLP — MNIST** đạt **97,39%** trên 9.890 ảnh MNIST test độc lập và **87,33%** (262/300) trên 300 ảnh viết tay ngoài mà không làm ảnh hưởng đến cấu trúc hay kết luận của Phần A.

### 9.2. Tổng hợp trả lời bộ câu hỏi chung và 5 câu hỏi Đề tài 13

| Câu hỏi định hướng (theo PDF học phần) | Tóm tắt câu trả lời dựa trên bằng chứng thực nghiệm |
|---|---|
| **1. Bài toán gì? Biến mục tiêu?** | Phân lớp đa lớp có giám sát (10 lớp); biến mục tiêu là nhãn chữ số $y \in \{0, \dots, 9\}$. |
| **2. Tiêu chí thành công & baseline?** | Baseline: `LogisticRegression` (C=1, lbfgs) trên 64 pixel thô. Tiêu chí chính: mean Macro F1 trên 5-fold Stratified CV (khóa trước khi xem test), bổ trợ Accuracy/Precision/Recall macro, không rò rỉ và tái lập được. |
| **3. Dữ liệu từ đâu, quy mô, tỷ lệ thiếu?** | Phần A: `load_digits()` (scikit-learn/UCI), 1.797 ảnh $8 \times 8$ (64 đặc trưng), 65 cột đều thiếu **0%**. Phần B: MNIST (CVDF, 54k train / 6k val / 9.890 test) và 600 ảnh viết tay từ 3 repo mở MIT/CC0 (300 val / 300 test). |
| **4. Vấn đề làm sạch & lý do xử lý?** | 0 giá trị thiếu, 0 sai miền/nhãn, 0 ảnh hằng, 0 trùng lặp → không dùng Imputer, giữ đủ 1.797 mẫu. Ba ảnh train có cờ IQR độ sáng (`id = 1747, 818, 1766`) được kiểm tra trực tiếp là số `1` nét đậm hợp lệ → quyết định giữ nguyên. |
| **5. Phòng tránh rò rỉ dữ liệu bằng cách nào?** | Mọi scaler nằm trong `Pipeline` (chỉ `fit` trên train fold), EDA/PCA chỉ chạy trên `X_train`, xác minh 0 ảnh trùng xuyên tập/fold, khóa mô hình vào `selection_lock.json` trước khi đánh giá tập test. |
| **6. Chọn độ đo nào và vì sao?** | Chọn **Macro F1** vì 10 chữ số có vai trò ngang nhau, phản ánh cân bằng Precision/Recall từng lớp thay vì để các lớp dễ che khuất lớp khó; báo cáo kèm **Accuracy** vì các lớp gần cân bằng (139–146 mẫu/lớp). |
| **7. Ảnh biểu diễn thế nào? Vì sao cần chuẩn hóa?** *(Câu 1 Đề tài 13)* | Ảnh Digits $8 \times 8$ duỗi theo hàng thành vector 64 chiều ($0\text{–}16$, `X=(1797, 64)`); ảnh MNIST $28 \times 28$ thành 784 chiều ($0\text{–}255$). Chuẩn hóa đưa các vị trí pixel có độ lệch chuẩn chênh lệch mạnh về cùng thang đo, giúp KNN tính khoảng cách công bằng và giúp MLP tăng CV Macro F1 từ **94,35% → 96,24%** (+1,89 điểm %) với độ dao động giảm hơn một nửa. |
| **8. Baseline đạt bao nhiêu? MLP cải thiện ra sao?** *(Câu 2 Đề tài 13)* | Baseline LR thô đạt **95,83%** Accuracy test (CV Macro F1 `96,37%`). MLP đạt **96,11%** Accuracy test (+0,28 điểm %, hơn 1/360 ảnh) nhưng CV Macro F1 lại thấp hơn baseline (`96,24%` vs `96,37%`). Do đó không khẳng định MLP cải thiện chắc chắn trên Digits; **KNN** mới là mô hình cao nhất (`96,67%` test, `97,62%` CV). |
| **9. Những cặp chữ số nào hay bị nhầm?** *(Câu 3 Đề tài 13)* | Trên 360 ảnh test Digits, **`8 → 1`** là cặp nhầm nhiều nhất ở cả 3 mô hình (LR 4 lần, KNN 3 lần, MLP 3 lần); ngoài ra LR hay nhầm `1 → 8` (3), KNN hay nhầm `4 → 7` (2), MLP hay nhầm `9 → 8` (2). Trên 300 ảnh ngoài với `MLP MNIST28`, cặp nhầm chính là `1 → 4` (6) và `1 → 7` (4). |
| **10. Đường cong học có chỉ ra điểm bắt đầu quá khớp?** *(Câu 4 Đề tài 13)* | Khi tăng train/fold từ 229 → 1.149, validation F1 tăng đều ở cả 3 mô hình; gap cuối của LR / KNN / MLP là `3,70 / 1,15 / 3,11` điểm %. Lịch sử MLP (52 iterations) cho thấy loss giảm xuống `0,0208` còn validation accuracy nội bộ bão hòa ở `97,92%`, không giảm kéo dài → **chưa đủ bằng chứng để xác định chính xác một epoch bắt đầu quá khớp**. |
| **11. So sánh chi phí và độ chính xác giữa mô hình đơn giản và mạng nơ-ron?** *(Câu 5 Đề tài 13)* | Trên Digits: LR nhỏ nhất (`5,9 KB`), predict nhanh nhất (`0,80 ms/360 ảnh`); KNN fit nhanh nhất (`3,1 ms`), độ chính xác cao nhất (`96,67%`) nhưng predict chậm nhất (`4,73 ms`); MLP tốn fit (`279 ms`), tuning (`4,23 s`) và dung lượng lớn nhất (`159 KB`) mà chưa thắng về điểm số. Khi mở rộng sang 54.000 ảnh MNIST $28 \times 28$, `MLP MNIST28` tốn `23,90 s` fit và `1,22 MB` nhưng vượt trội về độ chính xác trên ảnh ngoài (`87,33%` so với `58%–64,67%` của các mô hình Digits). |
| **12. Giới hạn và hướng cải tiến?** | Giới hạn: dữ liệu Digits nhỏ/$8 \times 8$, chưa tách người viết, xác suất chưa hiệu chỉnh, chưa kiểm thử trên tập ảnh chụp điện thoại thực tế của nhóm. Hướng cải tiến: thử nghiệm CNN + data augmentation trên train, hiệu chỉnh xác suất, phát hiện ảnh ngoài miền và đánh giá thêm tập ảnh điện thoại có nhãn. |

---

## 10. Phân công công việc, Tài liệu tham khảo và Phụ lục

### 10.1. Phân công công việc nhóm

*(Nhóm tự điền thông tin đóng góp thực tế và đối chiếu trước buổi bảo vệ)*

| STT | Họ và tên | MSSV | Hạng mục phụ trách | Minh chứng (notebook / code / báo cáo / slide) | Tỷ lệ đóng góp |
|---:|---|---|---|---|---:|
| 1 | `[Thành viên 1]` | `[MSSV]` | `[Ví dụ: Dữ liệu, làm sạch, EDA]` | `[Cell / commit / mục báo cáo]` | `[%]` |
| 2 | `[Thành viên 2]` | `[MSSV]` | `[Ví dụ: Pipeline, CV, tuning, phân tích lỗi]` | `[Cell / commit / mục báo cáo]` | `[%]` |
| 3 | `[Thành viên 3]` | `[MSSV]` | `[Ví dụ: Mở rộng ảnh ngoài, demo Streamlit, kiểm thử]` | `[Cell / commit / mục báo cáo]` | `[%]` |

### 10.2. Tài liệu tham khảo

1. Khoa Kỹ thuật Công nghệ — Trường Đại học Hùng Vương TP. Hồ Chí Minh (2026). *Hướng dẫn thực hiện đồ án cuối kỳ — Học phần Lập trình cho Trí tuệ nhân tạo và Khoa học dữ liệu (Mã HP: 04224)* (`docs/Huong_Dan_Do_An_CuoiKy.pdf`).
2. Alpaydin, E., & Kaynak, C. (1998). *Optical Recognition of Handwritten Digits*. UCI Machine Learning Repository. https://archive.ics.uci.edu/dataset/80/optical+recognition+of+handwritten+digits
3. Pedregosa, F. et al. (2011). *Scikit-learn: Machine Learning in Python* (`scikit-learn 1.7.2` — `load_digits`, `Pipeline`, `StandardScaler`, `MinMaxScaler`, `LogisticRegression`, `KNeighborsClassifier`, `MLPClassifier`, `StratifiedKFold`, `GridSearchCV`). https://scikit-learn.org/1.7/
4. LeCun, Y., Cortes, C., & Burges, C. J. *The MNIST Database of Handwritten Digits* (CVDF mirror, CC BY-SA 3.0).
5. Blachowski, W. (2019). *BHMSDS — Basic Handwritten Mathematical Symbols Dataset* (MIT License). https://github.com/wblachowski/bhmsds
6. Nishi, K. *Bitmap Numbers Dataset* (dẫn xuất từ *kensanata/numbers*, CC0-1.0 Public Domain). https://github.com/KentoNishi/Bitmap-Numbers-Dataset ; https://github.com/kensanata/numbers
7. Henning, N. (2024). *HwD-1000 Handwritten Digit Dataset* (MIT License). https://github.com/niklashenning/hwd-1000-dataset
8. Streamlit Documentation (`streamlit 1.67.0`) & Pillow Documentation (`pillow 13.0.0`).

### 10.3. Phụ lục kỹ thuật và tái lập

#### A. Môi trường và phiên bản thư viện (`requirements.txt`)

- **Hệ điều hành kiểm thử:** Windows 11 (`64-bit`), **Python 3.12.14**, `random_state = 42`.
- **Thư viện ghim phiên bản:** `numpy==2.3.5`, `pandas==2.3.3`, `matplotlib==3.11.2`, `seaborn==0.13.2`, `scikit-learn==1.7.2`, `joblib==1.6.0`, `scipy==1.18.1`, `threadpoolctl==3.8.0`, `streamlit==1.67.0`, `pillow==13.0.0`, `notebook==7.6.5`, `ipykernel==7.4.0`, `nbformat==5.11.1`, `nbclient==0.10.4`.

#### B. Định danh các lần thực nghiệm và mã kiểm tra toàn vẹn (SHA256)

| Thành phần | Đường dẫn tệp | Dung lượng (byte) | SHA256 |
|---|---|---:|---|
| `Logistic Regression` (Digits) | `models/20261117T081201Z_fd32180f/logreg_raw.joblib` | 5.935 | `4a8b780643e4c46d32a8cdd20692b16784c52470118c2668052f6c0fe5da95f8` |
| `KNN` (Digits — chọn chính thức) | `models/20261117T081201Z_fd32180f/knn.joblib` | 140.738 | `0ffb42df1ab1cf884f9c2b09bb1116602f0226153b71542300ffeb8d63211433` |
| `MLP` (Digits) | `models/20261117T081201Z_fd32180f/mlp.joblib` | 159.039 | `00ef926c4aeeb8aff5e8525d392f78a015d6ff1fca78f7c1f875aa55f17d725c` |
| `MLP — MNIST` (Mở rộng upload) | `models/external_optimization_20261118T175401Z_4ca3a08f/mlp_mnist.joblib` | 1.221.502 | `1618a82694c6fd6255b06fb2c1a6fd8e5233d2851693077418fc58e3f8594638` |
| Module tiền xử lý ảnh ngoài | `external_preprocessing.py` | 5.624 | `51a87adb661b5e54e931674416db1bbad6cb06f342c804497f388ec831f56443` |
| Khóa lựa chọn mở rộng | `outputs/external_optimization_20261118T175401Z_4ca3a08f/selection_lock.json` | — | `44d44ea10fe91dc40ec4ffe2623a1437a5876ff3e84494fd41043de7ca9655c3` |

#### C. Lệnh cài đặt, chạy ứng dụng và kiểm thử nhanh (Windows PowerShell)

```powershell
# 1. Tải kho mã nguồn (bật longpaths trên Windows)
git clone -c core.longpaths=true https://github.com/shengs1/HandwrittenDigitRecognition.git
cd HandwrittenDigitRecognition

# 2. Tạo môi trường ảo Python 3.12 và cài thư viện ghim
uv venv .venv --python 3.12
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
# (Hoặc dùng Python 3.12 cài sẵn: py -3.12 -m venv .venv && .\.venv\Scripts\python.exe -m pip install -r requirements.txt)

# 3. Chạy ứng dụng minh họa Streamlit
.\.venv\Scripts\python.exe -m streamlit run app.py --server.address 127.0.0.1

# 4. Chạy bộ kiểm thử tự động (53 unit tests)
.\.venv\Scripts\python.exe -X utf8 -m unittest discover -s tests -p "test_*.py" -v

# 5. Mở notebook thực nghiệm chính
.\.venv\Scripts\python.exe -m notebook digit_classification.ipynb
```
