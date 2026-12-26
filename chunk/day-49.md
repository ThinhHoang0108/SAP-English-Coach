# Day 49 — Authorization

**Chủ đề:** Nói về quyền truy cập và lỗi thiếu quyền của người dùng.

## Hội thoại

**Sarah:** A user from sales can see the orders of every country.  
_Có người dùng bên sales xem được đơn hàng của mọi nước._

**Minh:** That's not supposed to happen. They should only have access to their own.  
_Đúng ra không được như vậy. Họ chỉ được xem nước của mình._

**Sarah:** Is it the role or the app?  
_Lỗi ở role hay ở app?_

**Minh:** I suspect the app. The view has no access control, so it doesn't restrict the data.  
_Em nghi là app. View không có access control nên không giới hạn dữ liệu._

**Sarah:** How serious is it?  
_Có nghiêm trọng không?_

**Minh:** Quite serious. We're dealing with sensitive data, so I'll fix it right away.  
_Khá nghiêm trọng. Đây là dữ liệu nhạy cảm nên em sửa ngay._

**Sarah:** Thanks. Please test it with a user who has fewer rights.  
_Cảm ơn em. Nhớ test bằng user có ít quyền hơn._

## Từ và cụm từ

### have access to `/hæv ˈæk.ses tə/` · _phrase_

có quyền truy cập

> Do you **have access to** the test system yet?

Danh từ "access" không đếm được. Động từ thì không có "to": access the system.

### access control `/ˈæk.ses kənˌtroʊl/` · _noun phrase_

quy tắc giới hạn ai đọc được dữ liệu nào

> The **access control** filters the rows by sales organization.

Trong CDS, object này gọi là DCL.

### deal with `/ˈdiːl wɪð/` · _phrasal verb_

xử lý, làm việc với

> We're **dealing with** customer data, so access must be controlled.

Quá khứ là "dealt with" /delt/. Không nói "deal to a problem".

### sensitive data `/ˌsen.sə.t̬ɪv ˈdeɪ.t̬ə/` · _noun phrase_

dữ liệu nhạy cảm

> Salaries are **sensitive data**, so don't use them in a demo.

Đừng nhầm "sensitive" (nhạy cảm) với "sensible" (hợp lý).

### right away `/ˌraɪt əˈweɪ/` · _phrase_

ngay lập tức

> I'll call you **right away** if something changes.

Đồng nghĩa: immediately, nhưng thân mật hơn.

## Mẫu câu

### That's not supposed to happen.

Đúng ra không được như vậy.

> The app shows prices to guests. **That's not supposed to happen**.

### I suspect...

Tôi nghi là...

> **I suspect** the role is fine and the check is missing in the code.

### How serious is it?

Mức độ nghiêm trọng thế nào?

> I heard about the problem with the roles. **How serious is it**?

## Câu hỏi phỏng vấn

**How do you handle authorization in a RAP application?**

I think about reading and changing separately. For reading, I use an access control on the CDS view, so users only get the rows they may see. For changing, I add authorization checks in the behavior. The app then hides or blocks the actions that a user isn't allowed to run. I always test with a user who has fewer rights than I do, because as a developer I often have access to everything.
