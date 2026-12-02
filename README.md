# Bài tập 2 – Volumes & Dependency giữa các container (StoreX + PostgreSQL + Redis)

> Bài 1 (sửa lỗi `localhost` → tên service `postgres`) nằm ở nhánh `ex01`.

## 1. Nguyên nhân lỗi

### Backend crash khi khởi động
```yaml
depends_on:
  - postgres
  - redis
```
Dạng danh sách của `depends_on` chỉ đảm bảo container `postgres`/`redis` **được start trước**, không đợi
service bên trong **sẵn sàng nhận kết nối**. PostgreSQL mất vài giây để khởi tạo, nên backend kết nối quá sớm và crash.

### Mất dữ liệu sau `docker compose down && docker compose up`
Postgres không được mount volume, dữ liệu nằm trong lớp ghi của container (hoặc volume ẩn danh).
`docker compose down` xóa container, lần `up` sau tạo container mới với thư mục dữ liệu trống.

## 2. Cách sửa

1. **Healthcheck** cho cả 2 service:
   - postgres: `pg_isready -U admin -d storex_db`
   - redis: `redis-cli ping`
2. **`depends_on` với `condition: service_healthy`**: backend chỉ start khi postgres và redis đã healthy.
3. **Named volume** `postgres_data` mount vào `/var/lib/postgresql/data`, khai báo ở mục `volumes:` cuối file.
   Named volume không bị xóa bởi `docker compose down` (chỉ bị xóa khi dùng `docker compose down -v`).

Ghi chú: cổng phía host đổi thành `8081` và `5433` vì máy đang có ứng dụng khác chiếm `8080`/`5432`.

## 3. Kiểm tra

### Thứ tự khởi động
```
docker compose up --build -d
```
```
Container ss04-redis-1 Waiting
Container ss04-postgres-1 Waiting
Container ss04-redis-1 Healthy
Container ss04-postgres-1 Healthy
Container ss04-backend-1 Starting
Container ss04-backend-1 Started
```

### Dữ liệu bền vững
```bash
docker compose exec postgres psql -U admin -d storex_db -c "CREATE TABLE product(id SERIAL PRIMARY KEY, name TEXT); INSERT INTO product(name) VALUES ('Iphone 15');"
docker compose down
docker compose up -d
docker compose exec postgres psql -U admin -d storex_db -c "SELECT * FROM product;"
```
```
 id |   name
----+-----------
  1 | Iphone 15
(1 row)
```
