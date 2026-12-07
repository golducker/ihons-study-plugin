# Ôn HRM cùng AI · i-Hons Study Plugin

Bạn thử giải thích vì sao một công ty cho nhân viên đi học. Nếu công ty chỉ duyệt khóa học khi kỳ vọng khóa học sẽ giúp giảm chi phí trên mỗi đơn hàng, liệu đây có phải *soft HRM*? Bộ skill trong video giúp bạn tự kiểm tra lập luận, làm đề thử và dựng một trang HTML để ôn tập. Bạn có thể bắt đầu ngay trong chat miễn phí với một đoạn tài liệu, hoặc cài cả bộ vào thư mục môn học.

**Sao chép câu dưới đây vào công cụ AI bạn đang dùng.** Nếu dùng Codex, Claude Code hoặc Google Antigravity trên máy tính, mở thư mục môn học trước.

```text
Giúp mình cài bộ skill i-Hons từ https://github.com/golducker/ihons-study-plugin cho thư mục môn học đang mở. Nếu không đọc được link, bảo mình gửi file. Nếu chỉ đang chat, hướng dẫn mình dùng Prompt Kit ngay trong cuộc trò chuyện này. Xong, cho mình thử mẫu goal.
```

[Chọn skill theo việc bạn cần làm, xem câu lệnh và kết quả mẫu cho cả sáu skill](CACH-DUNG.md)

[Từng bước cho ChatGPT, Claude, Gemini, Codex, Claude Code và Google Antigravity](CAI-DAT.md)

## Thử ngay trong chat miễn phí

Một *skill* ở đây là một tệp hướng dẫn cách AI làm việc. Theo liên kết **Mở** của skill bạn muốn thử bên dưới, chọn **Raw** trên GitHub rồi sao chép nội dung. Nếu đang đọc bản ZIP, mở tệp `SKILL.md` bằng trình soạn thảo. Đây là tài liệu HRM tiếng Anh để dùng thử trước khi mang slide trên lớp vào. [Ghi chú HRM mẫu](examples/hrm-slides.md)

| Bạn đang dùng | Bạn làm gì trong một chat mới | Một câu để thử và cách nhận ra kết quả |
| --- | --- | --- |
| **ChatGPT Free** | Nhấn **+ → Add photos & files**, đính kèm ghi chú HRM và tệp `grill-me`. Nếu hết lượt tải lên, dán nội dung skill rồi dán đoạn nói về Company A. | Gửi `Use the attached skill instructions. I think any employee training is soft HRM. Ask one question at a time and wait for my answer.` AI có thể hỏi `What change does Company A expect before it funds a course?` Đến lượt bạn trả lời. [Hướng dẫn tải tệp của OpenAI](https://help.openai.com/en/articles/8555545-uploading-files-and-audio-to-chatgpt) |
| **Claude Free** | Nhấn **+ → Add files or photos** để chọn slide PDF hoặc ghi chú TXT. Dán nội dung `prompt-kit` vào ô chat. Nếu chưa thể đính kèm, dán luôn đoạn slide muốn ôn vào cùng tin nhắn. | Gửi `Use the outline template from Prompt Kit. Plan an HRM guide with Concepts, Practice and Mock exam. Wait for my approval before writing HTML.` Bạn nhận dàn ý để duyệt. [Hướng dẫn tải tệp của Anthropic](https://support.claude.com/en/articles/8241126-upload-files-to-claude) |
| **Gemini** với tài khoản miễn phí | Đăng nhập, chọn **Add files → Upload files** và đưa vào slide hoặc ghi chú đã tải về. Dán nội dung `caveman`. Nếu tài khoản trường giới hạn Drive hoặc đã hết lượt tải tệp, dán trực tiếp đoạn về international staffing. | Gửi `Use Caveman. In one line, explain why an ASEAN-only search is regiocentric.` Một câu phù hợp là `The eligible pool is one region: ASEAN.` [Hướng dẫn đính kèm tài liệu của Google](https://support.google.com/gemini/answer/14903178?hl=en) |

Trong chat, bạn dùng các câu tiếng Anh như trên. Nếu chat trả nội dung HTML dưới dạng mã, sao chép phần từ `<!doctype html>` đến `</html>`, lưu thành `hrm-review.html` và mở bằng trình duyệt. Với công cụ đọc thư mục ở phần dưới, bạn có thể yêu cầu nó tạo thẳng tệp trong thư mục môn. Nửa triệu đồng mỗi tháng là khoản đáng cân nhắc với sinh viên. Nếu chỉ hỏi vài khái niệm, hãy thử trọn bài mẫu trên gói miễn phí trước. Khi thường xuyên phải đối chiếu nhiều chương qua nhiều lượt, một gói như ChatGPT Plus cho bạn thêm lựa chọn mô hình suy luận và hạn mức cao hơn. [Quyền lợi ChatGPT Plus](https://help.openai.com/en/articles/6950777-what-is-chatgpt-plus)

## Cài plugin cho Claude Code

1. Tải repo bằng **Code → Download ZIP** rồi giải nén. Tìm thư mục chứa cả `README.md` và `.claude-plugin/marketplace.json`. Ví dụ bên dưới giả sử bạn đặt thư mục này ở `C:/Study/ihons-study-plugin`. Hãy thay bằng đường dẫn thật trên máy.
2. Mở Claude Code tại thư mục môn HRM, đăng nhập bằng gói Claude có quyền dùng Code hoặc tài khoản Claude Console có tín dụng API. Nếu mới bắt đầu, làm theo hướng dẫn cài cho hệ điều hành của bạn. [Cài và đăng nhập Claude Code](https://code.claude.com/docs/en/quickstart)
3. Trong **ô nhập của Claude Code**, gửi lần lượt hai lệnh. Chọn phạm vi cài trong cửa sổ plugin. Có thể mở phiên mới sau khi cài.

```text
/plugin marketplace add C:/Study/ihons-study-plugin
/plugin install ihons@ihons-study
```

Nếu đường dẫn chứa dấu cách, thay dòng đầu bằng `/plugin marketplace add golducker/ihons-study-plugin` để lấy bản công khai. Chọn **Install for you, in this repo only** nếu chỉ muốn dùng trong thư mục môn. Ở terminal, lệnh tương ứng sau khi thêm nguồn là `claude plugin install ihons@ihons-study --scope local`, chạy từ thư mục môn. Phạm vi `project` dành cho cấu hình dùng chung với cả nhóm, còn `user` áp dụng cho mọi thư mục trên máy. Gõ `/ihons:` và chọn một trong các skill bên dưới. Nếu chưa thấy, kiểm tra mục **Installed** bằng `/plugin` rồi mở phiên mới. [Quản lý plugin trong Claude Code](https://code.claude.com/docs/en/plugins/install) · [Cú pháp skill của Claude Code](https://code.claude.com/docs/en/skills)

**Nếu dùng Claude Cowork**, bạn có thể kết nối riêng thư mục môn qua Claude Desktop và yêu cầu đọc tệp hướng dẫn bằng đường dẫn. Ví dụ, sau khi chép `skills/` vào thư mục được kết nối, gõ `Read skills/slide-viva/SKILL.md, then quiz me on the attached HRM notes in English.` Cowork yêu cầu gói Claude đủ điều kiện và ứng dụng desktop phải đang mở để truy cập tệp cục bộ. [Bắt đầu với Claude Cowork](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork)

## Cài cho Codex và Google Antigravity

Cả hai có thể đọc skill từ `.agents/skills/` trong thư mục môn. Giải nén repo như trên, tạo thư mục `.agents` trong thư mục môn rồi chép nguyên thư mục `skills` từ repo vào đó. Giữ cả các tệp phụ bên trong từng thư mục skill. Nếu đã có `.agents/skills/`, chép các thư mục con còn thiếu vào đó. Nếu đã cài một skill cùng tên, kiểm tra phiên bản muốn dùng trước khi thay. Chép thêm `examples/hrm-slides.md` vào thư mục môn với tên `hrm-slides.md` nếu muốn chạy ví dụ ngay.

```text
HRM/
  hrm-slides.md
  .agents/
    skills/
      prompt-kit/SKILL.md
      grill-me/SKILL.md
      caveman/SKILL.md
      ponytail/SKILL.md
      slide-viva/SKILL.md
      humanizer/SKILL.md
```

- **Codex.** Mở thư mục `HRM` bằng Codex CLI hoặc tiện ích Codex trong IDE. Gõ `$` để chọn skill hoặc dùng `/skills` để kiểm tra danh sách. Thử `$slide-viva Read hrm-slides.md. Ask me one staffing question and wait.` Nếu vừa chép xong mà danh sách chưa cập nhật, khởi động lại phiên. Để dùng cho mọi môn, Codex cũng đọc `~/.agents/skills/` của người dùng. [Cài Codex CLI](https://developers.openai.com/codex/cli/) · [Vị trí và cách gọi skill trong Codex](https://learn.chatgpt.com/docs/build-skills)
- **Google Antigravity.** Mở thư mục `HRM` làm workspace. Trong Antigravity App, gõ `/slide-viva Read hrm-slides.md. Ask me one staffing question and wait.` Trong Antigravity CLI, dùng `/skills reload` sau khi chép nếu phiên đang mở. Với Antigravity IDE, kiểm tra **Customizations** ở khung agent. Bạn cũng có thể yêu cầu `Read .agents/skills/slide-viva/SKILL.md and quiz me on hrm-slides.md in English.` Phạm vi dùng model và hạn mức tùy tài khoản. [Cài đặt Antigravity](https://antigravity.google/docs/) · [Vị trí và cách gọi skill theo từng giao diện](https://antigravity.google/docs/skills/)

## Năm thao tác trong video

Các ví dụ dùng cú pháp của **Claude Code**. Với Codex, thay `/ihons:tên-skill` bằng `$tên-skill`. Trong Antigravity App hoặc CLI, dùng `/tên-skill`. Với chat thông thường, dán nội dung tệp skill, thêm tài liệu và gửi phần yêu cầu bằng tiếng Anh. Câu trả lời minh họa có thể khác câu chữ giữa các model.

| Bạn muốn làm gì? | Gõ trong Claude Code | Nhìn vào đâu để biết skill đã làm đúng? |
| --- | --- | --- |
| **Kiểm tra lập luận soft/hard HRM** | `/ihons:grill-me Challenge my claim that any training is soft HRM. Ask one question at a time.` | AI hỏi `What change does Company A expect before it funds a course?` và đợi. Bạn trả lời `It expects a lower cost per order. Its decision leans toward hard HRM.` Rồi AI mới hỏi về Company B. [Mở grill-me](skills/grill-me/SKILL.md) |
| **Lên dàn ý cho file ôn thi** | `/ihons:prompt-kit outline: Plan an HRM guide on soft vs hard HRM and international staffing. Check the slides for gaps.` | Dàn ý gồm `Concepts / Practice / Mock exam` và đánh dấu phần thiếu tài liệu. Khi đã duyệt, gửi `Build this outline as a single HTML file named hrm-review.html.` [Mở Prompt Kit](skills/prompt-kit/SKILL.md) |
| **Rút gọn một lời giải** | Gửi `/ihons:caveman` rồi gửi `Explain why the ASEAN-only search is regiocentric. Use one line.` | `One region. ASEAN-only pool. Regiocentric.` Thuật ngữ học thuật vẫn còn để đối chiếu với slide. [Mở Caveman](skills/caveman/SKILL.md) |
| **Sửa nút bốc đề trong file HTML** | Mở thư mục chứa `hrm-review.html`. Gửi `/ihons:ponytail lite` rồi gửi `Make the “New mock exam” button easier to see.` | Mở file và so sánh trước/sau. Nút dễ đọc hơn. Bấm thử để xác nhận vẫn bốc được đề mới. Nếu dùng chat, gửi kèm mã HTML hiện tại. [Mở Ponytail](skills/ponytail/SKILL.md) |
| **Luyện vấn đáp trước kỳ thi** | `/ihons:slide-viva Quiz me on staffing. Change one detail if I miss.` | `The Thai manager wins a worldwide search. Which policy applies?` Một đáp án đủ ý là `Geocentric, because candidates worldwide were eligible.` Nếu chỉ đáp `He is Thai`, AI hỏi lại về phạm vi tuyển. [Mở Slide Viva](skills/slide-viva/SKILL.md) |

## Prompt Kit giúp gì khi bạn chưa biết phải hỏi thế nào?

“Help me study HRM” là một điểm bắt đầu. Cùng câu đó, AI có thể tóm tắt cả chương, trong khi điều bạn muốn là tập nhận diện *hard HRM* và *soft HRM* trong một tình huống mới. Prompt Kit giúp bạn diễn đạt mục đích, tận dụng tài liệu đã đưa vào và nói rõ kết quả nào sẽ có ích cho mình. Bạn chỉ cần viết yêu cầu ban đầu bằng lời của mình rồi chọn một mẫu. [Mở Prompt Kit](skills/prompt-kit/SKILL.md)

**Dùng `goal` để biến ý định thành một mục tiêu có thể kiểm tra.** Giả sử bạn đã đính kèm ghi chú HRM mẫu và nói trong chat rằng mình hay nhầm hai cách tiếp cận ở slide 1–2. Giờ bạn chỉ cần gõ:

```text
/ihons:prompt-kit goal: Help me study HRM. Prompt only.
```

Một prompt bạn có thể nhận được:

```text
Goal: Help me decide whether a training decision leans toward hard or soft HRM and explain my reasoning.
Context: I mix up the two approaches. Use slides 1 and 2 of my attached HRM notes as the reference.
Done when:
- I have classified the training decisions at Company A and Company B.
- For each decision, I can name one detail from slide 2 that supports my answer.
- I have tried one new case before seeing the answer and checked my reasoning against slide 1.

Before starting, restate my goal in your own words. If you need more context, ask me first.
```

Bạn có thể sửa số tình huống muốn luyện rồi gửi prompt đó để bắt đầu ôn. Đuôi `prompt only` (hoặc `chỉ viết prompt`) yêu cầu skill trả về câu lệnh để bạn đọc và chỉnh. Bỏ đuôi này, AI áp dụng mẫu ngay trong cuộc trò chuyện. Nếu mới nói mỗi “ôn HRM”, bạn có thể điền chủ đề và tài liệu vào chỗ `[…]` mà skill để trống.

**Dùng `deeper` khi đã có đề bài và muốn biết chuyên gia sẽ tiếp cận nó thế nào.** Chẳng hạn, gõ `/ihons:prompt-kit deeper: Help me analyse Company A’s training decision.` AI xét bốn câu hỏi trước khi viết lại đề bài. Một người rành HRM sẽ hỏi thêm điều gì? Họ cần xem tài liệu gốc nào? Họ sẽ dùng phương pháp gì? Ai hoặc bằng chứng nào có thể kiểm tra kết luận? Trong ví dụ này, prompt mới có thể yêu cầu bạn tìm điều kiện phê duyệt khóa học ở slide 2 rồi đối chiếu với định nghĩa ở slide 1. Mẫu dừng sau khi viết lại đề bài để bạn quyết định có dùng hay không.

**Chọn trong 13 mẫu.** Gõ `/ihons:prompt-kit` để xem danh sách. Trong chat miễn phí, dán nội dung skill rồi gõ, chẳng hạn, `Use the goal template. Help me study HRM. Prompt only.`

| Khi bạn cần | Mẫu phù hợp |
| --- | --- |
| Bắt đầu một bài tập | `goal` xác định mục tiêu, bối cảnh và 2–4 tiêu chí hoàn thành. `deeper` viết lại đề bài theo cách chuyên gia sẽ tiếp cận. `outline` lập dàn ý theo từng phần hoặc từng slide để bạn duyệt. |
| Tìm ý tưởng hoặc thử một lập luận | `spread` đề xuất nhiều hướng khác nhau. `challenge` tìm ba phản biện mạnh nhất dựa trên tài liệu bạn gửi. `openings` viết mười cách mở bài để bạn chọn. |
| Theo một bài dài qua nhiều lượt chat | `finish` làm rõ điểm hoàn thành và tình huống cần hỏi bạn. `handoff` chuẩn bị bản bàn giao chi tiết cho chat mới. `restart` tóm tắt cuộc trò chuyện trong mười dòng để tiếp tục nhanh. |
| Kiểm tra tài liệu hoặc thông tin đã lưu | `check-dates` đối chiếu ngày, thứ và hạn nộp. `check-deck` so số trên biểu đồ với bảng dữ liệu. `check-sheet` rà và sửa công thức, số gõ trực tiếp ở ô cần dùng công thức và tham chiếu ô. `memory` giúp bạn duyệt những gì AI ghi nhớ trước khi áp dụng thay đổi. |

## Skill bổ sung cho bài viết tiếng Anh

**Humanizer** giúp biên tập bản nháp sau khi bạn đã có lập luận. Thử với một câu trong bài phân tích HRM. [Mở Humanizer](skills/humanizer/SKILL.md) · [Repo của blader](https://github.com/blader/humanizer)

```text
/ihons:humanizer Edit this sentence for my HRM paper. Keep the claim and its condition intact.
“It is important to note that Company A only approves a training course if it expects the course to reduce cost per order.”
```

Một cách sửa là *“Company A approves training only if it expects the course to reduce cost per order.”* Khi đọc lại, kiểm tra cụm *only if*. Đó là điều kiện để Company A duyệt khóa học, và cũng là chi tiết bạn dùng để bảo vệ lập luận về *hard HRM*.

Trong **Codex**, dùng `$humanizer` trước yêu cầu trên. Trong **Antigravity**, dùng `/humanizer`. Với **ChatGPT, Claude hoặc Gemini bản chat**, dán tệp hướng dẫn của Humanizer vào cuộc trò chuyện rồi gửi yêu cầu tiếng Anh cùng câu cần sửa.

## Prompt ba dòng để dựng file ôn môn khác

Thay tên chủ đề, tài liệu và dạng đề bằng đề cương của lớp. Dòng `Effort` chỉ rõ khâu bạn muốn AI làm kỹ. Nếu đây là tài liệu mẫu, yêu cầu AI tự viết câu luyện tập, rồi thử làm một câu và đối chiếu với slide.

```text
Scope: Use my HRM slides to cover soft and hard HRM and all four international staffing policies.
Effort: Check each concept against the slides, identify the supporting slide or heading, and flag gaps before drafting questions.
Output: One standalone English HTML file with Concepts, Practice, and Mock exam tabs. Generate original practice items and a New mock exam button. Show answers only after I submit.
```

Sản phẩm của **Ban Chuyên môn, Mạng lưới Sinh viên i-Hons**. Thông tin tác giả và giấy phép của các skill có trong bộ công cụ. [Ghi công và giấy phép](THIRD-PARTY-NOTICES.md)
