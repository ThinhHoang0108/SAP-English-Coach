# Day 34 — Debugging a dump

**Chủ đề:** Kể lại cách tìm nguyên nhân một short dump.

## Hội thoại

**Sarah:** Minh, the invoice job crashed last night. Can you look into it?  
_Minh, job hóa đơn đêm qua bị lỗi dừng. Anh xem giúp nhé?_

**Minh:** Sure. Let me pull up the short dump in ST22.  
_Vâng. Để tôi mở short dump trong ST22._

**Sarah:** What does it say?  
_Nó báo gì?_

**Minh:** It's a division by zero. One item has an empty quantity.  
_Lỗi chia cho 0. Có một item bị trống số lượng._

**Sarah:** Strange. It worked fine last week.  
_Lạ thật. Tuần trước vẫn chạy tốt._

**Minh:** I'll set a breakpoint and step through the code with the same data.  
_Tôi sẽ đặt breakpoint rồi chạy từng bước với cùng dữ liệu._

**Sarah:** Could it happen again tonight?  
_Tối nay có thể bị lại không?_

**Minh:** Not if we rule out bad data first. I'll add a check, and I'll get back to you by noon.  
_Không, nếu mình loại dữ liệu lỗi trước. Tôi thêm một bước kiểm tra và báo lại chị trước trưa._

## Từ và cụm từ

### short dump `/ʃɔːrt dʌmp/` · _noun_

lỗi runtime làm chương trình dừng

> The report ended with a **short dump** after two minutes.

Xem ở transaction ST22. Có thể nói gọn là "a dump".

### look into `/lʊk ˈɪn.tuː/` · _phrasal verb_

xem xét, điều tra

> I'll **look into** the error and call you back.

Khác "look for" (tìm) và "look at" (nhìn).

### step through `/step θruː/` · _phrasal verb_

chạy từng bước (debug)

> I **stepped through** the loop and found an empty field.

Đi với code, loop, program. "Step into" là đi vào bên trong method.

### rule out `/ruːl aʊt/` · _phrasal verb_

loại trừ khả năng

> We **ruled out** an authorization problem.

Dùng khi kể cách phân tích lỗi: loại dần từng khả năng.

### pull up `/pʊl ʌp/` · _phrasal verb_

mở ra để xem

> Can you **pull up** the log on your screen?

Dùng cho file, log, màn hình: pull up a document.

## Mẫu câu

### It worked fine last week.

Tuần trước vẫn chạy tốt.

> That's strange. The same variant **worked fine last week**.

### I'll get back to you by...

Tôi sẽ trả lời bạn trước...

> I need to check the data first. **I'll get back to you by** noon.

### Could it happen again?

Có thể xảy ra lại không?

> We fixed the data by hand. **Could it happen again**?

## Câu hỏi phỏng vấn

**A job crashed last night. How do you look into it?**

I pull up the short dump in ST22 first. It shows the error type, the line and the values of the variables. Then I run the program with the same data, set a breakpoint and step through the code. I rule out bad data and missing authorizations. When I know the cause, I fix it and add a test.
