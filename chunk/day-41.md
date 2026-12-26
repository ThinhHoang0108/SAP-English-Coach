# Day 41 — Associations and annotations

**Chủ đề:** Nói về quan hệ giữa các view và thông tin hiển thị trên màn hình Fiori.

## Hội thoại

**Olivia:** Why did you use an association here and not a join?  
_Sao chỗ này em dùng association mà không dùng join?_

**Minh:** Because most screens don't need the customer data. The join only happens on demand.  
_Vì đa số màn hình không cần dữ liệu khách hàng. Join chỉ chạy khi cần._

**Olivia:** And where do the column labels come from?  
_Còn nhãn cột lấy từ đâu?_

**Minh:** From annotations. I moved them to a metadata extension to keep the view easy to read.  
_Từ annotation. Em chuyển chúng sang metadata extension để view dễ đọc._

**Olivia:** The city field is missing a value help, by the way.  
_À mà field thành phố đang thiếu value help._

**Minh:** Good catch. I'll add it and expose the association too.  
_Chị tinh thật. Em sẽ thêm, và expose luôn association._

**Olivia:** Great. As far as I can tell, the rest is fine.  
_Tốt. Theo chị thấy thì phần còn lại ổn._

## Từ và cụm từ

### on demand `/ˌɑːn dɪˈmænd/` · _phrase_

khi cần mới chạy, theo nhu cầu

> The customer data is read **on demand**, not in every request.

Ngoài công việc: watch movies on demand.

### metadata extension `/ˈmet̬.əˌdeɪ.t̬ə ɪkˈsten.ʃən/` · _noun phrase_

object riêng chứa annotation giao diện của CDS view

> I put the UI annotations into a **metadata extension**.

Nói tắt với đồng nghiệp: DDLX.

### value help `/ˈvæl.juː help/` · _noun phrase_

danh sách chọn giá trị cho một field

> Users want a **value help** for the plant field.

Người dùng cũ hay gọi là "F4 help".

### expose `/ɪkˈspoʊz/` · _verb_

mở ra cho bên ngoài dùng

> We **expose** the item view in the service definition as well.

Expose something to somebody. Âm cuối là /z/, không phải /s/.

### good catch `/ˌɡʊd ˈkætʃ/` · _phrase_

tinh thật, phát hiện hay đấy

> **Good catch**! I forgot to translate that label.

Dùng để cảm ơn khi người khác thấy lỗi của bạn.

## Mẫu câu

### As far as I can tell...

Theo những gì tôi thấy...

> **As far as I can tell**, no other app uses this field.

### The reason I did it this way is...

Lý do tôi làm theo cách này là...

> **The reason I did it this way is** that the list page never shows the address.

### By the way...

À mà, nhân tiện...

> **By the way**, the date format on the second page is wrong.

## Câu hỏi phỏng vấn

**What is the difference between an association and a join in CDS?**

A join always combines the data sources of the view. An association describes a relationship. The join behind it is only created when somebody uses a field of the other view. So the data is read on demand. The view also stays easier to read, and other views can reuse the same relationship. I use a join when I always need fields from both sides.
