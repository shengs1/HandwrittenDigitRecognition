# Phân loại chữ số viết tay — Đề tài 13

[GitHub](https://github.com/shengs1/HandwrittenDigitRecognition) · Python 3.12 · scikit-learn · Streamlit

Đồ án cuối kỳ học phần **Lập trình cho Trí tuệ nhân tạo và Khoa học dữ liệu (Mã HP: 04224)** — Đề tài 13: Phân loại chữ số viết tay (0–9). Báo cáo tổng hợp chi tiết theo cấu trúc 10 mục của học phần nằm tại [docs/REPORT.md](docs/REPORT.md).

## Hai phần của dự án

| Phần | Dữ liệu và phương pháp | Vai trò |
|---|---|---|
| **A — Thực nghiệm chính** | Digits 1.797 ảnh 8×8 (64 đặc trưng); Logistic Regression trên điểm ảnh thô (baseline), K-Nearest Neighbors (KNN), Multilayer Perceptron (MLP) trong `Pipeline` | Trả lời đầy đủ yêu cầu và 5 câu hỏi định hướng Đề tài 13; KNN được chọn bằng kiểm định chéo 5-fold |
| **B — Mở rộng ảnh ngoài** | So sánh 7 biến thể tiền xử lý ảnh tải lên; huấn luyện riêng 01 mô hình `Multilayer Perceptron (MLP) — MNIST` trên MNIST 28×28; đánh giá trên 3 nguồn chữ viết tay ngoài | Cải thiện khả năng nhận diện ảnh ngoài cho ứng dụng demo mà không thay đổi mô hình hay số liệu Phần A |

Notebook thực nghiệm chính của Phần A là [digit_classification.ipynb](digit_classification.ipynb) (16 mục). Báo cáo chi tiết cả Phần A và Phần B nằm tại [docs/REPORT.md](docs/REPORT.md).

## Kết quả chính trên Digits (Phần A)

Nguồn: [model_comparison.csv](outputs/20261117T081201Z_fd32180f/model_comparison.csv) (Run `20261117T081201Z_fd32180f`). Chia 1.437 ảnh huấn luyện / 360 ảnh kiểm tra (`stratify=y`, `random_state=42`); kiểm định chéo `StratifiedKFold(5, shuffle=True, random_state=42)`. Bộ chuẩn hóa chỉ học bên trong `Pipeline` trên từng fold huấn luyện.

| Mô hình | Macro F1 kiểm định chéo (mean ± std) | Độ chính xác kiểm tra | Macro F1 kiểm tra |
|---|---:|---:|---:|
| Logistic Regression — điểm ảnh thô | 0,963687 ± 0,007866 | 95,8333% | 0,958075 |
| K-Nearest Neighbors (KNN) | **0,976170 ± 0,007575** | **96,6667%** | **0,966304** |
| Multilayer Perceptron (MLP) | 0,962365 ± 0,008314 | 96,1111% | 0,960888 |

KNN (`k=3`, `weights='uniform'`, `StandardScaler`) được khóa theo Macro F1 kiểm định chéo trước khi đánh giá tập kiểm tra. Bộ mô hình chính thức nằm tại `models/registry.json`.

## Kết quả mở rộng ảnh ngoài (Phần B)

Tiền xử lý `gray_bbox` được chọn bằng Macro F1 trung bình của ba `Pipeline` Digits trên 300 ảnh xác thực ngoài (**0,59260** so với **0,48980** của cách xử lý cũ). Mô hình mở rộng `Multilayer Perceptron (MLP) — MNIST` (`MinMaxScaler` → lớp ẩn `(128, 64)`, `random_state=42`, dừng sớm) học trên 54.000 ảnh MNIST (giữ riêng 6.000 ảnh xác thực ngoài), không dùng 600 ảnh chữ viết tay mới để huấn luyện.

| Hệ thống đã khóa trước kiểm tra | Độ chính xác MNIST (9.890 ảnh) | Độ chính xác ảnh ngoài (300 ảnh) | Macro F1 ảnh ngoài |
|---|---:|---:|---:|
| KNN + xử lý cũ | 41,9312% | 48,0000% | 0,490304 |
| KNN + `gray_bbox` | 47,0677% | 58,0000% | 0,573268 |
| MLP MNIST28 | **97,3913%** | **87,3333%** | **0,871326** |

Nguồn: [final_test/metrics.csv](outputs/external_optimization_20261118T175401Z_4ca3a08f/final_test/metrics.csv). Trên 300 ảnh kiểm tra ngoài, `MLP MNIST28` đúng 262/300 (BHMSDS 82/100, Bitmap Numbers 82/100, HwD-1000 98/100). Xem thêm [manifest 600 ảnh](data/external_handwriting/manifest.csv) và [nguồn/giấy phép](data/external_handwriting/SOURCES.md).

## Hướng dẫn chạy dự án lần đầu (sau khi clone)

### Yêu cầu trước khi cài

- **Git** (trên Windows cần bật `core.longpaths=true` để hỗ trợ đường dẫn artifact dài).
- **Python 3.12** (khuyến nghị đúng nhánh **3.12**, ví dụ `3.12.14`, vì [requirements.txt](requirements.txt) ghim phiên bản thư viện tương thích với Python 3.12 như `numpy==2.3.5` và `scikit-learn==1.7.2`; tránh dùng Python 3.13/3.14). Có thể dùng [uv](https://docs.astral.sh/uv/) nếu máy chưa cài sẵn Python 3.12.
- **Không cần huấn luyện lại mô hình:** Toàn bộ 04 `Pipeline` (`.joblib`) và tệp cấu hình/split cần thiết đã được lưu sẵn trong `models/` và `outputs/`; ứng dụng chạy suy luận trực tiếp và không tải thêm bộ dữ liệu MNIST khi mở.

### Bước 1 — Clone kho mã nguồn

```powershell
git clone -c core.longpaths=true https://github.com/shengs1/HandwrittenDigitRecognition.git
cd HandwrittenDigitRecognition
```

*(Trên macOS/Linux có thể dùng cùng lệnh `git clone` ở trên; `.gitattributes` tự động bảo toàn nguyên vẹn byte LF/CRLF của các tệp có checksum.)*

### Bước 2 — Tạo môi trường ảo Python 3.12 và cài đặt thư viện

**Windows PowerShell (cách 1 — máy đã cài sẵn Python 3.12):**

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**Windows PowerShell (cách 2 — dùng `uv`, tự động tải Python 3.12 nếu chưa có):**

```powershell
uv venv .venv --python 3.12
uv pip install --python .venv\Scripts\python.exe -r requirements.txt
```

**macOS / Linux:**

```bash
python3.12 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
```

*(Tất cả lệnh đều chạy trực tiếp từ thư mục gốc `HandwrittenDigitRecognition`, không cần kích hoạt `.venv` hay thay đổi `ExecutionPolicy` trên Windows.)*

### Bước 3 — Chạy ứng dụng minh họa (Streamlit)

**Windows PowerShell:**

```powershell
.\.venv\Scripts\python.exe -m streamlit run app.py --server.address 127.0.0.1
```

**macOS / Linux:**

```bash
./.venv/bin/python -m streamlit run app.py --server.address 127.0.0.1
```

Mở trình duyệt tại [http://localhost:8501](http://localhost:8501), chọn nguồn ảnh, chọn mô hình và nhấn **Nhận diện chữ số**.

| Nguồn ảnh trên giao diện | Mô hình và dữ liệu đầu vào |
|---|---|
| **Ảnh kiểm tra Digits** *(mặc định)* | 360 mã ảnh đúng split đã lưu; 03 mô hình Digits; giữ nguyên 8×8, 64 đặc trưng, miền 0–16 |
| **Ảnh mẫu Digits** | Toàn bộ 1.797 ảnh Digits (gồm cả train và test); 03 mô hình Digits; giữ nguyên điểm ảnh |
| **Tải ảnh từ máy** | 03 mô hình Digits dùng `gray_bbox` (8×8, 0–16); hoặc chọn **Multilayer Perceptron (MLP) — MNIST** dùng `mnist28` (28×28, 784 đặc trưng, 0–255) |

Ứng dụng hỗ trợ PNG/JPEG/BMP/WebP (tối đa 10 MB, 16 triệu pixel), chỉ tải các tệp `.joblib` tin cậy qua registry/SHA256 và không huấn luyện hay tải MNIST khi chạy.

### Bước 4 — Chạy kiểm thử tự động và mở Notebook (tùy chọn)

**Windows PowerShell:**

```powershell
.\.venv\Scripts\python.exe -X utf8 -m unittest discover -s tests -p "test_*.py" -v
.\.venv\Scripts\python.exe -m notebook digit_classification.ipynb
```

**macOS / Linux:**

```bash
./.venv/bin/python -X utf8 -m unittest discover -s tests -p "test_*.py" -v
./.venv/bin/python -m notebook digit_classification.ipynb
```

Notebook đã lưu sẵn kết quả thực nghiệm đầy đủ; không cần chạy lại `Run All` để mở ứng dụng demo. Bộ kiểm thử tự động gồm **53 unit test** xác minh hợp đồng notebook, chống rò rỉ dữ liệu, tính nhất quán artifact, tiền xử lý ảnh và các luồng hoạt động của Streamlit.

### Xử lý nhanh một số lỗi thường gặp khi chạy lần đầu

- **Báo lỗi `No runtime installed that matches 3.12` khi chạy `py -3.12`:** Dùng cách 2 với `uv` ở Bước 2 (hoặc cài đặt Python 3.12 từ [python.org](https://www.python.org/downloads/)).
- **Trùng cổng `8501`:** Thêm cờ `--server.port 8502` vào lệnh `streamlit run app.py` rồi mở `http://localhost:8502`.
- **Lỗi tên đường dẫn quá dài trên Windows khi clone:** Đảm bảo có tham số `-c core.longpaths=true` trong lệnh `git clone` ở Bước 1.

## Cấu trúc chính của kho mã nguồn

- `digit_classification.ipynb`: Notebook thực nghiệm chính gồm 16 mục (Phần A).
- `app.py`, `external_preprocessing.py`, `.streamlit/config.toml`: Ứng dụng minh họa Streamlit và module tiền xử lý ảnh ngoài.
- `models/`: Danh mục `registry.json`, `external_registry.json` và 04 `Pipeline` đã lưu (`.joblib`).
- `docs/REPORT.md`: Báo cáo tổng hợp toàn diện 10 mục theo [Hướng dẫn đồ án cuối kỳ](docs/Huong_Dan_Do_An_CuoiKy.pdf).
- `tests/`: Bộ kiểm thử tự động (53 unit test) và các script tái lập/xác minh thực nghiệm.
- `outputs/`, `data/`: Hồ sơ kết quả CSV/JSON/biểu đồ của các lần chạy và bộ 600 ảnh viết tay kèm giấy phép nguồn.
