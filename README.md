# Teaching skill (`/teach`)

Skill `/teach` biến AI Agent (Antigravity, Claude Code, Cursor, Codex) thành giảng viên hướng dẫn 1 kèm 1. Thay vì đổ ra một bài giải thích dài ngay lượt đầu, AI hỏi nhanh nền tảng của bạn, chia lộ trình từ kiến thức nền (`0.x`) lên phần cốt lõi (`1.x`), giảng từng ý ngắn qua ví dụ đời thường và dừng lại hỏi 1 câu kiểm tra trước khi đi tiếp.

Nội dung skill được tổng hợp từ 6 bộ skill và prompt dạy học mã nguồn mở: `teach` (Matt Pocock), `socratic-tutor` (Jane Street), `coding-tutor` (Every), `Mr. Ranedeer v2.7`, `Elite Course Mastery Tutor` và `Adaptive AI Tutor`.

## Cài đặt

Chọn một trong các cách sau:

Cài qua `npx skills` (dùng chung cho Antigravity, Claude Code, Cursor, Codex):

```powershell
npx skills add https://github.com/DaoDangMinhHoang/Teaching_skill --skill teach
```

Cài qua Antigravity CLI:

```powershell
agy plugin install https://github.com/DaoDangMinhHoang/Teaching_skill
```

Nhờ chính AI tự cài: mở Antigravity, dán link `https://github.com/DaoDangMinhHoang/Teaching_skill` vào khung chat và nhắn *"Cài giúp tôi skill teach từ link này vào cấu hình global"*.

Cài thủ công: tải file ZIP của repo về giải nén, chép thư mục `skills/teach` vào:
- Windows: `C:\Users\<Tên-Máy>\.gemini\config\skills\teach`
- macOS / Linux: `~/.gemini/config/skills/teach`

Sau khi cài xong, mở cuộc trò chuyện mới để lệnh `/teach` xuất hiện trong menu.

## Cách dùng

Gõ `/teach` kèm chủ đề bạn muốn học:

```text
/teach Quy hoạch động để thi thuật toán
/teach React useEffect trên chính dự án đang mở
/teach Xác suất Bayes cho người mất gốc
```

Trong lúc học, bạn có thể nhắn các từ khóa ngắn để đổi cách giảng bất kỳ lúc nào:

- `eli10` hoặc `dễ hơn`: giải thích bằng ẩn dụ đời thường như cho học sinh lớp 5, bỏ thuật ngữ nặng.
- `theory`: đi từ nguyên lý gốc, định nghĩa chuẩn, công thức và sơ đồ.
- `socratic`: chỉ đặt câu hỏi gợi mở từng bước để bạn tự suy ra đáp án.
- `code` hoặc `example`: học qua tình huống thực tế hoặc lấy ví dụ thẳng từ file code trong dự án của bạn.
- `test` hoặc `quiz`: kiểm tra 3 câu tăng dần độ khó (`3/10`, `6/10`, `9/10`) hoặc trắc nghiệm.
- `html`: xuất bài học hiện tại thành trang HTML trực quan kèm bảng tra cứu nhanh (cheat sheet).
- `tiến độ` (`map`), `tiếp` (`next`), `giải luôn` (`tell me`), `lưu` (`save`).

## Cấu trúc thư mục

```text
Teaching_skill/
├── plugin.json
├── README.md
└── skills/
    └── teach/
        ├── SKILL.md
        └── references/
            ├── course-and-exam-mastery.md
            ├── interactive-html-and-code.md
            └── modes-and-testing.md
```
