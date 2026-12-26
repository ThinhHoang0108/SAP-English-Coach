# Day 29 — Clarifying a requirement

**Chủ đề:** Hỏi lại cho rõ yêu cầu trước khi viết code.

## Hội thoại

**Sarah:** We need a report that shows open orders for each customer.  
_Bên em cần báo cáo đơn hàng còn mở theo từng khách._

**Minh:** Okay. Just to clarify, what counts as an open order?  
_Được. Hỏi lại cho rõ, thế nào là đơn hàng còn mở?_

**Sarah:** Good point. Any order that isn't fully delivered.  
_Hỏi hay đấy. Là đơn chưa giao đủ._

**Minh:** So partial deliveries should be included. Is that correct?  
_Vậy đơn giao một phần cũng tính. Đúng không?_

**Sarah:** Exactly. And the plant should be a mandatory field on the selection screen.  
_Đúng rồi. Và plant là field bắt buộc trên màn hình chọn._

**Minh:** Got it. Are there any edge cases, like cancelled items?  
_Rõ. Có trường hợp đặc biệt nào không, ví dụ item bị hủy?_

**Sarah:** Leave out cancelled items. The rest is up to you.  
_Bỏ item bị hủy ra. Phần còn lại tùy anh._

**Minh:** Great. Let me sum up what we agreed and send you an email.  
_Tốt. Để tôi tóm tắt những gì đã thống nhất rồi gửi email._

## Từ và cụm từ

### mandatory field `/ˈmæn.də.tɔːr.i fiːld/` · _noun phrase_

field bắt buộc nhập

> Company code is a **mandatory field** on this screen.

Trái nghĩa: optional field. "Required field" cùng nghĩa.

### edge case `/edʒ keɪs/` · _noun_

trường hợp hiếm, ở biên

> What about **edge cases**, such as orders with no items?

Hỏi về edge case cho thấy bạn nghĩ kỹ trước khi code.

### leave out `/liːv aʊt/` · _phrasal verb_

bỏ ra, không đưa vào

> Please **leave out** the cancelled items in the total.

Khác "leave" (rời đi). Trái nghĩa: include.

### count as `/kaʊnt æz/` · _phrasal verb_

được tính là

> Does a returned item **count as** a sale?

Câu hỏi hay để chốt định nghĩa: "What counts as...?"

### sum up `/sʌm ʌp/` · _phrasal verb_

tóm tắt lại

> Let me **sum up** the main points before we finish.

Dùng cuối cuộc họp. Danh từ là "summary".

## Mẫu câu

### Just to clarify,...

Hỏi lại cho rõ,...

> **Just to clarify**, do you want one line per order or per item?

### Is that correct?

Như vậy đúng không?

> So the user can't change the date. **Is that correct**?

### It's up to you.

Tùy bạn quyết định.

> We can use a list or a table. **It's up to you**.

## Câu hỏi phỏng vấn

**What do you do when a requirement is not clear?**

I ask before I write any code. I start with, "Just to clarify," and then ask one specific question, for example what counts as an open order. I also ask about edge cases and mandatory fields. At the end I sum up what we agreed in an email, so there's no confusion later.
