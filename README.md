# Lịch Bóc Fun Fact

Trang web dạng tờ lịch bóc: mỗi ngày một fun fact tiếng Việt, kèm hình vẽ, phần giải thích "Vì sao vậy?" và lời chúc.

## Các file

| File | Nội dung |
|---|---|
| `index.html` | Toàn bộ giao diện, hình vẽ và lời chúc |
| `facts.json` | Kho fact, mỗi dòng một fact |
| `og-5.png` | Ảnh xem trước khi gửi link qua Zalo, Facebook |
| `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png` | Biểu tượng trên tab trình duyệt và màn hình chính điện thoại |

## Thêm hoặc sửa fact

Mở `facts.json` và thêm một dòng theo mẫu (nhớ dấu phẩy giữa các dòng):

```json
{"c":"Động vật","f":"Câu fact ngắn.","d":"Phần giải thích 2-3 câu.","a":"cat"}
```

- `c`: chủ đề (Động vật, Vũ trụ, Cơ thể, Lịch sử, Việt Nam, Ngôn ngữ, Khoa học, Thực vật, Thực phẩm)
- `f`: câu fact
- `d`: phần "Vì sao vậy?"
- `a`: tên hình vẽ, ví dụ `cat`, `dog`, `moon`, `rocket`, `hat`, `lantern`… (xem danh sách trong `index.html`, mục `const ART`)
- `h` (không bắt buộc): đánh dấu fact nổi bật, số càng nhỏ càng ra sớm. Từ 1/12/2026 thỉnh thoảng trang hiện một fact nổi bật, cách nhau không đều (4 đến 9 ngày, xem `HOT_GAPS` trong `index.html`); khi bấm "Ngày mai" chúng xuất hiện rải rác; khi "Bóc thêm" chúng có khả năng ra gấp 2 lần
- `q` (không bắt buộc): câu đố vui hiện trước fact, dạng `{"q":"Câu hỏi?","o":["Đáp án A","Đáp án B","Đáp án C"],"k":2}`, trong đó `k` là vị trí đáp án đúng (0, 1 hoặc 2)

Sửa ngay trên GitHub (bấm biểu tượng bút chì) rồi bấm **Commit changes**. Trang web sẽ tự cập nhật sau khoảng 1 phút.

## Ngày lễ

Trong `index.html`, mục `SOLAR_HOL` (lễ theo dương lịch) và `LUNAR_HOL` (lễ theo âm lịch, ví dụ `"15-8"` là Rằm tháng Tám). Mỗi ngày lễ có tên `n` và lời chúc riêng `w`.

## Thêm lời chúc

Trong `index.html`, tìm `const WISHES = [` và thêm một dòng mới trong danh sách.

## Chạy thử trên máy

```bash
python3 -m http.server 8000
```

Rồi mở http://localhost:8000 (mở thẳng file `index.html` sẽ không tải được `facts.json`).
