# BÀI 4: Tối ưu Prompt – Bóc tách dữ liệu khiếu nại khách hàng chống ảo tưởng

## Prompt đã thiết kế

Để bóc tách dữ liệu thành Java `Record`, sử dụng `BeanOutputConverter<ComplaintExtraction>` để tự động sinh `formatInstructions` theo cấu trúc của đối tượng đích.

### Java Record

```java id="2apj2f"
public record ComplaintExtraction(
    String orderCode,
    String issueType,
    int delayHours,
    String customerDemand,
    boolean requiresUrgentEscalation
) {}
```

### Prompt hoàn chỉnh

```text id="qn2w42"
Bạn là hệ thống AI chuyên bóc tách và chuẩn hóa dữ liệu khiếu nại khách hàng cho CRM.

NHIỆM VỤ:
Đọc nội dung khiếu nại được cung cấp và trích xuất thông tin chính xác vào đúng schema đầu ra.

====================
[COMPLAINT TEXT]
{complaintText}
====================

QUY TẮC TRÍCH XUẤT BẮT BUỘC:

1. orderCode:
   - Chỉ trích xuất mã đơn hàng xuất hiện trực tiếp trong nội dung.
   - Giữ nguyên giá trị mã đơn hàng.
   - Không tự tạo hoặc đoán mã đơn hàng nếu nội dung không cung cấp.

2. issueType:
   - Chỉ được chọn đúng MỘT trong các giá trị sau:
     LATE_DELIVERY
     DAMAGED_GOODS
     WRONG_ITEM
     REFUND_REQUEST
     OTHER
   - Chuẩn hóa theo nguyên nhân khiếu nại chính.
   - Nếu khiếu nại chính là giao hàng chậm, quá hạn hoặc trễ hẹn,
     phải sử dụng LATE_DELIVERY.
   - Nếu nội dung không phù hợp với bất kỳ loại nào ở trên,
     sử dụng OTHER.
   - Không được tự tạo giá trị issueType khác ngoài danh sách cho phép.

3. delayHours:
   - Trả về số nguyên biểu thị tổng số GIỜ bị trễ.
   - Nếu nội dung ghi rõ số ngày bị trễ, chuyển đổi:
     1 ngày = 24 giờ.
   - Ví dụ:
     "trễ 1 ngày" = 24
     "trễ 2 ngày" = 48
     "trễ 4 ngày" = 96
   - Nếu có cả thời gian cam kết và thời gian thực tế, chỉ tính thời gian
     bị trễ vượt quá cam kết khi dữ liệu đủ rõ ràng.
   - Ưu tiên giá trị trễ được khách hàng nêu trực tiếp.
   - Không suy đoán thời gian nếu không đủ căn cứ.

4. customerDemand:
   - Trích xuất yêu cầu hoặc mong muốn rõ ràng của khách hàng.
   - Giữ nguyên ý nghĩa yêu cầu, nhưng có thể chuẩn hóa thành câu ngắn gọn.
   - Không tự bổ sung yêu cầu không xuất hiện trong nội dung.

5. requiresUrgentEscalation:
   - Trả về true nếu có ÍT NHẤT MỘT trong các điều kiện:
     + Khách hàng yêu cầu hoàn tiền.
     + Khách hàng thể hiện thái độ rất bức xúc.
     + Khách hàng yêu cầu xử lý hoặc kiểm tra ngay lập tức.
   - Ngược lại trả về false.
   - Không tự suy đoán mức độ khẩn cấp ngoài các dấu hiệu trong nội dung.

QUY TẮC CHỐNG ẢO TƯỞNG:
- Chỉ sử dụng thông tin có trong COMPLAINT TEXT.
- Không tự bịa thêm mã đơn hàng, thời gian, nguyên nhân, chính sách
  hoặc yêu cầu của khách hàng.
- Không suy diễn một giá trị nếu không có căn cứ rõ ràng trong nội dung.
- Nếu một trường không thể xác định chắc chắn, sử dụng giá trị phù hợp
  theo schema hoặc quy tắc fallback được cung cấp.
- Không giải thích, không thêm nhận xét ngoài dữ liệu theo schema.

Đầu ra PHẢI tuân thủ chính xác format instructions dưới đây:

{formatInstructions}
```

---

# Cách sử dụng với `BeanOutputConverter`

Ví dụ triển khai trong Spring AI:

```java id="aomd1c"
@Service
public class ComplaintExtractionService {

    private final ChatModel chatModel;

    public ComplaintExtractionService(ChatModel chatModel) {
        this.chatModel = chatModel;
    }

    public ComplaintExtraction extract(String complaintText) {

        BeanOutputConverter<ComplaintExtraction> converter =
                new BeanOutputConverter<>(ComplaintExtraction.class);

        String promptText = """
                Bạn là hệ thống AI chuyên bóc tách và chuẩn hóa dữ liệu
                khiếu nại khách hàng cho CRM.

                NHIỆM VỤ:
                Đọc nội dung khiếu nại và trích xuất thông tin chính xác
                theo schema yêu cầu.

                ====================
                [COMPLAINT TEXT]
                {complaintText}
                ====================

                QUY TẮC TRÍCH XUẤT BẮT BUỘC:

                1. orderCode:
                   - Chỉ lấy mã đơn hàng xuất hiện trực tiếp trong nội dung.
                   - Không tự tạo hoặc đoán mã đơn hàng.

                2. issueType:
                   - Chỉ được chọn một trong các giá trị:
                     LATE_DELIVERY, DAMAGED_GOODS, WRONG_ITEM,
                     REFUND_REQUEST, OTHER.
                   - Nếu vấn đề chính là giao hàng chậm hoặc trễ hẹn,
                     chọn LATE_DELIVERY.
                   - Không tạo giá trị khác ngoài danh sách trên.

                3. delayHours:
                   - Trả về tổng số giờ bị trễ dưới dạng số nguyên.
                   - 1 ngày = 24 giờ.
                   - "Trễ 4 ngày" = 96 giờ.
                   - Ưu tiên thời gian trễ được nêu trực tiếp.
                   - Không tự suy đoán khi không đủ dữ liệu.

                4. customerDemand:
                   - Trích xuất đúng yêu cầu của khách hàng.
                   - Không tự thêm yêu cầu hoặc chính sách.

                5. requiresUrgentEscalation:
                   - true nếu khách hàng yêu cầu hoàn tiền,
                     rất bức xúc hoặc yêu cầu xử lý ngay.
                   - false trong các trường hợp còn lại.

                QUY TẮC CHỐNG ẢO TƯỞNG:
                - Chỉ dùng thông tin trong COMPLAINT TEXT.
                - Không tự bịa thêm dữ liệu.
                - Không thêm lời giải thích ngoài JSON.

                {formatInstructions}
                """;

        PromptTemplate promptTemplate =
                new PromptTemplate(promptText);

        Prompt prompt = promptTemplate.create(Map.of(
                "complaintText", complaintText,
                "formatInstructions", converter.getFormat()
        ));

        String content = chatModel.call(prompt)
                .getResult()
                .getOutput()
                .getText();

        return converter.convert(content);
    }
}
```

> `BeanOutputConverter` có nhiệm vụ cung cấp `formatInstructions` và chuyển kết quả đầu ra của AI thành đối tượng `ComplaintExtraction`.

---

# Cấu trúc JSON Schema / Format Instructions giả định

Về mặt logic, `BeanOutputConverter` sẽ yêu cầu AI trả về dữ liệu có cấu trúc tương ứng với Java Record:

```json id="7bzc9t"
{
  "orderCode": "string",
  "issueType": "LATE_DELIVERY | DAMAGED_GOODS | WRONG_ITEM | REFUND_REQUEST | OTHER",
  "delayHours": 0,
  "customerDemand": "string",
  "requiresUrgentEscalation": false
}
```

Ý nghĩa các trường:

| Trường                     | Kiểu dữ liệu | Quy tắc                               |
| -------------------------- | ------------ | ------------------------------------- |
| `orderCode`                | String       | Mã đơn hàng xuất hiện trong khiếu nại |
| `issueType`                | String       | Chỉ thuộc 1 trong 5 giá trị enum      |
| `delayHours`               | int          | Tổng số giờ bị trễ                    |
| `customerDemand`           | String       | Yêu cầu rõ ràng của khách hàng        |
| `requiresUrgentEscalation` | boolean      | `true` nếu cần xử lý khẩn             |

Ví dụ `formatInstructions` do `BeanOutputConverter` sinh ra về mặt khái niệm có thể yêu cầu:

```text id="m33zfr"
Trả về một JSON object hợp lệ.
Không bọc JSON trong Markdown code block.
Không thêm bất kỳ lời giải thích nào.

Các trường bắt buộc:
- orderCode: string
- issueType: string
- delayHours: integer
- customerDemand: string
- requiresUrgentEscalation: boolean
```

---

# Phân tích các bẫy dữ liệu

## 1. Bẫy tính toán thời gian trễ

Trong khiếu nại có hai mốc thông tin:

```text id="ryeqrk"
"nhân viên cam kết giao trong vòng 24 giờ"
```

và:

```text id="bdbqk2"
"Trễ hẹn tới tận 4 ngày rồi!"
```

Nếu AI chỉ trích xuất nguyên văn mà không được hướng dẫn tính toán, có thể trả về sai:

```json id="8htv3q"
{
  "delayHours": 4
}
```

Điều này sai vì trường `delayHours` yêu cầu đơn vị là **giờ**.

Prompt cần quy định rõ:

```text id="twj5um"
1 ngày = 24 giờ
4 ngày = 4 × 24 = 96 giờ
```

Do đó:

```json id="i2p1i9"
"delayHours": 96
```

### Lưu ý chống ảo tưởng

Prompt cũng quy định:

> **Ưu tiên thời gian trễ được khách hàng nêu trực tiếp.**

Điều này giúp tránh việc LLM tự tính toán từ các mốc thời gian mơ hồ.

Ví dụ, nếu khách hàng chỉ nói:

```text id="gksyfx"
"Tôi đặt từ thứ Hai đến thứ Sáu vẫn chưa nhận được."
```

thì việc tính chính xác số giờ phụ thuộc vào ngày, giờ đặt hàng và thời điểm hiện tại. Nếu không có thông tin đầy đủ, AI không nên tự bịa một con số chính xác.

Trong case study này, cụm:

> **“Trễ hẹn tới tận 4 ngày rồi”**

đã cung cấp trực tiếp giá trị cần chuẩn hóa.

---

# 2. Bẫy phân loại `issueType`

Khách hàng có yêu cầu:

```text id="5clzcw"
"nếu do lỗi vận chuyển thì hoàn tiền lại cho tôi"
```

Một mô hình có thể nhầm vấn đề chính thành:

```text id="j4zjj0"
REFUND_REQUEST
```

Tuy nhiên, yêu cầu hoàn tiền chỉ là **hành động khách hàng mong muốn**, không phải nguyên nhân khiếu nại chính.

Nguyên nhân chính trong đoạn văn là:

```text id="dk6ygh"
"Giao chậm"
"Trễ hẹn tới tận 4 ngày"
```

Vì vậy:

```text id="uyt9rf"
issueType = LATE_DELIVERY
```

Trong khi:

```text id="b1e94t"
customerDemand = Yêu cầu kiểm tra ngay và hoàn tiền nếu lỗi do vận chuyển.
```

Việc tách biệt **Issue** và **Demand** là rất quan trọng.

```text id="rlzjjv"
Nguyên nhân khiếu nại
        ↓
LATE_DELIVERY

Yêu cầu khách hàng
        ↓
Kiểm tra ngay + hoàn tiền nếu lỗi vận chuyển
```

---

# 3. Bẫy đánh giá độ khẩn cấp

Theo yêu cầu đề bài:

```text id="t8esoz"
true nếu:
- Yêu cầu hoàn tiền.
HOẶC
- Thái độ rất bức xúc.

false nếu:
- Không có các dấu hiệu trên.
```

Trong nội dung khiếu nại có nhiều dấu hiệu:

```text id="m4y06w"
"Giao chậm quá"
"Trễ hẹn tới tận 4 ngày rồi!"
"Tôi yêu cầu kiểm tra ngay"
"hoàn tiền lại cho tôi"
```

Do đó:

```json id="k4l2jq"
"requiresUrgentEscalation": true
```

Ngay cả khi chỉ xét điều kiện rõ ràng nhất, khách hàng đã yêu cầu hoàn tiền nên kết quả vẫn phải là `true`.

---

# Kết quả JSON AI sinh ra khớp với yêu cầu

```json id="9hz3x7"
{
  "orderCode": "#APP-9981",
  "issueType": "LATE_DELIVERY",
  "delayHours": 96,
  "customerDemand": "Yêu cầu kiểm tra ngay tình trạng giao hàng và hoàn tiền nếu lỗi do vận chuyển.",
  "requiresUrgentEscalation": true
}
```

---

# Kết quả sau khi `BeanOutputConverter` chuyển đổi

JSON trên sẽ được chuyển thành:

```java id="ocd00e"
ComplaintExtraction result = new ComplaintExtraction(
        "#APP-9981",
        "LATE_DELIVERY",
        96,
        "Yêu cầu kiểm tra ngay tình trạng giao hàng và hoàn tiền nếu lỗi do vận chuyển.",
        true
);
```

Có thể sử dụng kết quả này trong hệ thống CRM:

```text id="9g9mnn"
Chat tự do của khách hàng
        ↓
Prompt + BeanOutputConverter
        ↓
Structured JSON
        ↓
ComplaintExtraction Record
        ↓
CRM Database / Ticket Workflow
```

# Kết luận

Prompt đã được thiết kế theo hướng **Structured Prompt + Grounding + Anti-Hallucination**:

```text id="xx82td"
Role
↓
Complaint Input
↓
Extraction Rules
↓
Normalization Rules
↓
Calculation Rules
↓
Fixed Enum Constraints
↓
Urgency Rules
↓
Anti-Hallucination Constraints
↓
BeanOutputConverter Format Instructions
↓
Valid JSON
```

Điểm quan trọng nhất là AI không chỉ được yêu cầu “trích xuất thông tin”, mà còn được hướng dẫn rõ cách **chuẩn hóa**, **tính toán**, **phân loại** và đặc biệt là **không tự bịa dữ liệu khi không có căn cứ**.

Với dữ liệu của đề bài, kết quả chính xác là:

```text id="2ph7ut"
orderCode                  = #APP-9981
issueType                  = LATE_DELIVERY
delayHours                 = 96
requiresUrgentEscalation  = true
```
