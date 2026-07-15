# Bài 4: Xây Dựng Yêu Cầu Phi Chức Năng (NFR)

## 1. Mẫu Prompt Tối Ưu Cho Antigravity

Dưới đây là một Prompt chi tiết giúp định hướng AI tập trung sản sinh ra các tiêu chí Non-Functional Requirements theo góc nhìn thiết kế giải pháp cấu trúc (Architect/BA).

```text
Act as a Senior System Architect hoặc Technical BA. Bạn được giao nhiệm vụ viết đặc tả Yêu cầu Phi chức năng (Non-Functional Requirements - NFR) cho hệ thống Guai-api (Shop AI) trước thềm các sự kiện kích cầu có lượng lưu lượng truy cập (Traffic) tăng tải đột biến (Flash Sale).

Nhiệm vụ của bạn là sinh ra bảng tiêu chuẩn NFR dưới dạng Markdown, tập trung phân tích cực kỳ khắt khe và đưa ra các chỉ tiêu kỹ thuật (Metrics) để giải quyết 3 rào cản nền tảng:
1. Performance (Thời gian phản hồi): Yêu cầu trần tối đa độ trễ (Max Response Time) cho các API truy xuất và tìm kiếm Sản phẩm.
2. Database Efficiency: Ràng buộc tối ưu hóa CSDL MySQL để tránh sụp đổ (Bottle-neck). Buộc phải đề xuất cơ chế đánh chỉ mục (Indexing Strategy) hợp lý đối phó với tần suất Read Data lớn.
3. Security & Validation (Độ trễ và rào cản bảo mật Security JWT): Không chỉ thiết lập các tiêu chuẩn an toàn cho JWT (ví dụ thuật toán và thời hạn) mà còn phải ấn định độ trễ tiêu chuẩn trong quá trình cấp mã Authorization ngầm.

Sử dụng định dạng [Markdown Table] và trình bày rõ ràng với 4 cột chính:
[Mã NFR] | [Loại Yêu Cầu] | [Mô tả chi tiết & Chỉ tiêu đo lường] | [Chiến lược thực thi & Triển khai].
```

---

## 2. Kết Quả Đặc Tả NFR Do AI Sinh Ra Dựa Trên Prompt

```markdown
# Tài liệu Đặc tả Yêu cầu Phi chức năng (Non-Functional Requirements)

Hệ thống Guai-api phục vụ Core business cho môi trường thương mại điện tử (Shop AI) yêu cầu đáp ứng khắt khe các tiêu chí kỹ thuật dưới tình trạng High-Traffic:

| Mã NFR          | Loại Yêu Cầu                     | Mô tả chi tiết & Chỉ tiêu đo lường (Metrics)                                                                                                                                                                                                                                                                                       | Chiến lược thực thi & Triển khai (Implementation Strategy)                                                                                                                                                                                                                                                                                                                                       |
| --------------- | -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **NFR-PERF-01** | Performance (Response Latency)   | Các API thuộc luồng tra cứu thông tin (Search, Trưng bày Catalog Sản phẩm, Tìm filter) phải chịu được băng thông lớn. Thời gian phản hồi (Response Time) đo ở 95th Percentile (P95) ở mức tải bình thường: **Dưới 150ms**. Khi xảy ra Spike (cú sốc traffic/Flash Sale), độ trễ tuyệt đối không được vượt qua ranh giới **500ms**. | Nâng cấp hệ thống in-memory Cache thông qua Redis, bộ nhớ đệm (caching) chặn đầu cho danh sách hàng hóa tra phổ biến. Đồng thời, áp dụng kỹ thuật Rate-Limiting chặn các công cụ Crawl Data ngầm cướp lưu lượng của khách hàng thật. Cấu hình cơ chế Auto-Scaling cho các Pod container của service Products.                                                                                    |
| **NFR-DB-01**   | Database Efficiency (MySQL)      | Các câu lệnh truy xuất Data (SELECT queries) vào MySQL phải kết thúc quá trình chạy thực thi trung bình trong **< 50ms**, tối đa vòng quay không chậm quá mốc **150ms**. Không cho phép xảy ra truy xuất chết hay quét toàn bộ dữ liệu bảng (Full-Table Scan) cho các hành vi tìm kiếm.                                            | **Triển khai Indexing Strategy chuyên nghiệp:** 1) Sử dụng B-Tree Index cho các trường hay nối/tìm thẳng: `product_id`, `category_id`. 2) Thiết lập Composite Index (Chỉ mục phức hợp) để tăng viễn cảnh khách hàng tích chọn Filter Filter: ví dụ Index chung 2 field `[category_id, range_price]`. 3) Chia tách kiến trúc Master-Slave (Master cho luồng Write/Order, Slave cho Read Catalog). |
| **NFR-SEC-01**  | JWT Latency & Security Hardening | Trọng tải giải thuật của bước ký Token và giải mã ở tầng Interceptor/Filter không lấy đi quá **30ms** cho một chu trình khép kín. Các cơ chế bảo mật cho JWT cấm lưu thông tin nhạy cảm của KH.                                                                                                                                    | Sử dụng chuẩn thuật toán `HMAC-SHA256` hoặc dùng khoá công khai RSA (`RS256`). Yêu cầu rút ngắn thời gian sinh tồn (Expiration Time) của cục Access Token xuống tối thiểu (ví dụ: **chỉ có tác dụng truy cập khoảng 15 đến 30 phút**). Liên kết cùng Refresh Token (lưu với cơ chế Rotate trong Redis) nhằm giảm bớt tổn thất dữ liệu trong sự cố cướp mã (Token Hijacking).                     |
```
