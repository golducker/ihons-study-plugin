# Dùng bộ skill i-Hons trên ứng dụng của bạn

Bạn có thể thử ngay với một câu hỏi của môn mình đang học trong ChatGPT, Claude hoặc Gemini, kể cả trên điện thoại. Nếu học nhiều buổi với cùng một thư mục slide trên máy tính, xem phần **Codex**, **Claude Code** hoặc **Google Antigravity** để gọi lại các skill ở buổi sau.

## Một câu để AI giúp bạn bắt đầu

Mở công cụ bạn đang dùng. Với ứng dụng trên máy tính có quyền làm việc với tệp, hãy mở thư mục môn học trước. Sao chép cả đoạn dưới đây.

```text
Giúp mình cài bộ skill i-Hons từ https://github.com/golducker/ihons-study-plugin cho thư mục môn học đang mở. Nếu không đọc được link, bảo mình gửi file. Nếu chỉ đang chat, hướng dẫn mình dùng Prompt Kit ngay trong cuộc trò chuyện này. Xong, cho mình thử mẫu goal.
```

Nếu công cụ có quyền đọc repo và ghi tệp, kiểm tra tên repo và tên thư mục môn trước khi chấp nhận thao tác cài. Bộ này dùng các tệp hướng dẫn có sẵn, bạn có thể chép thủ công theo các bước bên dưới. Nếu AI yêu cầu bạn chạy mã tải từ mạng, dùng cách chép tệp bên dưới. Trong một cuộc trò chuyện thông thường, gửi link hoặc tệp giúp AI đọc và áp dụng skill trong cuộc trò chuyện ấy. Để kiểm tra skill đã được cài, mở phiên mới tại cùng thư mục và thử lại bằng cú pháp của ứng dụng.

## Lấy tệp lần đầu

- **Thử trên điện thoại hoặc trình duyệt.** Mở [Prompt Kit](skills/prompt-kit/SKILL.md). Trên GitHub, chọn **Raw** nếu có rồi sao chép toàn bộ nội dung. Muốn có tài liệu để AI đọc cùng, mở [slide HRM mẫu](examples/hrm-slides.md) và sao chép phần về Company A và Company B.
- **Tải cả bộ trên máy tính.** Trên trang chính của repo, bấm **Code → Download ZIP**. Trên Windows, vào **Downloads**, nhấp phải tệp ZIP, chọn **Extract All… → Extract**. Trên macOS, nhấp đúp để giải nén. Mở các thư mục bên trong đến khi thấy cả `README.md` và `skills`. Để lấy một skill, mở **skills → prompt-kit → SKILL.md** bằng Notepad hoặc ứng dụng đọc văn bản. Các skill khác cũng có tệp mang tên `SKILL.md`, nên khi cài nhiều skill hãy giữ nguyên từng thư mục con.
- **Chuẩn bị thư mục môn nếu dùng công cụ làm việc với tệp.** Tạo một thư mục tên `HRM` ở nơi dễ tìm như Documents. Chép `examples/hrm-slides.md` từ bộ vừa tải vào đó. Sau này bạn có thể thêm slide của lớp vào cùng thư mục.

## ChatGPT

1. Mở ChatGPT và tạo một chat mới. Nhấn **+** ở ô nhập để chọn tệp hướng dẫn Prompt Kit và slide mẫu. Trên điện thoại, bạn cũng có thể dán nội dung skill rồi dán đoạn slide ở tin nhắn kế tiếp.
2. Gửi câu thử ở cuối trang. Nếu tài khoản Free đã hết lượt đính kèm hoặc ứng dụng từ chối tệp Markdown, dùng cách dán. Plus có hạn mức cao hơn. Nếu bạn có tài khoản ChatGPT Business, Enterprise, Healthcare hoặc Edu đủ điều kiện và được workspace cấp quyền, **Plugins → Skills → Add → Upload from your computer** là nơi tải skill lên để dùng lại. Với tài khoản cá nhân Free hoặc Plus, bạn có thể dùng cách gửi tệp hoặc dán hướng dẫn như trên. [ChatGPT Free](https://help.openai.com/en/articles/9275245-chatgpt-free-tier-faq) · [Quản lý Skills trong ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)

## Claude

1. Mở một chat mới. Chọn **+** để thêm slide. Dán nội dung Prompt Kit hoặc đính kèm tệp nếu được hỗ trợ, rồi gửi câu thử ở cuối trang. Cách này dùng được với Claude Free và các gói trả phí. Pro cho phép dùng nhiều hơn trong mỗi phiên. [Đính kèm tệp trong Claude](https://support.claude.com/en/articles/8241126-upload-files-to-claude) · [Quyền lợi Claude Pro](https://support.claude.com/en/articles/8325606-what-is-the-pro-plan)
2. Muốn Claude nhớ skill cho những lần sau, bạn có thể tải từng skill lên trong giao diện Claude. Nén riêng thư mục `prompt-kit` thành `prompt-kit.zip`, sao cho bên trong có `prompt-kit/SKILL.md`. Trong Claude, vào **Settings → Capabilities**, bật **Code execution and file creation** (một số giao diện ghi **Create and edit files**). Vào **Customize → Skills → + → Create skill → Upload a skill**, chọn file ZIP và bật skill. Tính năng này có cả trên gói Free cá nhân. Nếu dùng tài khoản trường, quyền sử dụng còn phụ thuộc cài đặt của quản trị viên. [Cài skill trong Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

## Gemini

1. Đăng nhập Gemini, mở chat mới, nhấn **Add files (+) → Upload files**, chọn slide mẫu. Dán nội dung Prompt Kit rồi gửi câu thử ở cuối trang. Trên điện thoại, có thể dán cả hai đoạn vào cuộc trò chuyện.
2. Tài khoản miễn phí có thể đính kèm tài liệu trong hạn mức. Các gói Google AI đủ điều kiện có hạn mức cao hơn. Nếu Gemini không đọc được tài liệu từ Drive của trường, tải bản sao được phép dùng về máy rồi chọn **Upload files**, hoặc dán đoạn cần học. [Đính kèm tài liệu và hạn mức của Gemini](https://support.google.com/gemini/answer/14903178?hl=en)

## Codex

1. Trên máy tính, mở Codex trong ứng dụng ChatGPT desktop, tiện ích Codex trong trình soạn thảo, hoặc Codex CLI. Đăng nhập bằng tài khoản ChatGPT rồi mở thư mục `HRM` trên máy. OpenAI cung cấp Codex trên cả gói Free và trả phí, với hạn mức khác nhau. Các bước dưới đây dùng thư mục cục bộ. [Quyền truy cập Codex theo gói](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)
2. Trong `HRM`, tạo thư mục tên `.agents`. Chép nguyên thư mục `skills` từ bộ đã giải nén vào `.agents`. Kiểm tra đường dẫn cuối cùng là `HRM/.agents/skills/prompt-kit/SKILL.md`. Nếu `.agents/skills` đã có sẵn, chỉ chép các thư mục skill còn thiếu vào đó. Trên macOS, nhấn **Cmd + Shift + .** trong Finder để hiện các thư mục bắt đầu bằng dấu chấm.
3. Mở phiên Codex mới trong `HRM`, gõ `$` để chọn **prompt-kit**, rồi gửi câu sau. Nếu chưa thấy skill, kiểm tra xem bạn có lỡ chép thành `skills/skills/prompt-kit` hay đã mở nhầm thư mục môn. [Cài và gọi skills trong Codex](https://learn.chatgpt.com/docs/build-skills)

```text
$prompt-kit goal: Help me study soft and hard HRM using hrm-slides.md. Prompt only.
```

## Claude Code

1. Trên máy tính, mở Claude Code trong thư mục `HRM`. Nếu mới cài, dùng hướng dẫn của Anthropic và đăng nhập bằng gói có Claude Code như Pro, hoặc bằng tài khoản Claude Console đã thiết lập thanh toán API riêng. Nếu đang dùng Claude Free, bạn có thể thử toàn bộ ví dụ bằng cách dán skill ở mục **Claude**. [Bắt đầu với Claude Code](https://code.claude.com/docs/en/quickstart)
2. Trong ô nhập **của Claude Code**, gửi dòng thứ nhất bên dưới. Lệnh này thêm repo i-Hons vào danh sách nguồn plugin. Gửi dòng thứ hai để mở trang cài plugin. Chọn **Install for you, in this repo only** nếu muốn dùng riêng trong thư mục môn. Nếu Claude Code đề nghị tải lại danh sách plugin, làm theo thông báo hoặc mở phiên mới trong cùng thư mục. [Cài plugin và chọn phạm vi](https://code.claude.com/docs/en/plugins/install)

```text
/plugin marketplace add golducker/ihons-study-plugin
/plugin install ihons@ihons-study
```

3. Nếu đã tải ZIP và muốn dùng bản trên máy, ở dòng thứ nhất hãy thay `golducker/ihons-study-plugin` bằng đường dẫn thư mục chứa `.claude-plugin/marketplace.json`, chẳng hạn `C:/Study/ihons-study-plugin-main`. Sau khi cài, gõ `/ihons:` để thấy các skill rồi gửi câu này. [Nguồn plugin từ thư mục trên máy](https://code.claude.com/docs/en/plugins/install)

```text
/ihons:prompt-kit goal: Help me study soft and hard HRM using hrm-slides.md. Prompt only.
```

## Google Antigravity

1. Trên máy tính, mở ứng dụng Antigravity và mở thư mục `HRM` làm workspace. Tài khoản Google cá nhân có gói miễn phí. Quyền dùng mô hình và hạn mức phụ thuộc gói Google AI; tài khoản Google Workspace của trường có điều kiện riêng. [Các gói Google Antigravity](https://antigravity.google/docs/plans)
2. Tạo `HRM/.agents` rồi chép thư mục `skills` từ bộ đã giải nén vào đó để có `HRM/.agents/skills/prompt-kit/SKILL.md`. Nếu đã làm mục **Codex** trong cùng thư mục `HRM`, Antigravity có thể đọc ngay bộ đó. Mở lại thư mục môn nếu phiên đang mở từ trước. [Vị trí thư mục skill](https://codelabs.developers.google.com/getting-started-with-antigravity-skills)
3. Trong **Antigravity App**, gõ `/prompt-kit` ở ô nhắn và gửi câu bên dưới. Với **Antigravity IDE**, mở **Customizations** trong bảng agent để kiểm tra skill đã xuất hiện, sau đó yêu cầu `Use the prompt-kit skill` kèm bài tập. [Gọi skill trong Antigravity App và IDE](https://antigravity.google/docs/skills/)

```text
/prompt-kit goal: Help me study soft and hard HRM using hrm-slides.md. Prompt only.
```

## Thử trong một phút

Trong **ChatGPT, Claude hoặc Gemini**, sau khi gửi nội dung skill và slide mẫu, nhập câu này.

```text
Use the attached Prompt Kit instructions and HRM notes. Use the goal template: Help me study soft and hard HRM. Prompt only.
```

Bạn sẽ nhận một **prompt tiếng Anh để đọc và sửa**. Tìm ba mục **Goal**, **Context** và **Done when**. Mục cuối có 2–4 tiêu chí bạn có thể tự kiểm tra, chẳng hạn *“For each company, I can identify one detail from the slide that supports my classification.”* Sau đó, gửi chính prompt vừa nhận để bắt đầu ôn. Nếu AI giảng ngay bài HRM, kiểm tra xem bạn đã gửi đúng tệp trong `skills/prompt-kit/` và thêm `Prompt only` ở cuối câu chưa.

Xem thêm ví dụ hỏi đáp, làm đề thử và biên tập bài viết trong [hướng dẫn thực hành cả sáu skill](CACH-DUNG.md).

