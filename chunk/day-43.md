# Day 43 — Draft and validation

**Chủ đề:** Giải thích bản nháp và cách hệ thống báo lỗi dữ liệu cho người dùng.

## Hội thoại

**Sarah:** What if a user closes the browser halfway through?  
_Nếu người dùng đóng trình duyệt giữa chừng thì sao?_

**Minh:** Nothing gets lost. The app saves a draft, so they can pick up where they left off.  
_Không mất gì. App lưu bản nháp nên họ làm tiếp từ chỗ đang dở._

**Sarah:** And if a mandatory field is empty?  
_Còn nếu bỏ trống field bắt buộc?_

**Minh:** They'll get an error message when they save, and the field is highlighted.  
_Khi lưu họ sẽ nhận thông báo lỗi, và field đó được đánh dấu._

**Sarah:** Can they still keep the draft?  
_Họ vẫn giữ bản nháp được chứ?_

**Minh:** Yes. The check only blocks the final save. Just to be clear, a draft isn't a real order yet.  
_Được. Kiểm tra chỉ chặn lần lưu cuối. Nói cho rõ, bản nháp chưa phải là đơn hàng thật._

## Từ và cụm từ

### halfway through `/ˌhæf.weɪ ˈθruː/` · _phrase_

đang giữa chừng

> I was **halfway through** the form when the connection dropped.

Theo sau là danh từ hoặc V-ing: halfway through writing the mail.

### save a draft `/ˌseɪv ə ˈdræft/` · _phrase_

lưu bản nháp

> You can **save a draft** and finish the request tomorrow.

"Draft" cũng dùng cho mail, tài liệu: a first draft.

### highlighted `/ˈhaɪ.laɪ.t̬ɪd/` · _adjective_

được tô nổi bật

> The wrong value is **highlighted**, so users can find it quickly.

Phát âm rõ âm cuối /ɪd/. Động từ: highlight a field.

### get lost `/ˌɡet ˈlɔːst/` · _phrase_

bị mất, bị lạc

> Don't worry, your changes won't **get lost**.

Nói về người là "lạc đường": We got lost in Berlin. Đừng quát "Get lost!", nghĩa là "Biến đi!".

### error message `/ˈer.ɚ ˌmes.ɪdʒ/` · _noun phrase_

thông báo lỗi

> A good **error message** tells the user what to do next.

Get, show, display an error message. Không nói "appear an error message".

## Mẫu câu

### Pick up where you left off.

Làm tiếp từ chỗ đang dở.

> Open the draft tomorrow and **pick up where you left off**.

### Just to be clear...

Nói cho rõ thì...

> **Just to be clear**, the order isn't created until you press Save.

### What if...?

Nếu ... thì sao?

> **What if** the user enters a date in the past?

## Câu hỏi phỏng vấn

**How do you check user input in a RAP application?**

I use validations in the behavior definition. A validation reads the data, checks it and returns a clear error message for the right field. With draft, the user can stop halfway through and nothing gets lost. The final save only works when all checks are fine. Because the validation belongs to the business object, it runs for the app and for other programs as well.
