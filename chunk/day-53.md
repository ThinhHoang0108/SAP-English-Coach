# Day 53 — System design and your own questions

**Chủ đề:** Trả lời câu hỏi thiết kế hệ thống và đặt câu hỏi cho người phỏng vấn.

## Hội thoại

**David:** How would you design a request app for five thousand users?  
_Em thiết kế app gửi yêu cầu cho năm nghìn người dùng thế nào?_

**Minh:** Before I start, can I ask a few questions? What's the most common use case?  
_Trước khi bắt đầu, em hỏi vài câu được không? Tình huống dùng phổ biến nhất là gì?_

**David:** People check the status on their phones.  
_Mọi người xem trạng thái trên điện thoại._

**Minh:** OK. Then I'd keep the list light and load details later. The main building blocks are a business object, a service and the app.  
_OK. Vậy em làm danh sách nhẹ, chi tiết tải sau. Các khối chính là business object, service và app._

**David:** What's the weak spot in your design?  
_Điểm yếu trong thiết kế của em là gì?_

**Minh:** The mail system. It's a single point of failure, so I'd send mails in the background.  
_Hệ thống mail. Nó hỏng là kẹt cả luồng, nên em gửi mail chạy nền._

**David:** Good answer. Now it's your turn. What would you like to know about us?  
_Trả lời tốt. Giờ tới lượt em. Em muốn biết gì về bên anh?_

## Từ và cụm từ

### use case `/ˈjuːs keɪs/` · _noun phrase_

tình huống sử dụng

> The most common **use case** is a quick status check.

"Use" là danh từ nên đọc /juːs/, âm cuối /s/.

### building block `/ˈbɪl.dɪŋ blɑːk/` · _noun phrase_

khối thành phần cơ bản

> Trust is a **building block** of every good team.

Thường dùng số nhiều: the main building blocks.

### weak spot `/ˈwiːk spɑːt/` · _noun phrase_

điểm yếu

> My **weak spot** is small talk, so I practise it every week.

Đừng nhầm "weak" /wiːk/ với "wick" /wɪk/.

### single point of failure `/ˌsɪŋ.ɡəl ˌpɔɪnt əv ˈfeɪl.jɚ/` · _noun phrase_

một chỗ hỏng làm dừng cả hệ thống

> If only one person knows the job, that person is a **single point of failure**.

Số nhiều: single points of failure.

### in the background `/ɪn ðə ˈbæk.ɡraʊnd/` · _phrase_

chạy nền, ở phía sau

> The export runs **in the background**, so you can keep working.

Ngoài công việc: I can hear music in the background.

## Mẫu câu

### Before I start, can I ask a few questions?

Trước khi bắt đầu, tôi hỏi vài câu được không?

> That's a big topic. **Before I start, can I ask a few questions**?

### What does a typical day look like?

Một ngày làm việc thường ra sao?

> **What does a typical day look like** for a developer in your team?

### What are the next steps?

Các bước tiếp theo là gì?

> Thank you for your time today. **What are the next steps**?

## Câu hỏi phỏng vấn

**Do you have any questions for us?**

Yes, I have three. What does a typical day look like for this role? How does the team review code and share knowledge? And what would you expect from me in the first three months? I ask the last one because I want to know where I can help first. Thank you, that's very clear. One more thing: what are the next steps after this interview?
