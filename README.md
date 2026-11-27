# knowledge-vault

Kho kiến thức cá nhân dạng markdown, mở được bằng Obsidian (File → Open folder as vault) và quản lý bằng git.

Ý tưởng: **bạn không tự thêm ghi chú theo kiểu truyền thống.** Bạn trao đổi với agent. Agent hỏi, phản biện, chấm. Khi bạn thật sự hiểu, agent mới tạo ghi chú và gắn vào kho.

## Quy trình một khái niệm

1. **Giải thích:** bạn nói với agent "tôi vừa học X", rồi giải thích bằng lời của mình (không nhìn tài liệu).
2. **Phản biện:** agent hỏi 3-5 câu, chỉ ra chỗ sai hoặc mơ hồ. Bạn sửa và giải thích lại.
3. **Chấm (gate):** agent chấm theo tiêu chí trong `CLAUDE.md`. Chưa đạt thì ghi vào `inbox/` với trạng thái `draft`.
4. **Ghi chú:** đạt thì agent tạo `notes/<khái-niệm>.md` từ lời bạn, gắn liên kết và cập nhật `MOC.md`.
5. **Ôn lại:** đến hạn (`review_due`), agent hỏi lại. Quên thì ghi chú chuyển sang `needs-review`.

## Cấu trúc

```
inbox/       khái niệm đang học, chưa qua cổng chấm
notes/       ghi chú đã qua cổng (mỗi khái niệm một file)
templates/   mẫu ghi chú
reviews/     nhật ký rà soát hằng tuần
logs/        nhật ký chỗ bạn từng sai hoặc mơ hồ, mỗi khái niệm một file (dùng khi ôn lại)
assets/      ảnh dùng trong ghi chú (ghi nguồn ở ghi chú)
docs/        ví dụ và hướng dẫn
MOC.md       bản đồ nội dung (mục lục theo chủ đề)
CLAUDE.md    chỉ dẫn cho agent (tên file này để Claude Code tự đọc)
```

## Cách dùng với agent

Mở thư mục này bằng công cụ agent có quyền truy cập file (ví dụ Claude Code), rồi nói chuyện như bình thường:

- "Tôi vừa xem xong video về backprop, kiểm tra tôi đi."
- "Rà soát tuần này."
- "Khái niệm nào tôi nhắc nhiều mà chưa có ghi chú?"

## Quy tắc vàng

- Ghi chú là lời của **bạn**. Agent không bịa thêm kiến thức.
- Chưa qua cổng thì không vào `notes/`.
- Mỗi tuần một buổi rà soát ngắn, đừng dồn.
