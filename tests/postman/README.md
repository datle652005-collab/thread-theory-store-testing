# Postman API test suite — 50 test case

## 1. Khởi động môi trường test

Đảm bảo Docker Desktop đã khởi động. Từ thư mục gốc dự án:

```bash
docker compose -f compose.test.yaml up -d --build --wait
docker compose -f compose.test.yaml exec test-api npm run postman:seed
```

API test: `http://localhost:5011/api`  
Database test: `thread_test` trên host port `5434`.

Không trỏ Postman tới API phát triển cổng 5000/5001 hoặc database ứng dụng `thread`.

## 2. Import vào Postman

Import 2 file:

- `Thread-Theory-API.postman_collection.json`
- `Thread-Theory-Test.postman_environment.json`

Chọn environment **Thread Theory - Docker Test DB (50 cases)**.

## 3. Chạy Collection Runner

Mở collection **Thread Theory Store - 50 API Test Cases** → **Run**. Giữ nguyên thứ tự request, tắt chạy song song và chạy cả collection. Mỗi request có Postman assertion về HTTP status và một số request kiểm tra thêm dữ liệu phản hồi.

Các request chia theo nhóm: xác thực; danh mục; quản lý sản phẩm; giỏ hàng/tồn kho; hồ sơ/địa chỉ/wishlist; coupon/checkout/đơn hàng; review/hỏi đáp; liên hệ/newsletter/analytics.

## 4. Dữ liệu fixture

| Dữ liệu | Giá trị |
|---|---|
| Admin | `admin@thread.local` / `admin123` |
| Customer fixture | `postman-coupon@example.test` / `PostmanTest123!` |
| Coupon | `POSTMAN10` |
| Base URL | `http://localhost:5011/api` |

TC-001 tạo `runId` và email ngẫu nhiên. Các request đăng ký/đăng nhập tạo token cho customer/admin/fixture. Những ID được sinh ra (product, checkout session, order, review, question) được lưu tự động qua collection variables.

## 5. Chạy lại

Vì các test tạo đơn hàng, hủy đơn, tạo review/question và thay đổi trạng thái, hãy seed lại trước mỗi lượt:

```bash
docker compose -f compose.test.yaml exec test-api npm run postman:seed
```

Seed script từ chối mọi database không có tên kết thúc bằng `test` hoặc `_test`.

## 6. Xử lý lỗi

```bash
docker compose -f compose.test.yaml ps
docker compose -f compose.test.yaml logs -f test-api
docker compose -f compose.test.yaml logs -f test-db
```

Kiểm tra health: mở `http://localhost:5011/api/health`. Nếu test thất bại, mở request đỏ → **Test Results** → xem **Response**; ghi lại TC-ID, status thực tế và nội dung lỗi.

Danh sách TC-ID, mục tiêu và HTTP mong đợi: `50_TEST_CASES.md`.
