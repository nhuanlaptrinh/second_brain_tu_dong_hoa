---
type: guide
status: active
tags:
  - huong-dan
---

# Cách Dùng Vault Ý Tưởng

## Bước 1: Ghi nhanh

Mở [[01_inbox/_inbox|Inbox]] và ghi một dòng ngắn.

Ví dụ:

```markdown
- [ ] Dự án học lập trình nhanh với AI
```

## Bước 2: Biến thành note ý tưởng

Nếu ý tưởng đó đáng giữ, tạo một note mới trong thư mục `02_y_tuong`.

Một note ý tưởng chỉ cần 3 phần:

1. Ý tưởng gốc
2. Vì sao đáng làm?
3. Bước tiếp theo

## Bước 3: Cho chatbot nhớ

Nếu muốn chatbot đọc được ý tưởng này, thêm tag:

```yaml
tags:
  - idea
  - chatbot-ready
```

Sau đó ra lệnh cho OpenClaw đọc thư mục:

```text
D:\00.Demo\59.Demo59\second_brain_tu_dong_hoa\02_y_tuong
```

Ví dụ lệnh Telegram:

```text
Đọc thư mục ý tưởng D:\00.Demo\59.Demo59\second_brain_tu_dong_hoa\02_y_tuong, ưu tiên các note có tag chatbot-ready, rồi cho tôi biết ý tưởng nào đáng phát triển nhất.
```
