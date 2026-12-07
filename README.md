# Học mọi môn cùng AI · i-Hons Study Plugin

Sáu skill này giúp bạn học với tài liệu của từng môn. Bạn có thể nhờ AI giải thích một khái niệm trong slide, hỏi lại từng bước trong lập luận của mình hoặc tạo đề luyện từ đề cương. Video và các ví dụ bên dưới dùng môn Quản trị nhân lực (HRM) để minh họa. Khi học môn khác, hãy thay slide mẫu bằng tài liệu của lớp và nói rõ phần bạn muốn luyện.

Một *skill* là một bộ hướng dẫn cho AI làm một việc cụ thể. Plugin i-Hons gom sáu skill để bạn có thể cài cả bộ cho thư mục môn học.

## Cài bộ skill trên máy tính

Mở công cụ AI bạn đang dùng và dán câu dưới đây. Với Codex, Claude Code hoặc Antigravity, hãy mở **thư mục môn học** trong ứng dụng trước để AI có chỗ cài skill.

```text
Giúp mình cài bộ skill i-Hons từ https://github.com/golducker/ihons-study-plugin cho thư mục môn học đang mở. Nếu không đọc được link, bảo mình gửi file. Nếu chỉ đang chat, hướng dẫn mình dùng Prompt Kit ngay trong cuộc trò chuyện này. Xong, cho mình thử mẫu goal.
```

Nếu Prompt Kit đã chạy, bạn có thể bắt đầu học. Nếu chưa, chọn mục có tên ứng dụng của bạn bên dưới.

### ChatGPT, Claude hoặc Gemini trên trình duyệt

1. Mở một cuộc trò chuyện mới. Cách này dùng được với cả tài khoản miễn phí và trả phí.
2. Trên trang GitHub này, mở **skills → prompt-kit → SKILL.md**, chọn **Raw**, rồi sao chép nội dung và dán vào chat. Muốn dùng skill khác, chọn thư mục mang tên skill đó.
3. Dán một đoạn bài giảng hoặc dùng nút **+** để gửi slide. Gõ `Use the goal template to rewrite “Help me study this topic.” Prompt only.` Khi thấy **Goal**, **Context** và **Done when**, bạn đã dùng được Prompt Kit trong cuộc trò chuyện này.

### Claude Code

Mở Claude Code trong thư mục môn học bằng tài khoản có quyền dùng Claude Code. Gửi hai lệnh dưới đây, mỗi lần một dòng.

```text
/plugin marketplace add golducker/ihons-study-plugin
/plugin install ihons@ihons-study
```

Chọn **Install for you, in this repo only** để cài riêng cho môn này. Mở lại phiên và gõ `/ihons:prompt-kit goal: Help me study this topic. Prompt only.` Nếu đang dùng Claude Free, bạn có thể làm theo mục trình duyệt ở trên.

### Codex hoặc Google Antigravity

1. Trên GitHub, chọn **Code → Download ZIP**. Trên Windows, nhấp phải tệp ZIP và chọn **Extract All**. Trên Mac, nhấp đúp tệp ZIP.
2. Trong thư mục môn học, tạo thư mục `.agents`. Chép thư mục `skills` vừa giải nén vào đó. Nếu đã có `.agents/skills`, chép sáu thư mục skill con vào bên trong. Kiểm tra bạn thấy `.agents/skills/prompt-kit/SKILL.md`.
3. Mở lại thư mục môn trong ứng dụng. Với **Codex**, gõ `$prompt-kit goal: Help me study this topic. Prompt only.` Với **Antigravity App**, gõ `/prompt-kit goal: Help me study this topic. Prompt only.` Với **Antigravity IDE**, gõ `Use the prompt-kit skill to rewrite my study goal. Prompt only.`

Bạn có thể thử Codex và Antigravity bằng tài khoản cá nhân miễn phí. Hạn mức tùy gói.

### Thử ngay trong chat miễn phí

Nếu đang dùng ChatGPT, Claude hoặc Gemini và muốn thử trước khi cài, hãy sao chép nguyên đoạn dưới đây vào một cuộc trò chuyện mới. Ví dụ này có sẵn cả tài liệu lẫn yêu cầu. Khi ứng dụng hỏi lại, bạn có thể bổ sung điều mình hay nhầm.

```text
My course notes: Hard HRM prioritises business targets. Soft HRM emphasises employee voice and long-term development. Company A approves training only if it expects a lower cost per order. Company B lets employees choose skills for their career paths.

I keep mixing up soft HRM and hard HRM. Rewrite “Help me study HRM” as a prompt with Goal, Context and Done when. Use my notes. Include two things I should be able to do on my own. Give me the prompt only.
```

Bạn sẽ thấy một câu lệnh mới với hai tiêu chí có thể tự kiểm tra, chẳng hạn phân loại được hai công ty và nêu được một dữ kiện cho mỗi lựa chọn. Đọc lại câu lệnh đó, sửa nếu cần rồi gửi nó để bắt đầu học. Đây là cách thử việc viết lại prompt ngay trong chat. Để gọi lại cả bộ skill từ thư mục môn, làm theo mục cài đặt của ứng dụng ở trên.

### Ghi chú mẫu cho các bài thực hành

Bạn đã có slide của lớp thì dùng slide của mình. Nếu muốn làm đúng các ví dụ ở dưới, dán bốn ghi chú giả định sau vào cùng cuộc trò chuyện. Khi dùng ứng dụng làm việc với thư mục, có thể lưu chúng vào một tệp tên `hrm-slides.md` trong thư mục môn học.

```text
Slide 1 — Hard and soft HRM
Hard HRM treats people as a resource to allocate against business targets. Soft HRM emphasises commitment, employee voice and long-term development. A firm can use both.

Slide 2 — Two training decisions
Company A approves training only if it expects the course to reduce cost per order. Company B lets employees choose the skills they need for their career paths. Both companies pay for training.

Slide 3 — Who may apply for a management role abroad?
Ethnocentric: parent-country nationals. Polycentric: host-country nationals.
Regiocentric: candidates from a specified region. Geocentric: qualified people worldwide.
The parent country is where the multinational is headquartered. The host country is where the subsidiary operates.

Slide 4 — Change one fact
A Japanese company hires a Thai manager for its Vietnamese subsidiary. In the first case, only ASEAN candidates may apply. In the second case, qualified candidates worldwide may apply. The same person is hired both times.
```

## Cách gọi và sử dụng sáu skill

Bảng dưới dành cho công cụ đã cài bộ skill. Bạn gõ lệnh vào **ô trò chuyện của AI**.

| Skill | Bạn cần làm gì? | Claude Code | Codex | Antigravity App |
| --- | --- | --- | --- | --- |
| Prompt Kit | Viết lại prompt, chọn mục tiêu hoặc lên dàn ý | `/ihons:prompt-kit` | `$prompt-kit` | `/prompt-kit` |
| Grill Me | Tự bảo vệ một lập luận qua từng câu hỏi | `/ihons:grill-me` | `$grill-me` | `/grill-me` |
| Slide Viva | Luyện vấn đáp từ slide của lớp | `/ihons:slide-viva` | `$slide-viva` | `/slide-viva` |
| Caveman | Rút một khái niệm khó thành câu dễ nhớ | `/ihons:caveman` | `$caveman` | `/caveman` |
| Ponytail | Sửa đúng phần cần sửa trong trang ôn tập | `/ihons:ponytail` | `$ponytail` | `/ponytail` |
| Humanizer | Biên tập câu chữ và giữ nguyên ý của người viết | `/ihons:humanizer` | `$humanizer` | `/humanizer` |

Các khối lệnh bên dưới viết cho Claude Code. Trong Codex và Antigravity App, thay phần đầu bằng lệnh ở cột tương ứng, giữ phần yêu cầu tiếng Anh. Chẳng hạn, trong Codex, gõ `$prompt-kit goal: Help me study HRM. Prompt only.`

**Trong Antigravity IDE**, bạn có thể chỉ thẳng tệp để agent đọc. Đổi tên thư mục skill và phần yêu cầu khi thử bài khác.

```text
Read .agents/skills/prompt-kit/SKILL.md and hrm-slides.md. Use the goal template. Help me study HRM. Prompt only.
```

**Trong ChatGPT, Claude hoặc Gemini bản chat**, cả tài khoản miễn phí và trả phí đều có thể thử bằng cách dán văn bản. Mỗi bài thực hành bên dưới có một câu tiếng Anh để dán trực tiếp vào chat cùng ghi chú mẫu. Nếu đã tải bộ skill về máy, bạn có thể gửi thêm tệp `SKILL.md` của skill tương ứng để AI dùng đầy đủ hướng dẫn. Ví dụ, sau khi đính kèm Prompt Kit và slide, bạn gõ:

```text
Follow the Prompt Kit instructions I attached or pasted. Use my HRM slides as the source. Use the goal template. Help me study HRM. Prompt only.
```

### Prompt Kit · Từ “giúp tôi ôn HRM” đến mục tiêu có thể kiểm tra

Bạn đã đưa vào slide 1 và 2. Hãy cho AI biết mình đang vướng ở đâu bằng một câu, chẳng hạn `I keep mixing up soft HRM and hard HRM.` Sau đó gửi yêu cầu ban đầu, dù câu chữ còn chung chung.

```text
/ihons:prompt-kit goal: Help me study HRM. Prompt only.
```

Với `goal`, Prompt Kit viết rõ bạn học để làm gì, dựa vào tài liệu nào và đến đâu thì coi như làm được. Thêm `prompt only` để đọc và chỉnh câu lệnh trước khi cho AI làm bài. Một kết quả bạn có thể nhận được

```text
Goal: Help me distinguish soft HRM from hard HRM in training decisions.
Context: I mix up these approaches. Use slides 1 and 2 of my HRM notes.
Done when:
1. I can explain one difference using the definition on slide 1.
2. I can classify both training decisions on slide 2 and give one reason for each. Wait for my reasons before showing the answers.
Before starting, restate my goal. Ask me for any missing context.
```

Nếu hai tiêu chí đúng nhu cầu, gửi lại prompt vừa nhận để bắt đầu ôn. Nếu đã có một đề bài nhưng chưa biết một người làm HR sẽ phân tích thế nào, thử mẫu `deeper`.

```text
/ihons:prompt-kit deeper: Help me analyse Company A's training decision using slides 1 and 2.
```

AI xem xét điều chuyên gia sẽ hỏi thêm, tài liệu gốc cần đọc, phương pháp và bằng chứng để kiểm tra kết luận. Một đề bài sau khi viết lại có thể là *“Quote Company A's approval rule from slide 2. Compare it with the definitions on slide 1. Which definition fits, and what further evidence could change your conclusion?”* Bạn có thể dùng đề này để tự làm bài.

Nếu chỉ gõ `/ihons:prompt-kit`, bạn sẽ thấy danh sách mẫu để chọn. Thêm `prompt only` hoặc `chỉ viết prompt` để đọc câu lệnh mới trước khi chạy. Ở chế độ mặc định, AI áp dụng mẫu vào việc bạn giao. Nếu bạn chưa cho biết chủ đề hoặc nguồn tài liệu, skill có thể để `[…]` cho bạn điền.

**Lên dàn ý trước khi dựng trang ôn.** Gửi `/ihons:prompt-kit outline: Plan an HRM guide with Concepts, Practice and Mock exam. Flag gaps in my slides.` Đọc các mục, rồi gửi `Build this outline as a single HTML file named hrm-review.html.` khi đã đồng ý.

**13 mẫu trong Prompt Kit**

| Khi bạn cần | Mẫu phù hợp |
| --- | --- |
| Bắt đầu một bài tập | `goal` xác định mục tiêu, bối cảnh và 2–4 tiêu chí hoàn thành. `deeper` viết lại đề bài theo cách chuyên gia sẽ tiếp cận. `outline` lập dàn ý theo từng phần hoặc từng slide để bạn duyệt. |
| Tìm ý tưởng hoặc thử một lập luận | `spread` đề xuất nhiều hướng khác nhau. `challenge` tìm ba phản biện mạnh nhất dựa trên tài liệu bạn gửi. `openings` viết mười cách mở bài để bạn chọn. |
| Theo một bài dài qua nhiều lượt chat | `finish` làm rõ điểm hoàn thành và tình huống cần hỏi bạn. `handoff` chuẩn bị bản bàn giao chi tiết cho chat mới. `restart` tóm tắt cuộc trò chuyện trong mười dòng để tiếp tục nhanh. |
| Kiểm tra tài liệu hoặc thông tin đã lưu | `check-dates` đối chiếu ngày, thứ và hạn nộp. `check-deck` so số trên biểu đồ với bảng dữ liệu. `check-sheet` rà và sửa công thức, số gõ trực tiếp ở ô cần dùng công thức và tham chiếu ô. `memory` giúp bạn duyệt những gì AI ghi nhớ trước khi áp dụng thay đổi. |

**Thử trong chat.** Sau khi dán ghi chú hoặc bài làm, gửi yêu cầu này.

```text
Rewrite my study request using Goal, Context and Done when. Give me two measurable checks based on the notes above. Return only the new prompt.
```

### Grill Me · Thử sức với lập luận mình vừa viết

Giả sử bạn cho rằng cứ đầu tư đào tạo nhân viên là *soft HRM*. Dùng Grill Me để tìm xem luận điểm này đứng vững ở đâu.

```text
/ihons:grill-me Use slides 1 and 2. Challenge my claim that any company that funds training uses soft HRM. Ask me one question at a time and wait for my answer.
```

- **AI hỏi** “What must training achieve for Company A to approve it?”
- **Bạn đáp** “Company A must expect the course to reduce cost per order.”
- **AI có thể phản hồi** “That is a business target, which supports a hard HRM interpretation. What guides Company B's training choices?”

Lượt hỏi đầu dừng để bạn trả lời. Sau lượt thứ hai, mở slide 2 và sửa lập luận của mình bằng chi tiết phân biệt hai công ty.

**Thử trong chat.** Sau khi dán ghi chú hoặc bài làm, gửi yêu cầu này.

```text
Challenge my claim that all employee training is soft HRM. Use slides 1 and 2. Ask one question at a time and wait for my answer.
```

### Slide Viva · Đổi một dữ kiện để tự kiểm tra

Bạn nhớ tên bốn chính sách tuyển quản lý nhưng hay nhìn quốc tịch của người trúng tuyển để đoán đáp án. Dùng slide 3 làm bảng tra và slide 4 làm đề vấn đáp.

```text
/ihons:slide-viva Use slides 3 and 4 to quiz me on international staffing. Start with the ASEAN-only case. Wait for my answer, cite the slide in your feedback and change one fact if my reasoning is wrong.
```

AI hỏi *“Only ASEAN candidates may apply. A Thai manager is hired. Which staffing policy is this, and why?”* Giả sử bạn đáp *“Geocentric because the hire is Thai.”* AI có thể phản hồi *“Regiocentric. Eligibility is limited to one region (slides 3 and 4). Now the same manager wins, but qualified people worldwide could apply. Which policy applies now?”*

Hãy trả lời trước khi mở slide 4. Ở lượt này, *“Geocentric, because candidates worldwide were eligible”* giải thích được vì sao đổi đáp án dù vẫn là người quản lý ấy.

**Thử trong chat.** Sau khi dán ghi chú hoặc bài làm, gửi yêu cầu này.

```text
Use slides 3 and 4 to quiz me on the ASEAN-only case. Wait for my answer, explain it using the slide, then change one fact and ask again.
```

### Caveman · Rút một lời giải thành một dòng để làm thẻ ôn

Caveman giải thích theo kiểu “người tiền sử”. Skill dùng câu ngắn, từ quen, vẫn giữ thuật ngữ môn học và điều kiện quyết định đáp án. Bật Caveman rồi gửi câu hỏi ở lượt kế tiếp.

```text
/ihons:caveman
```

```text
Use slide 4. Explain the ASEAN-only answer in one line. Keep the HRM term.
```

Một dòng đủ dùng là *“Only ASEAN candidates qualify. One region. Regiocentric.”* Đối chiếu với slide 3 rồi ghi câu này vào mặt sau thẻ ôn. Để trở lại cách giải thích bình thường trong cùng cuộc trò chuyện, gửi:

```text
stop caveman
```

**Thử trong chat.** Sau khi dán ghi chú hoặc bài làm, gửi yêu cầu này.

```text
Explain the ASEAN-only staffing decision from slide 4 in one short line. Use everyday words and keep the HRM term.
```

### Ponytail · Chỉnh một nút trên trang ôn tập

Ponytail giúp giới hạn phần mã AI cần sửa. Giả sử bạn đã có trang ôn HTML và muốn nút tạo đề nổi bật hơn. Nếu chưa có trang để thử, gửi câu này trước:

```text
Create a standalone hrm-review.html with a visible practice question and a “New mock exam” button that cycles between two HRM questions. Use my HRM slides.
```

Mở `hrm-review.html` trong trình duyệt và bấm thử nút. Trong Claude Code, gửi lần lượt hai tin nhắn:

```text
/ihons:ponytail lite
```

```text
Edit hrm-review.html. Make only the “New mock exam” button easier to see by increasing its contrast. Keep its current behaviour.
```

Một thay đổi phù hợp là thêm nền vàng và chữ tối cho nút. Mở lại trang, bấm hai lần và kiểm tra câu hỏi vẫn đổi. Trong chat thường, gửi kèm mã HTML hiện tại. Nếu AI trả về toàn bộ mã mới, lưu thành tệp `.html` để mở thử. Sửa ít mã có thể giúp dùng ít token hơn, mức tiết kiệm phụ thuộc vào công việc và đầu ra.

**Thử trong chat.** Sau khi dán ghi chú hoặc bài làm, gửi yêu cầu này.

```text
I will paste the HTML of my study page. Change only the contrast of the New mock exam button. Keep its current behaviour. Show me the change.
```

### Humanizer · Biên tập một câu tiếng Anh mà vẫn giữ đúng lập luận

Bạn đã viết xong ý chính nhưng câu mở đầu còn dài. Cho Humanizer biết chi tiết nào phải giữ, nhất là điều kiện và dẫn nguồn.

```text
/ihons:humanizer Edit this sentence for my HRM paper. Preserve the condition, metric and citation.
“It is important to note that Company A approves training only if it expects the course to reduce cost per order (slide 2).”
```

Câu cuối sau khi sửa có thể là *“Company A approves training only if it expects the course to reduce cost per order (slide 2).”* So hai bản với slide 2. Cụm *only if* vẫn là điều kiện duyệt khóa học, *cost per order* vẫn là thước đo, và người đọc vẫn lần được về slide để kiểm tra.

**Thử trong chat.** Sau khi dán ghi chú hoặc bài làm, gửi yêu cầu này.

```text
Edit this sentence for clarity. Keep the condition, metric and source: “It is important to note that Company A approves training only if it expects the course to reduce cost per order (slide 2).”
```

## Áp dụng cho môn của bạn

Đổi tên môn, chủ đề và nguồn tài liệu trong câu lệnh. Ví dụ với Kinh tế vi mô, bạn có thể thay việc phân biệt hai cách quản trị nhân lực bằng việc phân biệt **dịch chuyển đường cầu** và **di chuyển dọc theo đường cầu**. Sau đó yêu cầu AI cho hai tình huống để tự vẽ đồ thị và giải thích.

Để dựng một trang ôn cho bất kỳ môn nào, thay phần trong ngoặc vuông rồi gửi ba dòng sau. Dòng `Effort` chỉ rõ việc cần AI làm kỹ.

```text
Scope: Use my [course] slides and exam outline to cover [topics].
Effort: Check each concept against the slides, cite the slide or heading, and flag gaps before drafting practice questions.
Output: Create one standalone English HTML file with Concepts, Practice and Mock exam tabs. Write original practice questions and add a New mock exam button. Reveal answers after I submit.
```

Nếu AI có quyền làm việc với thư mục, yêu cầu nó lưu tệp tại đó. Nếu AI trả mã trong chat, sao chép từ `<!doctype html>` đến `</html>`, dán vào trình soạn văn bản thuần, lưu tên `review.html` với mã hóa UTF-8 rồi nhấp đúp để mở bằng trình duyệt. Trên Windows, chọn **Save as type → All files** nếu Notepad tự thêm đuôi `.txt`. Làm một câu và đối chiếu lời giải với slide của lớp.

Sản phẩm của **Ban Chuyên môn, Mạng lưới Sinh viên i-Hons**. [Tác giả và giấy phép của từng skill](THIRD-PARTY-NOTICES.md)
