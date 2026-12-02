# Bài tập 1 – Docker Compose: Backend (Spring Boot) + PostgreSQL

## 1. Nguyên nhân lỗi `Connection refused`

Trong file cũ, backend kết nối DB bằng:

```
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/storex
```

- Mỗi container có **network namespace riêng**, nên `localhost` bên trong container
  `backend` chỉ trỏ về **chính container backend**, không phải máy host hay container `postgres`.
- Trong container backend không có PostgreSQL nào lắng nghe cổng 5432, nên kết nối bị từ chối (`Connection refused`).
- Docker Compose tự tạo một **network mặc định** (`<tên-thư-mục>_default`) cho mọi service và có
  **DNS nội bộ**: mỗi service gọi được service khác bằng **tên service** (`postgres`, `backend`).
- Phần `ports: "5432:5432"` chỉ mở cổng ra **máy host**; giao tiếp giữa các container với nhau không cần đến nó.

## 2. Cách sửa

```yaml
- SPRING_DATASOURCE_URL=jdbc:postgresql://postgres:5432/storex   # dùng tên service
```

Ngoài ra:
- Thêm `depends_on` + `healthcheck` để backend chỉ khởi động khi PostgreSQL đã sẵn sàng.
- Thêm `build: ./storex` để Compose tự build image `storex-backend:latest` từ `storex/Dockerfile`.

- Đổi **cổng phía host** thành `8081:8080` và `5433:5432` vì trên máy đã có ứng dụng khác chiếm
  cổng 8080/5432 (lỗi `Bind for 0.0.0.0:5432 failed: port is already allocated`).
  Backend vẫn gọi `postgres:5432` vì giao tiếp giữa các container dùng cổng **bên trong** container.

## 3. Cách chạy

```bash
docker compose up --build -d
docker compose logs -f backend
```

Log kết nối thành công có dạng:

```
HikariPool-1 - Starting...
HikariPool-1 - Added connection org.postgresql.jdbc.PgConnection@...
HikariPool-1 - Start completed.
Tomcat started on port 8080 (http)
Started StorexApplication in ... seconds
```

Dừng: `docker compose down`
