BÀI 1: Phân tích & Lựa chọn (Lựa chọn công cụ tối ưu & Hạn chế chuyển đổi ngữ cảnh)

Đáp án: Phương án C

1. Phân tích vì sao phương án C là tối ưu nhất

Tác vụ 1: Viết tài liệu hướng dẫn API (API Guide)
- Công cụ phù hợp: Web Chat (ChatGPT/Claude).
- Lý do: API Guide chủ yếu là nội dung văn bản, mô tả nghiệp vụ và cách sử dụng API. Web Chat có khả năng tổng hợp thông tin, diễn đạt tự nhiên, viết Markdown rõ ràng và giải thích nghiệp vụ dễ hiểu.

Tác vụ 2: Refactor lớp Book trên nhiều file
- Công cụ phù hợp: Agentic/Repository-wide Assistant.
- Lý do: Nhiệm vụ ảnh hưởng đến nhiều tệp như Book.java, BookService.java, BookController.java và BookRepository.java. Agent có thể đọc toàn bộ repository, hiểu sự phụ thuộc giữa các file và cập nhật đồng bộ các thay đổi.

Tác vụ 3: Sửa lỗi cú pháp nhỏ (Quick Fix)
- Công cụ phù hợp: Inline Code Assistant.
- Lý do: Các lỗi nhỏ như thiếu dấu chấm phẩy hoặc sai kiểu dữ liệu chỉ cần ngữ cảnh cục bộ. Inline Assistant xử lý trực tiếp trong IDE nhanh và hiệu quả hơn.

2. Phân tích theo góc độ Context Window

Phương án C tận dụng đúng phạm vi ngữ cảnh của từng công cụ:
- API Guide: cần ngữ cảnh nghiệp vụ → Web Chat.
- Refactor Book: cần ngữ cảnh toàn dự án → Agentic Assistant.
- Quick Fix: cần ngữ cảnh vài dòng code → Inline Assistant.

Lợi ích:
- Giảm Context Switching.
- Tăng độ chính xác.
- Tiết kiệm thời gian.
- Nâng cao năng suất lập trình.

3. Nhược điểm của phương án A

- Context Switching rất lớn do phải liên tục sao chép nội dung giữa IDE và Web Chat.
- Bị giới hạn bởi Context Window, dễ bỏ sót file khi refactor.
- Không phù hợp với các lỗi cú pháp nhỏ vì thao tác quá tốn thời gian.

4. Nhược điểm của phương án B

- Không tối ưu cho việc viết tài liệu dài hoặc tài liệu nghiệp vụ.
- Khả năng nhìn toàn bộ dự án hạn chế hơn Agentic Assistant.
- Dễ bỏ sót thay đổi khi refactor trên nhiều file phụ thuộc.

Kết luận

Phương án C là lựa chọn tối ưu nhất vì sử dụng đúng công cụ cho đúng nhiệm vụ:
- Web Chat cho tài liệu API.
- Agentic Assistant cho refactor toàn dự án.
- Inline Assistant cho sửa lỗi nhanh.

Cách tiếp cận này giúp quản lý ngữ cảnh hiệu quả, giảm Context Switching và nâng cao năng suất phát triển phần mềm.
