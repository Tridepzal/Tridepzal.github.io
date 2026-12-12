# Ảnh acc đang bán + cách thêm acc lên web

Mọi acc hiện trên web nằm trong file **`acc.json`** (ở thư mục gốc). Ảnh acc bỏ vào **thư mục này** (`images/acc/`).

## Thêm 1 acc
Khi `acc.json` chỉ có `[]`, web hiện "Sắp có hàng". Muốn thêm acc, dán khối mẫu dưới đây vào giữa hai dấu `[` `]`
(nhiều acc thì cách nhau bằng dấu phẩy), rồi sửa từng ô:

```json
[
  {
    "ma": "GS1011",
    "tieuDe": "Reroll Furina + Nahida",
    "loai": "reroll",
    "server": "Asia",
    "ar": 12,
    "nhanVat5": ["Furina", "Nahida"],
    "vuKhi5": [],
    "nguyenThach": 1600,
    "gia": null,
    "trangThai": "con",
    "anh": ["images/acc/gs1011-1.jpg"],
    "ghiChu": ["Acc trắng thông tin, tự đổi mail & mật khẩu."]
  }
]
```

Các ô:

| Ô | Nghĩa | Ví dụ |
|---|---|---|
| `ma` | Mã acc (khách gửi mã này vào ticket) | `"GS1011"` |
| `mau` | `true` = acc mẫu (hiện chữ MẪU). Acc thật thì **xoá dòng này** hoặc để `false` | `false` |
| `tieuDe` | Tên ngắn hiện trên ô acc | `"Reroll Furina + Nahida"` |
| `loai` | `"reroll"`, `"build"` hoặc `"yeucau"` | `"reroll"` |
| `server` | `"Asia"`, `"America"`, `"Europe"`, `"TW/HK/MO"` | `"Asia"` |
| `ar` | Phiêu Lưu Cấp | `12` |
| `nhanVat5` | Nhân vật 5★ | `["Furina", "Nahida"]` |
| `vuKhi5` | Vũ khí 5★ (không có thì `[]`) | `[]` |
| `nguyenThach` | Số nguyên thạch | `1600` |
| `gia` | Giá (số, không dấu chấm). `null` = hiện "Liên hệ" | `150000` hoặc `null` |
| `trangThai` | `"con"` (còn hàng), `"giu-cho"` (đang giữ), `"da-ban"` (đã bán) | `"con"` |
| `anh` | Đường dẫn ảnh, ảnh đầu là ảnh bìa | `["images/acc/gs1011-1.jpg"]` |
| `ghiChu` | Vài dòng ghi chú | `["Acc trắng thông tin."]` |

Acc thêm **sau cùng** trong file sẽ hiện **đầu tiên** (mới nhất).

## Acc game khác (Steam…)
Xem khối `ST1001` (Black Myth: Wukong) trong `acc.json` làm mẫu. Khác acc Genshin ở các ô:
- `game` (mã ngắn, VD `"wukong"`) + `gameTen` (tên hiện trên web). Có từ 2 game trở lên thì web tự hiện hàng nút lọc "Trò chơi".
- `loai`: `"steam"`, `nenTang`: `"Steam"`.
- `noiBat`: vài điểm nổi bật (hiện thành nhãn xanh). `thongTin`: tối đa 3 cặp `["Tên", "Giá trị"]` hiện thành ô nhỏ.
- `giaGoc`: giá cũ để gạch ngang. Web tự tính % giảm và hiện nhãn SALE.
Không cần các ô `server`, `ar`, `nhanVat5`, `vuKhi5`, `nguyenThach`.

## ⚠️ Tuyệt đối KHÔNG ghi vào acc.json
Email acc, mật khẩu, mã xác minh. Web này **công khai** — ai cũng đọc được file này.
Che thông tin nhạy cảm (UID đầy đủ, mail) trong ảnh trước khi đăng.
