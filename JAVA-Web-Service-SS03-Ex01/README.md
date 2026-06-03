1. Web Service là một hệ thống cho phép các ứng dụng khác nhau giao tiếp và trao đổi dữ liệu với nhau thông qua mạng Internet bằng các giao thức chuẩn như HTTP.
Nó đóng vai trò trung gian để các phần mềm có thể gửi yêu cầu và nhận dữ liệu mà không cần biết ứng dụng bên kia được viết bằng ngôn ngữ gì hay chạy trên hệ điều hành nào.

Ví dụ thực tế:

Ứng dụng đặt đồ ăn gọi API của ngân hàng để kiểm tra thanh toán.
Ứng dụng thời tiết lấy dữ liệu nhiệt độ từ máy chủ thời tiết.
Một website bán hàng dùng Web Service để lấy thông tin vận chuyển từ đơn vị giao hàng.

Ví dụ cụ thể:
Khi dùng ứng dụng mobile để xem thông tin sản phẩm, app sẽ gửi yêu cầu GET /products đến Web Service của server. Server xử lý và trả về dữ liệu JSON chứa danh sách sản phẩm.

2.
| Tiêu chí                        | SOAP                        | REST                        |
| ------------------------------- | --------------------------- | --------------------------- |
| Giao thức truyền tải            | Chỉ dùng chủ yếu HTTP, SMTP | Chủ yếu dùng HTTP           |
| Định dạng dữ liệu chính         | XML                         | JSON, XML                   |
| Trạng thái (stateful/stateless) | Có thể stateful             | Stateless                   |
| Tính dễ dàng triển khai         | Phức tạp hơn                | Đơn giản, dễ triển khai hơn |


3. <sinhvien>
    <masv>SV001</masv>
    <hoten>Nguyễn Văn A</hoten>

    <diem>8.5</diem>
    <diem>7.0</diem>
    <diem>9.0</diem>
</sinhvien> 
4.
JSON có cú pháp ngắn gọn hơn XML nên dữ liệu truyền tải nhẹ hơn, giúp tốc độ xử lý và truyền dữ liệu nhanh hơn.
JSON dễ đọc, dễ viết và dễ chuyển đổi thành đối tượng trong JavaScript hoặc các ngôn ngữ lập trình khác.
JSON tốn ít băng thông hơn XML vì không cần nhiều thẻ đóng mở.
JSON được hỗ trợ rất tốt trong REST API và ứng dụng web/mobile hiện đại.