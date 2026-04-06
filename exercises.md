# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Ở mức temperature 0.0, phản hồi cực kỳ nhất quán và mang tính dữ liệu cao (thường nói về Sơn Đoòng hoặc ẩm thực). Khi tăng dần lên 1.0, cách diễn đạt trở nên phong phú và có tính "người" hơn. Tuy nhiên ở mức 1.5, câu trả lời bắt đầu trở nên lan man và có dấu hiệu bị lỗi logic hoặc dùng từ ngữ không tự nhiên.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Tôi sẽ đặt ở mức thấp, khoảng 0.1 đến 0.2. Vì trong hỗ trợ khách hàng, tính chính xác và sự đồng nhất của thông tin là quan trọng nhất, tránh việc AI tự sáng tạo ra các chính sách hoặc thông tin không có thực.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> GPT-4o đắt hơn khoảng 16.6 lần (theo giá $0.010/1k token so với $0.0006/1k token). Với 10.5 triệu token mỗi ngày, dùng GPT-4o sẽ tốn khoảng $105/ngày, trong khi GPT-4o-mini chỉ tốn khoảng $6.3/ngày.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> GPT-4o xứng đáng khi cần giải quyết các bài toán logic phức tạp, viết code chuyên sâu hoặc phân tích dữ liệu đa bước cần độ chính xác cao. GPT-4o-mini tốt hơn cho các tác vụ đơn giản, lặp đi lặp lại như phân loại email, tóm tắt ý chính hoặc chatbot trả lời các câu hỏi thường gặp (FAQs).

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming quan trọng nhất trong các giao diện Chat trực tiếp với người dùng, giúp tạo cảm giác "AI đang trả lời ngay lập tức" và giảm sự khó chịu khi phải chờ cả đoạn văn dài. Non-streaming phù hợp hơn khi bạn cần kết quả đầy đủ để thực hiện một logic khác ở phía Server (ví dụ: lấy kết quả để lưu vào Database hoặc để gửi email tự động) mà không cần hiển thị cho người xem.

---

## Danh Sách Kiểm Tra Nộp Bài
- [x] Tất cả tests pass: `pytest tests/ -v`
- [x] `call_openai` đã triển khai và kiểm thử
- [x] `call_openai_mini` đã triển khai và kiểm thử
- [x] `compare_models` đã triển khai và kiểm thử
- [x] `streaming_chatbot` đã triển khai và kiểm thử
- [x] `retry_with_backoff` đã triển khai và kiểm thử
- [x] `batch_compare` đã triển khai và kiểm thử
- [x] `format_comparison_table` đã triển khai và kiểm thử
- [x] `exercises.md` đã điền đầy đủ
- [x] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
