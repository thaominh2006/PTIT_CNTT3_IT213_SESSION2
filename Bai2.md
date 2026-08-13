Bài 2: Tính toán — Cơ chế Tokenization & Context Window

1. Tokenization là gì? Vì sao Tiếng Việt thường tốn nhiều token hơn Tiếng Anh?

Tokenization là quá trình chia văn bản đầu vào thành các đơn vị nhỏ gọi là token trước khi đưa vào mô hình ngôn ngữ lớn (LLM). Token có thể là một từ, một phần của từ, ký tự hoặc một nhóm ký tự tùy thuộc vào tokenizer của từng mô hình.

Ví dụ, một câu có thể được tokenizer chia thành nhiều token thay vì mỗi từ tương ứng với một token duy nhất.

Tiếng Việt thường có thể tiêu tốn nhiều token hơn Tiếng Anh trên một số tokenizer phổ biến như Llama hoặc Qwen vì:

Tiếng Việt sử dụng nhiều dấu và ký tự Unicode.

Từ tiếng Việt thường được viết cách nhau bằng dấu cách theo từng âm tiết, trong khi một từ tiếng Anh có thể được tokenizer biểu diễn thành một token hoặc một vài token.

Các tokenizer được huấn luyện trên dữ liệu đa ngôn ngữ nhưng mức độ đại diện cho từng ngôn ngữ không hoàn toàn giống nhau.

Những từ, cụm từ hoặc ký tự ít xuất hiện trong dữ liệu huấn luyện có thể bị tách thành nhiều token nhỏ hơn.

Do đó, số từ không bằng số token và cùng một lượng nội dung, tiếng Việt có thể cần nhiều token hơn tiếng Anh tùy tokenizer và nội dung cụ thể.

Trong đề bài, tài liệu có khoảng 8.000 từ nhưng tương đương khoảng 12.000 tokens.

2. Điều gì xảy ra khi gửi toàn bộ tài liệu đến Ollama?

Mô hình Qwen2.5-Coder:7B trong đề bài có Context Window = 8.192 tokens.

Trong khi đó:

Tài liệu: khoảng 12.000 tokens

Context Window: 8.192 tokens

Ta có:

12.000 > 8.192

Như vậy, toàn bộ tài liệu đã vượt quá giới hạn Context Window của mô hình.

Context Window là tổng lượng token mà mô hình có thể xử lý trong một lần request, bao gồm cả nội dung đầu vào và phần token dành cho output theo giới hạn cấu hình.

Vì vậy, khi gửi toàn bộ tài liệu cùng prompt tóm tắt, request có thể xảy ra các tình huống như:

Ollama/model báo lỗi do vượt quá context length.

Input bị cắt/truncate tùy cách cấu hình và implementation.

Một phần tài liệu không được mô hình nhìn thấy.

Nếu phần nội dung bị cắt mất, bản tóm tắt có thể thiếu thông tin hoặc không phản ánh đầy đủ toàn bộ tài liệu.

Ví dụ, nếu chỉ xét riêng phần tài liệu thì:

12.000 - 8.192 = 3.808 tokens

Tức là lượng tài liệu đã vượt giới hạn khoảng 3.808 tokens, chưa tính prompt và token output cần thiết.

Do đó, không thể đơn giản gửi nguyên 12.000 tokens vào một context 8.192 tokens và kỳ vọng mô hình tóm tắt đầy đủ.

3. Giải pháp kỹ thuật

Giải pháp 1: Chunking + MapReduce

Đây là giải pháp phù hợp khi tài liệu dài hơn Context Window.

Bước 1: Chunking

Chia tài liệu 12.000 tokens thành nhiều đoạn nhỏ, mỗi đoạn nằm trong giới hạn an toàn của Context Window.

Ví dụ:

Tài liệu 12.000 tokens
        ↓
Chunk 1: ~3.000 tokens
Chunk 2: ~3.000 tokens
Chunk 3: ~3.000 tokens
Chunk 4: ~3.000 tokens

Có thể sử dụng overlap giữa các chunk để hạn chế việc mất ngữ cảnh ở ranh giới đoạn.

Bước 2: Map

Gửi từng chunk cho LLM để tạo bản tóm tắt riêng:

Chunk 1 → Summary 1
Chunk 2 → Summary 2
Chunk 3 → Summary 3
Chunk 4 → Summary 4

Mỗi request đều nằm trong Context Window cho phép.

Bước 3: Reduce

Sau khi có các summary, gửi các summary này vào một request khác để tạo bản tóm tắt cuối cùng:

Summary 1
Summary 2
Summary 3
Summary 4
      ↓
LLM
      ↓
Final Summary

Ưu điểm:

Không cần đưa toàn bộ tài liệu vào một request.

Có thể xử lý tài liệu rất dài.

Có thể chạy các chunk độc lập, thuận lợi cho xử lý song song.

Phù hợp với kiến trúc ETL/AI pipeline.

Nhược điểm là cần nhiều lần gọi LLM hơn và có thể làm mất một phần thông tin chi tiết trong quá trình tóm tắt nhiều tầng.

Giải pháp 2: Tăng Context Window của Ollama

Nếu phần cứng và model hỗ trợ, có thể tăng Context Window của Ollama lên mức lớn hơn 12.000 tokens, ví dụ 16K hoặc cao hơn.

Có thể cấu hình thông qua Modelfile, ví dụ:

FROM qwen2.5-coder:7b

PARAMETER num_ctx 16384

Sau đó tạo model mới từ Modelfile và sử dụng model đó trong ứng dụng.

Khi Context Window được đặt ở 16.384 tokens, về lý thuyết tài liệu khoảng 12.000 tokens có thể nằm trong context. Tuy nhiên vẫn cần dành token cho prompt và output, nên thực tế nên để một khoảng đệm thay vì sử dụng sát giới hạn.

Ưu điểm:

Đơn giản hơn về mặt kiến trúc.

Có thể xử lý nhiều nội dung trong một request.

Không cần triển khai pipeline chunking phức tạp.

Nhược điểm:

Yêu cầu nhiều RAM/VRAM hơn.

Có thể làm tăng thời gian xử lý và chi phí tài nguyên.

Không phải model hoặc phần cứng nào cũng hoạt động hiệu quả với context rất lớn.

Nếu tài liệu tiếp tục tăng, vẫn có thể vượt Context Window.

4. Kết luận

Trong trường hợp đề bài:

Tài liệu: ~12.000 tokens

Context Window: 8.192 tokens

Phần vượt giới hạn: ~3.808 tokens

Vì vậy, việc gửi toàn bộ tài liệu trong một request có nguy cơ gây tràn Context Window, khiến request lỗi hoặc nội dung bị cắt, từ đó làm giảm chất lượng bản tóm tắt.

Hai giải pháp phù hợp nhất là:

Chunking + MapReduce: chia tài liệu thành các đoạn nhỏ, tóm tắt từng đoạn rồi tổng hợp thành bản tóm tắt cuối.

Tăng Context Window: cấu hình num_ctx lớn hơn, chẳng hạn 16.384 tokens, nếu phần cứng và model đáp ứng được.

Trong môi trường production, Chunking + MapReduce thường linh hoạt và an toàn hơn đối với tài liệu có độ dài không cố định, còn tăng Context Window phù hợp khi tài liệu chỉ lớn hơn giới hạn một mức vừa phải và hệ thống có đủ tài nguyên.
