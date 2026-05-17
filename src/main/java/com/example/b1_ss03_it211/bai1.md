# BTTH1: Lý thuyết tổng quan về Web Service và định dạng dữ liệu

## 1. Khái niệm Web Service và ví dụ thực tế

Web Service là một hệ thống cho phép các ứng dụng khác nhau giao tiếp và trao đổi dữ liệu với nhau thông qua mạng Internet.  
Các ứng dụng có thể được viết bằng ngôn ngữ khác nhau hoặc chạy trên các nền tảng khác nhau nhưng vẫn có thể kết nối với nhau nhờ Web Service.

Web Service thường sử dụng các giao thức như HTTP/HTTPS để truyền dữ liệu dưới dạng JSON hoặc XML.

### Ví dụ thực tế
- Ứng dụng đặt vé máy bay gọi API của ngân hàng để thanh toán online.
- Ứng dụng thời tiết lấy dữ liệu nhiệt độ từ server của nhà cung cấp thời tiết.
- Ứng dụng mobile sử dụng REST API để lấy dữ liệu người dùng từ database server.

---

## 2. Bảng so sánh SOAP và REST

| Tiêu chí | SOAP | REST |
|---|---|---|
| Giao thức truyền tải | Chủ yếu dùng HTTP, SMTP | Chủ yếu dùng HTTP |
| Định dạng dữ liệu chính | XML | JSON, XML |
| Trạng thái | Có thể stateful hoặc stateless | Stateless |
| Tính dễ dàng triển khai | Phức tạp hơn | Đơn giản, dễ triển khai |
| Tốc độ xử lý | Chậm hơn do XML nặng | Nhanh hơn |
| Độ bảo mật | Bảo mật cao với WS-Security | Thường dùng HTTPS |

---

## 3. Chuyển JSON sang XML

### JSON

```json
{
  "student": {
    "id": 1,
    "name": "Nguyen Van A",
    "age": 20
  }
}
```

### XML tương ứng

```xml
<student>
    <id>1</id>
    <name>Nguyen Van A</name>
    <age>20</age>
</student>
```

---

## 4. Ưu điểm của JSON so với XML

1. JSON có cú pháp ngắn gọn hơn XML nên dung lượng nhỏ hơn, giúp truyền dữ liệu nhanh hơn.

2. JSON dễ đọc và dễ xử lý hơn trong JavaScript và các ứng dụng Web.

3. JSON parse dữ liệu nhanh hơn XML.

4. JSON ít thẻ đóng/mở nên code gọn và dễ bảo trì hơn XML.