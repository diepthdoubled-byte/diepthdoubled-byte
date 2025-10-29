# Click Game - Telegram Mini App

Một game HTML đơn giản được thiết kế để chạy như Telegram Mini App.

## Tính năng

- 🎮 Game click trong 5 giây
- 👤 Hiển thị tên user từ Telegram
- 🏆 Tính điểm dựa trên số lần click
- 📤 Gửi kết quả về Telegram
- 📱 Responsive design cho mobile
- ✨ Hiệu ứng visual đẹp mắt

## Cách triển khai

### 1. Host trên GitHub Pages (Khuyến nghị)

#### Bước 1: Tạo repository trên GitHub
1. Truy cập [GitHub](https://github.com) và đăng nhập
2. Click nút **"New"** để tạo repository mới
3. Đặt tên repository (ví dụ: `telegram-click-game`)
4. Chọn **Public** (GitHub Pages miễn phí chỉ với repo public)
5. Check ✅ **"Add a README file"**
6. Click **"Create repository"**

#### Bước 2: Upload files lên GitHub
1. Trong repository vừa tạo, click **"Add file"** → **"Upload files"**
2. Kéo thả hoặc chọn các file:
   - `index.html`
   - `manifest.json`
3. Scroll xuống, nhập commit message: "Add Telegram Mini App game"
4. Click **"Commit changes"**

#### Bước 3: Kích hoạt GitHub Pages
1. Trong repository, click tab **"Settings"**
2. Scroll xuống phần **"Pages"** ở sidebar trái
3. Trong **"Source"**, chọn **"Deploy from a branch"**
4. Chọn branch **"main"** (hoặc **"master"**)
5. Chọn folder **"/ (root)"**
6. Click **"Save"**

#### Bước 4: Lấy URL của game
1. Sau vài phút, GitHub sẽ tạo URL dạng:
   ```
   https://[username].github.io/[repository-name]/
   ```
   Ví dụ: `https://johndoe.github.io/telegram-click-game/`

2. Test URL này trong browser để đảm bảo game hoạt động

#### Bước 5: Cập nhật repository (nếu cần)
```bash
# Clone repository về máy local
git clone https://github.com/[username]/[repository-name].git
cd [repository-name]

# Thực hiện thay đổi
# Copy các file game vào folder

# Commit và push
git add .
git commit -m "Update game files"
git push origin main
```

### 1.1. Host trên các platform khác
- **Netlify**: Kéo thả folder vào netlify.app
- **Vercel**: Import từ GitHub repository  
- **GitHub Codespaces**: Sử dụng live server extension

### 1.2. Test local trước khi deploy (Tùy chọn)
```bash
# Cài đặt live-server (cần Node.js)
npm install -g live-server

# Chạy local server
cd d:\PersonalProjects\TelegramMiniApp\testgame
live-server --port=8080

# Hoặc dùng Python
python -m http.server 8080

# Hoặc dùng PHP
php -S localhost:8080
```
⚠️ **Lưu ý**: Telegram chỉ chấp nhận HTTPS, nên test local chỉ để kiểm tra giao diện

### 2. Tạo Telegram Bot

#### Bước 1: Tạo bot với BotFather
1. Mở Telegram và tìm kiếm **@BotFather**
2. Gửi lệnh `/start` để bắt đầu
3. Gửi lệnh `/newbot` để tạo bot mới
4. Nhập tên hiển thị cho bot (ví dụ: "Click Game Bot")
5. Nhập username cho bot (phải kết thúc bằng "bot", ví dụ: "clickgame123_bot")
6. **Lưu lại Bot Token** được BotFather cung cấp

#### Bước 2: Thiết lập Mini App
1. Gửi lệnh `/newapp` cho @BotFather
2. Chọn bot vừa tạo từ danh sách
3. Nhập tên app: "Click Game"
4. Nhập mô tả: "Game click trong 5 giây để ghi điểm"
5. **Nhập URL GitHub Pages** (từ bước 1): 
   ```
   https://[username].github.io/[repository-name]/
   ```
6. Upload ảnh icon cho app (512x512 px, định dạng PNG/JPG)

#### Bước 3: Thiết lập Menu Button (Tùy chọn)
1. Gửi lệnh `/mybots` cho @BotFather
2. Chọn bot của bạn
3. Chọn **"Bot Settings"** → **"Menu Button"**
4. Chọn **"Configure menu button"**
5. Nhập text: "🎮 Chơi Game"
6. Chọn **"Mini App"** và chọn app vừa tạo

### 3. Test và sử dụng

#### Test Mini App
1. Tìm bot của bạn trên Telegram
2. Gửi `/start` hoặc click Menu Button
3. Game sẽ mở trong Telegram
4. Test các tính năng:
   - Hiển thị tên user
   - Gameplay 5 giây
   - Gửi kết quả về bot

#### Chia sẻ game
- Gửi link bot cho bạn bè: `https://t.me/[bot_username]`
- Hoặc chia sẻ trực tiếp trong Telegram

## Cấu trúc file

```
testgame/
├── index.html          # File game chính
├── manifest.json       # Web app manifest
└── README.md          # Hướng dẫn này
```

## Tính năng game

1. **Màn hình chào mừng**: Hiển thị tên user từ Telegram
2. **Gameplay**: 5 giây để click button càng nhiều càng tốt
3. **Kết thúc**: Hiển thị điểm số và gửi kết quả về Telegram
4. **Chia sẻ**: Có thể chia sẻ kết quả với bạn bè

## Telegram Web App API được sử dụng

- `tg.ready()`: Khởi tạo app
- `tg.expand()`: Mở rộng toàn màn hình
- `tg.initDataUnsafe.user`: Lấy thông tin user
- `tg.sendData()`: Gửi dữ liệu về bot
- `tg.showAlert()`: Hiển thị thông báo
- `tg.MainButton`: Nút chính của Telegram

## Lưu ý quan trọng

### GitHub Pages
- ✅ **Miễn phí** và hỗ trợ HTTPS tự động
- ✅ **Tên miền tin cậy** - Telegram không block
- ✅ **CDN toàn cầu** - tốc độ nhanh
- ⚠️ Repository phải **Public** (cho plan miễn phí)
- ⚠️ Có thể mất **5-10 phút** để deploy lần đầu

### Telegram Mini App
- 🔒 **Bắt buộc HTTPS** - HTTP sẽ không hoạt động
- 🌐 **Domain phải được trust** - GitHub Pages được recommend
- 📱 **Responsive design** - Game tự động adapt mobile/desktop
- 🔄 **Real-time data** - Kết quả gửi về bot ngay lập tức

### Troubleshooting
- **Game không mở**: Kiểm tra URL có HTTPS và accessible
- **Không lấy được tên user**: Đảm bảo đã include Telegram Web App script
- **Không gửi được data**: Kiểm tra bot token và permissions
- **Hiển thị lỗi**: Mở Developer Tools (F12) để xem console errors