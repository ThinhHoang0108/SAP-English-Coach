# Day 7 — Explaining technical decisions & trade-offs

**Chủ đề:** Giải thích lý do chọn giải pháp kỹ thuật — câu hỏi "why did you choose X over Y?"

## Từ và cụm từ

### trade-off `/ˈtreɪd.ɒf/` · _noun_

Sự đánh đổi — được cái này, mất cái kia.

> There was a **trade-off** between using a CDS view with built-in aggregation versus handling the logic in the RAP behavior implementation — the CDS approach was faster but less flexible for future changes.

High-value word — interviewer rất thích nghe ứng viên nhận ra trade-off, không chỉ "đúng/sai".

### leverage `/ˈlev.ər.ɪdʒ/` · _verb_

Khai thác / tận dụng (một công nghệ, công cụ có sẵn).

> Instead of writing custom validation logic, I decided to **leverage** the existing BAPI's built-in checks to avoid duplicating business logic.

Nghe "executive" hơn "use" — nhưng đừng overuse, 1-2 lần/câu trả lời là đủ.

### scalable `/ˈskeɪ.lə.bəl/` · _adjective_

Có khả năng mở rộng khi dữ liệu/yêu cầu tăng lên.

> We chose to model the data with a CDS view hierarchy because it's more **scalable** — adding new fields later doesn't require touching the consumption layer.

Đối lập với hard-coded hoặc rigid.

### maintainable `/meɪnˈteɪ.nə.bəl/` · _adjective_

Dễ bảo trì, dễ sửa đổi sau này bởi người khác.

> I split the logic into smaller methods following Clean ABAP principles to keep the code more **maintainable** for the next developer.

Pairs well with readable — "more readable and maintainable".

### justify `/ˈdʒʌs.tɪ.faɪ/` · _verb_

Đưa ra lý do hợp lý để bảo vệ một quyết định.

> I can **justify** that choice because the performance gain outweighed the slight increase in complexity.

Dùng khi interviewer hỏi "why did you do it this way?"

## Mẫu câu

### There were a couple of options on the table.

Mở đầu khi giải thích bạn đã cân nhắc nhiều hướng giải quyết.

> **There were a couple of options on the table** — either extend the standard CDS view or create a custom one from scratch.

### I went with X because...

Đơn giản, tự nhiên hơn "I chose/selected" — dùng khi giải thích quyết định.

> In the end, **I went with** a RAP-managed implementation because it gave us standard CRUD operations out of the box.

### The trade-off was between X and Y.

Thể hiện tư duy cân nhắc — rất ấn tượng với interviewer senior.

> **The trade-off was between** development speed and long-term flexibility, so we prioritized flexibility since the requirements were likely to change.

### Looking back, I'd probably do it differently.

Thể hiện khả năng tự đánh giá — interviewer thích sự khiêm tốn có chừng mực.

> **Looking back, I'd probably do it differently** — I'd use a CDS table function instead of a custom ABAP class for that calculation.

### That decision paid off because...

Kết luận tích cực — chứng minh quyết định đúng đắn bằng kết quả thực tế.

> **That decision paid off because** when the client added 10 new fields later, we only had to update one CDS view.
