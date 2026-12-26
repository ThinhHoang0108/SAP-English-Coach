# Day 48 — Workflow and approvals

**Chủ đề:** Mô tả luồng duyệt, người thay thế và nhắc việc quá hạn.

## Hội thoại

**Emma:** My request has been waiting for four days. Who's got it?  
_Yêu cầu của chị chờ bốn ngày rồi. Đang ở chỗ ai vậy?_

**Minh:** It's in David's inbox, and he's on leave.  
_Đang ở hộp duyệt của anh David, mà anh ấy đang nghỉ phép._

**Emma:** Doesn't he have a substitute?  
_Anh ấy không có người thay à?_

**Minh:** Not yet. I can forward it to his manager for now.  
_Chưa ạ. Tạm thời em chuyển cho quản lý của anh ấy được._

**Emma:** Please do. Can we avoid this next time?  
_Làm giúp chị nhé. Lần sau mình tránh được chuyện này không?_

**Minh:** Yes. We could send a reminder when a request is overdue.  
_Được ạ. Mình có thể gửi nhắc nhở khi yêu cầu quá hạn._

**Emma:** That would be a big help.  
_Vậy thì đỡ quá._

## Từ và cụm từ

### next time `/ˌnekst ˈtaɪm/` · _phrase_

lần sau

> **Next time**, please set a substitute before your vacation.

Không dùng "the" khi nói về lần sau tính từ bây giờ: next time, không phải "the next time".

### substitute `/ˈsʌb.stə.tuːt/` · _noun_

người thay thế

> Please name a **substitute** before your vacation.

A substitute for somebody.

### forward `/ˈfɔːr.wɚd/` · _verb_

chuyển tiếp

> Could you **forward** the request to the finance team?

Forward something to somebody. Không cần thêm "again".

### send a reminder `/ˌsend ə rɪˈmaɪn.dɚ/` · _phrase_

gửi nhắc nhở

> The job **sends a reminder** after two days.

Động từ: remind somebody to do something, không nói "remember me".

### overdue `/ˌoʊ.vɚˈduː/` · _adjective_

quá hạn

> Three approvals are **overdue**, and the customer is waiting.

Cũng dùng cho hóa đơn, sách thư viện: an overdue invoice.

## Mẫu câu

### For now...

Tạm thời thì...

> **For now**, the team lead approves everything by hand.

### That would be a big help.

Vậy thì đỡ cho tôi nhiều lắm.

> Could you test the mail today? **That would be a big help**.

### Who's in charge of...?

Ai phụ trách...?

> **Who's in charge of** the approval rules on your side?

## Câu hỏi phỏng vấn

**How would you design an approval process?**

First, I'd ask who approves, up to which amount, and what happens when that person is on leave. Every approver needs a substitute. I'd keep the rules in a table, so a key user can change them without new code. The system sends a reminder when a request is overdue. Every decision is stored with name, time and comment. Finally, if someone changes the request after the approval, it has to be approved again.
