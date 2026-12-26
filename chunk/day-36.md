# Day 36 — Enhancements and exits

**Chủ đề:** Nói về cách mở rộng chương trình chuẩn mà không sửa code của SAP.

## Hội thoại

**Sarah:** Can we fill the delivery block automatically when the order is saved?  
_Mình có thể tự điền delivery block khi lưu đơn hàng không?_

**Minh:** Yes, but let's not modify the standard code. I'd rather use an enhancement.  
_Được, nhưng đừng sửa code chuẩn. Tôi muốn dùng enhancement hơn._

**Sarah:** What's the difference for us?  
_Với bên em thì khác gì?_

**Minh:** If we change SAP's own code, the next upgrade could overwrite it.  
_Nếu sửa code của SAP, lần nâng cấp sau có thể ghi đè mất._

**Sarah:** I see. And how do you find the right place?  
_Em hiểu. Làm sao tìm được đúng chỗ?_

**Minh:** I check the existing exits first. There may already be one that suits our needs.  
_Tôi xem các exit có sẵn trước. Có thể đã có cái hợp với nhu cầu của mình._

**Sarah:** Does it affect other sales organizations?  
_Có ảnh hưởng tới các sales organization khác không?_

**Minh:** No, we can restrict it to yours. As far as I know, nobody else needs it.  
_Không, mình giới hạn cho bên chị được. Theo tôi biết thì không ai khác cần._

## Từ và cụm từ

### modify the standard code `/ˈmɑː.də.faɪ ðə ˈstæn.dɚd koʊd/` · _phrase_

sửa trực tiếp code chuẩn của SAP

> We never **modify the standard code** without approval.

Danh từ: "a modification". Cách nên dùng thay thế là enhancement.

### overwrite `/ˌoʊ.vɚˈraɪt/` · _verb_

ghi đè

> Be careful. The import may **overwrite** your changes.

Quá khứ: overwrote, overwritten.

### restrict `/rɪˈstrɪkt/` · _verb_

giới hạn

> We can **restrict** the check to one plant.

Nói "restrict something to", không nói "restrict in".

### suit `/suːt/` · _verb_

hợp với, tiện cho

> Does Tuesday afternoon **suit** you?

Có tân ngữ trực tiếp: suit you, không nói "suit with you".

### affect `/əˈfekt/` · _verb_

ảnh hưởng tới

> Will this change **affect** the billing process?

"Affect" là động từ, "effect" thường là danh từ. Không nói "affect to".

## Mẫu câu

### I'd rather...

Tôi muốn... hơn

> **I'd rather** wait for the test result than guess.

### What's the difference?

Khác nhau chỗ nào?

> You have two buttons here. **What's the difference**?

### As far as I know,...

Theo tôi biết,...

> **As far as I know**, the exit is only used in Germany.

## Câu hỏi phỏng vấn

**How do you add custom logic to a standard SAP transaction?**

I don't modify the standard code, because an upgrade could overwrite it. First, I look for a BAdI or an exit that suits the requirement. I check when it's called and which data is available. Then I restrict my logic to the right company code or plant, so it doesn't affect other users.
