# Bài làm DevOps – ShopLite

Họ tên: Lê Phú Thịnh
Mã sinh viên: N24DTCN082
Lớp: HCM-KS24-CNTT1
Repository: 

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  
- [x] 4.1.2 Nginx  
- [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  
- [x] 4.2.2 docker-compose  
- [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng / nơi xem | Nguyên nhân | Cách sửa | Lệnh kiểm chứng |
|---|---|---|---|---|
| 1 | Docker cảnh báo thiếu mật khẩu / terminal khi chạy `docker compose -f junior/docker-compose.yml config --quiet`. lỗi DB `docker compose -f junior/docker-compose.yml logs db`. | DB đọc `POSTGRES_PASSWORD`, file chỉ có `DB_PASSWORD`. | Ánh xạ cả DB và app từ `DB_PASSWORD`, báo lỗi nếu thiếu. | `cp junior/.env.example junior/.env`. `docker compose -f junior/docker-compose.yml config --quiet`. |
| 2 | App không tìm thấy DB / `docker compose -f junior/docker-compose.yml logs app`. | `DB_HOST: postgres` sai tên dịch vụ. | Đổi thành `DB_HOST: db`. | `curl http://localhost:8080/actuator/health`: PostgreSQL `UP`. |
| 3 | Nginx không nạp được cấu hình / xem `docker compose -f junior/docker-compose.yml logs proxy` | Mount khối `server` vào file cấu hình `nginx.conf`. | Mount vào `/etc/nginx/conf.d/default.conf:ro`. | `docker compose -f junior/docker-compose.yml exec proxy nginx -t`. |
| 4 | Proxy không tìm thấy upstream / `docker compose -f junior/docker-compose.yml logs proxy` và upstream trong `junior/nginx/default.conf`. | Upstream `shop-app` không tồn tại. | Đổi thành `http://app:8080`. | `curl -i http://localhost:8080/api/products`: HTTP 200. |
| 5 | App có thể chạy trước khi DB sẵn sàng / `docker compose -f junior/docker-compose.yml logs app db`. | Thiếu healthcheck và điều kiện chờ readiness. | DB dùng `pg_isready -h 127.0.0.1`. app kiểm tra HTTP health. app/proxy chờ `service_healthy`. | `docker compose -f junior/docker-compose.yml up -d --build --wait`. `docker compose -f junior/docker-compose.yml ps`. |

### Pipeline phát hành (release.yml): lỗi đã sửa
| # | Hiện tượng / nơi xem | Nguyên nhân | Cách sửa | Kiểm chứng |
|---|---|---|---|---|
| 1 | Tag release không kích hoạt workflow / .github/workflows/release.yml -> on.push và GitHub repository -> Actions -> Release image. | Lọc branches thay vì tags. | Dùng push.tags: ['release-*']. | Push một tag release mới rồi xem Actions; chưa thực hiện trong phiên này. |
| 2 | Test dùng sai Java / GitHub Actions -> Release image -> lần chạy -> job image -> bước Setup Java/Test; đối chiếu app/build.gradle. | JDK 11, chạy wrapper ở gốc. | Temurin 17, cache Gradle, chạy bash ./gradlew --no-daemon test` trong app/. | Bước Test phải xanh trước publish; chưa chạy workflow từ GitHub. |
| 3 | Build sai context / GitHub Actions -> Release image -> lần chạy -> job image -> bước Build and push và trường context trong workflow. | Context gốc không chứa Dockerfile app. | Đổi thành context: ./app. | docker build -t shoplite app: đã build local thành công |
| 4 | Có nguy cơ push GHCR bị từ chối/sai tên image / GitHub Actions -> Release image -> lần chạy -> job image -> bước Login GHCR/Build and push; đối chiếu quyền job và tên image trong workflow. | Thiếu quyền ghi package; owner có thể chứa chữ hoa. | Cấp packages: write tại job, dùng GITHUB_TOKEN, chuyển owner thành chữ thường. | Kiểm tra log push và docker pull ghcr.io/thinhlp2006/shoplite-km:release-1 sau phát hành. |


### Bổ sung vận hành và phiên bản image

| Nội dung | Cấu hình / cách làm | Kết quả kiểm chứng |
|---|---|---|
| Cổng và restart | Chỉ proxy publish `8080:80` / cả 3 dịch vụ `restart: unless-stopped`. | Đọc lại container: DB/app không publish port, restart policy đúng. |
| Bộ nhớ app | `mem_limit: 512m`. | Giới hạn thực tế 512m byte, app healthy. |
| Test gate và latest | Test trước publish trong cùng job, không bỏ qua lỗi / gắn tag release và `latest`. | Đã đối chiếu file YAML |
| Phiên bản image | Dockerfile ARG/ENV `APP_VERSION` / workflow truyền tên tag Git lúc build. | Build local với `APP_VERSION=release-1`, chạy profile local trên 18080. `/api/version` trả `{"version":"release-1"}`|

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì (prompt tổng hợp, không trích nguyên văn) | AI gợi ý gì | Giữ / sửa / loại bỏ và vì sao |
|---|---|---|---|
| 1. Sửa hệ thống junior | Sửa stack Nginx -> app -> PostgreSQL trong folder junior. Giữ nguyên tên dịch vụ, không ghi cứng mật khẩu hoặc xóa dữ liệu. Thêm healthcheck, app chờ DB sẵn sàng. Kết quả cần đạt: cả 3 dịch vụ chạy, DB/app healthy, khởi động lần đầu không cần restart. qua cổng 8080, products trả 200 và health/DB UP. | Đồng nhất DB_PASSWORD. sửa hostname db/app và mount Nginx. thêm healthcheck cùng điều kiện service_healthy. | Giữ: sửa cấu hình và readiness vì đã kiểm chứng local. Sửa: khôi phục nguồn app, dừng Compose gốc để nhường cổng sau khi được phép. Không áp dụng chờ cố định hoặc dùng H2 thay PostgreSQL vì không chứng minh DB thật đã sẵn sàng. |
| 2. Sửa pipeline GHCR | Sửa release.yml để push tag release-* sẽ chạy test bằng JDK 17 rồi build/push ghcr.io/<owner chữ thường>/shoplite-km:<tag>. Không hardcode token, bỏ qua test hoặc tự commit/push. Kết quả mong muốn: workflow xanh, image đúng tên và chạy được với profile local. ghi rõ phần chưa kiểm chứng trên GitHub. | Sửa trigger tags, JDK và thư mục test. context ./app. quyền packages: write. dùng GITHUB_TOKEN và owner chữ thường. | Giữ: các sửa chữa workflow và quyền tối thiểu. Sửa: gọi wrapper bằng bash để không phụ thuộc executable bit. Không áp dụng hardcode PAT/bỏ test. không coi build local là bằng chứng publish thành công. |
| 3. Nâng cao vận hành và release | Chỉ proxy mở cổng ra máy. thêm restart policy cho mọi dịch vụ và giới hạn app 512 MiB. Chỉ push khi test xanh, gắn thêm latest và nhúng tên tag vào image. Giữ dữ liệu, không sửa Java nếu không cần, không tự commit/push. Kết quả: app healthy trong giới hạn bộ nhớ, /api/version trả đúng tên tag khi chạy profile local. | Dùng unless-stopped, mem_limit: 512m, ARG/ENV APP_VERSION. truyền tên tag khi build. giữ test gate/latest sẵn có. | Giữ: cấu hình Docker/Compose và cơ chế phiên bản có sẵn. Sửa: kiểm thử trên cổng 18080 để không ảnh hưởng proxy. Không thêm logic Java hoặc bắt người chạy truyền version vì image đã chứa tên tag. |
