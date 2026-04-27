Phần 1: Phân tích logic

Câu lệnh:

@Query("UPDATE Order o SET o.status = 'CANCELLED' WHERE o.id = :orderId")
void cancelFraudulentOrder(@Param("orderId") Long orderId);

không update được DB vì thiếu 2 annotation quan trọng:

@Modifying
@Transactional

Trong Spring Data JPA:

@Query mặc định được hiểu là query đọc dữ liệu SELECT
Muốn chạy UPDATE, DELETE, INSERT thì phải có @Modifying
Muốn thay đổi dữ liệu được commit xuống database thì cần transaction, nên phải có @Transactional

Nếu thiếu @Modifying, Spring Data JPA không hiểu đây là câu lệnh làm thay đổi dữ liệu.

Nếu thiếu @Transactional, câu lệnh có thể không được commit vào database.