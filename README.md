# AI Gemini Excel Add-in 🤖

Trợ lý AI Gemini tích hợp trong Excel - **Hoàn toàn miễn phí** cho toàn trường.

---

## Hướng dẫn cài đặt

### Bước 1 — Lấy Gemini API Key (miễn phí)
1. Vào https://aistudio.google.com/app/apikey
2. Đăng nhập Google
3. Click **"Create API Key"**
4. Sao chép key lại

---

### Bước 2 — Tạo GitHub repository
1. Đăng ký/đăng nhập https://github.com
2. Click **"New repository"**
3. Đặt tên: `excel-ai-addin`
4. Chọn **Public**
5. Click **"Create repository"**

---

### Bước 3 — Upload files
Upload tất cả các file sau lên repo:
- `taskpane.html`
- `manifest.xml`
- `commands.html`
- 4 icon PNG (icon-16.png, icon-32.png, icon-64.png, icon-80.png)

---

### Bước 4 — Bật GitHub Pages
1. Vào repo → **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: **main** → **/ (root)**
4. Click **Save**
5. Đợi ~2 phút → GitHub Pages URL sẽ hiện ra: `https://YOUR-USERNAME.github.io/excel-ai-addin`

---

### Bước 5 — Cập nhật manifest.xml
Thay tất cả `YOUR-GITHUB-USERNAME` trong file `manifest.xml` bằng tên GitHub của bạn.
Rồi upload lại file `manifest.xml` lên GitHub.

---

### Bước 6 — Deploy cho toàn trường
1. Vào https://admin.microsoft.com
2. **Cài đặt** → **Phần bổ trợ** (Add-ins)
3. Click **"Triển khai phần bổ trợ mới"**
4. Chọn **"Tải lên ứng dụng tùy chỉnh"**
5. Upload file `manifest.xml`
6. Chọn **"Toàn bộ tổ chức"**
7. Deploy!

---

### Bước 7 — User dùng như thế nào
1. Mở Excel → Tab **Home** → Click **✨ AI Gemini**
2. Vào tab **Cài đặt** → Nhập Gemini API Key
3. Bắt đầu dùng!

> ⚠️ Mỗi giáo viên/nhân viên cần tạo API key riêng (miễn phí)
> Giới hạn: 1500 yêu cầu/ngày/key — đủ dùng thoải mái

---

## Tính năng
- 💬 **Chat AI** — Hỏi đáp về Excel bằng tiếng Việt
- 📐 **Tạo công thức** — Mô tả bằng tiếng Việt → AI tạo công thức
- 🔍 **Giải thích công thức** — Paste công thức → AI giải thích chi tiết
- 📥 **Chèn trực tiếp** — Chèn công thức vào ô đang chọn
