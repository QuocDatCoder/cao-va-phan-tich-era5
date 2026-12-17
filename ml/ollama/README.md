# Hướng dẫn Huấn luyện & Triển khai Trợ lý AI ERA v2 (`ERA-VN-3B` trên Kaggle + Ollama)

Tài liệu này hướng dẫn chi tiết từng bước từ **chuẩn bị dữ liệu**, **huấn luyện mô hình QLoRA miễn phí trên Kaggle GPU T4**, **tải tệp GGUF** đến **nạp vào Ollama cục bộ** để Weather-Hub chạy ở chế độ **`hybrid`** (Tầng 1 ML Core + Tầng 2 Local LLM `ERA-VN-3B`).

> **Lưu ý:** Không cần GPU để chạy Weather-Hub cơ bản — khi chưa bật Ollama, hệ thống tự động chạy **Tầng 1 (ML Core CPU)** cùng **510 thẻ tri thức RAG** (`mode: ml_fallback`). Chỉ cần làm hướng dẫn này khi bạn muốn tự huấn luyện lại hoặc bật **Tầng 2 (`ERA-3B cục bộ`)**.

---

## Phần 1: Xuất dữ liệu huấn luyện (Chạy trên máy cá nhân)

Bỏ qua bước 1–2 nếu bạn đã có sẵn `ml/datasets/era_sft_train.jsonl` và `ml/datasets/era_sft_val.jsonl`.

### 1. Cài gói Python cần thiết
```powershell
python -m pip install -r requirements-ml.txt pyarrow psycopg[binary]
```

### 2. Xuất dữ liệu khí tượng sạch từ PostgreSQL (Docker đang chạy)
```powershell
# Xuất từ PostgreSQL trong Docker (thay --db-name đúng theo DATABASE_URL trong .env)
python -m ml.data_loader --via-docker --db-name weatherhub_sqlite_20261202 --out ml/data/hourly_clean.parquet
```
*(Nếu muốn huấn luyện lại cả **Tầng 1 ML Core** trên CPU i7/Ryzen, chạy thêm 3 lệnh bên dưới — mất ~2–3 phút):*
```powershell
python -m ml.train_anomaly
python -m ml.train_forecast
python -m ml.eval_layer1
```

### 3. Sinh bộ dữ liệu hội thoại SFT (`2.400` mẫu) và kiểm định chống rò rỉ
```powershell
python -m ml.build_era_dataset --parquet ml/data/hourly_clean.parquet --out-dir ml/datasets --total 2400
python -m ml.validate_dataset
```
Sau bước này, thư mục `ml/datasets/` sẽ có 2 tệp quan trọng cần tải lên Kaggle:
- `ml/datasets/era_sft_train.jsonl` (`2.000` mẫu huấn luyện)
- `ml/datasets/era_sft_val.jsonl` (`200` mẫu kiểm định)

---

## Phần 2: Huấn luyện `ERA-VN-3B` (QLoRA) trên web Kaggle (Miễn phí)

Kaggle cấp **30 giờ GPU miễn phí/tuần** (mỗi phiên chạy tối đa 12 giờ), đủ huấn luyện trọn vẹn trong **~35–50 phút**.

### Bước 1: Chuẩn bị tài khoản Kaggle & xác minh SĐT
1. Truy cập https://www.kaggle.com và đăng nhập (hoặc tạo tài khoản mới).
2. Vào **Settings** (góc trên phải → Avatar → *Settings*) → mục **Phone Verification** → xác minh số điện thoại *(bắt buộc để mở khóa GPU T4 và Internet trên Kaggle)*.

### Bước 2: Tải 2 tệp JSONL lên làm Kaggle Dataset
1. Ở thanh bên trái Kaggle, chọn **Datasets** → bấm **+ New Dataset**.
2. Kéo–thả 2 tệp từ máy lên:
   - `ml/datasets/era_sft_train.jsonl`
   - `ml/datasets/era_sft_val.jsonl`
3. Đặt tên Dataset (ví dụ: `weatherhub-era-sft`), để chế độ **Private**, rồi bấm **Create**.

### Bước 3: Tạo Notebook & Import tệp huấn luyện
1. Ở thanh bên trái Kaggle, chọn **Code** → bấm **+ New Notebook**.
2. Trên thanh menu của Notebook: chọn **File** → **Import Notebook**.
3. Chọn tệp [`ml/notebooks/train_era_qwen25_3b.ipynb`](../notebooks/train_era_qwen25_3b.ipynb) từ máy tính của bạn → bấm **Import**.

### Bước 4: Cấu hình GPU, Internet và gắn Dataset (Bắt buộc)
Nhìn khung **Notebook Options** (panel bên phải màn hình Kaggle):
1. **Input → + Add Input:** Tìm tên Dataset bạn vừa tạo ở Bước 2 (`weatherhub-era-sft`) và bấm dấu **`+`** để gắn vào Notebook.
2. **Accelerator:** Chọn **`GPU T4 x2`** (hoặc **`GPU P100`** / **`GPU T4`** — notebook đã đặt sẵn `CUDA_VISIBLE_DEVICES = '0'` để tránh lỗi đa GPU).
3. **Internet:** Bật **`On`** (để tải thư viện `unsloth` và trọng số nền `Qwen2.5-3B-Instruct-bnb-4bit`).
4. **Persistence:** Chọn **`Files only`** (tùy chọn).

### Bước 5: Chạy huấn luyện bằng `Save & Run All (Commit)` *(Rất quan trọng!)*
> **Cảnh báo:** **KHÔNG** chỉ bấm `Run All` trong chế độ Draft Session rồi để tab trình duyệt ngủ — Kaggle sẽ tự ngắt phiên khi mất kết nối hoặc hết thời gian chờ.

1. Ở góc trên bên phải màn hình Notebook, bấm nút **`Save Version`**.
2. Chọn **`Save & Run All (Commit)`**.
3. Mở **Advanced Settings** → đảm bảo tùy chọn lưu output là **Always save output** → bấm **`Save`**.
4. Kaggle sẽ chạy ngầm toàn bộ 7 cell trong khoảng **35–50 phút** (bạn có thể đóng tab hoặc xem tiến độ trực tiếp ở góc dưới bên trái mục *View Active Events*):
   - Cài `unsloth`, `trl`, `peft`, `bitsandbytes`, `datasets`.
   - Tự động dò `era_sft_train.jsonl` và `era_sft_val.jsonl` trong `/kaggle/input`.
   - Huấn luyện QLoRA `2 epochs` (`r=16`, `lora_alpha=32`, `max_length=2048`, `train_on_responses_only`).
   - Chạy 3 bài test nhanh tiếng Việt và xuất tệp lượng tử hóa **`Q4_K_M`** (`~1,80–1,95 GB`), tự dọn thư mục checkpoint trung gian.

### Bước 6: Tải tệp `.gguf` về máy
1. Khi Version báo trạng thái **Succeeded**, mở trang **Version** đó (hoặc bấm vào số `Version 1` ở góc trên phải).
2. Chuyển sang tab **Output** → tìm tệp `era-vn-3b-Q4_K_M.gguf` *(hoặc `Qwen2.5-3B-Instruct.Q4_K_M.gguf` nếu nằm trong thư mục `era-vn-3b-gguf_gguf/`)*.
3. Bấm tải tệp về máy (~1,80 GB), chép vào thư mục **`ml/ollama/`** và đảm bảo tên tệp là:
   ```text
   ml/ollama/era-vn-3b-Q4_K_M.gguf
   ```

> **Nếu chạy trên Google Colab thay vì Kaggle:** Vào https://colab.research.google.com → *File → Upload notebook* chọn `ml/notebooks/train_era_qwen25_3b.ipynb` → *Runtime → Change runtime type → T4 GPU* → *Runtime → Run all* (cell 3 sẽ tự bật hộp thoại chọn upload 2 tệp `.jsonl`) → tải tệp `/content/era-vn-3b-Q4_K_M.gguf` ở thanh tệp bên trái.

---

## Phần 3: Cài Ollama & Bật Tầng 2 (`ERA-3B cục bộ`) trên Windows

Yêu cầu phần cứng: GPU NVIDIA từ **4 GB VRAM** trở lên (đã kiểm chứng trên **RTX 3050 Ti 4 GB** — chiếm ~2,2 GB VRAM, 100% GPU) hoặc chạy CPU (chậm hơn).

### Bước 1: Cài đặt Ollama và cấu hình cho Docker kết nối
1. Mở PowerShell và cài Ollama:
   ```powershell
   winget install Ollama.Ollama
   ```
2. Lưu cố định biến `OLLAMA_HOST=0.0.0.0:11434` (chạy **1 lần duy nhất**) để container Docker `api` kết nối được qua `host.docker.internal:11434`:
   ```powershell
   [Environment]::SetEnvironmentVariable("OLLAMA_HOST", "0.0.0.0:11434", "User")
   ```
3. Mở **cửa sổ PowerShell mới** và chạy máy chủ Ollama:
   ```powershell
   $env:OLLAMA_HOST="0.0.0.0:11434"; ollama serve
   ```
   *(Nếu cửa sổ cũ báo `ollama is not recognized`, gọi thẳng file exe: `$env:OLLAMA_HOST="0.0.0.0:11434"; & "$env:LOCALAPPDATA\Programs\Ollama\ollama.exe" serve`)*

### Bước 2: Tạo model `weatherhub-era` từ tệp GGUF
Mở thêm một cửa sổ PowerShell mới tại thư mục gốc dự án và chạy:
```powershell
.\ml\ollama\setup_era_ollama.ps1
```
*(Hoặc chạy thủ công 2 lệnh:* `cd ml\ollama; ollama create weatherhub-era -f Modelfile` *)*

### Bước 3: Kiểm tra kết nối Tầng 2 trên Weather-Hub
1. Đảm bảo Docker đang chạy (`docker compose up -d`).
2. Kiểm tra từ trong container `api`:
   ```powershell
   docker compose exec -T api python -c "from backend.app.services.era_llm_service import check_ollama_health; print(check_ollama_health())"
   ```
   Kết quả kỳ vọng: `{'llm_ready': True, 'llm_model': 'weatherhub-era', 'base_url': 'http://host.docker.internal:11434'}`.
3. Mở **User App** (http://localhost:8501) → mở khung chat **ERA** thấy nhãn xanh **`ERA-3B cục bộ`**, hoặc vào **Admin Portal** (http://localhost:8502/era) thấy **Tầng 2 · LLM Cục bộ: Hybrid GPU**.
4. Kiểm tra mô hình đang chạy trên GPU:
   ```powershell
   ollama ps
   ```
   *(Kỳ vọng: `weatherhub-era:latest | ~2.2 GB | 100% GPU`.)*

---

## Phần 4: Xử lý lỗi thường gặp

| Lỗi gặp phải | Nguyên nhân | Cách xử lý |
| --- | --- | --- |
| `ollama : The term 'ollama' is not recognized` | Cửa sổ PowerShell mở trước khi cài Ollama nên chưa nạp `PATH` mới. | Đóng và mở lại PowerShell mới, hoặc chạy thẳng `& "$env:LOCALAPPDATA\Programs\Ollama\ollama.exe" serve`. |
| `bind: Only one usage of each socket address (11434)` | Máy chủ Ollama (hoặc app Ollama dưới khay hệ thống) **đã đang chạy sẵn** ở cổng `11434`. | Không cần chạy lại `ollama serve`; chỉ cần kiểm tra `check_ollama_health()`. Nếu muốn chạy bằng CLI, chuột phải icon Ollama ở góc phải Taskbar → *Quit Ollama* trước. |
| `llm_ready: False` dù Ollama đang chạy | Ollama đang chỉ lắng nghe `127.0.0.1:11434` nên Docker không gọi vào được. | Chạy `[Environment]::SetEnvironmentVariable("OLLAMA_HOST", "0.0.0.0:11434", "User")`, tắt hoàn toàn Ollama và bật lại bằng `$env:OLLAMA_HOST="0.0.0.0:11434"; ollama serve`. |
| Kaggle bị mất tiến trình giữa chừng khi train | Dùng Draft Session (`Run All`) bị timeout khi trình duyệt ngủ. | Luôn dùng **`Save Version` → `Save & Run All (Commit)`** ở Bước 5. |
