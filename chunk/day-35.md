# Day 35 — Talking about performance

**Chủ đề:** Giải thích vì sao chương trình chậm và cách làm nhanh hơn.

## Hội thoại

**David:** Users say the stock report is slow. How bad is it?  
_Người dùng nói báo cáo tồn kho chậm. Tệ cỡ nào?_

**Linh:** It takes ages, about ten minutes for one plant.  
_Chạy rất lâu, khoảng mười phút cho một plant._

**David:** Do we know why?  
_Đã biết lý do chưa?_

**Linh:** Yes. There's a nested loop, and it reads the database for every single row.  
_Rồi. Có loop lồng nhau, và nó đọc database cho từng dòng._

**David:** Is that easy to fix?  
_Có dễ sửa không?_

**Linh:** It's fairly straightforward. We can read all the data up front and use a sorted table.  
_Khá đơn giản. Mình đọc hết dữ liệu ngay từ đầu rồi dùng sorted table._

**David:** Good. How will we know it works?  
_Tốt. Làm sao biết là có hiệu quả?_

**Linh:** I'll compare the runtime before and after the change. We should also cut down on the columns we select.  
_Tôi sẽ so thời gian chạy trước và sau khi sửa. Mình cũng nên bớt số cột cần đọc._

## Từ và cụm từ

### nested loop `/ˈnes.tɪd luːp/` · _noun phrase_

vòng lặp lồng nhau

> The **nested loop** is slow because both tables are large.

Cách sửa thường gặp: sorted hoặc hashed table.

### runtime `/ˈrʌn.taɪm/` · _noun_

thời gian chạy

> The **runtime** depends on the number of items.

Đi với reduce, compare, measure. "At runtime" là "lúc chương trình đang chạy".

### up front `/ˌʌp ˈfrʌnt/` · _adverb_

ngay từ đầu, trước tiên

> Let's agree on the scope **up front**.

Dùng cả ngoài kỹ thuật: pay up front là trả tiền trước.

### cut down on `/kʌt daʊn ɑːn/` · _phrasal verb_

giảm bớt

> I'm trying to **cut down on** coffee this month.

Dùng cho thói quen lẫn công việc: cut down on database reads.

### straightforward `/ˌstreɪtˈfɔːr.wɚd/` · _adjective_

đơn giản, không rắc rối

> The fix is **straightforward**, but testing needs a day.

Chuyên nghiệp hơn "easy" khi nói về công việc.

## Mẫu câu

### It takes ages.

Lâu kinh khủng.

> **It takes ages** to open this file on my laptop.

### How bad is it?

Tệ đến mức nào?

> I heard there's a problem with the printer. **How bad is it**?

### Before and after the change

Trước và sau khi sửa

> I ran the same variant **before and after the change**.

## Câu hỏi phỏng vấn

**A report is very slow. What do you do?**

First, I measure the runtime, so I know where the time goes. Often the problem is a nested loop or a SELECT for every single row. In that case I read the data up front and use a sorted or hashed table. Then I compare the runtime before and after the change with the same data.
