# SAP English Coach

Web luyện tiếng Anh cho SAP Technical Consultant và ABAP Developer, tập trung vào giao tiếp trong dự án và phỏng vấn. Web chạy trên máy cá nhân, không kết nối với hệ thống SAP nào.

Đây là một dự án vibe coding: tôi mô tả nhu cầu, dùng thử và phản hồi, còn code do AI (Claude Code) viết. Repo này giới thiệu chức năng và chứa các bài từ mới hằng ngày trong folder [chunk](chunk/README.md). Source code không nằm ở đây.

![Trang Hôm nay](https://thinhhoang0108.github.io/SAP-English-Coach/images/home.png)

## Các chức năng

| Trang | Dùng để |
|---|---|
| Hôm nay | Bắt đầu buổi học, web dẫn từng bước. Có ba độ dài để chọn theo ngày bận hay rảnh |
| Lộ trình | 12 tuần tiếng Anh giao tiếp trong công việc, 30–40 phút mỗi ngày, kiểm tra trình độ ở tuần 1, 4, 8 và 12 |
| Hội thoại | Nói chuyện với AI: stand-up, họp, gọi khách hàng, phỏng vấn |
| Nói trôi chảy | Nói cùng một chủ đề ba lần, mỗi lần ngắn hơn |
| Luyện nghe | AI soạn hội thoại theo chủ đề, nghe rồi trả lời câu hỏi |
| Luyện viết | Viết email, ticket, tin nhắn. AI sửa và giải thích bằng tiếng Việt |
| Phát âm | Chấm từng từ và từng âm, chỉ cách sửa |
| Từ mới | Mỗi ngày một bài khoảng 15 phút, học theo cụm từ trong câu |
| Bài mẫu | 16 tình huống có bài mẫu và 45 câu luyện âm |
| Ôn tập | Thẻ ôn làm từ chính lỗi sai và từ mới của người học |

### Lộ trình 12 tuần

Mỗi giai đoạn có mục tiêu dạng "Tôi có thể…", ví dụ tham gia stand-up hoặc giải thích một lỗi code. Nghỉ vài hôm thì bài đợi, không dồn lại.

![Trang Lộ trình](https://thinhhoang0108.github.io/SAP-English-Coach/images/roadmap.png)

### Hội thoại với AI

Người học chọn tình huống và trình độ (B1, B2, C1) rồi nói vào micro. AI hỏi tiếp theo đúng câu trả lời, sửa lỗi ngay dưới từng câu và chấm điểm cuối buổi. Có thể ẩn chữ để luyện nghe.

![Trang Hội thoại](https://thinhhoang0108.github.io/SAP-English-Coach/images/talk.png)

### Nói trôi chảy

Cùng một chủ đề nói ba lần: 2:00, 1:30 rồi 1:00. Máy đếm tốc độ nói và số chỗ ngừng dài của từng vòng.

![Trang Nói trôi chảy](https://thinhhoang0108.github.io/SAP-English-Coach/images/speak.png)

### Luyện nghe

Các cảnh lấy từ công việc SAP: phân loại lỗi trước go-live, interface bị lỗi, báo cáo chạy chậm, lập kế hoạch cutover.

![Trang Luyện nghe](https://thinhhoang0108.github.io/SAP-English-Coach/images/listen.png)

### Phát âm

Có bài riêng cho lỗi người Việt hay gặp (/θ/, /ʃ/, âm cuối) và cho thuật ngữ SAP.

![Trang Phát âm](https://thinhhoang0108.github.io/SAP-English-Coach/images/sound.png)

### Từ mới

Mỗi bài có 5 bước: nghe hội thoại, học 8 cụm từ, nhớ lại, đóng vai một người trong hội thoại, tự đặt câu. Học hết bài có sẵn thì AI soạn bài tiếp theo, hoặc thêm bài của mình bằng file Markdown.

![Nghe hội thoại của bài từ mới](https://thinhhoang0108.github.io/SAP-English-Coach/images/daily.png)

![Học một chunk trong câu](https://thinhhoang0108.github.io/SAP-English-Coach/images/daily-chunk.png)

## Một buổi học

1. Khởi động: nói đáp án của các thẻ ôn đến hạn rồi mới lật thẻ.
2. Học mới: bài từ mới của ngày.
3. Nghe hoặc phát âm, vào những ngày lộ trình xếp bài này.
4. Nói thật hoặc viết: cố dùng ít nhất 3 cụm vừa học.
5. Chốt buổi: nói lại câu vừa sai, hẹn một câu sẽ dùng trong công việc. Lần sau web hỏi đã dùng chưa.

Thẻ ôn lặp lại sau 1, 3, 7, 16 và 35 ngày.

## Folder chunk

[chunk](chunk/README.md) có 48 bài, 235 từ và 137 mẫu câu, mỗi ngày một file:

- Day 6–23: từ vựng phỏng vấn SAP ABAP (chưa có Day 19)
- Day 24–38: tiếng Anh trong dự án
- Day 39–53: tiếng Anh kỹ thuật SAP (CDS, RAP, clean core, workflow, go-live)
- Day 54: từ chối việc phát sinh một cách lịch sự

## Công nghệ

| Phần | Dùng |
|---|---|
| Server | Python, chỉ mở trên máy cá nhân |
| Giao diện | HTML, CSS, JavaScript thuần |
| AI | Claude, gọi qua Claude Code |
| Nhận giọng nói | Whisper, chạy trên máy |
| Chấm phát âm | OpenPronounce, chạy trên máy, có thể dùng GPU |
| Lưu tiến độ | SQLite |
| Kiểm thử | Python và Puppeteer, có bài thử đi hết một buổi học trong Chrome |

## Độ chính xác và giới hạn

- Thử với bản ghi trong bộ L2-ARCTIC của hai người Việt chưa dùng để chỉnh: máy báo sai nhầm 17 trong 623 từ đọc đúng (2,7%).
- Máy chỉ bắt được khoảng một nửa lỗi thiếu /t/, /d/, /s/ ở cuối từ. Một số âm không được chấm vì hay báo nhầm.
- Whisper có thể tự sửa lỗi nhỏ của người nói, nên điểm phát âm chỉ để tham khảo.

## Quyền riêng tư

- Phần ghi âm để luyện nói và chấm phát âm được xử lý trên máy, không lưu thành file. Phần chữ của câu trả lời được gửi tới Claude.
- Giọng đọc và chép lời trực tuyến của trình duyệt là tùy chọn, mặc định tắt. Khi bật, dữ liệu được gửi tới Google hoặc Microsoft.
- Ảnh trong repo chụp từ bản chạy thử, không có dữ liệu học thật. Tên khách hàng và câu trả lời phỏng vấn cá nhân đã được bỏ. Tên người trong hội thoại là hư cấu.

## Nguồn tham khảo

Dự án dùng lại một phần của các repo sau, bản quyền thuộc tác giả gốc:

- [JuhongPark/mcp-server-pronunciation](https://github.com/JuhongPark/mcp-server-pronunciation) (MIT)
- [georgesmomo/mock-interview](https://github.com/georgesmomo/mock-interview) (MIT)
- [lolopodcast/english-speaking-coach-plugin](https://github.com/lolopodcast/english-speaking-coach-plugin) (MIT)
- [tianmind-studio/english-coach](https://github.com/tianmind-studio/english-coach) (MIT)
- [noamseg/interview-coach-skill](https://github.com/noamseg/interview-coach-skill) (MIT)
- [king04aman/SAP-Interview-Questions](https://github.com/king04aman/SAP-Interview-Questions) (MIT)
- [SAP-samples/abap-cheat-sheets](https://github.com/SAP-samples/abap-cheat-sheets) (Apache-2.0)
- [SAP-samples/on-stack-partner-reference-extension](https://github.com/SAP-samples/on-stack-partner-reference-extension) (Apache-2.0)
- OpenPronounce (AGPL-3.0), tải riêng khi cài đặt
