# H4X Store

Landing page bán tool/config H4X (Free Fire VN + Vanta Client).

## Cách chỉnh sửa

Mở `index.html`, tìm khối `const SHOP = { ... }` trong `<script>` ở cuối trang:

- `zaloNumber`, `zaloUrl`: số Zalo hiển thị và link `https://zalo.me/<số>`.
- `bank`: `{ bin, stk, holder }` — điền vào để bật VietQR + nút copy STK (tự ẩn đi nếu để trống).
  - Mã BIN: MB=970422, Vietcombank=970436, Techcombank=970407, ACB=970416, TPBank=970423, VietinBank=970415, BIDV=970418.
- `momo`: số Momo nếu muốn hiện dòng Momo.
- Giá và nội dung sản phẩm: sửa trực tiếp trong HTML.

## Deploy

GitHub Pages từ nhánh `main`, thư mục gốc: https://binem123.github.io/h4x-store/

Sau khi sửa: `git add -A && git commit -m "update" && git push` — Pages tự build lại sau ~1 phút.