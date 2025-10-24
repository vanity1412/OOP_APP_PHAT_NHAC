# 🎵 Music Player Application

<div align="center">

![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-5C2D91?style=for-the-badge&logo=.net&logoColor=white)
![NAudio](https://img.shields.io/badge/NAudio-00A4EF?style=for-the-badge&logo=audio&logoColor=white)

**Ứng dụng phát nhạc đa chức năng với giao diện console đẹp mắt**

</div>

## 📋 Mục lục

- [🎯 Giới thiệu](#-giới-thiệu)
- [✨ Tính năng](#-tính-năng)
- [🛠️ Công nghệ sử dụng](#️-công-nghệ-sử-dụng)
- [📦 Cài đặt](#-cài-đặt)
- [🚀 Hướng dẫn sử dụng](#-hướng-dẫn-sử-dụng)
- [🏗️ Cấu trúc dự án](#️-cấu-trúc-dự-án)
- [👥 Đóng góp](#-đóng-góp)
- [📄 Giấy phép](#-giấy-phép)

## 🎯 Giới thiệu

**Music Player Application** là một ứng dụng phát nhạc được phát triển bằng C# với giao diện console đẹp mắt và đầy đủ tính năng. Ứng dụng cho phép người dùng quản lý tài khoản, tạo playlist, phát nhạc và quản lý danh sách yêu thích một cách trực quan và dễ dàng.

### 🎨 Giao diện đẹp mắt
- Giao diện console với màu sắc sinh động
- Menu điều hướng trực quan với emoji
- Thanh tiến trình loading đẹp mắt
- Hiển thị thông tin bài hát chi tiết

## ✨ Tính năng

### 🔐 Quản lý tài khoản
- ✅ Đăng ký tài khoản mới
- ✅ Đăng nhập an toàn
- ✅ Đổi mật khẩu
- ✅ Lưu trữ thông tin người dùng

### 🎵 Phát nhạc
- ✅ Phát/tạm dừng/dừng nhạc
- ✅ Chuyển bài hát tiếp theo/trước đó
- ✅ Phát ngẫu nhiên (Shuffle)
- ✅ Lặp lại bài hát
- ✅ Hiển thị lời bài hát

### 📁 Quản lý Playlist
- ✅ Tạo playlist mới
- ✅ Thêm/xóa bài hát khỏi playlist
- ✅ Đổi tên playlist
- ✅ Xóa playlist
- ✅ Xem thông tin chi tiết bài hát

### ❤️ Danh sách yêu thích
- ✅ Thêm bài hát vào yêu thích
- ✅ Phát danh sách yêu thích
- ✅ Quản lý bài hát yêu thích

### 🎶 Playlist có sẵn
- 🎤 **Sơn Tùng M-TP Collection** - Bộ sưu tập các bài hit của Sơn Tùng
- 🏆 **Top Hits VN** - Những bài hát hot nhất Việt Nam
- 🎭 **Bolero** - Dòng nhạc bolero truyền thống
- 🎵 **Hiếu Thứ Hai** - Tuyển tập nhạc của ca sĩ Hiếu Thứ Hai

## 🛠️ Công nghệ sử dụng

- **C# 8.0+** - Ngôn ngữ lập trình chính
- **.NET 8.0** - Framework phát triển
- **NAudio 2.2.1** - Thư viện xử lý âm thanh
- **Newtonsoft.Json 13.0.3** - Xử lý dữ liệu JSON
- **Console Application** - Giao diện dòng lệnh

## 📦 Cài đặt

### Yêu cầu hệ thống
- Windows 10/11
- .NET 8.0 Runtime
- Visual Studio 2022 hoặc VS Code (khuyến nghị)

### Các bước cài đặt

1. **Clone repository**
```bash
git clone https://github.com/your-username/music-player-app.git
cd music-player-app
```

2. **Khôi phục packages**
```bash
dotnet restore
```

3. **Build ứng dụng**
```bash
dotnet build
```

4. **Chạy ứng dụng**
```bash
dotnet run
```

## 🚀 Hướng dẫn sử dụng

### 1. Khởi động ứng dụng
Khi chạy ứng dụng, bạn sẽ thấy màn hình chào mừng với thanh loading đẹp mắt.

### 2. Đăng ký/Đăng nhập
- **Đăng ký**: Tạo tài khoản mới với tên, email và mật khẩu
- **Đăng nhập**: Sử dụng email và mật khẩu đã đăng ký

### 3. Menu chính
Sau khi đăng nhập, bạn có thể:

#### 📁 Tạo playlist
- Tạo playlist mới
- Thêm playlist có sẵn (Sơn Tùng, Top Hits VN, Bolero)
- Thêm bài hát vào playlist

#### ▶️ Phát nhạc
- Chọn playlist để phát
- Điều khiển phát nhạc (play/pause/stop)
- Chuyển bài hát (next/previous)
- Phát ngẫu nhiên (shuffle)
- Xem lời bài hát

#### 🛠️ Quản lý
- Xem danh sách playlist và bài hát
- Quản lý playlist (đổi tên, xóa)
- Thêm bài hát vào yêu thích
- Phát danh sách yêu thích
- Xem thông tin tài khoản
- Đổi mật khẩu

## 🏗️ Cấu trúc dự án

```
📁 Music Player App/
├── 📁 Models/                    # Các model chính
│   ├── 🎵 MusicPlayer.cs         # Class phát nhạc chính
│   ├── 👤 User.cs               # Thông tin người dùng
│   ├── 🎶 Song.cs               # Thông tin bài hát
│   ├── 📁 Playlist.cs           # Quản lý playlist
│   └── 🔐 Account.cs            # Tài khoản người dùng
├── 📁 Interfaces/               # Interface định nghĩa
│   ├── 🎵 IPlayable.cs          # Interface phát nhạc
│   └── 📁 IPlaylistControllable.cs # Interface quản lý playlist
├── 📁 Models/                   # Manager classes
│   ├── 👥 AccountManager.cs     # Quản lý tài khoản
│   ├── 📁 PlaylistManager.cs    # Quản lý playlist
│   └── 💾 DataStorage.cs       # Lưu trữ dữ liệu
├── 🎵 Program.cs                # Entry point
├── 📄 accounts.json             # Dữ liệu tài khoản
└── 📁 Music Files/              # Thư mục chứa nhạc
    ├── 🎤 songsSonTung/         # Nhạc Sơn Tùng M-TP
    ├── 🏆 topbaihitVN/          # Top hits Việt Nam
    ├── 🎭 Baihatgoiy/           # Nhạc Bolero
    └── 🎵 SongvaLyricHIEUTHUHAI/ # Nhạc Hiếu Thứ Hai
```

### 🔧 Các class chính

#### `MusicPlayer`
- Quản lý việc phát nhạc
- Hỗ trợ play/pause/stop/next/previous
- Tính năng shuffle và repeat

#### `User`
- Lưu trữ thông tin người dùng
- Quản lý playlist cá nhân
- Danh sách bài hát yêu thích

#### `PlaylistManager`
- Tạo và quản lý playlist
- Thêm/xóa bài hát
- Load playlist có sẵn

#### `AccountManager`
- Xử lý đăng ký/đăng nhập
- Quản lý mật khẩu
- Lưu trữ dữ liệu tài khoản

## 🎵 Danh sách nhạc có sẵn

### 🎤 Sơn Tùng M-TP Collection
- Am thầm bên em
- Chúng ta của tương lai
- Có chắc yêu là đây
- Dùng làm trái tim anh đau
- Lạc trời

### 🏆 Top Hits VN
- Bên trên tầng lầu
- Chim sáo
- Có hẹn với thanh xuân
- Hay trao cho anh
- Vì mình anh bắt chia tay
- Waiting for you

### 🎭 Bolero
- Đập mở cuộc tình
- Duyên phận
- Mưa đêm tình nhớ

### 🎵 Hiếu Thứ Hai
- Exit sign
- Không thể say
- Ngạo nghễ

## 👥 Đóng góp

Chúng tôi hoan nghênh mọi đóng góp để cải thiện ứng dụng! 

### Cách đóng góp:
1. Fork repository
2. Tạo branch mới (`git checkout -b feature/AmazingFeature`)
3. Commit thay đổi (`git commit -m 'Add some AmazingFeature'`)
4. Push lên branch (`git push origin feature/AmazingFeature`)
5. Tạo Pull Request

### 🐛 Báo lỗi
Nếu bạn phát hiện lỗi, vui lòng tạo issue với:
- Mô tả chi tiết lỗi
- Các bước tái tạo lỗi
- Screenshot (nếu có)

## 📄 Giấy phép

Dự án này được phân phối dưới giấy phép MIT. Xem file `LICENSE` để biết thêm thông tin.

---

<div align="center">

**🎵 Được phát triển với ❤️ bởi Nhóm 8 🎵**

*Cảm ơn bạn đã sử dụng ứng dụng Music Player!*

</div>