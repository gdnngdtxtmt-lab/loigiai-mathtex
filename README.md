# Web Lời Giải QR — MathTex

Thư mục tĩnh chứa các trang HTML lời giải chi tiết (`de-<made>.html`, `index.html`) để đẩy lên **GitHub + Vercel**.

## Thiết lập 1 lần duy nhất (2 phút)
1. Vào [github.com/new](https://github.com/new) (tài khoản `pmtuan2609-tuan`), tạo 1 repository mới, ví dụ: `loigiai-mathtex` (chọn **Public** để học sinh quét xem tự do).
2. Vào [vercel.com](https://vercel.com) → **Continue with GitHub** → **Add New... → Project** → chọn repo `loigiai-mathtex` → **Deploy**.
   - Vercel sẽ cấp link dạng: `https://loigiai-mathtex.vercel.app`
3. Mở MathTex (hoặc sửa `\qrbase` trong `TichPhan-Main.tex`):
   - Dán `https://loigiai-mathtex.vercel.app` vào ô **Link gốc QR**.
   - Dán `https://github.com/pmtuan2609-tuan/loigiai-mathtex.git` vào ô **Repo GitHub** và tích **Tự động đẩy GitHub → Vercel**.

Từ các lần xuất đề sau, bấm 1 nút là MathTex tự cập nhật HTML, tự `git push`, sau ~10 giây mọi học sinh có smartphone 4G/Wi-Fi đều quét xem được!
