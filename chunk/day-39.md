# Day 39 — Clean core — Keeping the standard clean

**Chủ đề:** Giải thích vì sao không sửa code chuẩn và nên mở rộng ở đâu.

## Hội thoại

**Sarah:** Can't we just change the standard program? It's only one field.  
_Mình sửa luôn chương trình chuẩn được không? Chỉ có một field thôi mà._

**Minh:** I'd rather not. We want to keep the core clean, and a modification can break with the next upgrade.  
_Em không muốn làm vậy. Mình cần giữ lõi hệ thống sạch, và bản sửa có thể hỏng ở lần nâng cấp tới._

**Sarah:** So what's the alternative?  
_Vậy có cách nào khác?_

**Minh:** There's an extension point for this screen, and we can rely on it because it's a released API.  
_Màn hình này có điểm mở rộng, và mình yên tâm dùng vì đó là API đã được release._

**Sarah:** Is it more work?  
_Có tốn công hơn không?_

**Minh:** A little. But in the long run it saves us a lot of testing.  
_Một chút. Nhưng về lâu dài thì đỡ rất nhiều công kiểm thử._

**Sarah:** Makes sense. Let's stick to the standard wherever we can.  
_Hợp lý. Chỗ nào được thì mình cứ theo chuẩn._

## Từ và cụm từ

### keep the core clean `/kiːp ðə kɔːr kliːn/` · _phrase_

giữ lõi hệ thống sạch, không sửa code chuẩn

> We **keep the core clean** by using released extension points only.

Danh từ là "clean core": a clean core strategy.

### released API `/rɪˈliːst ˌeɪ.piːˈaɪ/` · _noun phrase_

API đã được SAP cho phép dùng và giữ ổn định

> I checked that it's a **released API** before I used it in my class.

Nói "a released API", đừng quên âm /t/ cuối của "released".

### extension point `/ɪkˈsten.ʃən pɔɪnt/` · _noun phrase_

điểm mở rộng có sẵn

> The app has an **extension point**, so we don't need a modification.

Đi với "use", "offer": SAP offers an extension point here.

### in the long run `/ɪn ðə ˈlɔːŋ rʌn/` · _phrase_

về lâu dài

> It takes longer today, but it's cheaper **in the long run**.

Dùng được cả ngoài công việc: Cooking at home is cheaper in the long run.

### stick to `/ˈstɪk tə/` · _phrasal verb_

bám theo, giữ đúng (kế hoạch, chuẩn)

> Let's **stick to** the plan and talk about new ideas next week.

Quá khứ là "stuck to". Sau "to" dùng danh từ hoặc V-ing.

## Mẫu câu

### That saves us a lot of...

Việc đó giúp chúng ta đỡ được nhiều...

> We only use released APIs. **That saves us a lot of** testing after an upgrade.

### What's the alternative?

Có cách nào khác không?

> If we can't use this function module in the cloud, **what's the alternative**?

### The benefit is that...

Cái lợi là...

> **The benefit is that** we can upgrade without checking all our own code again.

## Câu hỏi phỏng vấn

**What does clean core mean to you in daily work?**

For me, it means I don't modify SAP code. First I check if the standard already covers the need. If not, I look for a released API or an extension point. The benefit is that upgrades become easier, because my code only uses interfaces that SAP keeps stable. Sometimes it takes more time at the start, but in the long run it saves testing.
