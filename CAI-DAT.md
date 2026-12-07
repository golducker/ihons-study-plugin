# Cài bộ skill trên máy tính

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
