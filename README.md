# Weather Hub

Weather Hub là nền tảng web thu thập, lưu trữ, kiểm soát chất lượng, phân tích trực quan dữ liệu khí tượng theo giờ (18 biến từ Open-Meteo, tương thích đọc dữ liệu ERA5/ERA5-Land cũ) và tích hợp **Trợ lý AI Khí tượng tự huấn luyện ERA v2** chạy hoàn toàn cục bộ. Hướng dẫn dưới đây dành cho người dùng và giảng viên chạy **bản cài mới bằng Docker Compose và PostgreSQL 16**.

## Chức năng chính

- **Thu thập 18 biến khí tượng chuẩn hóa (UTC+7):** Tìm địa danh thông minh (tự gợi ý tỉnh/thành cấp cha), chọn trực tiếp trên **bản đồ tương tác Leaflet** hoặc nhập tọa độ; tải nền phân tầng tiến độ (`0% → 100%`) hỗ trợ hủy an toàn, sử dụng `SharedOpenMeteoCache` + `Singleflight` + `Gap-Filling`.
- **Trang chủ 2 cột, Dự báo 7 ngày & Bản đồ Leaflet:** Poster động Sáng/Tối, biểu đồ xem nhanh cho các bộ dữ liệu ghim ưu tiên, **dự báo thời tiết 7 ngày theo giờ** và hộp thoại **Bản đồ tất cả trạm** trên lãnh thổ Việt Nam.
- **Kho dữ liệu nâng cao & Tải bù 1 chạm (Gap-Fill):** Tách rõ **Dữ liệu đã ghim** (hỗ trợ **kéo–thả xếp hạng `#1, #2, #3...`** tự bật Live & đồng bộ Trang chủ) và **Dữ liệu vừa thu thập**; hỗ trợ **Nhãn/Ghi chú**, **Cảnh báo ngưỡng thời tiết tự động**, xóa hàng loạt, phát hiện khoảng giờ thiếu liên tục kèm nút **`Tải bù X giờ thiếu`** tự cập nhật nhãn `Đủ dữ liệu`, và xuất **CSV/Excel (`.xlsx`)** chống Formula Injection.
- **Phân tích trực quan Plotly:** Chuỗi thời gian đa biến, tóm tắt cực trị khí hậu, lưu góc nhìn biểu đồ, 6 biểu đồ dẫn xuất (chu kỳ giờ, nhiệt độ–mưa, bất thường, tương quan, gió vòng tròn, **so sánh hai bộ dữ liệu tự lọc khoảng ngày trùng**).
- **Trợ lý AI Khí tượng tự huấn luyện ERA v2 (Kiến trúc lai 2 tầng cục bộ):**
  - **Tầng 1 — ML Core (CPU `< 55 ms`):** Huấn luyện trên **1.400.480 bản ghi giờ** tại 8 trạm Việt Nam; phát hiện bất thường (`F1 = 0,9879`, chấm đỏ trực tiếp lên Plotly) và dự báo đa bước 24 giờ (`LightGBM`, giảm MAE trung bình `+34,23%` so với Diurnal Naive).
  - **Tầng 2 — Local LLM (`ERA-VN-3B`):** Tinh chỉnh QLoRA trên `Qwen2.5-3B-Instruct`, lượng tử hóa GGUF `Q4_K_M` (`1,80 GB`) phục vụ qua **Ollama cục bộ** (tự fallback về ML Core khi tắt GPU), kết hợp **510 thẻ tri thức RAG** tiếng Việt, dự báo 7 ngày thời gian thực, giao diện Agent Chat chữ chạy mượt kèm mascot ERA ngủ/thức kéo thả.
- **Cập nhật Live theo lịch (`Adaptive Backoff`):** Tối đa 5 bộ tự động/tài khoản, tự giãn chu kỳ theo thời gian nhàn rỗi (6 giờ / 24 giờ) và tự tắt sau 7 ngày kèm thông báo tự động.
- **Xác thực Google OAuth2/OIDC thật & Hồ sơ (`/profile`):** Đăng nhập 1 chạm, đặt/đổi mật khẩu (Argon2id), liên kết/đổi/gỡ Google bảo toàn 100% dữ liệu, thu hồi phiên thiết bị khác và **Chuông thông báo 3 tab** (*Tất cả / Riêng tôi / Hệ thống*).
- **Cổng Quản trị 8 phân hệ (`:8502`):** Tổng quan, Tài khoản, Thu thập, Lịch trực tiếp, **Quản trị Trợ lý AI ERA (`/era` — 510 thẻ RAG & thống kê)**, Thông báo mục tiêu/tự động, **Quản lý Poster Sáng/Tối (1:1)** và Hệ thống bảo trì Shared Cache.

Toàn bộ 18 biến theo giờ gồm: nhiệt độ 2 m, điểm sương 2 m, độ ẩm tương đối, lượng mưa, mưa rào đối lưu, độ sâu tuyết, áp suất mực nước biển, bức xạ mặt trời, tầm nhìn ngang, mây tổng & 3 tầng thấp/trung/cao, tốc độ/hướng gió 10 m, gió giật 10 m và tốc độ/hướng gió 80 m. Thời gian trên giao diện thống nhất múi giờ Việt Nam (**UTC+7**).

## Yêu cầu

- Docker Engine hoặc Docker Desktop đang chạy, có Docker Compose plugin (`docker compose`). Dùng Compose phiên bản hỗ trợ `env_file.required` (Compose 2.24 trở lên).
- Git để tải mã nguồn hoặc một bản sao thư mục dự án. Mở terminal tại thư mục chứa `docker-compose.yml`.
- Các cổng mặc định 8000, 8501 và 8502 còn trống; đủ dung lượng để tải image, build và lưu dữ liệu.
- Kết nối mạng để tải image và dependencies khi build. Thu thập dữ liệu thật và gọi AI còn cần kết nối tới nhà cung cấp tương ứng; ERA5 cần thông tin CDS hợp lệ.

Không cần cài Python trên máy để chạy ứng dụng bằng Compose. Các lệnh dưới đây dùng PowerShell; trên Linux/macOS, tạo cấu hình bằng `[ -f .env ] || cp .env.example .env` để không ghi đè file đã có.

## Cài đặt mới và khởi chạy

### 1. Tạo cấu hình

```powershell
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

Lệnh trên chỉ tạo file khi chưa có `.env`, tránh ghi đè cấu hình và khóa đang dùng. Trên Linux/macOS, chỉ sao chép nếu `.env` chưa tồn tại. Nếu đã có dữ liệu, đọc mục **Dữ liệu và môi trường đã có sẵn** trước khi khởi chạy.

Mở `.env` bằng trình soạn thảo và điền các giá trị còn trống:

| Biến | Ý nghĩa |
| --- | --- |
| `POSTGRES_PASSWORD` | Bắt buộc cho Compose. Tạo mật khẩu ngẫu nhiên riêng, chỉ gồm chữ, số, dấu `-` hoặc `_` để an toàn trong URL kết nối. Không để trống. |
| `ADMIN_PASSWORD` | Đặt mật khẩu riêng từ 8 đến 128 ký tự để bootstrap tài khoản quản trị lần đầu. Giá trị cấu hình này vẫn phải hợp lệ khi tài khoản đã tồn tại; không đặt mật khẩu ngắn vào `.env`. |
| `ADMIN_USERNAME` | Tên admin bootstrap; mặc định `admin`. |
| `CLIMATE_PROVIDER` | Mặc định `open_meteo`; có thể dùng `mock` để thử dữ liệu giả lập. Mock không thay thế PostgreSQL. |
| `ERA_ENABLED`, `ERA_OLLAMA_URL`, `ERA_OLLAMA_MODEL` | Cấu hình Trợ lý AI ERA v2 (mặc định `true`, `http://host.docker.internal:11434`, `weatherhub-era`). Khi Ollama chưa bật, hệ thống tự động chạy chế độ `ml_fallback` trên CPU. |
| `CDS_URL`, `CDS_API_KEY` | Cấu hình kế thừa cho nguồn ERA5 khi sử dụng CDS. |

Không đưa `.env`, mật khẩu hoặc khóa thật vào Git hay chia sẻ công khai. Compose tự cung cấp `DATABASE_URL` cho API, trỏ tới dịch vụ PostgreSQL nội bộ; giá trị `DATABASE_URL` trong `.env` không thay thế giá trị Compose này. Runtime yêu cầu URL PostgreSQL hợp lệ và không fallback sang SQLite.

Khi xác thực bật, startup tạo admin nếu username chưa tồn tại; nếu đã tồn tại, mật khẩu băm trong database được giữ nguyên, **không reset theo `ADMIN_PASSWORD`**. Đổi mật khẩu qua Admin Portal được lưu trong database. Không đổi `ADMIN_USERNAME` tùy tiện trên database đang dùng: username mới có thể tạo thêm admin.

### 2. Khởi chạy

```powershell
docker compose up --build -d
docker compose ps
```

Compose khởi động PostgreSQL 16, đợi database sẵn sàng, rồi khởi động API, React User và React Admin. Lần đầu build/tải image có thể mất thời gian.

Địa chỉ mặc định cho cả bản cài mới và cấu hình máy hiện tại:

| Dịch vụ | Địa chỉ trên máy chạy Docker |
| --- | --- |
| User App | http://localhost:8501 |
| Admin Portal | http://localhost:8502 |
| Tài liệu API | http://localhost:8000/docs |
| Kiểm tra API | http://localhost:8000/health |

Các cổng này chỉ bind vào `127.0.0.1`; PostgreSQL không được publish ra host trong Compose cơ sở. Có thể đặt `APP_PORT`, `ADMIN_PORT`, `API_PORT` trong `.env` để đổi cổng host; khi đổi cổng giao diện, đồng thời đặt `MAIN_APP_URL` và/hoặc `ADMIN_BASE_URL` tương ứng để liên kết giữa hai giao diện đúng địa chỉ trình duyệt.

### 3. Xem log và dừng

```powershell
docker compose logs -f
docker compose logs -f api
docker compose stop
```

Nhấn `Ctrl+C` để thoát chế độ xem log. `docker compose stop` dừng container; chạy lại bằng `docker compose up -d`. Có thể dùng `docker compose down` để gỡ container và mạng mà vẫn giữ named volume mặc định. **Không dùng `docker compose down -v` khi cần giữ dữ liệu**: tùy chọn này xóa volume của Compose.

## Dữ liệu và môi trường đã có sẵn

Compose cơ sở khai báo named volume `pgdata` cho dữ liệu PostgreSQL và `artifacts` cho file thu thập tại `/app/data`. Dữ liệu tồn tại qua việc dừng hoặc tạo lại container, nhưng không thay thế việc sao lưu. Thay `POSTGRES_PASSWORD` trong `.env` không tự đổi mật khẩu của database đã được khởi tạo; thông tin kết nối phải khớp database hiện có.

Hướng dẫn cài mới ở trên dùng database và volume do **Compose project hiện tại** quản lý; không mặc định kết nối tới dữ liệu đã migrate trong một project, database hoặc volume khác. Với môi trường đã có dữ liệu, xác định và sao lưu database, artifacts và cấu hình triển khai hiện hành trước khi thay đổi; tiếp tục dùng đúng cấu hình kết nối và volume của môi trường đó. Không chạy cài mới rồi kết luận dữ liệu cũ đã mất hoặc đã được chuyển sang volume mới.

### Cấu hình triển khai riêng trên máy hiện tại

Nếu `.env` có `COMPOSE_PROJECT_NAME`, `COMPOSE_FILE` và `COMPOSE_PATH_SEPARATOR`, Compose sẽ chọn project và các file triển khai đã chỉ định thay vì chỉ dùng cấu hình cơ sở. File `docker-compose.local.yml` là cấu hình riêng cho máy có dữ liệu cũ, được bỏ qua bởi Git; giữ file này cùng `.env` khi sao lưu cấu hình. File local này không cần cho bản cài mới từ `.env.example`.

Với môi trường đã cấu hình như trên, vẫn dùng `docker compose up --build -d` và `docker compose ps`. Các cổng thực tế lấy từ `.env`, không nhất thiết là các cổng mặc định trong bảng. Không xóa các biến chọn project/file hoặc file local khi chưa xác định lại database và volume đang dùng.

Biến `$env:...` đã đặt trong PowerShell được ưu tiên hơn `.env`. Nếu đã thử cấu hình khác trong terminal cũ, mở terminal mới trước khi chạy. Kiểm tra cấu hình mà không in mật khẩu bằng `docker compose config --quiet`, rồi kiểm tra dịch vụ bằng `docker compose ps`.

Công cụ `scripts/migrate_sqlite_to_postgres.py` vẫn tồn tại cho trường hợp chuyển dữ liệu SQLite lịch sử, không phải đường chạy runtime thông thường. Chỉ xử lý ngoại lệ này ngoại tuyến: dừng các tiến trình ghi nguồn và đích, sao lưu trước, kiểm tra hướng dẫn/tùy chọn của công cụ và chạy thử `--dry-run` trước khi chuyển thật. Cần xem xét cả artifact và đường dẫn cũ; không xóa nguồn hoặc volume. Các nhánh tương thích SQLite và công cụ lịch sử vẫn còn trong mã nguồn; đuôi `.sqlite3` ở một số đường dẫn cache còn được dùng làm định danh tương thích để suy ra tenant, không biểu thị database runtime.

## Sử dụng cơ bản

1. Mở User App, đăng ký/đăng nhập, chọn địa điểm và khoảng thời gian tại mục thu thập.
2. Mở kho dữ liệu để xem bộ sưu tập, độ phủ và chất lượng; xuất dữ liệu hoặc bật Live nếu phù hợp.
3. Dùng mục biểu đồ để phân tích, so sánh; dùng ERA khi đã cấu hình AI.
4. Đăng nhập Admin Portal bằng tài khoản quản trị đã bootstrap để quản lý hệ thống.

Mã lịch sử trong `Latex_Report/` giữ nguyên để phục vụ hồ sơ bàn giao; runtime hiện tại chỉ gồm React + FastAPI + PostgreSQL.


```text
Trình duyệt
  ├── User App :8501 ────┐
  └── Admin Portal :8502 ├── HTTP (Nginx same-origin) ── FastAPI :8000 (19 routers + ERA ML Core CPU)
                         │                                  ├── PostgreSQL 16 (3 vùng + RLS + 510 thẻ RAG)
                         │                                  ├── Tác vụ nền / Live Scheduler / Cảnh báo ngưỡng
                         │                                  ├── Open-Meteo / Google OAuth2 / Ollama :11434 (tùy chọn GPU)
                         │                                  └── File thu thập & ảnh Poster: volume artifacts
```

Hai giao diện React dùng chung FastAPI; API dùng PostgreSQL. PostgreSQL lưu tài khoản, phiên, bộ sưu tập, lịch, cảnh báo ngưỡng, kho 510 thẻ tri thức ERA và cache dùng chung; dữ liệu theo tài khoản được giới hạn bằng `user_id` và row-level security. Các cổng trong sơ đồ là cổng mặc định trên host.

| Đường dẫn | Nội dung |
| --- | --- |
| `web/` | React 19 + TypeScript User/Admin frontend (gồm Leaflet, Plotly, `EraDrawer`, `EraAdminPage`) |
| `backend/app/api/`, `backend/app/services/` | 19 router API, nghiệp vụ, ERA ML/LLM service và tác vụ nền |
| `backend/app/providers/` | Nguồn Open-Meteo, ERA5 kế thừa và mock |
| `backend/app/storage/` | Repository PostgreSQL, 510 thẻ RAG (`era_cards/`), schema và adapter truy cập dữ liệu |
| `backend/app/core/`, `backend/app/domain/` | Cấu hình, context tenant, danh mục 18 biến và quy tắc miền |
| `ml/` | Pipeline huấn luyện ERA v2, trọng số ML Core (`ml/artifacts/*.joblib`), notebook QLoRA, cấu hình Ollama và benchmark 200 kịch bản |
| `tests/`, `web/tests/`, `scripts/` | 147 ca kiểm thử tự động (114 backend + 33 frontend) và công cụ vận hành |
| `Latex_Report/`, `Latex_Guide/`, `PowerPoint/` | Báo cáo Seminar (92 trang), Tài liệu User & Dev (19 trang) và Slide thuyết trình (14 slide) |

## Trợ lý AI cục bộ ERA v2 (Huấn luyện trên Kaggle & Bật Tầng 2 GPU qua Ollama)

Mặc định khi chạy `docker compose up -d`, **Tầng 1 (ML Core CPU)** và **510 thẻ tri thức RAG** hoạt động ngay lập tức không cần GPU (`mode: ml_fallback`). Để **tự huấn luyện Tầng 2 (`ERA-VN-3B`) miễn phí trên Kaggle GPU T4** và chạy cục bộ qua Ollama:

### 1. Xuất dữ liệu huấn luyện (nếu muốn train lại từ DB mới)
```powershell
python -m pip install -r requirements-ml.txt pyarrow psycopg[binary]
python -m ml.data_loader --via-docker --db-name weatherhub_sqlite_20261202 --out ml/data/hourly_clean.parquet
# (Tùy chọn) Huấn luyện lại Tầng 1 ML Core trên CPU:
python -m ml.train_anomaly; python -m ml.train_forecast; python -m ml.eval_layer1
# Sinh 2.400 mẫu SFT (2.000 train / 200 val / 200 test) và kiểm định:
python -m ml.build_era_dataset --parquet ml/data/hourly_clean.parquet --out-dir ml/datasets --total 2400
python -m ml.validate_dataset
```

### 2. Huấn luyện QLoRA miễn phí trên Kaggle (GPU T4 — ~35–50 phút)
1. Đăng nhập https://www.kaggle.com và xác minh SĐT (*Settings → Phone Verification*) để mở khóa GPU.
2. Vào **Datasets → + New Dataset**, tải lên `ml/datasets/era_sft_train.jsonl` và `ml/datasets/era_sft_val.jsonl`, đặt tên (vd `weatherhub-era-sft`) và bấm **Create**.
3. Vào **Code → + New Notebook → File → Import Notebook**, chọn [`ml/notebooks/train_era_qwen25_3b.ipynb`](ml/notebooks/train_era_qwen25_3b.ipynb).
4. Ở panel **Notebook Options** bên phải:
   - **Input → + Add Input:** gắn Dataset vừa tạo ở bước 2.
   - **Accelerator:** chọn **`GPU T4 x2`** (hoặc **`GPU T4`**).
   - **Internet:** bật **`On`**.
5. Bấm **`Save Version` → `Save & Run All (Commit)`** *(không chỉ bấm `Run All` ở Draft Session để tránh bị ngắt phiên giữa chừng)*.
6. Khi phiên báo **Succeeded**, mở tab **Output** của Version, tải tệp `.gguf` (`~1,80 GB`), đặt vào `ml/ollama/era-vn-3b-Q4_K_M.gguf`.

### 3. Nạp vào Ollama & bật Tầng 2 trên máy Windows
1. Cài [Ollama](https://ollama.com/) (`winget install Ollama.Ollama`) và lưu cố định biến lắng nghe cho Docker (chạy **1 lần duy nhất**):
   ```powershell
   [Environment]::SetEnvironmentVariable("OLLAMA_HOST", "0.0.0.0:11434", "User")
   ```
2. Mở cửa sổ PowerShell mới chạy máy chủ Ollama:
   ```powershell
   $env:OLLAMA_HOST="0.0.0.0:11434"; ollama serve
   ```
   *(Nếu cửa sổ cũ chưa nhận lệnh `ollama`, gọi thẳng:* `$env:OLLAMA_HOST="0.0.0.0:11434"; & "$env:LOCALAPPDATA\Programs\Ollama\ollama.exe" serve` *)*
3. Mở thêm một cửa sổ PowerShell khác tại thư mục gốc repo để nạp model `weatherhub-era`:
   ```powershell
   .\ml\ollama\setup_era_ollama.ps1
   # Hoặc chạy thủ công: cd ml\ollama; ollama create weatherhub-era -f Modelfile
   ```

### 4. Bật lại sau khi khởi động lại máy
Chỉ cần chạy lại Ollama (mở ứng dụng Ollama nếu đã lưu biến `OLLAMA_HOST` cố định, hoặc chạy 1 dòng lệnh):
```powershell
$env:OLLAMA_HOST="0.0.0.0:11434"; & "$env:LOCALAPPDATA\Programs\Ollama\ollama.exe" serve
```
Kiểm tra trong khung chat ERA hiện nhãn xanh **`ERA-3B cục bộ`** (hoặc bên Admin `/era` hiện **Hybrid GPU**) và `ollama ps` báo đang nạp `weatherhub-era` trên GPU. Xem hướng dẫn đầy đủ kèm Google Colab và bảng xử lý lỗi tại [`ml/ollama/README.md`](ml/ollama/README.md) và thiết kế chi tiết tại [`era.md`](era.md).

## Đánh giá SOLID

Dự án đã hoàn tất tái cấu trúc và đạt đầy đủ **5/5 nguyên tắc SOLID** trên cả Backend (FastAPI + PostgreSQL) và Frontend (React + TypeScript). Chi tiết kiến trúc và bằng chứng nằm trong [`docs/SOLID_AUDIT.md`](docs/SOLID_AUDIT.md).

- **S:** Đã tách `backend/app/api/auth.py` thành 5 router theo domain (`auth`, `admin_common`, `admin_users`, `admin_system`, `admin_operations`), tách `storage/auth_repository.py` thành 4 repository chuyên biệt, và tách gọn các màn hình lớn ở `web/src/features/`.
- **O/L:** Provider thật (`OpenMeteo`, `ERA5`) và `Mock` dùng chung contract `ClimateDataProvider`; có thể mở rộng nguồn dữ liệu hoặc nhóm API admin mà không sửa lõi hiện có.
- **I/D:** Tầng `api/` và `main.py` chỉ làm việc qua public interface của tầng `services/`, không truy cập `._repository` trực tiếp.

## Frontend React

Mã React + TypeScript duy nhất nằm trong `web/`, dùng lại FastAPI và PostgreSQL. User App và Admin Portal dùng chung component/API client, chỉ khác surface và quyền truy cập.

### Cách chạy thống nhất

Chỉ dùng Docker cho backend và hai frontend. Không chạy backend trực tiếp bằng Python, không mở thêm Vite ở 5175/5176, không cần chạy `npm ci` trên Windows.

```powershell
docker compose up --build -d
```

- User App: http://localhost:8501
- Admin Portal: http://localhost:8502
- FastAPI trong Docker: http://localhost:8000/docs

Hai frontend cùng build từ `web/Dockerfile`, lấy mã nguồn trong `web/`. Cấu hình runtime phân biệt User/Admin; Nginx chuyển tiếp API tới dịch vụ `api:8000`. Hai phiên đăng nhập lưu riêng trong `sessionStorage`.

### Cập nhật sau khi sửa frontend

```powershell
docker compose up -d --build --no-deps app admin
```

Phải build lại hai dịch vụ này để các thay đổi trong `web/src/` xuất hiện ở **8501/8502**. Đây là bản build production, không có tự cập nhật mã nguồn như Vite. Lệnh build kiểm tra TypeScript nhưng không chạy test; không khởi động lại backend hoặc PostgreSQL.

Khi sửa backend:

```powershell
docker compose up -d --build --no-deps api
```

Giữ nguyên `.env`, `COMPOSE_PROJECT_NAME`, `COMPOSE_FILE` và cấu hình local (`docker-compose.local.yml`) của môi trường có dữ liệu. Không dùng `down -v`.

### Cấu hình Đăng nhập Google (Local & Chuyển lên Production bằng 1 bước)

Hệ thống dùng **Google OAuth2 / OIDC thật** cho cả môi trường Local lẫn Production, đi qua cùng origin Nginx (`/api/v1/auth/google/callback`) để cookie `HttpOnly` hoạt động ổn định và bảo mật:

1. **Tạo OAuth Client trên Google Cloud Console** (*APIs & Services → Credentials → Create OAuth client ID → Web application*):
   - Thêm Authorized JavaScript origins: `http://localhost:8501`
   - Thêm Authorized redirect URIs: `http://localhost:8501/api/v1/auth/google/callback`
2. **Điền vào `.env` ở máy Local:**
   ```env
   PUBLIC_APP_URL=http://localhost:8501
   GOOGLE_CLIENT_ID=<Client ID của bạn>
   GOOGLE_CLIENT_SECRET=<Client Secret của bạn>
   GOOGLE_REDIRECT_URI=
   ```
   Sau đó chạy `docker compose up -d --build --no-deps api app`.
3. **Khi deploy lên Internet chính thức (chuyển bằng ĐÚNG 1 bước):**
   - Dùng script tự động cập nhật `.env` và kiểm tra Docker Compose:
     ```powershell
     # Windows (Local -> Production)
     .\scripts\switch_env.ps1 -Mode prod -Domain https://tenmien-cua-ban.com -Apply
     # Quay lại Local khi cần
     .\scripts\switch_env.ps1 -Mode local -Apply
     ```
     *(Trên server Linux/macOS dùng `./scripts/switch_env.sh prod https://tenmien-cua-ban.com --apply`)*
   - Hoặc sửa thủ công **1 dòng** trong `.env`: `PUBLIC_APP_URL=https://tenmien-cua-ban.com` (backend tự suy ra `https://tenmien-cua-ban.com/api/v1/auth/google/callback` và tự bật cờ cookie `Secure`).
   - Dán đúng dòng Authorized redirect URI mà script in ra vào Google Cloud Console. Không cần sửa bất kỳ dòng code nào.

Không đưa bí mật vào biến `VITE_*` hoặc `web/public/config.js` vì frontend là nội dung công khai.

## Kiểm thử & Đánh giá

Các lệnh sau chạy trên máy phát triển (**100% ngoại tuyến**, đạt tổng cộng **147/147 ca kiểm thử** + **200/200 kịch bản benchmark ERA**); chi tiết xem tại [`tests/README.md`](tests/README.md).

### Backend (`pytest` — 114 test trên 20 tệp) & Benchmark ERA (200 kịch bản)

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt -r requirements-ml.txt
.\.venv\Scripts\python.exe -m pytest -q
.\.venv\Scripts\python.exe -m ml.eval.benchmark_era --mode fallback
```

### Frontend (`web/` — TypeScript + Vite build + 33 unit test trên 6 tệp)

```powershell
npm --prefix web run typecheck
npm --prefix web run build
npm --prefix web test
```

## Tài liệu bàn giao

- **Báo cáo Seminar chuyên đề (92 trang):** [`Latex_Report/main.pdf`](Latex_Report/main.pdf)
- **Tài liệu Hướng dẫn Người dùng & Lập trình viên (19 trang):** [`Latex_Guide/main.pdf`](Latex_Guide/main.pdf)
- **Slide thuyết trình (14 slide):** [`PowerPoint/Weather_Hub_Product_Pitch_Readable.pptx`](PowerPoint/Weather_Hub_Product_Pitch_Readable.pptx)
- **Hồ sơ kiểm định kiến trúc SOLID:** [`docs/SOLID_AUDIT.md`](docs/SOLID_AUDIT.md)

Không đặt URL hoặc mật khẩu database thật vào README, test hay Git.
