# Hướng dẫn sử dụng MDER cho Windows và Linux

[Tiếng Việt](#tiếng-việt) · [English](#english)

## Tiếng Việt

MDER (Markdown Editor & Reader, trước đây là HVN Markdown Viewer) là ứng dụng đọc và soạn tài liệu Markdown cho Windows
10 và Windows 11 (64-bit), và Linux x86_64 từ bản 2.0. Hai bản dùng chung giao diện và phím tắt; chỗ nào khác nhau được
ghi rõ. Mỗi cửa sổ làm việc với một **thư mục** (gọi là workspace): cây thư mục bên trái, các tài
liệu mở thành tab, tìm nhanh trên toàn thư mục, xem và sửa trong cùng một cửa sổ.

### Cài đặt

#### Windows

Tại trang [Releases](https://github.com/hvngroup/universal-mder-app-releases/releases) có hai bản:

| File | Dùng khi |
|:-----|:---------|
| `MDER-windows-x64-setup.exe` | Cài vào máy, gắn với file `.md` để nhấp đúp là mở. Không cần quyền quản trị. |
| `MDER-windows-x64-portable.zip` | Chạy ngay không cần cài: giải nén rồi mở `MDER.exe`. Không gắn với file `.md`. |

Muốn kiểm tra file tải về nguyên vẹn, so mã trong file `.sha256` đi kèm với kết quả lệnh `Get-FileHash <tên file>` trong
PowerShell.

Bộ cài chưa được ký số, nên lần đầu Windows có thể hiện **Windows protected your PC**: bấm **More info → Run anyway**. App
cần WebView2, có sẵn trên Windows 11 và Windows 10 đã cập nhật; bộ cài tự tải WebView2 nếu máy thiếu.

#### Linux

Bản Linux cho máy x86_64 (amd64), từ bản 2.0. Hỗ trợ chính thức Ubuntu LTS từ 22.04, Debian 12 và Fedora bản mới. App
cần glibc 2.34 trở lên (Ubuntu 22.04, Debian 12, Fedora 35 trở lên); Debian 11 không chạy được. Tại trang
[Releases](https://github.com/hvngroup/universal-mder-app-releases/releases) có hai bản:

| File | Dùng khi |
|:-----|:---------|
| `MDER-linux-x86_64.AppImage` | Một file chạy ngay, không cần cài và không cần quyền quản trị. Tự cập nhật. |
| `MDER-linux-amd64.deb` | Cài vào máy trên Ubuntu, Debian: thêm MDER vào menu ứng dụng và vào danh sách app mở được file `.md`. Không tự cập nhật. |

**AppImage.** Đặt file ở một thư mục cố định mà bạn có quyền ghi (ví dụ `~/Applications`), vì bản cập nhật ghi đè đúng
file đó. Cho phép chạy rồi mở:

```bash
chmod +x MDER-linux-x86_64.AppImage
./MDER-linux-x86_64.AppImage
```

AppImage không tự thêm MDER vào menu ứng dụng và không tự gắn với file `.md`. Muốn có, cài gói .deb, hoặc dùng một công
cụ tích hợp AppImage như AppImageLauncher (không đi kèm MDER; HVN GROUP chưa thử với MDER).

**Gói .deb.** Tải về thư mục hiện tại rồi cài:

```bash
sudo apt install ./MDER-linux-amd64.deb
```

Gói cài chương trình vào `/usr/bin/mder`, thêm MDER vào menu ứng dụng và khai báo MDER mở được file Markdown (MIME
`text/markdown`). Gói cần `libwebkit2gtk-4.1-0` và `libgtk-3-0`; `apt` tự cài nếu máy thiếu.

**Gỡ cài:**

- Gói .deb: `sudo apt remove mder`.
- AppImage: xoá file AppImage.
- Muốn xoá cả cài đặt của app: xoá thư mục `~/.config/vn.hvn.markdownviewer` (cài đặt, danh sách thư mục chia sẻ với trợ
  lý AI) và `~/.local/share/vn.hvn.markdownviewer` (bản sao hướng dẫn, bản `mder-mcp` chép ra từ AppImage).

Muốn kiểm tra file tải về nguyên vẹn, chạy `sha256sum -c <tên file>.sha256` trong cùng thư mục với file tải về.

Giao diện mặc định bằng tiếng Việt. Tên nút trong tài liệu này ghi tiếng Việt, kèm tên tiếng Anh trong ngoặc cho máy đang
dùng giao diện tiếng Anh.

### Mở thư mục và tài liệu

- **Nhấp đúp file `.md`** trong File Explorer (bản cài đặt Windows) hoặc trình quản lý file (gói .deb trên Linux): app
  mở thư mục chứa file làm workspace và mở file thành tab. Nếu một cửa sổ đang mở thư mục đó, file mở thành tab mới trong
  cửa sổ ấy. Nếu Windows hỏi chọn app, chọn MDER và tích **Always**. Trên Linux, nếu file vẫn mở bằng app khác, xem
  [Xử lý sự cố](#xử-lý-sự-cố).
- **Mở thư mục…** (Open folder…, Ctrl+O): chọn một thư mục làm workspace.
- Kéo một thư mục hoặc file `.md` thả vào cửa sổ.
- Mở app không kèm file: app mở lại workspace dùng gần nhất và các tab đang mở lần trước (có thể tắt trong Cài đặt).

App nhận các đuôi `.md`, `.markdown`, `.mdown`, `.mkd`, `.mkdn`. Cây thư mục bỏ qua thư mục và file ẩn (tên bắt đầu bằng
dấu chấm, như `.git`), `node_modules` và `target`.

### Giao diện

| Khu vực | Nội dung |
|:--------|:---------|
| Thanh bên trái | Ba tab: **Thư mục** (Files) là cây thư mục của workspace; **Mục lục** (Contents) là các heading của tài liệu đang mở, mỗi phần một màu; **Category** là các category của workspace (xem phần Category). Chân thanh bên ghi tên file, số từ, thời gian đọc và nút ⚙ Cài đặt. |
| Thanh công cụ | Tên và đường dẫn tài liệu, ô **Tìm** (Ctrl+K), ba chế độ **Xem / Chia đôi / Sửa**, In, Xuất PDF, **Lưu** và nút **⋯** (Cài đặt, hướng dẫn, hỗ trợ, giới thiệu, cập nhật). Cửa sổ hẹp thì In và Xuất PDF chuyển vào nút ⋯. |
| Thanh tab | Mỗi tài liệu đang mở là một tab; chấm đỏ là còn thay đổi chưa lưu. Kéo tab để đổi thứ tự, bấm chuột giữa để đóng. |
| Hàng phía trên nội dung | Nút định dạng (ở Chia đôi và Sửa), các category của tài liệu và nút **+ Category**, trạng thái **Đã lưu / Chưa lưu / Có xung đột**. |
| Vùng nội dung | Tài liệu đã định dạng: bảng, task list, khối code có tô màu, trích dẫn, chú thích cuối trang, ảnh. Front matter YAML ở đầu file không hiện trong bản xem. |

### Xem, chia đôi và sửa

- **Xem** (View, Ctrl+1): chỉ bản đã định dạng.
- **Chia đôi** (Split, Ctrl+2): bên trái là nội dung Markdown, bên phải là bản xem; cuộn một bên thì bên kia cuộn theo.
- **Sửa** (Edit, Ctrl+3): chỉ trình soạn thảo.

Trong Chia đôi và Sửa có hàng nút định dạng: tiêu đề, đậm, nghiêng, liên kết, code, danh sách, danh sách đánh số, danh
sách việc cần làm, chèn bảng, chèn khối code, và **Hướng dẫn cú pháp** (biểu tượng quyển sách) với ví dụ cho từng cú pháp
và nút **Chèn**. Khi con trỏ đang ở trong trình soạn thảo, Ctrl+F mở ô tìm và thay thế riêng của nó.

### Lưu và xung đột

- **Lưu** (Save, Ctrl+S). Tab và file trong cây có chấm đỏ khi còn thay đổi chưa lưu.
- **Tự động lưu** bật sẵn: lưu sau 1 giây ngừng gõ, nên thay đổi được đồng bộ mà không cần Ctrl+S. Trong Cài đặt có thể đổi sang lưu khi chuyển sang cửa sổ khác, hoặc tắt.
- Khi file đang mở được sửa bằng chương trình khác: nếu anh chị chưa sửa gì, app tự cập nhật nội dung mới. Nếu anh chị
  đang có thay đổi chưa lưu, app hiện thanh vàng **File này vừa thay đổi trên đĩa** với ba lựa chọn: **So sánh** (xem khác
  biệt từng dòng), **Tải bản trên đĩa** (bỏ thay đổi của mình, có nút Hoàn tác) hoặc **Giữ bản của tôi** (lưu đè ở lần lưu
  sau). App không bao giờ ghi đè file đã đổi trên đĩa mà không hỏi.
- File đang mở bị xoá hoặc chuyển đi ở nơi khác: nội dung vẫn còn trong tab, bấm Lưu để ghi lại.
- Đóng tab hoặc cửa sổ khi còn thay đổi chưa lưu: app hỏi **Lưu / Không lưu / Huỷ**. Chọn Không lưu khi đóng tab vẫn còn
  nút Hoàn tác để mở lại.

### Tạo, đổi tên và xoá tài liệu

- **Tài liệu mới:** nút có dấu cộng cạnh tên workspace trong tab Thư mục. Tài liệu được tạo trong thư mục của tài liệu đang
  mở (hoặc thư mục gốc); app tự thêm đuôi `.md` và báo nếu tên đã có.
- **Đổi tên** và **Chuyển vào thùng rác:** chuột phải một file trong cây, hoặc bấm nút ⋯ hiện ra khi rê chuột lên file. File
  chuyển vào Thùng rác (Recycle Bin) của Windows; ngay sau đó có nút **Hoàn tác** để lấy lại.

### Category

Category phân loại tài liệu độc lập với thư mục: một tài liệu có thể thuộc nhiều category, category lồng nhau bằng dấu `/`
(ví dụ `Dự án/HVN Cloud`). Category được ghi ngay trong front matter của file, nên đi theo file khi sao chép hay đồng bộ:

```yaml
---
title: Biên bản họp
categories: [Dự án/HVN Cloud, Biên bản]
---
```

App đọc cả khoá `category` và `tags` của tài liệu viết bằng Obsidian, Jekyll hay Hugo (thẻ `#ghi-chu` thành category
`ghi-chu`). Category mới luôn được ghi vào `categories`.

- **Gán category:** bấm **+ Category** phía trên nội dung, gõ để tìm (không dấu cũng được) rồi chọn, hoặc gõ tên mới và
  chọn **Tạo "…"**. Bấm × trên một category để gỡ. Thay đổi được ghi xuống file ngay, kể cả khi tài liệu còn chỉnh sửa
  chưa lưu (phần chỉnh sửa đó vẫn giữ nguyên, chờ bạn lưu).
- **Kéo thả:** kéo một tài liệu từ tab Thư mục (hoặc từ danh sách trong tab Category) thả vào một category để gán.
- **Lọc:** trong tab Category, bấm một hoặc nhiều category. **Tất cả** chỉ giữ tài liệu có mọi category đã chọn, **Bất kỳ**
  giữ tài liệu có ít nhất một. Chọn category cha thì gồm cả category con. Danh sách tài liệu khớp hiện bên dưới.
- **Đổi tên, gộp, xoá:** bấm ⋯ cạnh một category. Đổi tên sửa mọi tài liệu có category đó (và category con); gõ tên một
  category đã có để gộp hai category. Xoá chỉ gỡ category khỏi tài liệu, không xoá tài liệu. Hộp thoại ghi trước số file sẽ
  bị sửa; sau khi áp dụng có nút **Hoàn tác** trên thông báo, và nút ↶ ở đầu tab Category hoàn tác thay đổi gần nhất kể cả
  sau khi mở lại app.
- **Màu và biểu tượng:** cũng trong ⋯, tab **Màu và biểu tượng**. Category con dùng màu của category cha nếu không chọn riêng.

App giữ màu, biểu tượng và nhật ký hoàn tác (20 thay đổi gần nhất) trong thư mục ẩn `.mder` của workspace. Front matter
có YAML app không chắc sửa đúng (anchor `&`, giá trị nhiều dòng, khoá trùng) thì app không tự sửa và báo để bạn sửa tay ở
chế độ Sửa.

### Tìm kiếm

- **Tìm trong workspace** (Ctrl+K): tìm tên file và nội dung mọi tài liệu trong thư mục. Gõ không dấu cũng được: `ke hoach`
  tìm ra "Kế hoạch". Kết quả ghi tên file, số dòng (`L12`) và đoạn trích có tô chữ khớp. Dùng phím mũi tên để chọn, Enter
  để mở tài liệu và nhảy tới đúng dòng.
- **Lọc theo category:** thêm `category:"Dự án/HVN Cloud"` vào ô tìm (hoặc bấm chip category ngay dưới ô tìm). Không có
  dấu cách thì bỏ ngoặc kép được, dùng `_` thay dấu cách: `category:Biên_bản`. Nhiều điều kiện category phải khớp cả; chỉ
  gõ category thì ra mọi tài liệu thuộc category đó.
- **Tìm trong tài liệu** (Ctrl+F ở chế độ Xem): thanh tìm hiện ở góc trên bên phải; mọi kết quả được tô vàng, kết quả đang
  chọn tô đậm hơn, bên cạnh ghi thứ tự (ví dụ `2/15`). Enter hoặc F3 sang kết quả tiếp, Shift+Enter hoặc Shift+F3 về kết
  quả trước, Esc đóng thanh tìm. Tìm trong tài liệu phân biệt dấu (`má` không khớp `ma`).

### Liên kết trong tài liệu

- Link web (`https://…`) và email (`mailto:…`) mở bằng trình duyệt hoặc ứng dụng thư mặc định.
- Link tới mục trong cùng tài liệu (`#ten-muc`) cuộn tới mục đó.
- Link tới file Markdown khác mở thành tab (hoặc trong cửa sổ của thư mục chứa file đó).
- Link tới file khác (PDF, ảnh, ứng dụng…) chỉ hiện file đó trong File Explorer, không tự mở, để tài liệu không thể khởi
  chạy chương trình lạ.
- Ảnh dùng đường dẫn tương đối so với thư mục chứa file `.md`.

### Xuất PDF và In

- **Xuất PDF** (Export as PDF, Ctrl+Shift+E) hỏi nơi lưu rồi ghi tài liệu đang mở thành PDF khổ A4, chỉ gồm nội dung tài
  liệu, luôn ở màu sáng.
- **In** (Print, Ctrl+P) mở hộp thoại in. Có thể chọn máy in **Microsoft Print to PDF** để lưu PDF với khổ giấy khác.
- Trên Linux, **Xuất PDF** chưa hỗ trợ: lệnh này cần WebView2, chỉ có trên Windows.

### Cài đặt ứng dụng

Bấm ⚙ ở chân thanh bên hoặc **⋯ → Cài đặt** (Settings, Ctrl+,). Thay đổi áp dụng ngay cho mọi cửa sổ.

| Tab | Gồm |
|:----|:----|
| Chung (General) | Ngôn ngữ (Tiếng Việt, English, 简体中文, 日本語, 한국어 hoặc Theo hệ thống); Tự động lưu (Tắt / Sau 1 giây / Khi rời cửa sổ); Mở lại các tab khi khởi động; Tự động kiểm tra bản cập nhật; Gửi báo cáo lỗi (xem dưới). |
| Trình soạn thảo (Editor) | Cỡ chữ; số dòng; ngắt dòng mềm; kiểm tra chính tả; tự đóng ngoặc và dấu nháy. |
| Giao diện (Appearance) | Sáng, Tối hoặc Theo hệ thống; kiểu hiển thị Markdown (chữ, độ rộng dòng, font code), tô màu theo section, xuống dòng như khi gõ (tắt sẵn: các dòng liền nhau nối thành một đoạn như GitHub), độ rộng nội dung (Hẹp / Vừa / Rộng); bản xem trước theo đúng kiểu của khung đọc. |
| Phím tắt (Shortcuts) | Bảng phím tắt; mở nhanh bằng Ctrl+/. |
| Kết nối (Connections) | Trợ lý AI: chia sẻ thư mục đang mở với trợ lý AI qua MCP; Ứng dụng trợ lý: kết nối Claude Desktop, Cursor, VS Code, lệnh cho Claude Code. Xem [Trợ lý AI (MCP)](#trợ-lý-ai-mcp). |

#### Báo cáo lỗi

**Cài đặt → Chung → Báo cáo lỗi → Gửi báo cáo lỗi** (Send error reports) mặc định tắt; mục này có khi bản MDER đang
dùng có tính năng báo lỗi. Khi bật, mỗi lần giao diện MDER gặp lỗi, app gửi về máy chủ MDER (`api.mder.app`): thông báo
lỗi, vị trí lỗi trong mã của app, phiên bản app, hệ điều hành và thời điểm. Trước khi gửi, MDER xoá địa chỉ email, chuỗi
trông như mã truy cập, phần tham số của địa chỉ web, đường dẫn thư mục cá nhân và tên tệp. MDER không gửi nội dung tài
liệu, tên tệp, đường dẫn thư mục làm việc, thông tin tài khoản hay cookie. Mỗi lần mở app gửi tối đa 10 báo cáo, mỗi lỗi
một lần; tắt công tắc thì ngừng gửi ngay. Chi tiết trong [chính sách quyền riêng tư](https://mder.app/privacy).

### Trợ lý AI (MCP)

MDER đi kèm `mder-mcp`, một chương trình chạy trên máy cho trợ lý AI (Claude Desktop, Claude Code, Cursor, VS Code…) đọc,
tìm và, khi được phép, sửa tài liệu trong các thư mục bạn chia sẻ. Không gửi tài liệu lên máy chủ nào.

1. Mở thư mục, vào **Cài đặt → Kết nối** (Connections), bật **Trợ lý AI qua MCP cục bộ** (AI assistants through local
   MCP). Mặc định trợ lý chỉ đọc. Muốn trợ lý tạo và sửa file `.md`, bật thêm **Cho phép ghi file** (Allow writing files);
   MDER giữ bản cũ trong `.mder/history` của thư mục.
2. Ở mục **Ứng dụng trợ lý** (Assistant apps), bấm **Kết nối** (Connect) cạnh ứng dụng, rồi khởi động lại ứng dụng đó.
   MDER chỉ thêm mục `mder` vào file cấu hình MCP của ứng dụng, giữ các mục khác và lưu bản cũ ngay bên cạnh
   (`<file>.mder-backup-<thời điểm>`). Với Claude Code, bấm **Sao chép** (Copy) rồi chạy lệnh trong Terminal.
3. Tắt chia sẻ hoặc bấm **Ngừng chia sẻ** có hiệu lực ngay.

Vị trí `mder-mcp` theo bản cài:

| Bản | Vị trí |
|:----|:-------|
| Windows (bản cài đặt và portable) | `mder-mcp.exe` cạnh `MDER.exe` |
| Linux, gói .deb | `/usr/bin/mder-mcp` |
| Linux, AppImage | Khi bấm **Kết nối**, MDER chép `mder-mcp` ra `~/.local/share/vn.hvn.markdownviewer/bin/mder-mcp`, vì thư mục bên trong AppImage chỉ có khi app đang chạy. Sau khi AppImage cập nhật, mở **Cài đặt → Kết nối** một lần: MDER chép lại `mder-mcp` nếu bản đã chép khác bản trong AppImage. |

File cấu hình mà nút **Kết nối** sửa trên Linux: Claude Desktop `~/.config/Claude/claude_desktop_config.json`, Cursor
`~/.cursor/mcp.json`, VS Code `~/.config/Code/User/mcp.json`. Trên Windows: `%APPDATA%\Claude\claude_desktop_config.json`,
`%USERPROFILE%\.cursor\mcp.json`, `%APPDATA%\Code\User\mcp.json`.

### Phím tắt

| Thao tác | Phím tắt |
|:---------|:--------:|
| Mở thư mục | Ctrl+O |
| Tài liệu mới | Ctrl+N |
| Tìm trong workspace | Ctrl+K |
| Tìm trong tài liệu | Ctrl+F |
| Kết quả tìm tiếp theo / trước | F3 hoặc Enter / Shift+F3 hoặc Shift+Enter |
| Lưu | Ctrl+S |
| Xem / Chia đôi / Sửa | Ctrl+1 / Ctrl+2 / Ctrl+3 |
| Tab tiếp theo / trước | Ctrl+Tab / Ctrl+Shift+Tab |
| Đóng tab | Ctrl+W |
| Đậm, nghiêng, code | Ctrl+B, Ctrl+I, Ctrl+E |
| Chèn liên kết | Ctrl+Shift+K |
| Danh sách, đánh số, việc cần làm | Ctrl+Shift+8, Ctrl+Shift+7, Ctrl+Shift+9 |
| Xuất PDF (khổ A4) | Ctrl+Shift+E |
| In | Ctrl+P |
| Mở Cài đặt | Ctrl+, |
| Bảng phím tắt | Ctrl+/ |
| Mở hướng dẫn này | F1 |
| Đóng hộp thoại | Esc |

### Cập nhật

Bấm **⋯ → Kiểm tra cập nhật…** (Check for Updates…) để tìm bản mới ngay. Khi có bản mới, app hiện số phiên bản và ghi chú
phát hành:

- **Bản cài đặt:** bấm **Cài đặt và khởi động lại** (Install and Relaunch). App tải bộ cài mới, kiểm chữ ký số, cài rồi tự
  mở lại. Bản cập nhật chỉ được cài khi chữ ký khớp với khoá của HVN GROUP.
- **Bản portable:** không tự cập nhật. Bấm **Mở trang tải về**, tải file `portable.zip` mới và giải nén thay bản cũ.
- **Bản MSI (do bộ phận IT cài):** không tự cập nhật; bộ phận IT của công ty đẩy bản mới.
- **AppImage (Linux):** bấm **Cài đặt và khởi động lại**. App tải AppImage mới, kiểm chữ ký số, ghi đè file AppImage đang
  dùng rồi tự mở lại. Thư mục chứa file AppImage phải cho phép ghi. Bản AppImage đã giải nén (`--appimage-extract`) không
  tự cập nhật.
- **Gói .deb (Linux):** không tự cập nhật; hộp thoại báo bản mới và nhắc cài gói mới. Bấm **Mở trang tải về** (Open
  Download Page), tải file `MDER-linux-amd64.deb` mới và cài đè bằng `sudo apt install ./MDER-linux-amd64.deb`.

**Cập nhật từ HVN Markdown Viewer 1.x:** bộ cài MDER tự gỡ bản HVN Markdown Viewer cũ trước khi cài, nên máy chỉ còn một
app. Cài đặt và ngôn ngữ giữ nguyên; lối tắt trong menu Start và liên kết với file `.md` chuyển sang MDER.

Nếu menu ⋯ không có mục Kiểm tra cập nhật, bản này chưa bật cập nhật tự động: tải bản mới thủ công từ trang Releases.

### Xử lý sự cố

| Hiện tượng | Cách xử lý |
|:-----------|:-----------|
| Windows chặn bộ cài | Bấm **More info → Run anyway** (xem phần Cài đặt). |
| App mở ra cửa sổ trắng | Cài hoặc cập nhật Microsoft Edge WebView2 Runtime từ trang của Microsoft. |
| Nhấp đúp file `.md` không mở app | Windows: chuột phải file → **Open with → Choose another app** → chọn MDER, tích **Always**. Linux (bản .deb): chuột phải file → **Open With** → chọn MDER và đặt làm mặc định, hoặc chạy `xdg-mime default MDER.desktop text/markdown`. AppImage không tự gắn với file `.md`. |
| AppImage không chạy, báo thiếu FUSE | Cài thư viện FUSE 2: `sudo apt install libfuse2` (Ubuntu 22.04) hoặc `sudo apt install libfuse2t64` (Ubuntu 24.04). Có thể chạy không cần FUSE: `./MDER-linux-x86_64.AppImage --appimage-extract-and-run`. |
| Không thấy một file trong cây | File ẩn, file trong `node_modules` hoặc `target` không được liệt kê; workspace quá 20.000 file Markdown thì phần dư bị bỏ qua. |
| Không gán hoặc đổi tên được category của một file | Front matter của file có YAML app không tự sửa; mở file ở chế độ Sửa và sửa dòng `categories:` bằng tay. Nếu báo không ghi được file, kiểm tra thư mục có đang chỉ đọc không. |
| Ảnh không hiển thị | Kiểm tra đường dẫn ảnh tương đối so với thư mục chứa file `.md`. |
| Một mục trong Cài đặt bị mờ, ghi **Do tổ chức quản lý** | Bộ phận IT của công ty đã khoá mục đó trên máy này. Cần thay đổi thì liên hệ bộ phận IT. |
| Báo không kiểm tra được bản cập nhật | Kiểm tra kết nối mạng hoặc proxy công ty (app cần truy cập `github.com`), rồi thử lại. |

### Hỗ trợ

- Email kỹ thuật: [kythuat@mder.app](mailto:kythuat@mder.app)
- Hotline: 024.9999.7777
- Website: [mder.app](https://mder.app)

## English

MDER (Markdown Editor & Reader, formerly HVN Markdown Viewer) is an app for reading and writing Markdown documents on
Windows 10 and Windows 11 (64-bit), and on Linux x86_64 from version 2.0. The two versions share the interface and the
shortcuts; where they differ, it is stated. Each window works with one **folder** (called a workspace): the folder tree
on the left, documents open as tabs, quick search across the whole folder, and viewing and editing in the same window.

### Installation

#### Windows

The [Releases](https://github.com/hvngroup/universal-mder-app-releases/releases) page has two downloads:

| File | Use when |
|:-----|:---------|
| `MDER-windows-x64-setup.exe` | Installs on the machine and associates with `.md` files so a double-click opens them. No administrator rights needed. |
| `MDER-windows-x64-portable.zip` | Runs without installing: unzip it and open `MDER.exe`. Not associated with `.md` files. |

To check that the download is intact, compare the hash in the accompanying `.sha256` file with the output of
`Get-FileHash <file name>` in PowerShell.

The installer is not digitally signed yet, so the first time Windows may show **Windows protected your PC**: click **More
info → Run anyway**. The app needs WebView2, which is built into Windows 11 and updated Windows 10; the installer
downloads WebView2 itself if the machine lacks it.

#### Linux

The Linux version is for x86_64 (amd64) machines, from version 2.0. Officially supported: Ubuntu LTS from 22.04, Debian 12
and recent Fedora. The app needs glibc 2.34 or later (Ubuntu 22.04, Debian 12, Fedora 35 or later); Debian 11 cannot run
it. The [Releases](https://github.com/hvngroup/universal-mder-app-releases/releases) page has two downloads:

| File | Use when |
|:-----|:---------|
| `MDER-linux-x86_64.AppImage` | One file that runs right away, with no install and no administrator rights. Updates itself. |
| `MDER-linux-amd64.deb` | Installs on Ubuntu or Debian: adds MDER to the application menu and to the list of apps that can open `.md` files. Does not update itself. |

**AppImage.** Put the file in a fixed folder you can write to (for example `~/Applications`), because updates overwrite
that very file. Allow it to run, then open it:

```bash
chmod +x MDER-linux-x86_64.AppImage
./MDER-linux-x86_64.AppImage
```

The AppImage does not add MDER to the application menu and does not associate itself with `.md` files. To get that,
install the .deb package, or use an AppImage integration tool such as AppImageLauncher (not shipped with MDER; HVN GROUP
has not tested it with MDER).

**The .deb package.** Download it to the current folder, then install:

```bash
sudo apt install ./MDER-linux-amd64.deb
```

The package installs the program at `/usr/bin/mder`, adds MDER to the application menu and declares that MDER can open
Markdown files (MIME `text/markdown`). The package needs `libwebkit2gtk-4.1-0` and `libgtk-3-0`; `apt` installs them if
they are missing.

**Uninstalling:**

- .deb package: `sudo apt remove mder`.
- AppImage: delete the AppImage file.
- To also remove the app's settings: delete the folder `~/.config/vn.hvn.markdownviewer` (settings, the list of folders
  shared with AI assistants) and `~/.local/share/vn.hvn.markdownviewer` (the copy of this guide, the `mder-mcp` copied out
  of the AppImage).

To check that the download is intact, run `sha256sum -c <file name>.sha256` in the same folder as the downloaded file.

The interface is in Vietnamese by default. Button names in this guide are the English interface names; to switch the
interface to English, choose **English** under **Settings → General → Language**.

### Open folders and documents

- **Double-click a `.md` file** in File Explorer (the Windows installed version) or in the file manager (the .deb package
  on Linux): the app opens the folder that contains the file as the workspace and opens the file as a tab. If a window
  already has that folder open, the file opens as a new tab in that window. If Windows asks you to choose an app, choose
  MDER and tick **Always**. On Linux, if the file still opens in another app, see [Troubleshooting](#troubleshooting).
- **Open folder…** (Ctrl+O): choose a folder as the workspace.
- Drag a folder or a `.md` file into the window.
- Open the app without a file: it reopens the most recent workspace and the tabs that were open last time (you can turn
  this off in Settings).

The app recognises the extensions `.md`, `.markdown`, `.mdown`, `.mkd` and `.mkdn`. The folder tree skips hidden folders
and files (names that start with a dot, such as `.git`), `node_modules` and `target`.

### Interface

| Area | Contents |
|:-----|:---------|
| Left sidebar | Three tabs: **Files** is the workspace's folder tree; **Contents** lists the headings of the open document, one colour per section; **Categories** lists the workspace's categories (see Categories). The sidebar footer shows the file name, word count, reading time and the ⚙ Settings button. |
| Toolbar | Document name and path, the **Search** box (Ctrl+K), the three modes **View / Split / Edit**, Print, Export as PDF, **Save** and the **⋯** button (Settings, help, support, about, updates). In a narrow window, Print and Export as PDF move into the ⋯ button. |
| Tab bar | Each open document is a tab; a red dot means unsaved changes. Drag a tab to reorder it, middle-click to close it. |
| Row above the content | Formatting buttons (in Split and Edit), the document's categories and the **+ Category** button, and the status **Saved / Unsaved / Version conflict**. |
| Content area | The formatted document: tables, task lists, highlighted code blocks, quotes, footnotes, images. YAML front matter at the top of the file is not shown in the preview. |

### View, Split and Edit

- **View** (Ctrl+1): the formatted version only.
- **Split** (Ctrl+2): the Markdown source on the left, the preview on the right; scrolling one side scrolls the other.
- **Edit** (Ctrl+3): the editor only.

Split and Edit show a row of formatting buttons: heading, bold, italic, link, code, bulleted list, numbered list, task
list, insert table, insert code block, and **Syntax guide** (the book icon) with an example for each syntax and an
**Insert** button. When the cursor is in the editor, Ctrl+F opens the editor's own find and replace box.

### Save and conflicts

- **Save** (Ctrl+S). Tabs and files in the tree show a red dot while they have unsaved changes.
- **Save automatically** is on by default: it saves 1 second after you stop typing, so changes sync without Ctrl+S. In
  Settings you can switch it to save when you leave the window, or turn it off.
- When the open file is changed by another program: if you have not edited anything, the app updates to the new content
  by itself. If you have unsaved changes, the app shows a yellow bar **This file changed on disk while you were editing
  it.** with three choices: **Compare** (see the line-by-line differences), **Use the disk version** (discard your
  changes, with an Undo button) or **Keep mine** (your version overwrites the file the next time you save). The app never
  overwrites a file that changed on disk without asking.
- If the open file is deleted or moved elsewhere: its content stays in the tab; click Save to write it again.
- Closing a tab or a window with unsaved changes: the app asks **Save / Don't Save / Cancel**. After choosing Don't Save
  on a tab, an Undo button still lets you reopen it.

### Create, rename and delete documents

- **New document:** the button with a plus sign next to the workspace name in the Files tab. The document is created in
  the folder of the open document (or the root folder); the app adds the `.md` extension itself and tells you if the name
  already exists.
- **Rename** and **Move to Trash:** right-click a file in the tree, or click the ⋯ button that appears when you hover over
  the file. The file goes to the Windows Recycle Bin; right afterwards there is an **Undo** button to get it back.

### Categories

Categories sort documents independently of folders: a document can belong to several categories, and categories nest with
the `/` character (for example `Projects/HVN Cloud`). Categories are written in the file's front matter, so they travel
with the file when it is copied or synced:

```yaml
---
title: Meeting minutes
categories: [Projects/HVN Cloud, Meeting minutes]
---
```

The app also reads the `category` and `tags` keys of documents written in Obsidian, Jekyll or Hugo (a `#note` tag becomes
the category `note`). New categories are always written to `categories`.

- **Assign a category:** click **+ Category** above the content, type to search (accents are not needed) and choose one, or
  type a new name and choose **Create “…”**. Click × on a category to remove it. The change is written to the file
  immediately, even when the document has unsaved edits (those edits stay as they are, waiting for you to save).
- **Drag and drop:** drag a document from the Files tab (or from the list in the Categories tab) onto a category to
  assign it.
- **Filter:** in the Categories tab, click one or more categories. **All** keeps only documents that have every selected
  category, **Any** keeps documents that have at least one. Selecting a parent category includes its subcategories. The
  matching documents are listed below.
- **Rename, merge, delete:** click ⋯ next to a category. Renaming edits every document that has the category (and its
  subcategories); type the name of an existing category to merge the two. Deleting only removes the category from
  documents; it does not delete the documents. The dialog states beforehand how many files will be edited; after applying,
  there is an **Undo** button on the notice, and the ↶ button at the top of the Categories tab undoes the latest change,
  even after reopening the app.
- **Colour and icon:** also in ⋯, the **Colour and icon** tab. A subcategory uses its parent's colour unless you choose
  its own.

The app keeps colours, icons and the undo log (the latest 20 changes) in the workspace's hidden `.mder` folder. If the
front matter has YAML the app is not sure it can edit correctly (an `&` anchor, multi-line values, duplicate keys), the app
does not edit it and tells you to fix it by hand in Edit mode.

### Search

- **Search the workspace** (Ctrl+K): searches file names and the contents of every document in the folder. It works
  without accents: `ke hoach` finds "Kế hoạch". Results show the file name, the line number (`L12`) and an excerpt with
  the matching text highlighted. Use the arrow keys to select, and Enter to open the document and jump to the right line.
- **Filter by category:** add `category:"Projects/HVN Cloud"` to the search box (or click the category chip right under
  the box). Without spaces you can drop the quotes, and use `_` in place of a space: `category:Meeting_minutes`. Several
  category conditions must all match; if you type only a category, you get every document in that category.
- **Find in the document** (Ctrl+F in View mode): the find bar appears at the top right; every match is highlighted in
  yellow, the selected one more strongly, with its position next to it (for example `2/15`). Enter or F3 goes to the next
  match, Shift+Enter or Shift+F3 to the previous one, Esc closes the find bar. Find in the document is accent-sensitive
  (`má` does not match `ma`).

### Links in documents

- Web links (`https://…`) and email links (`mailto:…`) open in your default browser or mail app.
- A link to a section in the same document (`#section-name`) scrolls to that section.
- A link to another Markdown file opens it as a tab (or in the window of the folder that contains that file).
- A link to any other file (PDF, image, application…) only reveals the file in File Explorer; it does not open it, so a
  document cannot launch unknown programs.
- Images use paths relative to the folder that contains the `.md` file.

### Export PDF and Print

- **Export as PDF** (Ctrl+Shift+E) asks where to save, then writes the open document as an A4 PDF, with the document
  content only, always in light colours.
- **Print** (Ctrl+P) opens the print dialog. You can choose the **Microsoft Print to PDF** printer to save a PDF with a
  different paper size.
- On Linux, **Export as PDF** is not supported: the command needs WebView2, which exists only on Windows.

### App settings

Click ⚙ in the sidebar footer or **⋯ → Settings** (Ctrl+,). Changes apply immediately to every window.

| Tab | Contains |
|:----|:---------|
| General | Language (Tiếng Việt, English, 简体中文, 日本語, 한국어 or Follow System); Save automatically (Off / After 1 second / When leaving the window); Reopen tabs at start; Automatically check for updates; Send error reports (see below). |
| Editor | Text size; Line numbers; Soft wrap; Check spelling; Close brackets and quotes. |
| Appearance | Light, Dark or System; Markdown style (typeface, line width, code font), Colour by section, Line breaks as typed (off by default: lines next to each other join into one paragraph, as on GitHub), Content width (Narrow / Medium / Wide); the preview uses the same style as the reading pane. |
| Shortcuts | The shortcut table; open it quickly with Ctrl+/. |
| Connections | AI assistants: share the open folder with AI assistants through MCP; Assistant apps: connect Claude Desktop, Cursor, VS Code, and the command for Claude Code. See [AI assistants (MCP)](#ai-assistants-mcp). |

#### Error reports

**Settings → General → Error reports → Send error reports** is off by default; the section is there when your MDER build
has error reporting. When it is on, each time the MDER interface hits an error, the app sends the MDER server
(`api.mder.app`) the error message, where the error occurred in the app's code, the app version, the operating system and
the time. Before sending, MDER removes email addresses, strings that look like access tokens, the parameter part of web
addresses, home-folder paths and file names. MDER does not send document contents, file names, working-folder paths,
account information or cookies. The app sends at most 10 reports each time it is opened, one per error; turning the switch
off stops sending immediately. Details are in the [privacy policy](https://mder.app/privacy).

### AI assistants (MCP)

MDER ships with `mder-mcp`, a program that runs on your machine so AI assistants (Claude Desktop, Claude Code, Cursor, VS
Code…) can read, search and, when allowed, edit the documents in the folders you share. No documents are sent to any
server.

1. Open a folder, go to **Settings → Connections**, and turn on **AI assistants through local MCP**. By default the
   assistant is read-only. To let the assistant create and edit `.md` files, also turn on **Allow writing files**; MDER
   keeps the old copy in the folder's `.mder/history`.
2. In the **Assistant apps** section, click **Connect** next to the app, then restart that app. MDER only adds an `mder`
   entry to the app's MCP configuration file, keeps the other entries and saves the old file right beside it
   (`<file>.mder-backup-<time>`). For Claude Code, click **Copy** and run the command in a terminal.
3. Turning sharing off or clicking **Stop sharing** takes effect immediately.

Where `mder-mcp` is, by installation type:

| Version | Location |
|:--------|:---------|
| Windows (installed and portable) | `mder-mcp.exe` next to `MDER.exe` |
| Linux, .deb package | `/usr/bin/mder-mcp` |
| Linux, AppImage | When you click **Connect**, MDER copies `mder-mcp` to `~/.local/share/vn.hvn.markdownviewer/bin/mder-mcp`, because the folder inside an AppImage exists only while the app is running. After the AppImage updates, open **Settings → Connections** once: MDER copies `mder-mcp` again if the copied one differs from the one in the AppImage. |

The configuration files the **Connect** button edits on Linux: Claude Desktop `~/.config/Claude/claude_desktop_config.json`,
Cursor `~/.cursor/mcp.json`, VS Code `~/.config/Code/User/mcp.json`. On Windows: `%APPDATA%\Claude\claude_desktop_config.json`,
`%USERPROFILE%\.cursor\mcp.json`, `%APPDATA%\Code\User\mcp.json`.

### Shortcuts

| Action | Shortcut |
|:-------|:--------:|
| Open folder | Ctrl+O |
| New document | Ctrl+N |
| Search the workspace | Ctrl+K |
| Find in the document | Ctrl+F |
| Next / previous match | F3 or Enter / Shift+F3 or Shift+Enter |
| Save | Ctrl+S |
| View / Split / Edit | Ctrl+1 / Ctrl+2 / Ctrl+3 |
| Next / previous tab | Ctrl+Tab / Ctrl+Shift+Tab |
| Close tab | Ctrl+W |
| Bold, italic, code | Ctrl+B, Ctrl+I, Ctrl+E |
| Insert link | Ctrl+Shift+K |
| Bulleted, numbered, task list | Ctrl+Shift+8, Ctrl+Shift+7, Ctrl+Shift+9 |
| Export as PDF (A4) | Ctrl+Shift+E |
| Print | Ctrl+P |
| Open Settings | Ctrl+, |
| Keyboard shortcuts | Ctrl+/ |
| Open this guide | F1 |
| Close a dialog | Esc |

### Updates

Click **⋯ → Check for Updates…** to look for a new version right away. When there is one, the app shows the version
number and the release notes:

- **Installed version:** click **Install and Relaunch**. The app downloads the new installer, checks the digital
  signature, installs, and reopens by itself. An update is installed only when its signature matches the HVN GROUP key.
- **Portable version:** does not update itself. Click **Open Download Page**, download the new `portable.zip` file and
  unzip it over the old copy.
- **MSI version (installed by your IT team):** does not update itself; your IT team pushes new versions.
- **AppImage (Linux):** click **Install and Relaunch**. The app downloads the new AppImage, checks the digital signature,
  overwrites the AppImage file in use and reopens by itself. The folder that holds the AppImage file must be writable. An
  extracted AppImage (`--appimage-extract`) does not update itself.
- **.deb package (Linux):** does not update itself; the dialog reports the new version and reminds you to install the new
  package. Click **Open Download Page**, download the new `MDER-linux-amd64.deb` file and install it over the old one with
  `sudo apt install ./MDER-linux-amd64.deb`.

**Updating from HVN Markdown Viewer 1.x:** the MDER installer removes the old HVN Markdown Viewer before installing, so the
machine is left with one app. Your settings and language stay; the Start menu shortcut and the association with `.md`
files move to MDER.

If the ⋯ menu has no Check for Updates item, this build does not have automatic updates turned on: download the new version
by hand from the Releases page.

### Troubleshooting

| Symptom | What to do |
|:--------|:-----------|
| Windows blocks the installer | Click **More info → Run anyway** (see Installation). |
| The app opens a blank window | Install or update the Microsoft Edge WebView2 Runtime from Microsoft's page. |
| Double-clicking a `.md` file does not open the app | Windows: right-click the file → **Open with → Choose another app** → choose MDER, tick **Always**. Linux (.deb): right-click the file → **Open With** → choose MDER and make it the default, or run `xdg-mime default MDER.desktop text/markdown`. The AppImage does not associate itself with `.md` files. |
| The AppImage does not run and reports missing FUSE | Install the FUSE 2 library: `sudo apt install libfuse2` (Ubuntu 22.04) or `sudo apt install libfuse2t64` (Ubuntu 24.04). You can run it without FUSE: `./MDER-linux-x86_64.AppImage --appimage-extract-and-run`. |
| A file is missing from the tree | Hidden files and files in `node_modules` or `target` are not listed; in a workspace with more than 20,000 Markdown files, the excess is skipped. |
| Cannot assign or rename a category of a file | The file's front matter has YAML the app does not edit by itself; open the file in Edit mode and fix the `categories:` line by hand. If it reports that it cannot write the file, check whether the folder is read-only. |
| An image does not show | Check that the image path is relative to the folder that contains the `.md` file. |
| An item in Settings is dimmed and says **Managed by your organization** | Your company's IT team locked it on this computer. Ask them if you need it changed. |
| The app reports it cannot check for updates | Check your network connection or company proxy (the app needs access to `github.com`), then try again. |

### Support

- Technical email: [kythuat@mder.app](mailto:kythuat@mder.app)
- Hotline: 024.9999.7777
- Website: [mder.app](https://mder.app)

---

HVN GROUP · mder.app
