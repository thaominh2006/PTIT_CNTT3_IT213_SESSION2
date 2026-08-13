Bài 1: Phân tích & Lựa chọn — Cấu hình đa môi trường (Profiles)

Đáp án tối ưu: Phương án B

1. Lý do chọn phương án B

Phương án B là tối ưu nhất vì tận dụng đúng cơ chế Spring Profiles để tách biệt cấu hình theo từng môi trường.

application-local.properties chứa cấu hình cho môi trường Development/Testing, sử dụng Qwen chạy local thông qua Ollama.

application-cloud.properties chứa cấu hình cho Staging/Production, sử dụng Gemini thông qua OpenRouter.

application.properties chỉ thiết lập profile mặc định:
spring.profiles.active=local

Khi chạy môi trường local, Spring Boot sẽ nạp application.properties và application-local.properties. Khi chuyển sang môi trường cloud, chỉ cần thay đổi profile thành cloud, ví dụ:

spring.profiles.active=cloud

hoặc thiết lập profile bằng biến môi trường khi deploy. Nhờ đó không cần sửa bất kỳ dòng code Java nào.

Cách tổ chức này có tính đóng gói cao vì mỗi môi trường chỉ chứa những cấu hình AI cần thiết. Nó cũng dễ bảo trì, dễ kiểm thử và giảm nguy cơ các cấu hình của Ollama và OpenRouter cùng được kích hoạt trong một môi trường.

2. Phân tích phương án A

Phương án A không tối ưu vì tất cả cấu hình Ollama và OpenAI/OpenRouter đều được đặt chung trong application.properties, trong khi:

spring.profiles.active=local

chỉ xác định profile active chứ không tự động vô hiệu hóa các property Ollama hoặc OpenAI đang nằm trong file chung.

Do đó, nếu project có cả starter Ollama và OpenAI thì Spring có thể tạo nhiều ChatModel bean. Khi code inject một ChatModel mà không có @Primary, @Qualifier hoặc cơ chế điều kiện phù hợp, có nguy cơ xảy ra lỗi:

NoUniqueBeanDefinitionException

tức Spring không biết phải inject ChatModel nào.

Ngoài ra, khi chuyển sang Production vẫn phải thay đổi cấu hình chung hoặc xử lý thêm logic để tránh việc cả hai provider cùng được cấu hình. Điều này làm giảm tính tách biệt giữa các môi trường và khó bảo trì hơn.

3. Phân tích phương án C

Phương án C không phù hợp với cơ chế cấu hình chuẩn của Spring AI.

Các key như:

spring.ai.active-model-type
spring.ai.ollama.url
spring.ai.openai.url

không phải cách cấu hình chuẩn tương ứng để Spring AI tự động lựa chọn model.

Ví dụ với Ollama, cấu hình chuẩn phải sử dụng nhóm property tương ứng như:

spring.ai.ollama.base-url

và cấu hình model thông qua:

spring.ai.ollama.chat.options.model

Đối với OpenAI/OpenRouter cần sử dụng nhóm:

spring.ai.openai.*

và cấu hình base-url, api-key, model tương ứng.

Ngoài ra, việc tự đặt:

spring.ai.active-model-type=ollama

không khiến Spring Boot tự động chuyển đổi giữa Ollama và OpenRouter nếu ứng dụng không có code Java đọc property này và tự xử lý.

Như vậy, phương án C vừa sử dụng sai/không đầy đủ property chuẩn của Spring AI, vừa không tận dụng được cơ chế Spring Profiles để quản lý môi trường.

4. Kết luận

Chọn phương án B vì:

Tách riêng cấu hình Local và Cloud.

Tận dụng đúng cơ chế application-{profile}.properties.

Chuyển môi trường chỉ bằng cách thay đổi profile.

Không cần sửa code Java.

Hạn chế nguy cơ nhiều ChatModel bean cùng tồn tại.

Dễ bảo trì, mở rộng và triển khai Production.

Sử dụng đúng nhóm property chuẩn của Spring AI.

Đáp án: B
