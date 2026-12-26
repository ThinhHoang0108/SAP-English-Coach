# Day 45 — When an interface fails

**Chủ đề:** Nói về lỗi interface, gửi lại và không để mất dữ liệu.

## Hội thoại

**Emma:** Two orders never made it to the warehouse system.  
_Có hai đơn hàng không tới được hệ thống kho._

**Minh:** I saw that. The connection timed out during the night.  
_Em thấy rồi. Kết nối bị timeout trong đêm._

**Emma:** Did we lose them?  
_Mình có bị mất đơn không?_

**Minh:** No. Failed messages go to a queue, and I can resend them.  
_Không. Các message lỗi nằm trong hàng đợi, em gửi lại được._

**Emma:** Won't that create duplicates?  
_Có tạo ra bản ghi trùng không?_

**Minh:** It shouldn't. Each message has a unique ID, and the receiver rejects duplicate entries.  
_Không đâu. Mỗi message có một ID riêng, bên nhận sẽ từ chối bản ghi trùng._

**Emma:** Good. Better safe than sorry, so please double-check in the target system.  
_Tốt. Cẩn thận vẫn hơn, em kiểm tra lại bên hệ thống đích nhé._

## Từ và cụm từ

### time out `/ˌtaɪm ˈaʊt/` · _phrasal verb_

quá thời gian chờ

> The call **timed out** because the other system was too slow.

Danh từ viết liền: a timeout.

### resend `/ˌriːˈsend/` · _verb_

gửi lại

> Please **resend** the file. The first one was empty.

Quá khứ là "resent". Không nói "resend again" vì "re-" đã là "lại".

### duplicate entry `/ˌduː.plə.kət ˈen.tri/` · _noun phrase_

bản ghi bị trùng

> The table key prevents **duplicate entries**.

Tính từ đọc /ˈduː.plə.kət/, động từ đọc /ˈduː.plə.keɪt/.

### target system `/ˈtɑːr.ɡət ˌsɪs.təm/` · _noun phrase_

hệ thống đích

> The document exists here, but not in the **target system**.

Trái nghĩa: source system.

### double-check `/ˌdʌb.əl ˈtʃek/` · _verb_

kiểm tra lại cho chắc

> I'll **double-check** the address before I send the invoice.

Theo sau trực tiếp là danh từ, không cần "again".

## Mẫu câu

### Better safe than sorry.

Cẩn thận vẫn hơn.

> Let's take a backup first. **Better safe than sorry**.

### It never made it to...

Nó không tới được...

> The message left our system, but **it never made it to** the partner.

### Is there a way to...?

Có cách nào để ... không?

> **Is there a way to** send only the failed records?

## Câu hỏi phỏng vấn

**How do you make sure an interface doesn't lose data?**

I store every message with a status and a unique ID. If a call times out, the message stays there and we can resend it. The target system uses the ID to avoid a duplicate entry. I also write a log that support can read, and I send an alert when messages stay open too long. Then I test it by switching off the connection on purpose.
