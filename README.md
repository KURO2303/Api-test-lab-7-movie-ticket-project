Tên Dự Án: Test Collection of APIs - Movie Ticket Booking System

Ngày Kiểm Thử: 17/06/2026

Người Kiểm Thử: Nguyễn Gia Bảo

1. Mục Tiêu Kiểm Thử: Sử dụng Postman để kiểm thử tích hợp các API của hệ thống đặt vé xem phim trực tuyến qua API Gateway
2. Môi Trường Kiểm Thử: Postman.
3. Phương Pháp Kiểm Thử: Kiểm thử thủ công trên phần mềm Postman.
4. Kịch Bản Kiểm Thử Lần 1:
Tên Kịch Bản: Đăng nhập tài khoản quản trị (Admin Login)
Mục Đích: Xác thực tài khoản Admin để lấy mã thông báo (Access Token) phục vụ cho các quyền quản trị
Phương Thức HTTP (GET/POST/PUT/DELETE): POST
URL: http://localhost:5005/api/auth/login

Tham Số: 
Headers:
- peko-key: BO_CHIKA
- Content-Type: application/json

Dữ liệu đầu vào (Body):
{
    "email": "admin@system.com",
    "password": "111111"
}

Kết Quả Mong Đợi: Gửi yêu cầu thành công, trả về mã trạng thái 200 OK kèm mã Token hợp lệ

Kết Quả Thực Tế: Đã gửi yêu cầu thành công, mã trạng thái 200 OK

Trạng Thái: Thành công

Kết quả sau khi kiểm thử:
<img width="1919" height="1020" alt="image" src="https://github.com/user-attachments/assets/bfa6b114-22f5-4f53-8ee6-efb5678b425a" />


Kết quả kiểm thử chi tiết:

{
    "email": "admin@system.com",
    "role": "admin",
    "token": "eb9b8701-701c-4407-bbc4-e0b526e56cda"
}

Kịch Bản Kiểm Thử Lần 2:
Tên Kịch Bản: Thêm phim mới không có quyền xác thực

Mục Đích: Kiểm tra tính năng bảo mật của API Gateway khi từ chối yêu cầu tạo dữ liệu từ người dùng chưa được xác thực

Phương Thức HTTP (GET/POST/PUT/DELETE): POST

URL: http://localhost:5005/api/movies

Tham Số: 
Headers:
- peko-key: BO_CHIKA
- Content-Type: application/json

Dữ liệu đầu vào (Body):
{
    "title": "Interstellar",
    "genre": "Sci-Fi",
    "duration": 169,
    "release_date": "2014-11-07",
    "description": "A team of explorers travel through a wormhole in space."
}

Kết Quả Mong Đợi: Gửi yêu cầu thất bại, trả về trạng thái từ chối truy cập 401 Unauthorized

Kết Quả Thực Tế: Gửi yêu cầu thất bại, trả về 401 Unauthorized

Trạng Thái: Không thành công

Kết quả sau khi kiểm thử:
<img width="1919" height="1018" alt="image" src="https://github.com/user-attachments/assets/edc0eee0-7bec-470a-ace8-e4b4813ade2c" />

Kết quả kiểm thử chi tiết:

{
    "error": "Unauthorized: Access via Gateway"
}

Kịch Bản Kiểm Thử Lần 3:
Tên Kịch Bản: Thêm phim mới hợp lệ có Token Admin

Mục Đích: Kiểm tra tính năng thêm phim mới của Admin khi cung cấp đầy đủ thông tin xác thực

Phương Thức HTTP (GET/POST/PUT/DELETE): POST

URL: http://localhost:5005/api/movies

Tham Số:
Headers:
- peko-key: BO_CHIKA
- Authorization: Bearer eb9b8701-701c-4407-bbc4-e0b526e56cda
- Content-Type: application/json

Dữ liệu đầu vào (Body): (Giống kịch bản 2)

Kết Quả Mong Đợi: Gửi yêu cầu thành công, trả về trạng thái 201 Created và thông tin phim đã lưu

Kết Quả Thực Tế: Đã gửi yêu cầu thành công, trả về 201 Created

Trạng Thái: Thành công

Kết quả sau khi kiểm thử:
<img width="1919" height="1019" alt="image" src="https://github.com/user-attachments/assets/117e7f71-fdbb-479c-a8bc-611caa33bbd4" />


Kết quả kiểm thử chi tiết:

{
    "title": "Interstellar",
    "genre": "Sci-Fi",
    "duration": 169,
    "release_date": "2014-11-07",
    "description": "A team of explorers travel through a wormhole in space."
}

Kịch Bản Kiểm Thử Lần 4:
Tên Kịch Bản: Xem danh sách phim hiện có trên hệ thống

Mục Đích: Xác minh khả năng truy vấn danh sách phim công khai của khách hàng

Phương Thức HTTP (GET/POST/PUT/DELETE): GET

URL: http://localhost:5005/api/movies

Tham Số:
Headers:
- peko-key: BO_CHIKA

Dữ liệu đầu vào (Body): Không có

Kết Quả Mong Đợi: Gửi yêu cầu thành công, nhận mã trạng thái 200 OK kèm danh sách phim

Kết Quả Thực Tế: Đã gửi yêu cầu thành công, mã trạng thái 200 OK

Trạng Thái: Thành công

Kết quả sau khi kiểm thử:
<img width="1919" height="993" alt="image" src="https://github.com/user-attachments/assets/1950e641-0a9b-4b1c-b855-6d579c90eb53" />
<img width="1919" height="1022" alt="image" src="https://github.com/user-attachments/assets/8668f6ca-1e23-48e2-9bf0-c97a17c30fbe" />

Kết quả kiểm thử chi tiết:

[
  {
    "description": null,
    "duration": 120,
    "genre": "Action",
    "id": 1,
    "image_url": null,
    "release_date": "2025-05-01",
    "title": "Test Movie"
  },
  {
    "description": "A thief who steals corporate secrets through the use of dream-sharing technology is given the inverse task of planting an idea into the mind of a C.E.O.",
    "duration": 148,
    "genre": "Sci-Fi",
    "id": 2,
    "image_url": "Inception.jpg",
    "release_date": "2010-07-16",
    "title": "Inception"
  },
  {
    "description": "When the menace known as the Joker wreaks havoc and chaos on the people of Gotham, Batman must accept one of the greatest psychological and physical tests of his ability to fight injustice.",
    "duration": 152,
    "genre": "Action",
    "id": 3,
    "image_url": "The_Dark_Knight.jpg",
    "release_date": "2008-07-18",
    "title": "The Dark Knight"
  },
  ...
]

Kịch Bản Kiểm Thử Lần 5:
Tên Kịch Bản: Cập nhật thông tin chi tiết phim

Mục Đích: Kiểm tra tính năng cập nhật thông tin phim của Admin

Phương Thức HTTP (GET/POST/PUT/DELETE): PUT

URL: http://localhost:5005/api/movies/22

Tham Số:
Headers:
- peko-key: BO_CHIKA
- Authorization: Bearer 4f9d7c8e-32ab-41cd-9b8e-616aebe82641
- Content-Type: application/json

Dữ liệu đầu vào (Body):
{
    "title": "Interstellar Updated",
    "genre": "Sci-Fi/Adventure",
    "duration": 169,
    "release_date": "2014-11-07",
    "description": "Explorers travel through a wormhole to save humanity."
}

Kết Quả Mong Đợi: Gửi yêu cầu thành công, trả về trạng thái 200 OK và cập nhật thông tin trong DB

Kết Quả Thực Tế: Đã gửi yêu cầu thành công, mã trạng thái 200 OK

Trạng Thái: Thành công

Kết quả sau khi kiểm thử:
<img width="1919" height="1021" alt="image" src="https://github.com/user-attachments/assets/0da47a3c-f746-436f-ab13-9d6d03d6b3e5" />


Kết quả kiểm thử chi tiết:

{
  "id": "22",
  "message": "Movie updated"
}


5. Kết Quả Kiểm Thử: Tóm tắt kết quả kiểm thử, bao gồm số lượng kịch bản kiểm thử đã chạy, số lượng thành công, số lượng thất bại, và tỷ lệ thành công.

Số lượng kịch bản đã kiểm thử: 5

Số lần thành công: 4

Số lần thất bại: 1

Tỉ lệ thành công: 80%

6. Phát Hiện Lỗi: Chi tiết về lỗi, bao gồm:

ID Lỗi: 401 Unauthorized

Mô Tả Lỗi: Yêu cầu thêm phim bị Gateway chặn và từ chối xử lý do thiếu Token xác thực vai trò Admin trong tiêu đề Authorization

Mức Độ Ảnh Hưởng: Thấp (Lỗi do cấu hình thiếu Token xác thực ở phía Postman)

Ghi Chú/Đề Xuất: Phải chạy kịch bản 1 để lấy Token Admin hợp lệ, sau đó chèn vào Header `Authorization: Bearer <token>` để chạy tiếp kịch bản thêm phim.
