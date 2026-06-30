BÀI 5: BÀI TẬP SÁNG TẠO - KHỞI TẠO WORKFLOW SRS HOÀN CHỈNH

1. Phân tích & Thiết kế luồng (Input/Output & Sơ đồ)

A. Xác định Input/Output
- **Input:** 
  - ID Sản phẩm người dùng đang xem (`current_product_id`).
  - ID Người dùng hiện tại (`user_id`) để truy vấn lịch sử mua hàng.
  - Lịch sử mua hàng và hành vi click trong phiên làm việc (Session).
- **Output:**
  - Danh sách tối đa 5 mã sản phẩm gợi ý liên quan (`suggested_product_ids`) kèm theo điểm số tin cậy (Confidence Score).

B. Sơ đồ luồng nghiệp vụ (ASCII)
```text
+------------------+          +------------------------+          +-------------------------+
|                  | (user_id)|                        | (truy vấn|                         |
| Người dùng xem   |--------->| Hệ thống Shop AI       |--------->| Cơ sở dữ liệu hành vi   |
| chi tiết món đồ  |          | (Module Recommendation)|          | & Lịch sử mua hàng      |
|                  |          |                        |          |                         |
+------------------+          +------------------------+          +-------------------------+
        ^                                 |                                    |
        |                                 | (Xử lý thuật toán                  | (Trả về dữ liệu
        |                                 |  Gợi ý/Filtering)                  |  lịch sử của user)
        |                                 v                                    v
+------------------+          +------------------------+          +-------------------------+
| Hiển thị block   |          | Danh sách mã sản phẩm  |          | Tập hợp sản phẩm đã mua |
| "Sản phẩm gợi ý" |<---------| liên quan + Điểm số    |<---------| & thuộc tính danh mục   |
| (Tối đa 5 món)   |          |                        |          |                         |
+------------------+          +------------------------+          +-------------------------+