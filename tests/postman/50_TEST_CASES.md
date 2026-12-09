# Danh sách 50 test case — Thread Theory Store

**Môi trường:** Docker test API `http://localhost:5011/api`, PostgreSQL `thread_test` (host port 5434).  
**Cách chạy:** Collection Runner, chạy tuần tự theo đúng thứ tự collection.

| STT | TC-ID | Nhóm | Test case | Method | HTTP mong đợi |
|---:|---|---|---|---|---:|
| 1 | TC-001 | Health and authentication | Service health | GET | 200 |
| 2 | TC-002 | Health and authentication | Profile without token | GET | 401 |
| 3 | TC-003 | Health and authentication | Profile with malformed bearer token | GET | 401 |
| 4 | TC-009 | Health and authentication | Signup valid customer | POST | 200 |
| 5 | TC-011 | Health and authentication | Reject duplicate signup | POST | 409 |
| 6 | TC-014 | Health and authentication | Login valid customer | POST | 200 |
| 7 | TC-016 | Health and authentication | Login admin fixture | POST | 200 |
| 8 | TC-017 | Health and authentication | Login coupon fixture customer | POST | 200 |
| 9 | TC-018 | Catalog, search and product detail | List products | GET | 200 |
| 10 | TC-021 | Catalog, search and product detail | List jeans category | GET | 200 |
| 11 | TC-026 | Catalog, search and product detail | Search matching keyword | GET | 200 |
| 12 | TC-038 | Catalog, search and product detail | Read known product | GET | 200 |
| 13 | TC-039 | Catalog, search and product detail | Read missing product | GET | 404 |
| 14 | TC-042 | Admin product management | Create product with variants | POST | 201 |
| 15 | TC-044 | Admin product management | Update product fields | PUT | 200 |
| 16 | TC-047 | Admin product management | Customer cannot create product | POST | 403 |
| 17 | TC-055 | Cart and inventory | Customer cart starts empty | GET | 200 |
| 18 | TC-056 | Cart and inventory | Add available product | POST | 200 |
| 19 | TC-060 | Cart and inventory | Reject zero cart quantity | PUT | 400 |
| 20 | TC-062 | Cart and inventory | Reject quantity above inventory | PUT | 400 |
| 21 | TC-066 | Cart and inventory | Remove cart item | DELETE | 200 |
| 22 | TC-080 | Profile, addresses and wishlist | Update profile name | PATCH | 200 |
| 23 | TC-084 | Profile, addresses and wishlist | Add product to wishlist | PATCH | 200 |
| 24 | TC-085 | Profile, addresses and wishlist | Wishlist includes saved product | GET | 200 |
| 25 | TC-088 | Profile, addresses and wishlist | Create default shipping address | POST | 200 |
| 26 | TC-093 | Coupons, checkout and orders | Validate valid coupon | POST | 200 |
| 27 | TC-094 | Coupons, checkout and orders | Reject unknown coupon | POST | 404 |
| 28 | TC-095 | Coupons, checkout and orders | Checkout empty cart is rejected | POST | 400 |
| 29 | TC-096 | Coupons, checkout and orders | Add checkout fixture product | POST | 200 |
| 30 | TC-097 | Coupons, checkout and orders | Create coupon fixture address | POST | 200 |
| 31 | TC-098 | Coupons, checkout and orders | Checkout rejects missing address | POST | 400 |
| 32 | TC-100 | Coupons, checkout and orders | Create checkout with valid coupon | POST | 201 |
| 33 | TC-102 | Coupons, checkout and orders | Confirm simulated payment once | POST | 200 |
| 34 | TC-106 | Coupons, checkout and orders | Customer order list contains own order | GET | 200 |
| 35 | TC-107 | Coupons, checkout and orders | Another customer cannot read fixture order | GET | 404 |
| 36 | TC-112 | Coupons, checkout and orders | Cancel own processing order | POST | 200 |
| 37 | TC-116 | Coupons, checkout and orders | Create second fixture cart line | POST | 200 |
| 38 | TC-117 | Coupons, checkout and orders | Create second tracking checkout | POST | 201 |
| 39 | TC-118 | Coupons, checkout and orders | Confirm second tracking order | POST | 200 |
| 40 | TC-119 | Coupons, checkout and orders | Admin advances processing order to shipped | PATCH | 200 |
| 41 | TC-123 | Reviews and product questions | Reject review from non-purchaser | POST | 403 |
| 42 | TC-126 | Reviews and product questions | Create verified pending review | POST | 201 |
| 43 | TC-131 | Reviews and product questions | Admin approves purchased review | PATCH | 200 |
| 44 | TC-133 | Reviews and product questions | Create product question | POST | 201 |
| 45 | TC-139 | Reviews and product questions | Admin answers question | PATCH | 200 |
| 46 | TC-146 | Contact, newsletter and subscriber support | Submit valid contact form | POST | 201 |
| 47 | TC-152 | Contact, newsletter and subscriber support | Subscribe valid email | POST | 201 |
| 48 | TC-154 | Contact, newsletter and subscriber support | Unsubscribe subscriber | GET | 200 |
| 49 | TC-159 | Contact, newsletter and subscriber support | Save simulated newsletter campaign | POST | 200 |
| 50 | TC-166 | Contact, newsletter and subscriber support | Admin analytics returns metrics | GET | 200 |

## Các phụ thuộc quan trọng

- TC-001 tạo `runId` và email ngẫu nhiên.
- TC-009 tạo customer; TC-014 đăng nhập customer và lưu `customerToken`.
- TC-016 đăng nhập admin; TC-017 đăng nhập fixture customer; cả hai lưu token.
- TC-042 tạo product test; TC-044 cập nhật product đó.
- TC-056 thêm sản phẩm vào giỏ; TC-060/062 kiểm tra số lượng không hợp lệ/vượt tồn kho; TC-066 xóa dòng giỏ.
- TC-080/084/085/088 kiểm tra hồ sơ, wishlist và địa chỉ.
- TC-096/097/100 tạo giỏ, địa chỉ và checkout có coupon; TC-102 xác nhận thanh toán mô phỏng, lưu `orderId`.
- TC-112 hủy đơn processing; TC-116/117/118 tạo đơn thứ hai; TC-119 admin chuyển đơn đó sang shipped.
- TC-126 gửi review sau giao dịch mua hợp lệ; TC-131 admin duyệt review.
- TC-133 tạo câu hỏi; TC-139 admin trả lời.
- TC-152 đăng ký subscriber; TC-154 hủy đăng ký bằng email tương ứng.
- TC-166 kiểm tra analytics bằng admin token.

**Passed** là response đạt HTTP mong đợi và các assertion trong request đều đúng. Đây là bộ regression rút gọn 50 case; không thay thế đầy đủ 179 case của bộ ban đầu.
