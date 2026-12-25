# Trả lời S11-P2: Đoán rồi đo — sáu bảng tin của ga tàu

## 1 & 2. Bảng dự đoán và kết quả đo (Google Chrome 159, chế độ thiết bị, ngăn Computed `background-color`)

Quy ước màu trong bảng:
- **trắng**: `#ffffff` (`rgb(255, 255, 255)`)
- **vàng**: `#fff3c4` (`rgb(255, 243, 196)`)

| Bảng | Dự đoán nền ở 390 / 767 / 768 / 1023 / 1024 / 1280 px | Đo được | Đúng/Sai |
|---|---|---|---|
| A | trắng / trắng / vàng / vàng / vàng / vàng | trắng / trắng / vàng / vàng / vàng / vàng | Đúng |
| B | vàng / vàng / trắng / trắng / trắng / trắng | vàng / vàng / trắng / trắng / trắng / trắng | Đúng |
| C | trắng / trắng / vàng / vàng / trắng / trắng | trắng / trắng / vàng / vàng / trắng / trắng | Đúng |
| D | trắng / trắng / trắng / trắng / trắng / trắng | trắng / trắng / trắng / trắng / trắng / trắng | Đúng |
| E | trắng / trắng / trắng / trắng / trắng / trắng | trắng / trắng / trắng / trắng / trắng / trắng | Đúng |
| F | trắng / trắng / trắng / trắng / trắng / trắng | trắng / trắng / trắng / trắng / trắng / trắng | Đúng |

### Giải thích từng bảng
- **Bảng A** (`@media screen and (min-width: 768px)` ở dòng 68): khớp từ `768 px` trở lên nên ở `390, 767` là trắng; ở `768, 1023, 1024, 1280` là vàng.
- **Bảng B** (`@media screen and (max-width: 767px)` ở dòng 74): khớp từ `767 px` trở xuống nên ở `390, 767` là vàng; từ `768` trở lên là trắng.
- **Bảng C** (`@media screen and (min-width: 768px) and (max-width: 1023px)` ở dòng 80): chỉ khớp trong đoạn `[768, 1023]` nên chỉ vàng ở `768` và `1023`; các mức `390, 767, 1024, 1280` đều trắng.
- **Bảng D, E, F**: giữ nguyên màu trắng ở mọi bề rộng vì ba lỗi khác nhau (phân tích chi tiết ở mục 3).

## 3. Các bảng không bao giờ đổi màu, nguyên nhân, cách sửa và kết quả trình kiểm CSS

Có **ba bảng không bao giờ đổi màu** là **Bảng D**, **Bảng E** và **Bảng F**:

1. **Bảng D**
   - **Nguyên nhân:** Dòng 86 viết `@media screen and (min-width: 1024)` bị **thiếu đơn vị `px`** sau con số `1024`. Trong CSS, mọi giá trị độ dài khác `0` đều bắt buộc có đơn vị; điều kiện sai cú pháp nên trình duyệt bỏ qua toàn bộ khối `@media` này.
   - **Cách sửa (1 dòng):** Sửa dòng 86 thành:
     ```css
     @media screen and (min-width: 1024px) {
     ```
   - **Trình kiểm CSS của W3C báo gì với bảng D:** Trình kiểm CSS của W3C (W3C CSS Validator) báo lỗi ở dòng 86 tại điều kiện `min-width: 1024` vì thiếu đơn vị cho giá trị độ dài khác `0` (thông báo lỗi cú pháp/giá trị dạng *Parse Error / Value Error: `min-width` — chỉ số `0` mới được bỏ đơn vị, cần thêm đơn vị đo như `px` sau `1024`*).

2. **Bảng E**
   - **Nguyên nhân:** Khối `@media screen and (min-width: 768px) { .notice-e { background-color: #fff3c4; } }` được đặt ở **đầu tệp** (dòng 1–5), đứng **trước** cả quy tắc `.notice` (dòng 42) và `.notice-e` (dòng 60) đều đặt `background-color: #ffffff;`. Bản thân `@media` **không cộng thêm độ ưu tiên** cho bộ chọn bên trong; các bộ chọn đều có cùng độ ưu tiên `(0, 1, 0)` nên quy tắc viết sau luôn ghi đè nền vàng thành nền trắng ở mọi bề rộng.
   - **Cách sửa:** Đưa khối `@media` của `.notice-e` (dòng 1–5) xuống **cuối tệp CSS** (sau dòng 62, theo đúng thứ tự viết của môn: quy tắc mặc định viết trước, khối `@media` viết sau). Nếu bắt buộc chỉ sửa đúng 1 dòng tại chỗ, có thể đổi bộ chọn ở dòng 2 thành `.board .notice-e {` để độ ưu tiên tăng lên `(0, 2, 0)`, nhưng cách chuẩn và sạch hơn là chuyển khối `@media` xuống sau quy tắc mặc định.

3. **Bảng F**
   - **Nguyên nhân:** Quy tắc nền mặc định ở dòng 64 viết `.board .notice-f { background-color: #ffffff; }` có độ ưu tiên **(0, 2, 0)** (2 lớp), cao hơn bộ chọn `.notice-f` bên trong `@media` ở dòng 93 chỉ có độ ưu tiên **(0, 1, 0)** (1 lớp). Vì `@media` không làm tăng độ ưu tiên, dù đứng cuối tệp, `.notice-f` vẫn thua `.board .notice-f` nên nền luôn giữ màu trắng.
   - **Cách sửa (1 dòng):** Sửa dòng 64 từ `.board .notice-f {` thành `.notice-f {` (đưa về cùng độ ưu tiên `(0, 1, 0)` để quy tắc trong `@media` viết sau thắng khi màn hình từ `1024px` trở lên; hoặc đổi dòng 93 thành `.board .notice-f {`, nhưng nên chọn cách hạ độ ưu tiên ở dòng 64 để mã gọn hơn).

## 4. Viết lại bảng C theo quy ước của môn (Mobile-First)

Theo quy ước của môn học, thiết kế đáp ứng viết theo hướng **Mobile-First**: chỉ dùng `min-width`, sắp xếp các khối `@media` theo thứ tự điểm gãy **tăng dần** và ghi đè lại ở điểm gãy lớn hơn, không gộp `min-width` và `max-width` trong cùng một điều kiện.

Vì `.notice` đã đặt sẵn nền trắng (`#ffffff`) cho màn hình nhỏ (dưới `768px`), ta viết lại cho bảng C thành hai khối `min-width` tăng dần:

```css
@media screen and (min-width: 768px) {
  .notice-c {
    background-color: #fff3c4;
  }
}

@media screen and (min-width: 1024px) {
  .notice-c {
    background-color: #ffffff;
  }
}
```

Cách viết này đảm bảo:
- Dưới `768px` (`390, 767`): giữ nền mặc định màu trắng từ `.notice`.
- Từ `768px` đến dưới `1024px` (`768, 1023`): khối `min-width: 768px` đổi nền thành vàng `#fff3c4`.
- Từ `1024px` trở lên (`1024, 1280`): khối `min-width: 1024px` viết sau ghi đè nền trở lại màu trắng `#ffffff`, không bị khe hở ở các giá trị lẻ như `1023.5px`.
