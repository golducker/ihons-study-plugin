# Học mọi môn cùng AI · i-Hons Study Plugin

Bộ sáu skill giúp bạn viết prompt, luyện vấn đáp, kiểm tra lập luận và sửa bài của chính mình.

---

<a id="cai-dat"></a>

## 1. Cài đặt trên máy tính

### Dùng Codex, Claude Code hoặc Antigravity

Mở thư mục môn học trong ứng dụng bạn đang dùng, rồi dán câu này vào ô chat:

```text
Hãy cài cả sáu skill từ https://github.com/golducker/ihons-study-plugin cho thư mục môn học đang mở. Dùng cách cài phù hợp với ứng dụng của mình. Khi xong, cho mình biết đã cài những skill nào và cách gọi Prompt Kit.
```

Để kiểm tra, mở lại thư mục môn trong phiên mới rồi gõ `$prompt-kit` ở **Codex**, `/ihons:prompt-kit` ở **Claude Code**, hoặc `/prompt-kit` ở **Antigravity App**. Trong **Antigravity IDE**, gõ `Use the prompt-kit skill`.

**Nếu AI chưa cài được:**

- **Claude Code:** gửi lần lượt `/plugin marketplace add golducker/ihons-study-plugin` và `/plugin install ihons@ihons-study`, rồi chọn **Install for you, in this repo only**.
- **Codex hoặc Antigravity:** tải và giải nén repo theo bước 1 bên dưới. Trong thư mục môn, tạo thư mục `.agents` rồi chép cả thư mục `skills` vừa giải nén vào đó. Kiểm tra có tệp `.agents/skills/prompt-kit/SKILL.md`.

---

### Dùng ChatGPT, Claude hoặc Gemini trên trình duyệt

Cách này dùng được với tài khoản miễn phí và trả phí.

1. [Tải bộ ZIP](https://github.com/golducker/ihons-study-plugin/archive/refs/heads/main.zip), hoặc bấm nút xanh **Code → Download ZIP** phía trên danh sách tệp. Vào thư mục **Downloads**. Trên Windows, nhấp phải tệp vừa tải, chọn **Extract All → Extract**. Trên Mac, nhấp đúp tệp ZIP.
2. Trong một chat mới, bấm **+** cạnh ô nhập. Chọn **Add photos & files** trên ChatGPT, **Add files or photos** trên Claude, hoặc **Upload files** trên Gemini. Mở thư mục vừa giải nén → **imports** → chọn **iHons-Study-Skills.txt**. Tệp này chứa cả sáu skill.
3. Gửi `Hãy dùng Prompt Kit trong tệp đính kèm để giúp tôi viết lại yêu cầu tiếp theo.` Sau đó nhập yêu cầu của bạn. Để đổi skill, gọi tên skill mới trong cùng cuộc trò chuyện. Khi mở chat mới, đính kèm lại tệp TXT. Nếu hết lượt tải tệp, mở tệp TXT, sao chép phần của skill cần dùng và dán vào chat.

**Muốn lưu một skill trong Claude để dùng ở những chat sau?** Vào **Settings → Capabilities**, bật **Code execution and file creation** (hoặc **Create and edit files**). Vào **Customize → Skills → + → Create skill → Upload a skill**. Trong **imports**, chọn ZIP mang tên skill, chẳng hạn **prompt-kit.zip**, rồi bật skill đó.

[Đính kèm tệp trong ChatGPT](https://help.openai.com/en/articles/8555545-uploading-files-and-audio-to-chatgpt) · [Nhập skill vào Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) · [Đính kèm tệp trong Gemini](https://support.google.com/gemini/answer/14903178?hl=en)

---

<a id="cach-dung"></a>

## 2. Cách dùng sáu skill

Ví dụ bên dưới dùng **Claude Code**. Trong **Codex**, đổi `/ihons:tên-skill` thành `$tên-skill`. Trong **Antigravity App**, dùng `/tên-skill`. Trong **Antigravity IDE**, yêu cầu AI dùng skill theo tên. Với **ChatGPT, Claude hoặc Gemini** bản chat, sau khi đính kèm tệp TXT, gọi tên skill bằng lời thường. Ví dụ: `Dùng Caveman trong tệp đã gửi. Giải thích chi phí cơ hội bằng một câu.`

### Prompt Kit

Biến một yêu cầu chung chung thành prompt rõ mục tiêu. Gõ `/ihons:prompt-kit` để xem danh sách, hoặc `/ihons:prompt-kit tên-mẫu: yêu cầu`. Mặc định AI thực hiện mẫu. Thêm `prompt only` nếu bạn muốn đọc và sửa prompt trước.

| Việc cần làm | Mẫu |
| --- | --- |
| Bắt đầu | `goal` xác định mục tiêu và 2–4 tiêu chí hoàn thành. `deeper` viết lại đề bài theo cách chuyên gia chọn nguồn, phương pháp và kiểm chứng. `outline` lập dàn ý để duyệt. |
| Phát triển ý | `spread` đề xuất nhiều hướng khác nhau. `challenge` phản biện lập luận dựa trên tài liệu. `openings` viết mười cách mở đầu. |
| Tiếp tục việc dài | `finish` chốt điều kiện hoàn thành. `handoff` bàn giao cho chat mới. `restart` tóm tắt trong mười dòng để tiếp tục. |
| Rà soát | `check-dates` kiểm tra ngày và hạn nộp. `check-deck` đối chiếu biểu đồ với bảng số liệu. `check-sheet` rà và sửa công thức, tham chiếu ô. `memory` cho bạn duyệt thông tin AI đã ghi nhớ. |

```text
/ihons:prompt-kit goal: Help me understand opportunity cost. Prompt only.
```

**Ví dụ kết quả**

```text
Goal: Help me identify opportunity cost in a decision.
Context: Use a choice between two electives.
Done when: I can name the next-best alternative and explain what I give up.
```

---

### Ponytail

Giúp AI sửa đúng phần mã cần thiết và có thể tiết kiệm token. Gõ `/ihons:ponytail` để bật, hoặc thêm một mức sau lệnh. `lite` làm theo yêu cầu và gợi ý cách đơn giản hơn. `full` (mặc định) chọn thay đổi nhỏ nhất giải quyết đủ việc. `ultra` còn hỏi lại về phần có thể bỏ. Tắt bằng `/ihons:ponytail off`, `stop ponytail` hoặc `normal mode`.

```text
/ihons:ponytail full
```

Gửi tiếp `Change only the text of <button>Go</button> to “Start quiz”.`

**Ví dụ kết quả** · `<button>Start quiz</button>`.

---

### Humanizer

Gõ `/ihons:humanizer` kèm đoạn cần sửa. AI biên tập câu chữ cho tự nhiên và giữ ý của người viết.

```text
/ihons:humanizer Rewrite this sentence plainly: “It is important to note that sales fell by 8%.”
```

**Ví dụ kết quả** · “Sales fell by 8%.”

---

### Grill Me

Gõ `/ihons:grill-me` kèm ý tưởng, kế hoạch hoặc lập luận còn mơ hồ để AI phỏng vấn kỹ. Với kế hoạch, AI hỏi theo từng vòng. Thêm `Ask one question at a time.` để AI hỏi từng câu rồi chờ bạn.

```text
/ihons:grill-me I want to study why students skip lectures. Ask one question at a time.
```

**Ví dụ kết quả** · AI hỏi “Which group of students do you want to study?” rồi chờ bạn trả lời.

---

### Slide Viva

Gõ `/ihons:slide-viva` kèm chủ đề và slide hoặc đoạn trích của bạn. AI hỏi từng câu, nhận xét dựa trên slide và đổi một dữ kiện nếu bạn trả lời sai. Gõ `Recap` để ôn lại hoặc `Stop` để dừng.

```text
/ihons:slide-viva Slide 3: A variable cost changes with output. Quiz me on this concept.
```

**Ví dụ kết quả** · “A bakery buys more flour as it makes more bread. What type of cost is the flour?”

---

### Caveman

Gõ `/ihons:caveman` để AI giải thích theo “ngôn ngữ người tiền sử”, a.k.a. dễ hiểu nhất có thể. Chế độ này giữ thuật ngữ và điều kiện quan trọng. Hỏi `Is Caveman on?` để kiểm tra. Gõ `stop caveman` hoặc `normal mode` để tắt.

```text
/ihons:caveman Explain opportunity cost in one line.
```

**Ví dụ kết quả** · “Opportunity cost is the value of the best alternative you give up.”

---

Sản phẩm của **Ban Chuyên môn, Mạng lưới Sinh viên i-Hons**. [Ghi công và giấy phép](THIRD-PARTY-NOTICES.md)
