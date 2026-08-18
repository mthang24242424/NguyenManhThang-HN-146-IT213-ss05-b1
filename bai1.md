# BÀI 1: Phân tích & Lựa chọn - Thiết kế mô tả Tool (Metadata Description) tối ưu

---

## Phương án lựa chọn: **Phương án B**

---

## Phân tích phương án chọn

### Tại sao Phương án B là tối ưu?

Trong cơ chế **Function Calling** của Spring AI (và các LLM nói chung), mô hình không đọc code — nó **chỉ đọc phần mô tả (description)** của tool để quyết định:
1. Có nên gọi tool này không?
2. Gọi tool nào trong số các tool đang có?
3. Truyền tham số gì vào?

Phương án B đáp ứng đầy đủ các tiêu chí này vì:

#### 1. Mô tả rõ mục đích nghiệp vụ, không mơ hồ

- `getRoomAvailability`: nêu rõ đây là **kiểm tra tình trạng còn phòng trống**, phân biệt hoàn toàn với việc tính giá.
- `calculateTotalPrice`: nêu rõ đây là **tính tổng chi phí lưu trú**, không phải tra cứu.

→ LLM phân biệt được hai tool khác nhau về chức năng, tránh gọi nhầm.

#### 2. Định nghĩa tham số tường minh ngay trong description

Đối với `getRoomAvailability`, mô tả chỉ rõ:
- `checkInDate` — định dạng `yyyy-MM-dd`
- `checkOutDate` — định dạng `yyyy-MM-dd`
- `roomType` — ví dụ: Deluxe, Standard

→ LLM biết chính xác cần trích xuất thông tin gì từ câu nói của người dùng và truyền đúng format. Nếu thiếu thông tin, model sẽ hỏi lại thay vì tự bịa giá trị sai.

#### 3. Thiết lập điều kiện tiên quyết (precondition) cho tool

`calculateTotalPrice` có ghi rõ: *"chỉ được gọi sau khi đã xác định được roomType và numberOfDays (phải lớn hơn 0)"*.

→ Điều này định hướng LLM về **thứ tự gọi tool** — phải chạy `getRoomAvailability` trước để xác nhận loại phòng, rồi mới gọi `calculateTotalPrice`. Đây là kỹ thuật quan trọng trong thiết kế **multi-step tool chaining**.

#### 4. Mô tả output có ý nghĩa

`getRoomAvailability` cho biết trả về "trạng thái và đơn giá mỗi đêm" → LLM hiểu output của tool này có thể làm input cho bước tiếp theo, hỗ trợ reasoning chuỗi.

---

## Phân tích các phương án loại trừ

### Phương án A — Mô tả tối giản: **RỦI RO CAO**

```java
@Description("Check phòng trống khách sạn")
@Tool(description = "Tính toán giá tiền phòng")
```

**Nhược điểm và rủi ro cụ thể:**

| Vấn đề | Hậu quả |
|--------|---------|
| Không liệt kê tham số bắt buộc | LLM không biết cần truyền `checkInDate`, `checkOutDate`, `roomType` → có thể bỏ qua hoặc truyền sai tên/format |
| Không có ràng buộc format dữ liệu | Người dùng nói "ngày mai" → LLM có thể truyền `"tomorrow"` thay vì `"2026-08-19"`, gây lỗi runtime |
| Mô tả quá ngắn, dễ nhầm lẫn | "Check phòng trống" và "Tính giá tiền phòng" nghe có vẻ liên quan, LLM đôi khi gộp chung hoặc gọi sai tool trong ngữ cảnh phức tạp |
| Không có điều kiện gọi tool | LLM có thể gọi `calculateTotalPrice` trước khi biết `roomType`, dẫn đến tính toán sai hoặc lỗi null |

**Kết luận:** Phương án A chấp nhận được cho prototype nhanh, nhưng không đủ độ tin cậy cho môi trường production có nhiều tool.

---

### Phương án C — Mô tả kỹ thuật nội bộ: **PHẢN TÁC DỤNG**

```java
@Description("Thực thi phương thức getRoomAvailability từ class BookingService, kết nối tới bảng room_status trong MySQL DB qua JPA...")
@Tool(description = "Gọi hàm calculateTotalPrice nhận vào String roomType và int numberOfDays, trả về kiểu double...")
```

**Nhược điểm và rủi ro cụ thể:**

| Vấn đề | Hậu quả |
|--------|---------|
| Mô tả chi tiết triển khai nội bộ (MySQL, JPA, class name) | LLM không cần và không hiểu các khái niệm này theo nghĩa nghiệp vụ — đây là thông tin nhiễu (noise) làm giảm độ chính xác khi reasoning |
| Không nêu *khi nào* nên gọi tool | LLM không có cơ sở để quyết định tool này dùng cho tình huống nào của người dùng |
| Mô tả `calculateTotalPrice` chỉ nói về kiểu dữ liệu (`String`, `int`, `double`) | LLM đã biết kiểu dữ liệu qua schema, mô tả lặp lại điều này là vô nghĩa và chiếm chỗ của thông tin hữu ích hơn |
| Lộ chi tiết kiến trúc hệ thống | Về mặt bảo mật, việc expose tên bảng DB, class nội bộ trong description là rủi ro nếu response của tool bị log hoặc trả về client |
| Không có ví dụ giá trị tham số | LLM không biết `roomType` nhận giá trị gì hợp lệ (Deluxe? Suite? Standard?) |

**Kết luận:** Phương án C là sai hướng hoàn toàn. Mô tả tool phục vụ LLM, không phải developer. Kỹ thuật triển khai nội bộ không có giá trị gì với model AI trong việc đưa ra quyết định gọi tool.

---

## Tổng kết so sánh

| Tiêu chí | Phương án A | Phương án B | Phương án C |
|----------|:-----------:|:-----------:|:-----------:|
| Mục đích nghiệp vụ rõ ràng | ⚠️ Mờ | ✅ Rõ | ❌ Thiếu |
| Liệt kê & định dạng tham số | ❌ Không | ✅ Có | ⚠️ Chỉ kiểu dữ liệu |
| Điều kiện tiên quyết (precondition) | ❌ Không | ✅ Có | ❌ Không |
| Tránh thông tin nhiễu | ✅ | ✅ | ❌ Nhiều noise |
| An toàn / bảo mật | ✅ | ✅ | ⚠️ Lộ chi tiết hệ thống |
| Hỗ trợ multi-step reasoning | ❌ | ✅ | ❌ |

→ **Phương án B** là lựa chọn duy nhất đáp ứng đầy đủ yêu cầu của một hệ thống AI Booking Agent hoạt động đáng tin cậy trong thực tế.
