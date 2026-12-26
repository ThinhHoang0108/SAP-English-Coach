# Day 6 — Describing your debugging & problem-solving process

**Chủ đề:** Giải thích quy trình debug/phân tích lỗi trong phỏng vấn và stand-up

## Từ và cụm từ

### pinpoint `/ˈpɪn.pɔɪnt/` · _verb_

Xác định chính xác nguyên nhân / vị trí của vấn đề.

> After analyzing the dump, I was able to **pinpoint** the root cause — a missing authority check in the BAdI implementation.

High-value word — dùng thay cho "find" hay "identify" để nghe professional hơn.

### replicate `/ˈrep.lɪ.keɪt/` · _verb_

Tái tạo lại lỗi trong môi trường kiểm thử để phân tích.

> I tried to **replicate** the issue in the sandbox system, but the error only occurs with specific material types.

Collocations: replicate the issue / the bug / the error — dùng 3 từ này là đủ.

### narrow down `/ˈnær.oʊ daʊn/` · _phrasal verb_

Thu hẹp phạm vi điều tra / khả năng gây lỗi.

> I used breakpoints in the ABAP Debugger to **narrow down** which enhancement spot was triggering the incorrect behavior.

Hay dùng trong cấu trúc: narrow down the scope / the issue / the candidates

### trace `/treɪs/` · _verb / noun_

Theo dõi luồng xử lý để tìm ra điểm gây lỗi.

> I ran an SQL **trace** in ST05 to check whether the performance issue came from a missing index on the custom Z-table.

Dùng được cả: trace the issue back to... / run a trace / the trace showed...

### workaround `/ˈwɜːk.ə.raʊnd/` · _noun_

Giải pháp tạm thời để bypass lỗi trong khi chờ fix chính thức.

> While waiting for the OSS note fix, I implemented a **workaround** by adding a validation in the user exit to prevent invalid data from being posted.

Distinguish: workaround (tạm) vs. fix / permanent solution (lâu dài) — interviewer thích nghe bạn phân biệt được.

## Mẫu câu

### My first step was to reproduce the issue.

Mở đầu giải thích quy trình debug — luôn dùng câu này trước.

> **My first step was to reproduce the issue** in our development system to confirm the root cause.

### I traced the problem back to...

Chỉ ra nguyên nhân gốc rễ sau khi phân tích.

> After checking the call stack, **I traced the problem back to** a BAPI parameter that was not being passed correctly.

### The root cause turned out to be...

Kết luận sau điều tra — nghe professional hơn "the problem was..."

> **The root cause turned out to be** a timing issue — the lock object was released too early in the processing chain.

### As a temporary measure, I...

Giới thiệu workaround — dùng thay cho "first I fixed it by..."

> **As a temporary measure, I** added a fallback check in the RFC to prevent the dump from occurring.

### To prevent this from happening again, I...

Thể hiện tư duy phòng ngừa — interviewer rất thích câu này.

> **To prevent this from happening again, I** added a unit test in the ABAP Unit framework and updated the technical spec.
