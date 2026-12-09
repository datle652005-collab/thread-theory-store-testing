# Thread Theory Store

Ứng dụng bán quần áo trực tuyến gồm giao diện React/Vite, API Express và PostgreSQL. Thanh toán và newsletter chỉ mô phỏng; ứng dụng không thu thập thông tin thẻ, không thực hiện giao dịch tiền thật và không gửi email thật.

## 1. Chạy website bằng Docker

Yêu cầu: Docker Desktop đã cài và Docker Engine đang chạy.

```bash
git clone https://github.com/datle652005-collab/thread-theory-store-testing.git
cd thread-theory-store-testing
docker compose up --build
```

Mở website tại **http://localhost:5000**. Giữ Terminal chạy khi sử dụng; dừng bằng `Ctrl+C`, sau đó:

```bash
docker compose down
```

Dữ liệu PostgreSQL của ứng dụng được lưu trong Docker volume `postgres_data`; lệnh `docker compose down` không xóa volume.

### Tài khoản quản trị demo

- Email: `admin@thread.local`
- Mật khẩu: `admin123`

Chỉ sử dụng tài khoản mặc định trên máy local. Đổi `JWT_SECRET`, `ADMIN_EMAIL` và `ADMIN_PASSWORD` trước khi triển khai ra mạng công cộng.

### Kết nối PostgreSQL ứng dụng

| Thuộc tính | Giá trị |
|---|---|
| Host | localhost |
| Port | 5433 |
| Database | thread |
| Username | thread |
| Password | thread |

## 2. Chuẩn bị môi trường Postman riêng bằng Docker

**Không chạy Postman trên database ứng dụng `thread`.** Dự án có Compose riêng tạo database `thread_test` cùng API kiểm thử ở cổng `5011`; dữ liệu test được tách khỏi dữ liệu website.

Mở Terminal thứ hai tại thư mục dự án:

```bash
docker compose -f compose.test.yaml up -d --build --wait
```

Seed dữ liệu test trước mỗi lượt chạy:

```bash
docker compose -f compose.test.yaml exec test-api npm run postman:seed
```

Kiểm tra API test tại **http://localhost:5011/api/health**.

Tài khoản và dữ liệu fixture:

| Thành phần | Thông tin |
|---|---|
| Admin | `admin@thread.local` / `admin123` |
| Customer fixture | `postman-coupon@example.test` / `PostmanTest123!` |
| Coupon fixture | `POSTMAN10` |
| Database | `thread_test` |
| Cổng database test | `5434` |

Seed script có kiểm tra tên database: chỉ chấp nhận database kết thúc bằng `test` hoặc `_test`. Nó không được phép reset database ứng dụng.

## 3. Import và chạy đúng 50 test case trên Postman

Import 2 file:

- `tests/postman/Thread-Theory-API.postman_collection.json`
- `tests/postman/Thread-Theory-Test.postman_environment.json`

Trong Postman:

1. Chọn environment **Thread Theory - Docker Test DB (50 cases)** ở góc trên bên phải.
2. Mở collection **Thread Theory Store - 50 API Test Cases**.
3. Chọn **Run** để mở Collection Runner.
4. Giữ nguyên thứ tự request và không bật chạy song song.
5. Nhấn **Run Thread Theory Store - 50 API Test Cases**.
6. Xem tổng Passed/Failed. Mở request màu đỏ, xem **Test Results** và **Response** để tìm nguyên nhân.

Collection có đúng 50 request. Nó tự tạo email ngẫu nhiên, đăng nhập fixture, lưu token và ID của product/order/review/question để các request sau sử dụng. Vì vậy, hãy chạy tuần tự từ đầu đến cuối.

Chi tiết từng TC-ID, mục tiêu và HTTP mong đợi: `tests/postman/50_TEST_CASES.md`.

### Chạy lại từ đầu

Chạy seed lại để làm sạch database test trước khi mở Collection Runner lần nữa:

```bash
docker compose -f compose.test.yaml exec test-api npm run postman:seed
```

## 4. Chạy Postman collection bằng dòng lệnh (tùy chọn)

Sau khi môi trường test Docker đã chạy và seed xong, cài Node.js 20+ rồi chạy trên máy:

```bash
npm install
npm run test:postman
```

Lệnh sử dụng Newman để chạy cùng collection và environment.

## 5. Dừng môi trường

Dừng website và database ứng dụng:

```bash
docker compose down
```

Dừng riêng môi trường test:

```bash
docker compose -f compose.test.yaml down
```

Không thêm `-v` nếu bạn muốn giữ dữ liệu ứng dụng. Database test sử dụng vùng lưu trữ tạm và có thể bị xóa khi container test được dừng/xóa.

## 6. Cấu trúc chính

- `frontend/` — giao diện React/Vite, trang cửa hàng, tài khoản, đơn hàng và admin.
- `backend/local-server.js` — API Express.
- `backend/migrate.js` — áp dụng migration và lưu lịch sử.
- `database/` — migration PostgreSQL và dữ liệu mẫu.
- `compose.yaml`, `compose.override.yaml` — website và database phát triển.
- `compose.test.yaml` — database test + API Postman tách biệt.
- `tests/postman/` — collection 50 case, environment, seed script và hướng dẫn kiểm thử.
