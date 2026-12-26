# Day 44 — API with a nested structure

**Chủ đề:** Mô tả một API trả về phần đầu và các dòng open item trong một lần gọi.

## Hội thoại

**David:** What exactly does your API return?  
_API của em trả về chính xác những gì?_

**Minh:** One header with the customer and the total balance, plus a list of open items.  
_Một header gồm khách hàng và tổng số dư, kèm danh sách open item._

**David:** In a single call?  
_Trong một lần gọi à?_

**Minh:** Yes, it's a nested structure. The caller only passes in the customer number and the company code.  
_Vâng, đó là cấu trúc lồng nhau. Bên gọi chỉ cần truyền mã khách hàng và company code._

**David:** What if there are thousands of lines?  
_Nếu có hàng nghìn dòng thì sao?_

**Minh:** Good point. In that case, we should return the data page by page.  
_Đúng là cần tính. Khi đó mình nên trả dữ liệu theo từng trang._

**David:** OK. Keep me posted.  
_OK. Có gì mới báo anh nhé._

## Từ và cụm từ

### open item `/ˌoʊ.pən ˈaɪ.t̬əm/` · _noun phrase_

khoản chưa được thanh toán, chưa clear

> The customer has three **open items** from last month.

Trong cuộc họp, "open items" còn là việc chưa giải quyết xong.

### total balance `/ˌtoʊ.t̬əl ˈbæl.əns/` · _noun phrase_

tổng số dư

> The **total balance** at the top must match the sum of the lines.

Ngoài công việc: check my bank balance.

### nested structure `/ˌnes.tɪd ˈstrʌk.tʃɚ/` · _noun phrase_

cấu trúc lồng nhau

> The response has a **nested structure**: one header with many items.

Trong ABAP cũng gọi là "deep structure".

### pass in `/ˌpæs ˈɪn/` · _phrasal verb_

truyền vào (tham số)

> You **pass in** the customer number, and the API does the rest.

Pass something in, pass something to a method.

### page by page `/ˌpeɪdʒ baɪ ˈpeɪdʒ/` · _phrase_

từng trang một

> The app loads the list **page by page** to stay fast.

Cùng mẫu: step by step, line by line, one by one.

## Mẫu câu

### Keep me posted.

Có gì mới báo tôi nhé.

> I can't join the test tomorrow, so please **keep me posted**.

### Good point.

Ý hay. / Đúng là cần tính tới.

> **Good point**. I hadn't thought about customers without any documents.

### In that case...

Trong trường hợp đó thì...

> The partner needs only the total? **In that case**, we can skip the lines.

## Câu hỏi phỏng vấn

**How would you design an API that returns a customer's open items?**

First, I'd ask who calls it and how much data they need. Then I'd return one header with the customer and the total balance, and the open items below it as a nested structure. In OData, the caller can expand the items in the same request. For large customers, I'd return the lines page by page. I'd also define what happens when the customer number is wrong.
