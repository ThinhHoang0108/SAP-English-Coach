# Day 17 — Describing system integration & data flow

**Chủ đề:** Giải thích kiến trúc tích hợp hệ thống và luồng dữ liệu — câu hỏi kỹ thuật thường gặp trong vòng technical interview với senior consultant hoặc solution architect.

## Từ và cụm từ

### interface `/ˈɪn.tə.feɪs/` · _noun / verb_

Điểm kết nối giữa hai hệ thống hoặc thành phần trao đổi dữ liệu với nhau.

> The custom ABAP program **interfaces** with the third-party logistics system via a REST API — it sends a JSON payload containing the delivery confirmation and receives an acknowledgment in return.

Dùng được cả noun lẫn verb — "the interface between X and Y" hoặc "system A interfaces with system B."

### payload `/ˈpeɪ.ləʊd/` · _noun_

Dữ liệu thực sự được truyền đi trong một request hoặc message — phần nội dung chính.

> The **payload** sent to the external API included the purchase order number, vendor ID, and line item details — all serialized as a JSON object from the ABAP internal table.

Từ này xuất hiện thường xuyên khi giải thích REST API, RFC, IDoc integration — cần nắm vững.

### trigger `/ˈtrɪɡ.ər/` · _verb / noun_

Kích hoạt một hành động hoặc quy trình xử lý tiếp theo.

> The posting of a goods receipt in SAP **triggers** a BAdI implementation that validates the batch classification before allowing the stock update to proceed.

Collocations: trigger an event / trigger a process / triggered by / the trigger for this was

### downstream `/ˌdaʊnˈstriːm/` · _adjective / adverb_

Các hệ thống hoặc quy trình nằm sau trong luồng xử lý — nhận dữ liệu từ hệ thống hiện tại.

> Any data quality issue in the source SAP system cascades into the **downstream** analytics platform — which is why we added a validation layer at the integration point rather than relying on the receiving system to catch errors.

Cặp từ: upstream (nguồn đầu vào) ↔ downstream (đầu ra / hệ thống nhận).

### orchestrate `/ˈɔː.kɪ.streɪt/` · _verb_

Điều phối nhiều thành phần hoặc hệ thống khác nhau hoạt động nhịp nhàng với nhau.

> The middleware layer **orchestrates** the data flow between SAP S/4HANA, the external WMS, and the reporting database — ensuring each system receives the right data at the right time.

Từ này thể hiện tư duy kiến trúc hệ thống — dùng khi giải thích integration design với interviewer senior.

## Mẫu câu

### The data flows from X to Y via...

Cấu trúc chuẩn để mô tả luồng dữ liệu — rõ ràng, dễ follow.

> **The data flows from** the SAP S/4HANA system to the external fulfillment platform via a REST API call that is triggered by the outbound delivery creation event.

### On the sending side... / On the receiving side...

Phân tách rõ hai chiều của integration — tránh giải thích lộn xộn.

> **On the sending side**, the ABAP program serializes the internal table into a JSON payload. On the receiving side, the external system parses the message and returns a status code.

### The integration point is...

Xác định chính xác điểm kết nối — thể hiện bạn hiểu architecture, không chỉ hiểu code.

> **The integration point is** the goods receipt posting event in MM — that's where we intercept the process and push the data to the downstream quality system.

### If that call fails, the fallback is...

Thể hiện error handling awareness — interviewer senior luôn hỏi về failure scenarios.

> **If that call fails**, the fallback is a retry mechanism with exponential backoff — after three failed attempts, the message is written to a custom error log table for manual reprocessing.

### The key design decision here was...

Mở đầu giải thích lý do kiến trúc — kết hợp tốt với từ vựng Day 7 (trade-off, justify).

> **The key design decision here was** whether to use synchronous RFC or asynchronous IDoc for the message transfer — we went with IDoc because reliability mattered more than real-time response in this scenario.
