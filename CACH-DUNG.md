# Cách dùng sáu skill cho môn bạn đang học

Mỗi ví dụ dùng [bốn slide HRM mẫu](examples/hrm-slides.md) để bạn có thể thử ngay và đối chiếu kết quả. Để áp dụng cho môn của mình, hãy thay tên chủ đề trong câu lệnh và dùng slide, bài tập hoặc đề cương của lớp. Nếu bạn đang dùng AI trong thư mục môn học, chép tệp `hrm-slides.md` vào thư mục đang mở. Nếu đang chat, đính kèm tệp hoặc dán phần slide cần dùng.

## Chọn đúng cách gọi skill

Bảng dưới dành cho công cụ đã cài bộ skill. Bạn gõ lệnh vào **ô trò chuyện của AI**. Nếu mới dùng lần đầu, xem [hướng dẫn cài đặt](CAI-DAT.md).

| Tệp hướng dẫn | Claude Code | Codex | Antigravity App |
| --- | --- | --- | --- |
| [Prompt Kit](skills/prompt-kit/SKILL.md) | `/ihons:prompt-kit` | `$prompt-kit` | `/prompt-kit` |
| [Grill Me](skills/grill-me/SKILL.md) | `/ihons:grill-me` | `$grill-me` | `/grill-me` |
| [Slide Viva](skills/slide-viva/SKILL.md) | `/ihons:slide-viva` | `$slide-viva` | `/slide-viva` |
| [Caveman](skills/caveman/SKILL.md) | `/ihons:caveman` | `$caveman` | `/caveman` |
| [Ponytail](skills/ponytail/SKILL.md) | `/ihons:ponytail` | `$ponytail` | `/ponytail` |
| [Humanizer](skills/humanizer/SKILL.md) | `/ihons:humanizer` | `$humanizer` | `/humanizer` |

Các khối lệnh bên dưới viết cho Claude Code. Trong Codex và Antigravity App, thay phần đầu bằng lệnh ở cột tương ứng, giữ phần yêu cầu tiếng Anh. Chẳng hạn, trong Codex, gõ `$prompt-kit goal: Help me study HRM. Prompt only.`

**Trong Antigravity IDE**, bạn có thể chỉ thẳng tệp để agent đọc. Đổi tên thư mục skill và phần yêu cầu khi thử bài khác.

```text
Read .agents/skills/prompt-kit/SKILL.md and hrm-slides.md. Use the goal template. Help me study HRM. Prompt only.
```

**Trong ChatGPT, Claude hoặc Gemini bản chat**, cả tài khoản miễn phí và trả phí đều có thể thử bằng cách dán văn bản. Mở liên kết tệp hướng dẫn trong bảng, chọn **Raw** nếu đang ở GitHub, rồi sao chép nội dung hoặc đính kèm tệp. Thêm slide và gửi câu dưới đây. Ở các bài sau, đổi tên skill và thay câu cuối bằng việc mình cần làm.

```text
Follow the Prompt Kit instructions I attached or pasted. Use my HRM slides as the source. Use the goal template. Help me study HRM. Prompt only.
```

## Prompt Kit · Từ “giúp tôi ôn HRM” đến mục tiêu có thể kiểm tra

Bạn đã đưa vào slide 1 và 2. Hãy cho AI biết mình đang vướng ở đâu bằng một câu, chẳng hạn `I keep mixing up soft HRM and hard HRM.` Sau đó gửi yêu cầu ban đầu, dù câu chữ còn chung chung.

```text
/ihons:prompt-kit goal: Help me study HRM. Prompt only.
```

Với `goal`, Prompt Kit viết rõ bạn học để làm gì, dựa vào tài liệu nào và đến đâu thì coi như làm được. Thêm `prompt only` để đọc và chỉnh câu lệnh trước khi cho AI làm bài. Một kết quả có thể là:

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

AI xem xét điều chuyên gia sẽ hỏi thêm, tài liệu gốc cần đọc, phương pháp và bằng chứng để kiểm tra kết luận. Một đề bài sau khi viết lại có thể là *“Quote Company A's approval rule from slide 2. Compare it with the definitions on slide 1. Which definition fits, and what further evidence could change your conclusion?”* Bạn có thể dùng đề này để tự làm bài. Xem [danh sách 13 mẫu Prompt Kit](README.md) khi cần lập dàn ý, phản biện hoặc kiểm tra số liệu.

## Grill Me · Thử sức với lập luận mình vừa viết

Giả sử bạn cho rằng cứ đầu tư đào tạo nhân viên là *soft HRM*. Dùng Grill Me để tìm xem luận điểm này đứng vững ở đâu.

```text
/ihons:grill-me Use slides 1 and 2. Challenge my claim that any company that funds training uses soft HRM. Ask me one question at a time and wait for my answer.
```

- **AI hỏi** “What must training achieve for Company A to approve it?”
- **Bạn đáp** “Company A must expect the course to reduce cost per order.”
- **AI có thể phản hồi** “That is a business target, which supports a hard HRM interpretation. What guides Company B's training choices?”

Lượt hỏi đầu dừng để bạn trả lời. Sau lượt thứ hai, mở slide 2 và sửa lập luận của mình bằng chi tiết phân biệt hai công ty.

## Slide Viva · Đổi một dữ kiện để tự kiểm tra

Bạn nhớ tên bốn chính sách tuyển quản lý nhưng hay nhìn quốc tịch của người trúng tuyển để đoán đáp án. Dùng slide 3 làm bảng tra và slide 4 làm đề vấn đáp.

```text
/ihons:slide-viva Use slides 3 and 4 to quiz me on international staffing. Start with the ASEAN-only case. Wait for my answer, cite the slide in your feedback and change one fact if my reasoning is wrong.
```

AI hỏi *“Only ASEAN candidates may apply. A Thai manager is hired. Which staffing policy is this, and why?”* Giả sử bạn đáp *“Geocentric because the hire is Thai.”* AI có thể phản hồi *“Regiocentric. Eligibility is limited to one region (slides 3 and 4). Now the same manager wins, but qualified people worldwide could apply. Which policy applies now?”*

Hãy trả lời trước khi mở slide 4. Ở lượt này, *“Geocentric, because candidates worldwide were eligible”* giải thích được vì sao đổi đáp án dù vẫn là người quản lý ấy.

## Caveman · Rút một lời giải thành một dòng để làm thẻ ôn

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

## Ponytail · Chỉnh một nút trên trang ôn tập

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

## Humanizer · Biên tập một câu tiếng Anh mà vẫn giữ đúng lập luận

Bạn đã viết xong ý chính nhưng câu mở đầu còn dài. Cho Humanizer biết chi tiết nào phải giữ, nhất là điều kiện và dẫn nguồn.

```text
/ihons:humanizer Edit this sentence for my HRM paper. Preserve the condition, metric and citation.
“It is important to note that Company A approves training only if it expects the course to reduce cost per order (slide 2).”
```

Câu cuối sau khi sửa có thể là *“Company A approves training only if it expects the course to reduce cost per order (slide 2).”* So hai bản với slide 2. Cụm *only if* vẫn là điều kiện duyệt khóa học, *cost per order* vẫn là thước đo, và người đọc vẫn lần được về slide để kiểm tra.
