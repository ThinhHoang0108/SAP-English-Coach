# Day 40 — Explaining a CDS view

**Chủ đề:** Giải thích một CDS view lấy dữ liệu gì và vì sao thiết kế như vậy.

## Hội thoại

**Michael:** Can you walk me through this view?  
_Em giải thích view này cho anh được không?_

**Minh:** Sure. At a high level, it returns one row per sales order item.  
_Vâng. Nói tổng quát, nó trả về một dòng cho mỗi item của sales order._

**Michael:** Where does the data come from?  
_Dữ liệu lấy từ đâu?_

**Minh:** It's built on top of a standard interface view, and it filters out rejected items.  
_Nó được dựng trên một interface view chuẩn và lọc bỏ các item bị từ chối._

**Michael:** And this field here?  
_Còn field này?_

**Minh:** That's a calculated field. It boils down to net amount minus discount.  
_Đó là field tính toán. Tóm lại là số tiền net trừ chiết khấu._

**Michael:** Good. Easy to follow.  
_Tốt. Dễ hiểu._

## Từ và cụm từ

### one row per `/wʌn ˈroʊ pɚ/` · _phrase_

mỗi ... một dòng

> The view returns **one row per** customer and company code.

Sau "per" dùng danh từ số ít, không có mạo từ: per customer.

### built on top of `/ˈbɪlt ɑːn ˈtɑːp əv/` · _phrase_

được dựng trên

> My report is **built on top of** a standard CDS view.

Dùng khi nói các lớp view chồng lên nhau.

### filter out `/ˈfɪl.tɚ aʊt/` · _phrasal verb_

lọc bỏ

> We **filter out** cancelled orders in the WHERE condition.

"Filter out" là bỏ đi. "Filter by" là lọc theo: filter by plant.

### calculated field `/ˈkæl.kjə.leɪ.t̬ɪd fiːld/` · _noun phrase_

field được tính ra, không lưu trong bảng

> The margin is a **calculated field**, so you won't find it in the table.

Hay đi với "add": I added a calculated field.

### boil down to `/ˌbɔɪl ˈdaʊn tə/` · _phrasal verb_

tóm lại là, cốt lõi là

> The whole discussion **boils down to** one question: who approves the discount?

Chủ ngữ thường là "it", "the problem": It boils down to cost.

## Mẫu câu

### At a high level...

Nói một cách tổng quát...

> **At a high level**, the view joins the order header with the customer data.

### Let me break it down.

Để tôi giải thích từng phần.

> The logic looks long, but it's simple. **Let me break it down**.

### Does that make sense so far?

Đến đây có dễ hiểu không?

> The first view reads the data and the second one adds the texts. **Does that make sense so far**?

## Câu hỏi phỏng vấn

**How would you explain a CDS view to a person who only knows classic ABAP?**

At a high level, a CDS view is a SELECT statement that lives in the system as its own object. Many programs and apps can use it. It can hold joins, a calculated field and extra information for the user interface. The calculation runs in the database, so we move less data. In classic ABAP, each report often had its own SELECT. Now they can share one view.
