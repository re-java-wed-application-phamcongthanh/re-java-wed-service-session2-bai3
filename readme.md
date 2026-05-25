1. Vai trò của HTTP Status Codes trong việc xây dựng API vững chắc
   HTTP Status Code đóng vai trò như "ngôn ngữ giao tiếp tiêu chuẩn" giữa Server và Client. Thay vì phải tải toàn bộ nội dung (body) của phản hồi để phân tích xem thành công hay thất bại, Client chỉ cần đọc mã 3 chữ số trên Header để ngay lập tức biết hướng xử lý. Một API robust (vững chắc) tận dụng triệt để mã trạng thái (2xx cho thành công, 4xx cho lỗi từ phía người dùng, 5xx cho lỗi máy chủ) để tạo ra sự nhất quán, giúp các hệ thống khác biệt về ngôn ngữ hoặc nền tảng vẫn có thể giao tiếp mượt mà với nhau.

2. Tác hại của việc trả về null thay vì 404 Not Found
   Khi API trả về null nhưng mã trạng thái mặc định vẫn là 200 OK, thư viện HTTP của Client (như Axios, Fetch, hoặc Retrofit trên Mobile) sẽ nhận diện đây là một request thành công.

Luồng thực thi của Client sẽ nhảy vào khối xử lý thành công (ví dụ: khối then() hoặc try).

Tại đây, Client cố gắng đọc các thuộc tính của đối tượng (ví dụ: item.name), nhưng do đối tượng thực chất là null, nó sẽ gây ra lỗi runtime nghiêm trọng (như NullPointerException hoặc Cannot read properties of null), làm sập (crash) toàn bộ ứng dụng.

Việc trả về chuẩn ResponseEntity với HttpStatus.NOT_FOUND (404) sẽ ép thư viện HTTP của Client văng lỗi (throw error), giúp luồng code nhảy vào khối catch(), từ đó hiển thị UI báo lỗi thân thiện cho người dùng.

3. Tại sao cần Jackson Dataformat XML cho Content Negotiation?
   Mặc định, Spring Boot tích hợp sẵn thư viện Jackson để tự động chuyển đổi (serialize/deserialize) các đối tượng Java thành định dạng JSON. Tuy nhiên, Jackson gốc không biết cách biến đối tượng thành các thẻ XML. Dependency jackson-dataformat-xml chính là một module mở rộng, cung cấp "bộ dịch" để hệ thống tự động bọc dữ liệu vào các cấu trúc thẻ <xml> hợp lệ khi Client gửi yêu cầu với header Accept: application/xml.