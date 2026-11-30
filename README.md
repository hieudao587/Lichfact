# Lịch Bóc Fun Fact

Trang web dạng tờ lịch bóc: mỗi ngày một fun fact tiếng Việt, kèm hình vẽ, phần giải thích "Vì sao vậy?" và lời chúc.

## Các file

| File | Nội dung |
|---|---|
| `index.html` | Toàn bộ giao diện, hình vẽ và lời chúc |
| `facts.json` | Kho fact, mỗi dòng một fact |

## Thêm hoặc sửa fact

Mở `facts.json` và thêm một dòng theo mẫu (nhớ dấu phẩy giữa các dòng):

```json
{"c":"Động vật","f":"Câu fact ngắn.","d":"Phần giải thích 2-3 câu.","a":"cat"}
```

- `c`: chủ đề (Động vật, Vũ trụ, Cơ thể, Lịch sử, Việt Nam, Ngôn ngữ, Khoa học, Thực vật, Thực phẩm)
- `f`: câu fact
- `d`: phần "Vì sao vậy?"
- `a`: tên hình vẽ, ví dụ `cat`, `dog`, `moon`, `rocket`, `hat`, `lantern`… (xem danh sách trong `index.html`, mục `const ART`)

Sửa ngay trên GitHub (bấm biểu tượng bút chì) rồi bấm **Commit changes**. Trang web sẽ tự cập nhật sau khoảng 1 phút.

## Thêm lời chúc

Trong `index.html`, tìm `const WISHES = [` và thêm một dòng mới trong danh sách.

## Chạy thử trên máy

```bash
python3 -m http.server 8000
```

Rồi mở http://localhost:8000 (mở thẳng file `index.html` sẽ không tải được `facts.json`).
