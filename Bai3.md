Bài 3: Phân tích Tài chính — Tính toán chi phí AI

1. Tính tổng số token sử dụng mỗi ngày

Hệ thống xử lý:

10.000 hóa đơn/ngày.

Input: 1.500 tokens/hóa đơn.

Output: 500 tokens/hóa đơn.

Input mỗi ngày

10.000 × 1.500 = 15.000.000 tokens

= 15 triệu input tokens/ngày

Output mỗi ngày

10.000 × 500 = 5.000.000 tokens

= 5 triệu output tokens/ngày

2. Chi phí Mô hình A — Direct API DeepSeek Chat

Chi phí Input

Giá Input:

$0.14 / 1M tokens

Số input mỗi ngày:

15M tokens

Chi phí:

15 × $0.14 = $2.10/ngày

Chi phí Output

Giá Output:

$0.28 / 1M tokens

Số output mỗi ngày:

5M tokens

Chi phí:

5 × $0.28 = $1.40/ngày

Tổng chi phí mỗi ngày

$2.10 + $1.40 = $3.50/ngày

Tổng chi phí 30 ngày

$3.50 × 30 = $105/tháng

Mô hình A:

$3.50/ngày

$105/30 ngày

3. Chi phí Mô hình B — OpenRouter + Gemini 2.5 Flash

Chi phí Input

Giá Input:

$0.075 / 1M tokens

Số input:

15M tokens/ngày

Chi phí:

15 × $0.075 = $1.125/ngày

Chi phí Output

Giá Output:

$0.30 / 1M tokens

Số output:

5M tokens/ngày

Chi phí:

5 × $0.30 = $1.50/ngày

Tổng chi phí mỗi ngày

$1.125 + $1.50 = $2.625/ngày

Tổng chi phí 30 ngày

$2.625 × 30 = $78.75/tháng

Mô hình B:

$2.625/ngày

$78.75/30 ngày

4. Tính chi phí retry thực tế của Mô hình B

Đề bài cho biết API Aggregator có tỷ lệ lỗi/mất kết nối 0.5%, gây ra retry và làm phát sinh thêm khoảng 5% tổng số token đầu vào hàng ngày.

Vì retry chỉ được mô tả là làm tăng 5% token đầu vào, ta điều chỉnh phần Input; Output giữ nguyên theo giả định của đề bài.

Input sau khi tính retry

Input ban đầu:

15M tokens/ngày

Token phát sinh thêm:

15M × 5% = 0.75M tokens

Tổng input thực tế:

15M + 0.75M = 15.75M tokens/ngày

Chi phí Input sau retry

15.75 × $0.075 = $1.18125/ngày

Chi phí Output vẫn là:

5 × $0.30 = $1.50/ngày

Tổng chi phí thực tế mỗi ngày

$1.18125 + $1.50 = $2.68125/ngày

Tổng chi phí thực tế 30 ngày

$2.68125 × 30 = $80.4375/tháng

Làm tròn:

≈ $80.44/tháng

5. So sánh chi phí

Phương án

Input/ngày

Output/ngày

Chi phí/ngày

Chi phí/30 ngày

A - DeepSeek Direct

15M

5M

$3.50

$105.00

B - Gemini + OpenRouter

15M

5M

$2.625

$78.75

B - Có retry

15.75M

5M

$2.68125

~$80.44

Ngay cả sau khi tính thêm retry, Mô hình B vẫn rẻ hơn Mô hình A.

Mức tiết kiệm so với A:

$105 - $80.4375 = $24.5625/tháng

Tỷ lệ tiết kiệm xấp xỉ:

24.5625 / 105 × 100 ≈ 23.39%

6. Phân tích các yếu tố phi tài chính

6.1. Vendor Lock-in

Mô hình A — Direct API

Ứng dụng gọi trực tiếp API của DeepSeek.

Ưu điểm:

Kiến trúc đơn giản.

Ít một tầng trung gian.

Dễ kiểm soát request và response.

Nhược điểm:

Dễ phụ thuộc vào một nhà cung cấp.

Nếu muốn chuyển sang Gemini, OpenAI hoặc nhà cung cấp khác có thể phải thay đổi cấu hình/API integration.

Rủi ro vendor lock-in cao hơn nếu ứng dụng phụ thuộc sâu vào API riêng của nhà cung cấp.

Mô hình B — OpenRouter

OpenRouter đóng vai trò API Aggregator, cung cấp interface tương thích OpenAI và cho phép truy cập nhiều model.

Ưu điểm:

Có thể thay đổi model phía sau mà ít ảnh hưởng đến application.

Có khả năng thử nghiệm nhiều nhà cung cấp.

Giảm mức độ phụ thuộc trực tiếp vào một model duy nhất.

Nhược điểm:

Bản thân OpenRouter trở thành thêm một dependency trong kiến trúc.

Nếu hệ thống phụ thuộc sâu vào tính năng riêng của OpenRouter thì vẫn có một dạng vendor lock-in ở tầng aggregator.

Kết luận: xét về khả năng thay đổi model, B linh hoạt hơn.

7. Latency

Mô hình A

Luồng xử lý:

Application → DeepSeek API

Chỉ có một tầng API bên ngoài nên về lý thuyết latency có thể thấp và dễ dự đoán hơn.

Mô hình B

Luồng xử lý:

Application → OpenRouter → Gemini

Có thêm một tầng trung gian nên có thể phát sinh thêm network latency.

Tuy nhiên, latency thực tế còn phụ thuộc vào:

Vị trí server.

Tải hệ thống.

Model được lựa chọn.

Thời gian xử lý của model.

Chất lượng kết nối mạng.

Vì vậy không nên kết luận rằng B luôn chậm hơn A chỉ dựa trên số lượng tầng.

8. SLA và độ ổn định

Mô hình A

Ưu điểm:

Kiến trúc đơn giản.

Có ít dependency hơn.

Có thể quản lý trực tiếp việc tích hợp với nhà cung cấp model.

Nhược điểm:

Phụ thuộc vào SLA và tình trạng hoạt động của một nhà cung cấp.

Mô hình B

Ưu điểm:

Aggregator có thể cung cấp khả năng lựa chọn nhiều model/provider.

Có thể thiết kế fallback sang model khác nếu kiến trúc và dịch vụ hỗ trợ.

Nhược điểm:

Có thêm một dependency là OpenRouter.

Khi OpenRouter gặp sự cố, request có thể bị ảnh hưởng ngay cả khi Gemini vẫn hoạt động.

Cần kiểm tra SLA, rate limit và chính sách của cả aggregator lẫn model provider.

9. Quyết định kiến trúc

Nếu ưu tiên chính của dự án là chi phí thấp, khả năng thay đổi model linh hoạt và tránh phụ thuộc vào một nhà cung cấp AI, có thể ưu tiên Mô hình B — OpenRouter + Gemini 2.5 Flash.

Trong bài toán này, chi phí sau retry của B khoảng:

$80.44/tháng

so với:

$105/tháng

của A.

Tuy nhiên, với hệ thống enterprise yêu cầu SLA rất cao, latency ổn định và khả năng kiểm soát trực tiếp nhà cung cấp, Direct API có thể phù hợp hơn.

Một kiến trúc tốt cho hệ thống lâu dài là sử dụng tầng abstraction như Spring AI ChatModel, để business logic không phụ thuộc trực tiếp vào SDK của một nhà cung cấp. Khi đó có thể thay đổi giữa Direct API và Aggregator hoặc chuyển model khi cần mà ít ảnh hưởng đến code nghiệp vụ.

Kết luận

Về chi phí: Mô hình B có lợi thế rõ ràng.

Về tính linh hoạt: Mô hình B có lợi thế nhờ khả năng tiếp cận nhiều model/provider.

Về latency và độ ổn định: Mô hình A có kiến trúc đơn giản hơn, nhưng cần đánh giá SLA thực tế.

Khuyến nghị: Nếu dự án ưu tiên tối ưu chi phí và khả năng thay đổi model, chọn B. Nếu ưu tiên kiểm soát trực tiếp, latency ổn định và giảm dependency trung gian, cân nhắc A.

Đáp án đề xuất: Mô hình B — OpenRouter + Gemini 2.5 Flash
