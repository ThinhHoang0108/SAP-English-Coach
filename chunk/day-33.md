# Day 33 — Code review

**Chủ đề:** Góp ý và trả lời trong một buổi review code ABAP.

## Hội thoại

**Michael:** I've gone through your class. Overall, it looks good to me.  
_Tôi đã xem hết class của bạn. Nhìn chung là ổn._

**Linh:** Great. Is there anything I should tidy up?  
_Tốt quá. Có gì cần dọn lại không?_

**Michael:** A few things. This number here is hard-coded. Could you move it to a constant?  
_Vài chỗ. Số này đang bị gán cứng. Bạn đưa vào hằng số nhé?_

**Linh:** Sure, that makes sense.  
_Vâng, hợp lý._

**Michael:** There's also some dead code at the end. Nobody calls this method.  
_Cuối class còn code thừa. Không ai gọi method này._

**Linh:** You're right, I overlooked that. I'll remove it.  
_Đúng rồi, tôi bỏ sót. Tôi sẽ xóa._

**Michael:** One nitpick: the name "data1" isn't very meaningful.  
_Một góp ý nhỏ: tên "data1" không rõ nghĩa._

**Linh:** Fair point. I'll rename it and let you know when it's done.  
_Đúng. Tôi đổi tên rồi báo anh khi xong._

## Từ và cụm từ

### hard-coded `/ˌhɑːrdˈkoʊ.dɪd/` · _adjective_

gán cứng trong code

> The company code is **hard-coded** in three places.

Hay đi với value: a hard-coded value.

### dead code `/ded koʊd/` · _noun phrase_

code không còn được dùng

> I found some **dead code** and removed two methods.

Không đếm được: some dead code, không nói "a dead code".

### tidy up `/ˈtaɪ.di ʌp/` · _phrasal verb_

dọn gọn lại

> I'll **tidy up** the comments before the transport.

Dùng được cho phòng, bàn làm việc và cả code.

### overlook `/ˌoʊ.vɚˈlʊk/` · _verb_

bỏ sót, không để ý

> Sorry, I **overlooked** the empty table case.

Khác "oversee" (giám sát). Hai từ này rất dễ nhầm.

### nitpick `/ˈnɪt.pɪk/` · _noun / verb_

góp ý nhỏ nhặt

> It's just a **nitpick**, but this line is too long.

Nói trước "Just a nitpick" để người nghe biết lỗi không nghiêm trọng.

## Mẫu câu

### It looks good to me.

Theo tôi là ổn.

> I checked the changes, and **it looks good to me**.

### That makes sense.

Hợp lý, tôi hiểu rồi.

> **That makes sense**. I'll split the method into two.

### Let me know when it's done.

Xong thì báo tôi.

> Please fix the names, and **let me know when it's done**.

## Câu hỏi phỏng vấn

**What do you look for in a code review?**

First, I check that the code does what the requirement says. Then I look for risks, such as a SELECT in a loop, a hard-coded value or a missing check. I also look for dead code and unclear names. I say clearly what is important and what is only a nitpick.
