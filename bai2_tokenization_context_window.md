# Bài 2: Tính toán — Cơ chế Tokenization & Context Window

## 1. Cơ chế Tokenization và Đặc thù xử lý ngôn ngữ Tiếng Việt

### Cơ chế Tokenization là gì?
**Tokenization** là quá trình tiền xử lý trong đó văn bản thô (text) được chia nhỏ thành các đơn vị cơ bản gọi là "token" để Mô hình ngôn ngữ lớn (LLM) có thể hiểu và xử lý. Một token có thể là một từ trọn vẹn, một phần của từ (subword), một ký tự, hoặc các ký hiệu đặc biệt. 
Thay vì đọc chữ như con người, LLM xử lý văn bản dưới dạng các dãy số nguyên. Mỗi token được gán với một ID duy nhất trong bộ từ vựng (Vocabulary) của tokenizer.

### Vì sao Tiếng Việt tiêu tốn nhiều token hơn Tiếng Anh?
Với cùng một đoạn văn bản/ý nghĩa, Tiếng Việt thường tiêu tốn số lượng token lớn hơn Tiếng Anh (thường gấp 1.5 đến 2.5 lần) trên các bộ Tokenizer phổ biến như Llama hay Qwen. Nguyên nhân là do:
1.  **Đặc thù dữ liệu huấn luyện Tokenizer:** Các thuật toán Tokenizer (như BPE - Byte Pair Encoding) được huấn luyện chủ yếu trên kho dữ liệu tiếng Anh khổng lồ. Do đó, các từ tiếng Anh thông dụng thường nằm trọn vẹn trong 1 token (Ví dụ: "Student" = 1 token).
2.  **Đặc thù ngôn ngữ đơn lập & Dấu câu Tiếng Việt:** Tiếng Việt có nhiều từ ghép tạo bởi nhiều âm tiết rời (ví dụ "sinh viên"). Bên cạnh đó, Tiếng Việt sử dụng các ký tự có dấu (Unicode) không phổ biến trong tiếng Anh. Vì bộ từ vựng của Tokenizer không chứa sẵn các từ nguyên vẹn của Tiếng Việt, nó buộc phải chia nhỏ từ thành nhiều subwords hoặc cắt vụn thành từng ký tự/byte.
    *   *Ví dụ:* Từ "Technology" (Tiếng Anh) = 1 token. Nhưng "Công nghệ" (Tiếng Việt) có thể bị cắt nhỏ thành 3-4 tokens (như `C`, `ông`, ` ngh`, `ệ`). Kết quả là số lượng token bị đội lên rất nhiều.

---

## 2. Phân tích lỗi tràn Context Window và Hậu quả

### Hiện tượng xảy ra
**Context Window** (Cửa sổ ngữ cảnh) là giới hạn về số lượng token tối đa mà một mô hình AI có thể tiếp nhận và ghi nhớ trong một lần xử lý (bao gồm cả prompt đầu vào và câu trả lời đầu ra).

Với thông số: Tài liệu 12,000 tokens > Context Window mặc định 8,192 tokens.
Khi gửi request này đến Ollama, hiện tượng **Tràn Context Window (Context Window Overflow / Truncation)** sẽ ngay lập tức xảy ra.

### Hậu quả đối với chất lượng tóm tắt
Hệ thống (hoặc API của Ollama) sẽ không ném ra lỗi (crash) mà sẽ áp dụng cơ chế **cắt bỏ (Truncation)**. Nó sẽ tự động cắt bớt khoảng 4,000 tokens dư thừa (thường là ở phần đầu hoặc phần giữa của tài liệu) để vừa với bộ nhớ 8,192 tokens. Điều này dẫn đến các hậu quả nghiêm trọng:
*   **Mất mát thông tin (Information Loss):** Gần 1/3 nội dung tài liệu kỹ thuật biến mất khỏi "trí nhớ" của LLM. Bản tóm tắt sẽ bị thiếu hụt hoàn toàn các thông tin nằm trong phần bị cắt.
*   **Đứt gãy logic và Ảo giác (Hallucination):** Vì tài liệu bị cắt ngang, mô hình mất đi ngữ cảnh nền tảng. Khi bị ép phải đưa ra bản tóm tắt, LLM có thể sẽ tự suy diễn, "bịa" ra thông tin sai lệch để lấp liếm sự thiếu hụt ngữ cảnh.

---

## 3. Các giải pháp kỹ thuật khắc phục

Để hoàn thành mục tiêu tóm tắt toàn bộ tài liệu 12,000 tokens với Qwen2.5-Coder:7B, ta có thể áp dụng 2 giải pháp sau:

### Giải pháp 1: Tăng kích thước Context Window cấu hình trong Ollama (Scale Up)
Mặc định Ollama đặt `num_ctx` là 8,192 để tiết kiệm VRAM. Tuy nhiên, bản thân kiến trúc mô hình Qwen2.5 hỗ trợ Context Window lớn hơn rất nhiều (lên tới 32k hoặc 128k). Nếu máy tính của sinh viên có đủ tài nguyên (RAM/VRAM), ta có thể ép Ollama mở rộng giới hạn này.
*   **Thực thi:** 
    *   **Cách 1 (API):** Khi gọi API từ Spring Boot tới Ollama, truyền thêm cấu hình tham số `num_ctx: 16384` (hoặc con số lớn hơn 12,000) vào phần `options` của request payload.
    *   **Cách 2 (Modelfile):** Tạo một Modelfile custom (`FROM qwen2.5-coder:7b \n PARAMETER num_ctx 16384`) rồi build lại model bằng lệnh `ollama create`.
*   **Ưu điểm:** Dễ triển khai, giữ nguyên vẹn 100% ngữ cảnh toàn bài, giúp chất lượng tóm tắt có tính liền mạch và chính xác cao nhất.
*   **Nhược điểm:** Yêu cầu phần cứng mạnh. Việc tăng gấp đôi Context Window sẽ ngốn thêm nhiều GB VRAM và làm tăng đáng kể thời gian sinh text (Inference Time).

### Giải pháp 2: Chia nhỏ và Tóm tắt tổng hợp (Chunking & Map-Reduce)
Nếu phần cứng có hạn và không thể tăng Context Window, ta phải xử lý ở tầng logic của ứng dụng. Kỹ thuật phổ biến nhất là **Map-Reduce**.
*   **Thực thi:**
    1.  **Chia nhỏ (Chunking):** Sử dụng code Java (hoặc thư viện như Spring AI / LangChain4j) để cắt tài liệu 12,000 tokens thành 3 đoạn (chunk), mỗi đoạn khoảng 4,000 tokens. Nên có sự lồng ghép (overlap) vài trăm token giữa các chunk để không làm đứt đoạn logic giữa các câu.
    2.  **Tóm tắt cục bộ (Map):** Gửi 3 request riêng biệt đến Ollama để tóm tắt 3 đoạn này. Vì mỗi đoạn chỉ có 4,000 tokens nên hoàn toàn nằm an toàn trong giới hạn 8,192. Ta thu được 3 bản tóm tắt phụ.
    3.  **Tóm tắt tổng hợp (Reduce):** Gộp 3 bản tóm tắt phụ này lại thành một văn bản duy nhất. Văn bản gộp này thường rất ngắn (chỉ khoảng 1,500 - 2,000 tokens). Cuối cùng, gửi văn bản gộp này cho Ollama với prompt: *"Hãy tổng hợp các ý chính sau đây thành một bài tóm tắt cuối cùng"*.
*   **Ưu điểm:** Khắc phục triệt để giới hạn Context Window. Giải pháp này không đòi hỏi phần cứng cao, thậm chí có thể dùng để tóm tắt cả một cuốn sách hàng trăm ngàn tokens.
*   **Nhược điểm:** Phải lập trình thêm logic phức tạp. Đôi khi có thể bỏ sót một vài ý tưởng liên kết mang tính toàn cục do tài liệu đã bị cắt khúc trước khi mô hình phân tích.
