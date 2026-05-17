Vai trò của HTTP Status Code: Là tín hiệu "chuẩn quốc tế" báo kết quả ngay lập tức (200: OK, 404: Không tìm thấy, 500: Lỗi server). Client dựa vào đó để xử lý rẽ nhánh luôn mà không cần tốn thời gian bóc tách dữ liệu bên trong.

Tác hại của việc trả về null thay vì 404: Client sẽ bị lừa là "Thành công (200)" nhưng khi lấy dữ liệu ra dùng thì bị rỗng, dẫn đến sập ứng dụng (Crash/NullPointerException) trên giao diện Frontend/Mobile.

Tại sao cần Jackson XML: Spring Boot mặc định chỉ biết "nói tiếng JSON". Thêm thư viện jackson-dataformat-xml là để dạy cho nó biết chuyển đổi dữ liệu sang "tiếng XML" khi Client yêu cầu.