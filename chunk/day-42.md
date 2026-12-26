# Day 42 — RAP behavior — What a business object can do

**Chủ đề:** Mô tả một business object RAP cho phép làm gì và logic nằm ở đâu.

## Hội thoại

**Daniel:** What can a user do with this object?  
_Người dùng làm được gì với object này?_

**Minh:** They can create, change and submit a request. The rules are defined in the behavior definition.  
_Họ tạo, sửa và gửi yêu cầu được. Các quy tắc khai báo trong behavior definition._

**Daniel:** What happens behind the scenes when they press Submit?  
_Khi họ bấm Submit thì bên trong xảy ra gì?_

**Minh:** An action sets the status, and a determination fills in the approver.  
_Một action đổi trạng thái, và determination tự điền người duyệt._

**Daniel:** Could another program do the same?  
_Chương trình khác làm được vậy không?_

**Minh:** Yes, through EML. Either way, the same checks kick in.  
_Được, qua EML. Cách nào thì các kiểm tra đó cũng chạy._

**Daniel:** That's the part I like.  
_Anh thích nhất chỗ đó._

## Từ và cụm từ

### behavior definition `/bɪˈheɪ.vjɚ ˌdef.əˈnɪʃ.ən/` · _noun phrase_

nơi khai báo business object làm được gì

> The **behavior definition** says which fields are read-only.

Viết tắt BDEF. Tiếng Anh-Anh viết "behaviour".

### behind the scenes `/bɪˌhaɪnd ðə ˈsiːnz/` · _phrase_

ở bên trong, phần người ngoài không thấy

> The app looks simple, but a lot happens **behind the scenes**.

Dùng được cho cả sự kiện, phim ảnh, công việc.

### fill in `/ˌfɪl ˈɪn/` · _phrasal verb_

điền vào

> The system **fills in** the currency from the sales organization.

Fill in a field, fill out a form (điền cả mẫu đơn).

### kick in `/ˌkɪk ˈɪn/` · _phrasal verb_

bắt đầu có tác dụng

> The new approval rule **kicks in** when the discount is too high.

Ngoài công việc: The coffee is starting to kick in.

### set the status `/set ðə ˈsteɪ.t̬əs/` · _phrase_

đặt trạng thái

> The action **sets the status** to Approved and locks the price.

"Set" không đổi ở quá khứ: Yesterday the job set the status.

## Mẫu câu

### Either way...

Đằng nào thì... / Cách nào thì...

> You can use the app or the API. **Either way**, the same rules apply.

### What happens when...?

Chuyện gì xảy ra khi...?

> **What happens when** two users open the same request?

### It's up to the user to...

Việc ... là do người dùng quyết định

> **It's up to the user to** add a comment before sending the request.

## Câu hỏi phỏng vấn

**What is the difference between a determination and an action in RAP?**

A determination runs automatically. For example, when the customer changes, it fills in the payment terms. An action is called on purpose, by a button in the app or by another program. For example, Submit is an action that sets the status. So I ask one question: should the user decide when it happens? If yes, I use an action. If it should always happen, I use a determination.
