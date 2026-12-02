# Bài tập 3 – Tối ưu biến môi trường (.env) & Custom Network

> Bài 1 ở nhánh `ex01`, bài 2 ở nhánh `ex02`.

## 1. Vấn đề

1. **Hardcode mật khẩu** trong `docker-compose.yml`: khi public mã nguồn, ai cũng thấy mật khẩu DB.
2. **Mở port 5432 ra host** không cần thiết: bất kỳ ai truy cập được máy host đều có thể kết nối thẳng vào DB.
3. **Dùng chung default bridge network**: không cô lập, container khác cùng mạng mặc định có thể truy cập DB.

## 2. Cách sửa

| Vấn đề | Cách sửa |
|---|---|
| Hardcode mật khẩu | Đưa vào file `.env`, compose đọc qua `${DB_USER}`, `${DB_PASS}`... `.env` được thêm vào `.gitignore`, chỉ commit `.env.example` |
| Mở port 5432 | Xóa `ports` của postgres, backend vẫn truy cập qua network nội bộ `postgres:5432` |
| Mạng mặc định | Khai báo custom network `storex-net` (bridge), gắn cả `backend`, `postgres`, `redis` vào |

## 3. Cách chạy

```bash
cp .env.example .env      # rồi điền giá trị thật vào .env
docker compose up --build -d
```

Kiểm tra biến đã được inject: `docker compose config`

## 4. Kiểm tra

```bash
# Các container trong storex-net
docker network inspect storex-net --format '{{range .Containers}}{{.Name}} {{end}}'
# -> ss04-backend-1 ss04-postgres-1 ss04-redis-1

# Container trong storex-net kết nối được DB
docker run --rm --network storex-net postgres:13 pg_isready -h postgres
# -> postgres:5432 - accepting connections

# Container ở default bridge KHÔNG kết nối được DB (đã cô lập)
docker run --rm postgres:13 pg_isready -h postgres -t 3
# -> postgres:5432 - no response

# Postgres không còn publish port ra host
docker compose ps
# -> ss04-postgres-1 ... 5432/tcp   (không có 0.0.0.0:5432->5432)
```

Backend vẫn kết nối DB thành công (`HikariPool-1 - Start completed`, `Started StorexApplication`).
