# SAP English Coach

Web luyện tiếng Anh cho SAP Technical Consultant và ABAP Developer, tập trung vào giao tiếp trong dự án và phỏng vấn. Web chạy trên máy cá nhân, không kết nối với hệ thống SAP nào.

Đây là một dự án vibe coding: tôi mô tả nhu cầu, dùng thử và phản hồi, còn code do AI (Claude Code) viết. Repo này giới thiệu chức năng và chứa các bài từ mới hằng ngày trong folder [chunk](chunk/README.md). Source code không nằm ở đây.

![Trang Hôm nay](https://thinhhoang0108.github.io/SAP-English-Coach/images/home.png)

## Mới trong bản 31/12/2026

Bản này giúp hôm nào bận hoặc mệt vẫn học được một ít, và phần đã học không mất.

- **[Nói theo](#nói-theo) chia thành đoạn 5 câu**, khoảng 2–3 phút. Dừng lúc nào cũng được, lần sau web mở đúng câu kế tiếp.
- **[File nghe MP3](#file-nghe-mp3)** của từng bài, để nghe và nhại lại lúc đi đường.
- **Thêm bài bằng một lần bấm**: file bài mới nằm trong thư mục Downloads thì hiện ngay ở trang Hôm nay.
- **Đỡ phải chờ**: giọng đọc cho đoạn kế tiếp được tạo sẵn từ trang Hôm nay.
- Bài từ mới học dở thì hôm sau mở lại đúng bước. Thẻ ôn dồn lại nhiều thì mỗi ngày chỉ giao 15 thẻ.
- Bài mới: [Day 57](chunk/day-57.md), kể lại một năm làm việc và kế hoạch năm tới.

## Bản 28/12/2026

Bản này giúp bắt đầu dễ hơn và làm xong buổi học, kể cả hôm mệt.

- **[Nói theo](#nói-theo)**: nói cùng lúc với giọng đọc theo hội thoại của bài từ mới, không phải tự nghĩ câu.
- **Buổi "Ngắn nhất"**: chỉ một bước Nói theo. Buổi trước bỏ dở thì hôm sau web chọn sẵn buổi này.
- **Thẻ ôn có câu với chỗ trống**, để biết đang hỏi cụm nào, và có phiên âm Anh, Mỹ. Ôn từ 5 thẻ trở lên thì dừng lúc nào cũng được.
- **Bật câu** dùng được với hội thoại của từng bài.
- Bài mới: [Day 56](chunk/day-56.md), xử lý khi người ta nói quá nhanh.

## Bản 27/12/2026

Bản này thêm phần chuẩn bị phỏng vấn, nhắm vào ba chỗ khó khi trả lời bằng tiếng Anh.

| Chỗ khó | Phần mới |
|---|---|
| Bí từ, không bật ra câu | [Bật câu](#bật-câu), và nút "Bí từ?" trong Hội thoại: gõ ý tiếng Việt, nhận một câu tiếng Anh ngắn để nói |
| Nghe không kịp | [Luyện tai](#luyện-tai), và mức A2 trong Hội thoại: AI nói câu ngắn và chậm |
| Nói mà người nghe không hiểu | [Câu trả lời của chính mình](#phỏng-vấn) viết thành câu ngắn rồi tập từng câu, có giọng mẫu tự nhiên để nghe theo |

Lộ trình phỏng vấn 6 tuần xếp các phần này vào từng ngày.

## Các chức năng

| Trang | Dùng để |
|---|---|
| Hôm nay | Bắt đầu buổi học, web dẫn từng bước. Có bốn độ dài để chọn, ngắn nhất 3 phút |
| Lộ trình | 6 tuần chuẩn bị phỏng vấn, hoặc 12 tuần tiếng Anh giao tiếp trong công việc. Mỗi ngày 30–45 phút |
| Phỏng vấn | Soạn câu trả lời của chính mình, tập đến khi nói được mà không nhìn, rồi để AI hỏi xoáy |
| Bật câu | Nhìn tiếng Việt, nói ngay tiếng Anh. Máy đo mấy giây mới mở miệng |
| Luyện tai | Nghe từ cuối của một câu ngắn, chọn giữa hai từ gần giống nhau |
| Hội thoại | Nói chuyện với AI: stand-up, họp, gọi khách hàng, phỏng vấn |
| Nói trôi chảy | Nói cùng một chủ đề ba lần, mỗi lần ngắn hơn |
| Luyện nghe | AI soạn hội thoại theo chủ đề, nghe rồi trả lời câu hỏi |
| Luyện viết | Viết email, ticket, tin nhắn. AI sửa và giải thích bằng tiếng Việt |
| Phát âm | Chấm từng từ và từng âm, chỉ cách sửa |
| Từ mới | Mỗi ngày một bài khoảng 15 phút, học theo cụm từ trong câu |
| Nói theo | Nghe một câu, nói cùng lúc với giọng đọc, rồi nói một mình |
| Bài mẫu | 16 tình huống có bài mẫu và 45 câu luyện âm |
| Ôn tập | Thẻ ôn làm từ chính lỗi sai và từ mới của người học |

### Hai lộ trình

- **Phỏng vấn, 6 tuần**: giới thiệu bản thân, dự án, lỗi và sự cố, ABAP và hiệu năng, RAP và clean core, phỏng vấn thử. Mỗi tuần có một buổi phỏng vấn với AI.
- **Giao tiếp công việc, 12 tuần**: stand-up, làm rõ yêu cầu, code review, báo trễ, demo, bàn giao.

Mỗi giai đoạn có mục tiêu dạng "Tôi có thể…", ví dụ kể một lỗi đã sửa trong một phút. Nghỉ vài hôm thì bài đợi, không dồn lại.

![Trang Lộ trình](https://thinhhoang0108.github.io/SAP-English-Coach/images/roadmap.png)

### Phỏng vấn

Có 12 câu hỏi hay gặp. Người học ghi ý bằng tiếng Việt, AI viết thành vài câu ngắn, người học sửa lại cho đúng sự thật. Sau đó nói cả câu trả lời ba lượt: nhìn cả bài, chỉ nhìn từ khóa, không nhìn gì. Cuối cùng AI hỏi xoáy vào đúng câu trả lời đó.

![Trang Phỏng vấn](https://thinhhoang0108.github.io/SAP-English-Coach/images/answer.png)

### Bật câu

Màn hình hiện một câu tiếng Việt, người học nói ngay bằng tiếng Anh. Máy chép lại lời nói, so với câu mẫu và đo số giây từ lúc hiện câu đến lúc mở miệng. Có 8 bộ, mỗi bộ 8 câu: xin thêm thời gian, giới thiệu bản thân, kể về dự án, kể một lỗi…

![Trang Bật câu](https://thinhhoang0108.github.io/SAP-English-Coach/images/reflex.png)

### Luyện tai

Nghe một câu ngắn rồi chọn từ cuối câu trong hai từ gần giống nhau, ví dụ ship và sheep. Có 7 nhóm âm người Việt hay lẫn, đọc bằng nhiều giọng nam nữ, Mỹ và Anh.

![Trang Luyện tai](https://thinhhoang0108.github.io/SAP-English-Coach/images/ear.png)

### Hội thoại với AI

Người học chọn tình huống và trình độ (từ A2 đến C1) rồi nói vào micro. AI hỏi tiếp theo đúng câu trả lời, sửa lỗi ngay dưới từng câu và chấm điểm cuối buổi. Có thể ẩn chữ để luyện nghe.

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

### Nói theo

Lấy hội thoại của bài từ mới, chia thành câu ngắn. Mỗi câu nghe một lần, nói cùng lúc với giọng đọc hai lần, rồi micro tự mở để nói một mình. Máy chép lại và chỉ ra từ nào nghe khác. Hai lượt đầu có giọng chậm, từ lượt thứ tư không hiện chữ. Mỗi lần làm một đoạn khoảng 5 câu, câu nào nói rồi được lưu ngay cả khi đóng trang giữa chừng.

![Trang Nói theo](https://thinhhoang0108.github.io/SAP-English-Coach/images/shadow.png)

### File nghe MP3

Mỗi bài từ mới có hội thoại tạo được một file MP3 để chép vào điện thoại. File gồm bốn phần: nghe cả hội thoại, nghe từng câu hai lần có khoảng lặng để nhại lại, các câu có cụm mới, rồi nghe lại cả hội thoại. Giọng đọc và file đều được tạo trên máy, không gửi nội dung đi đâu.

![Tạo file nghe ở trang Nói theo](https://thinhhoang0108.github.io/SAP-English-Coach/images/track.png)

## Một buổi học

1. Khởi động: nói đáp án của các thẻ ôn đến hạn rồi mới lật thẻ.
2. Học mới: bài từ mới của ngày.
3. Luyện tai, nghe, phát âm, Bật câu hoặc câu trả lời phỏng vấn, tùy ngày lộ trình xếp bài nào.
4. Nói thật hoặc viết: cố dùng ít nhất 3 cụm vừa học.
5. Chốt buổi: nói lại câu vừa sai, hẹn một câu sẽ dùng trong công việc. Lần sau web hỏi đã dùng chưa.

Thẻ ôn lặp lại sau 1, 3, 7, 16 và 35 ngày.

## Folder chunk

[chunk](chunk/README.md) có 52 bài, 255 từ và 149 mẫu câu, mỗi ngày một file:

- Day 6–23: từ vựng phỏng vấn SAP ABAP (chưa có Day 19)
- Day 24–38: tiếng Anh trong dự án
- Day 39–53: tiếng Anh kỹ thuật SAP (CDS, RAP, clean core, workflow, go-live)
- Day 54: từ chối việc phát sinh một cách lịch sự
- [Day 55](chunk/day-55.md): xoay xở khi bí từ giữa buổi phỏng vấn
- [Day 56](chunk/day-56.md): xử lý khi người ta nói quá nhanh
- [Day 57](chunk/day-57.md): kể lại một năm làm việc và kế hoạch năm tới
- [Day 58](chunk/day-58.md): trả lời khi bị hỏi thứ mình chưa biết

## Công nghệ

| Phần | Dùng |
|---|---|
| Server | Python, chỉ mở trên máy cá nhân |
| Giao diện | HTML, CSS, JavaScript thuần |
| AI | Claude, gọi qua Claude Code |
| Nhận giọng nói | Whisper, chạy trên máy |
| Giọng đọc | Kokoro-82M, chạy trên máy, giọng Mỹ và giọng Anh |
| Chấm phát âm | OpenPronounce, chạy trên máy, có thể dùng GPU |
| Lưu tiến độ | SQLite |
| Kiểm thử | Python và Puppeteer, có bài thử đi hết một buổi học và phần phỏng vấn trong Chrome |

## Độ chính xác và giới hạn

- Thử với bản ghi trong bộ L2-ARCTIC của hai người Việt chưa dùng để chỉnh: máy báo sai nhầm 17 trong 623 từ đọc đúng (2,7%).
- Máy chỉ bắt được khoảng một nửa lỗi thiếu /t/, /d/, /s/ ở cuối từ. Một số âm không được chấm vì hay báo nhầm.
- Whisper có thể tự sửa lỗi nhỏ của người nói, nên điểm phát âm chỉ để tham khảo.

## Quyền riêng tư

- Phần ghi âm để luyện nói và chấm phát âm được xử lý trên máy, không lưu thành file. Phần chữ của câu trả lời được gửi tới Claude.
- Giọng đọc chạy trên máy. Chép lời qua trình duyệt là tùy chọn, mặc định tắt. Khi bật, âm thanh được gửi tới Google hoặc Microsoft.
- Ảnh trong repo chụp từ bản chạy thử, không có dữ liệu học thật. Tên khách hàng và câu trả lời phỏng vấn cá nhân đã được bỏ. Tên người trong hội thoại là hư cấu.

## Nghiên cứu đứng sau các phần mới

- **Nói theo**: [Hashizaki, Sekiyama, Xing và Wakita (2025)](https://jalt-publications.org/sites/default/files/pdf-article/jj47.1-art1.pdf) theo dõi 30 sinh viên Nhật qua 11 buổi. Ai nói theo nhiều lượt hơn thì nghe hiểu và nhớ cụm từ tốt hơn. Nghiên cứu không có nhóm đối chứng, nên chưa chắc tiến bộ hoàn toàn nhờ cách này.
- **Luyện tai**: [Uchihara, Karas và Thomson (2025)](https://www.cambridge.org/core/journals/studies-in-second-language-acquisition/article/high-variability-phonetic-training-hvpt-a-metaanalysis-of-l2-perceptual-training-studies/6ABB8C1F32D88D53EA8D05A4565E76F6) gộp 79 nghiên cứu về nghe phân biệt âm với nhiều giọng đọc. Người học nghe tốt hơn rõ (g = 0,92 so với trước khi luyện) và giữ được sau đó.
- **Bật câu**: [Steinel, Hulstijn và Steinel (2007)](https://www.cambridge.org/core/journals/studies-in-second-language-acquisition/article/abs/second-language-idiom-learning-in-a-pairedassociate-paradigm-effects-of-direction-of-learning-direction-of-testing-idiom-imageability-and-idiom-transparency/0737B52D9F3AAEED194A6AE6E845EB3A) thử với 129 sinh viên Hà Lan: học theo chiều tiếng mẹ đẻ sang tiếng Anh giúp tự nói ra được thành ngữ. Chưa tìm thấy nghiên cứu nào thử đúng dạng bài có bấm giờ như ở đây.
- **Câu trả lời soạn trước**: [Wray và Fitzpatrick](https://www.degruyterbrill.com/document/doi/10.1075/z.138.11wra) chỉ theo dõi sáu người học, nên mới là gợi ý.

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
- [hexgrad/Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) (Apache-2.0) và [thewh1teagle/kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx) (MIT), tải riêng khi cài đặt
