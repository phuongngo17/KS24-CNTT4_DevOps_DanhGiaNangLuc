# Bài làm DevOps – ShopLite

Họ tên:
Mã sinh viên:
Lớp:
Repository:

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [ ] 4.1.1 Git  - [ ] 4.1.2 Nginx  - [ ] 4.1.3 PostgreSQL
- [ ] 4.2.1 Dockerfile  - [ ] 4.2.2 docker-compose  - [ ] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào | Kết quả thực tế |
|---|---|---|---|---|---|
| 1 | `docker compose` báo lỗi service `web` phụ thuộc vào service không tồn tại `api` (xem tại `junior/docker-compose.yml`, mục `services.web.depends_on`) | Khai báo `depends_on: [api]` nhưng tên service backend thực tế là `shop` | Đổi `depends_on` của `web` sang `shop` với `condition: service_healthy`, giữ nguyên tên service `web`, `shop`, `db` | `docker compose -f junior/docker-compose.yml --env-file junior/.env.example config` | **PASS** (exit code 0, render đúng `depends_on.shop.condition: service_healthy`) |
| 2 | Container `web` lỗi mount volume (không thể mount thư mục lên đường dẫn file) khi khởi chạy Nginx (xem tại `junior/docker-compose.yml`, mục `services.web.volumes`) | Cấu hình cũ mount cả thư mục `./nginx` vào file `/etc/nginx/conf.d/default.conf:ro` | Sửa thành mount đúng file `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` | `docker compose -f junior/docker-compose.yml --env-file junior/.env.example config` | **PASS** (exit code 0, bind source trỏ đúng tệp `junior/nginx/default.conf`) |
| 3 | Service `shop` không kết nối được PostgreSQL (`FATAL: database "shoplite" does not exist`) (xem tại `junior/docker-compose.yml` và `app/src/main/resources/application.properties`) | `db` khởi tạo `POSTGRES_DB: shop` nhưng `shop` kết nối tới `DB_NAME: shoplite` | Đồng bộ `POSTGRES_DB: shoplite` ở `db`, giữ `DB_NAME: shoplite`, bổ sung `DB_PORT: "5432"` ở `shop` | `docker compose -f junior/docker-compose.yml --env-file junior/.env.example config` và `curl -s http://localhost:8085/actuator/health` | `config`: **PASS**. Runtime (`up`/`curl`): **NOT TESTED** (xem ghi chú bên dưới) |
| 4 | Khởi động lần đầu trên volume trống dễ crash `shop` do kết nối DB trước khi PostgreSQL init xong; không có trạng thái `healthy` (xem tại `junior/docker-compose.yml`) | Thiếu `healthcheck` cho `db` và `shop`; `depends_on` chỉ chờ container start chứ không chờ `service_healthy`; thiếu `restart` policy | Thêm `healthcheck` cho `db` (`pg_isready -U shoplite -d shoplite`) và `shop` (`wget -q --spider http://localhost:9090/actuator/health`); đặt `condition: service_healthy` cho `shop -> db` và `web -> shop`; thêm `restart` (`unless-stopped` / `on-failure`) | `docker compose -f junior/docker-compose.yml --env-file junior/.env.example config`, `docker compose -f junior/docker-compose.yml up -d --build`, `docker compose -f junior/docker-compose.yml ps` | `config`: **PASS**. `up`/`ps`: **NOT TESTED** do Docker Desktop daemon chưa chạy (`open //./pipe/dockerDesktopLinuxEngine: The system cannot find the file specified`) và `app/Dockerfile` (phần 4.2.1 AI-0) chưa được tạo |
| 5 | Gọi API qua Nginx cổng `8085` trả `502 Bad Gateway` (xem tại `junior/nginx/default.conf`) | Nginx cấu hình `proxy_pass http://shop:8080;`, trong khi `shop` chạy cố định ở `SERVER_PORT=9090` | Sửa `proxy_pass http://shop:9090;` và bổ sung header `X-Forwarded-For`, `X-Forwarded-Proto`; giữ nguyên `SERVER_PORT="9090"` | `curl -i http://localhost:8085/api/products` và `curl -i http://localhost:8085/actuator/health` | **NOT TESTED** (chưa khởi chạy được stack vì Docker Desktop chưa bật và chưa có `app/Dockerfile` ở mục 4.2.1) |

> **Ghi chú kết quả kiểm thử thực tế 4.3.1**:
> - Đã chạy thành công: `docker compose -f junior/docker-compose.yml --env-file junior/.env.example config` (exit code `0`).
> - Chưa thể chạy `docker compose -f junior/docker-compose.yml up -d --build`, `docker compose ps`, và `curl` vì 2 lý do thực tế tại thời điểm kiểm tra: (1) Docker Desktop daemon không chạy trên máy host (`docker info` trả lỗi không kết nối được `//./pipe/dockerDesktopLinuxEngine`); (2) file `app/Dockerfile` thuộc mục 4.2.1 (AI-0) chưa tồn tại trong repository.

### Pipeline phát hành (release.yml): lỗi đã sửa

| # | Hiện tượng / Vị trí | Nguyên nhân | Cách sửa | Kiểm chứng & Kết quả thực tế |
|---|---|---|---|---|
| 1 | Workflow không chạy khi push tag `phat-hanh-*` (`.github/workflows/release.yml`, mục `on`) | Trigger đang cấu hình `on: release: types: [published]` | Đổi trigger sang `on: push: tags: ['phat-hanh-*']` | Đọc & rà soát file `.github/workflows/release.yml`; **NOT TESTED** trên GitHub Actions (chưa merge vào `main` và chưa có `app/Dockerfile` từ 4.2.1) |
| 2 | Bước push image lên GHCR bị lỗi `403 / permission_denied` (`.github/workflows/release.yml`, mục `permissions`) | Chỉ khai báo `contents: read`, thiếu quyền ghi package | Thêm `packages: write` vào `permissions` | Đã kiểm tra cấu hình YAML; chờ chạy thực tế sau khi merge & gắn tag `phat-hanh-*` |
| 3 | Bước `actions/setup-java@v4` lỗi thiếu input bắt buộc `distribution` | `setup-java@v4` bắt buộc có tham số `distribution` | Thêm `distribution: 'temurin'` và `cache: 'gradle'` | Đã kiểm tra cấu hình YAML |
| 4 | Bước `Test` (`run: gradlew test`) lỗi `gradlew: command not found` trên runner `ubuntu-latest` | Trên Linux cần gọi `./gradlew` và đảm bảo quyền thực thi (`+x`) | Sửa thành `chmod +x gradlew` và `./gradlew test` | Đã kiểm tra cấu hình YAML |
| 5 | Image được build nhưng không được đẩy lên GHCR (`docker/build-push-action@v6`) | Tham số `push` đang đặt là `false` và chưa cấu hình `setup-buildx-action` | Thêm `docker/setup-buildx-action@v3` và đổi `push: true` | Đã kiểm tra cấu hình YAML |
| 6 | Tên image có nguy cơ lỗi nếu `github.repository_owner` chứa chữ hoa | GHCR/Docker yêu cầu tên repository viết thường hoàn toàn | Thêm bước `Normalize image owner` chuyển `github.repository_owner` về lowercase, tag là `ghcr.io/${{ steps.meta.outputs.owner }}/shoplite-shop:${{ github.ref_name }}` | Đã kiểm tra cấu hình YAML (với owner `phuongngo17`, tag tạo ra đúng định dạng `ghcr.io/phuongngo17/shoplite-shop:phat-hanh-*`) |

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Nhờ AI audit toàn bộ repository, kiểm tra tình trạng 4.1–4.2 (chỉ báo cáo, không sửa) và phân tích lỗi trong `junior/docker-compose.yml`, `junior/nginx/default.conf`, `junior/.env.example` | AI liệt kê 5 lỗi ở `junior/` (sai `depends_on: api`, mount sai thư mục `./nginx` vào file `default.conf`, lệch `POSTGRES_DB=shop` vs `DB_NAME=shoplite`, thiếu `healthcheck` & `service_healthy`, Nginx proxy nhầm cổng `8080` thay vì `9090`) và báo cáo thiếu sót ở 4.1–4.2 (`.env.local` bị commit lại, thiếu `--memory 256m`, sai `--restart`, thiếu `app/Dockerfile`, `docker-compose.yml` root, `ci.yml`) | **Giữ** toàn bộ phần sửa 4.3.1; **Bỏ** mọi đề xuất đụng vào 4.1 và 4.2 (không tạo `app/Dockerfile`) để tuân thủ tuyệt đối quy định AI-0; **Giữ nguyên** tên service `db`, `shop`, `web` và `SERVER_PORT=9090` |
| 2 | Nhờ AI thiết kế healthcheck cho `db` và `shop` trên volume trống | AI gợi ý dùng `pg_isready -U shoplite -d shoplite` cho `db` và `wget -q --spider http://localhost:9090/actuator/health` cho `shop`, kết hợp `condition: service_healthy` và `restart` policy | **Giữ** vì phù hợp với `postgres:16-alpine` và yêu cầu runtime image có `wget` ở mục 4.2.1; **Sửa** thêm `start_period: 30s` cho `shop` để Spring Boot có đủ thời gian khởi động |
| 3 | Nhờ AI kiểm tra và sửa `.github/workflows/release.yml` theo yêu cầu 4.3.2 | AI phát hiện 6 lỗi (`on: release`, thiếu `packages: write`, thiếu `distribution` ở `setup-java@v4`, `gradlew` không có `./`, `push: false`, thiếu chuẩn hoá lowercase cho `repository_owner`) và đề xuất bản sửa đầy đủ | **Giữ** toàn bộ 6 bản sửa; **Sửa** bổ sung `chmod +x gradlew` để tránh lỗi quyền thực thi khi repo được chỉnh sửa từ Windows; **Bỏ** việc tự tạo tag `phat-hanh-*` hay tự đổi package visibility trên GitHub vì tag phải trỏ vào commit trên `main` và cần thao tác thủ công trên GitHub |
| 4 | Yêu cầu AI kiểm chứng bằng Docker Compose và cập nhật kết quả thực tế vào `bai_lam.md` | AI chạy `docker compose -f junior/docker-compose.yml --env-file junior/.env.example config` (PASS) và `docker info` (FAIL vì Docker Desktop chưa bật), đồng thời ghi nhận chưa có `app/Dockerfile` | **Giữ** nguyên kết quả thực tế trung thực, **Bỏ** mọi kết quả giả lập cho `up`, `ps`, `curl` và GitHub Actions |
