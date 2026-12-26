# Hướng dẫn sử dụng MDER cho Mac

[Tiếng Việt](#tiếng-việt) · [English](#english)

## Tiếng Việt

MDER (Markdown Editor & Reader, trước đây là HVN Markdown Viewer) là ứng dụng đọc và soạn tài liệu Markdown cho máy Mac
chip Apple, chạy macOS 13 Ventura trở lên. Mỗi cửa sổ làm việc với một **thư mục** (gọi là workspace): cây thư mục bên
trái, các tài liệu mở thành tab, tìm nhanh trên toàn thư mục, xem và sửa trong cùng một cửa sổ.

### Cài đặt

1. Tải `MDER-macOS.dmg` tại trang [Releases](https://github.com/hvngroup/universal-mder-app-releases/releases).
   Muốn kiểm tra file tải về nguyên vẹn, so mã trong `MDER-macOS.dmg.sha256` với kết quả lệnh
   `shasum -a 256 MDER-macOS.dmg`.
2. Mở file `.dmg`, kéo **MDER** vào lối tắt **Applications** ngay bên cạnh.
3. Mở app từ **Applications**. App được ký Developer ID của HVN GROUP và đã qua kiểm tra của Apple, nên macOS chỉ hỏi xác
   nhận lần đầu: bấm **Open**.
4. Đặt làm app mặc định cho file `.md`: chuột phải một file `.md` → **Get Info** → **Open with** → chọn app → **Change
   All…**.

Giao diện mặc định bằng tiếng Việt. Tên nút và menu trong tài liệu này ghi tiếng Việt, kèm tên tiếng Anh trong ngoặc cho
máy đang dùng giao diện tiếng Anh.

### Mở thư mục và tài liệu

- **Nhấp đúp file `.md`** trong Finder: app mở thư mục chứa file làm workspace và mở file thành tab. Nếu một cửa sổ đang
  mở thư mục đó, file mở thành tab mới trong cửa sổ ấy.
- **Tệp → Mở thư mục…** (File → Open Folder…, ⌘O): chọn một thư mục làm workspace. **Tệp → Mở gần đây** (Open Recent) liệt
  kê 10 thư mục dùng gần nhất.
- Kéo một thư mục hoặc file `.md` thả vào icon app trên Dock.
- Mở app không kèm file: app mở lại workspace dùng gần nhất và các tab đang mở lần trước (có thể tắt trong Cài đặt).
- **Tệp → Cửa sổ mới** (New Window, ⇧⌘N) mở thêm một cửa sổ để chọn thư mục khác.

App nhận các đuôi `.md`, `.markdown`, `.mdown`, `.mkd`, `.mkdn`. Cây thư mục bỏ qua thư mục và file ẩn (tên bắt đầu bằng
dấu chấm, như `.git`), `node_modules` và `target`.

### Giao diện

| Khu vực | Nội dung |
|:--------|:---------|
| Thanh bên trái | Ba tab: **Thư mục** (Files) là cây thư mục của workspace; **Mục lục** (Contents) là các heading của tài liệu đang mở, mỗi phần một màu; **Category** là các category của workspace. Chân thanh bên ghi tên file, số từ, thời gian đọc và nút ⚙ Cài đặt. |
| Thanh công cụ | Tên và đường dẫn tài liệu, ô **Tìm** (⌘K), ba chế độ **Xem / Chia đôi / Sửa**, In, Xuất PDF, **Lưu** và nút **⋯**. |
| Thanh tab | Mỗi tài liệu đang mở là một tab; chấm đỏ là còn thay đổi chưa lưu. Kéo tab để đổi thứ tự. |
| Hàng phía trên nội dung | Nút định dạng (ở Chia đôi và Sửa), các category của tài liệu và nút **+ Category**, trạng thái **Đã lưu / Chưa lưu / Có xung đột**. |
| Vùng nội dung | Tài liệu đã định dạng: bảng, task list, khối code có tô màu, trích dẫn, chú thích cuối trang, ảnh. Front matter YAML ở đầu file không hiện trong bản xem. |

Các lệnh cũng có trên thanh menu của macOS: **Tệp** (mở, lưu, đóng, in), **Sửa** (tìm), **Xem** (ba chế độ, thanh bên),
**Định dạng**. Giao diện đổi theo chế độ Sáng/Tối của macOS, hoặc theo lựa chọn trong Cài đặt.

### Xem, chia đôi và sửa

- **Xem** (View, ⌘1): chỉ bản đã định dạng.
- **Chia đôi** (Split, ⌘2): bên trái là nội dung Markdown, bên phải là bản xem; cuộn một bên thì bên kia cuộn theo.
- **Sửa** (Edit, ⌘3): chỉ trình soạn thảo.

Trong Chia đôi và Sửa có hàng nút định dạng (cũng có trong menu **Định dạng**): tiêu đề, đậm, nghiêng, liên kết, code, danh
sách, danh sách đánh số, danh sách việc cần làm, chèn bảng, chèn khối code, và **Hướng dẫn cú pháp** với ví dụ cho từng cú
pháp. Gõ tiếng Việt bằng bộ gõ của macOS (Telex, VNI) như trong mọi app khác.

### Lưu và xung đột

- **Lưu** (Save, ⌘S). Tab và file trong cây có chấm đỏ khi còn thay đổi chưa lưu.
- **Tự động lưu** bật sẵn: lưu sau 1 giây ngừng gõ, nên thay đổi được đồng bộ mà không cần Ctrl+S. Trong Cài đặt có thể đổi sang lưu khi chuyển sang cửa sổ khác, hoặc tắt.
- Khi file đang mở được sửa bằng chương trình khác: nếu anh chị chưa sửa gì, app tự cập nhật nội dung mới. Nếu đang có
  thay đổi chưa lưu, app hiện thanh vàng với ba lựa chọn: **So sánh**, **Tải bản trên đĩa** (có Hoàn tác) hoặc **Giữ bản
  của tôi**. App không bao giờ ghi đè file đã đổi trên đĩa mà không hỏi.
- Đóng tab (⌘W), cửa sổ (⇧⌘W) hoặc thoát app (⌘Q) khi còn thay đổi chưa lưu: app hỏi **Lưu / Không lưu / Huỷ**. ⌘W khi không
  còn tab nào thì đóng cửa sổ.

### Tạo, đổi tên và xoá tài liệu

- **Tài liệu mới** (⌘N, hoặc nút dấu cộng cạnh tên workspace): tạo trong thư mục của tài liệu đang mở; app tự thêm đuôi `.md`
  và báo nếu tên đã có.
- **Đổi tên** và **Chuyển vào thùng rác:** chuột phải một file trong cây, hoặc bấm nút ⋯ hiện ra khi rê chuột lên file. File
  vào Thùng rác của macOS; ngay sau đó có nút **Hoàn tác** để lấy lại.

### Category

Category phân loại tài liệu độc lập với thư mục, ghi trong front matter của file (`categories: [Dự án/HVN Cloud, Biên
bản]`), lồng nhau bằng `/`. App đọc cả khoá `category` và `tags` của Obsidian, Jekyll, Hugo.

- **Gán:** bấm **+ Category** phía trên nội dung, gõ để tìm hoặc tạo mới; bấm × để gỡ. Thay đổi được ghi xuống file ngay.
  Hoặc kéo một tài liệu từ tab Thư mục thả vào một category.
- **Lọc:** trong tab Category, chọn một hoặc nhiều category; **Tất cả** hoặc **Bất kỳ**; category cha gồm cả category con.
- **Đổi tên, gộp, xoá, màu và biểu tượng:** bấm ⋯ cạnh một category. Có nút **Hoàn tác** sau mỗi thay đổi, và nút ↶ ở đầu
  tab Category hoàn tác thay đổi gần nhất kể cả sau khi mở lại app.

Màu, biểu tượng và nhật ký hoàn tác nằm trong thư mục ẩn `.mder` của workspace. Front matter có YAML app không chắc sửa
đúng (anchor `&`, giá trị nhiều dòng, khoá trùng) thì app không tự sửa và báo để anh chị sửa tay ở chế độ Sửa.

### Tìm kiếm

- **Tìm trong workspace** (⌘K): tìm tên file và nội dung mọi tài liệu trong thư mục, gõ không dấu cũng được (`ke hoach` tìm
  ra "Kế hoạch"). Enter mở tài liệu và nhảy tới đúng dòng. Thêm `category:"Dự án"` để chỉ tìm trong một category.
- **Tìm trong tài liệu** (⌘F ở chế độ Xem): mọi kết quả được tô vàng. ⌘G hoặc Enter sang kết quả tiếp, ⇧⌘G hoặc ⇧Enter về
  kết quả trước, Esc đóng thanh tìm.

### Liên kết trong tài liệu

- Link web (`https://…`) và email (`mailto:…`) mở bằng trình duyệt hoặc ứng dụng thư mặc định.
- Link tới mục trong cùng tài liệu (`#ten-muc`) cuộn tới mục đó.
- Link tới file Markdown khác mở thành tab (hoặc trong cửa sổ của thư mục chứa file đó).
- Link tới file khác (PDF, ảnh, ứng dụng…) chỉ hiện file đó trong Finder, không tự mở.
- Ảnh dùng đường dẫn tương đối so với thư mục chứa file `.md`, và chỉ hiển thị ảnh nằm trong workspace.

### Xem nhanh bằng phím Space (Quick Look)

Chọn file `.md` trong Finder và bấm Space để xem bản đã định dạng mà không cần mở app.

Nếu Quick Look vẫn hiện văn bản thô:

1. Đảm bảo app nằm trong **Applications** và đã được mở ít nhất một lần.
2. Kiểm tra **System Settings → General → Login Items & Extensions → Quick Look** đã bật MDER.
3. Chạy `qlmanage -r` trong Terminal rồi thử lại.

Trong Quick Look, ảnh theo đường dẫn tương đối có thể không hiển thị do giới hạn sandbox của macOS; mở bằng app để xem đầy đủ.

### Xuất PDF và In

- **Tệp → Xuất PDF…** (Export as PDF…, ⇧⌘E) lưu tài liệu đang mở thành PDF khổ A4, chỉ gồm nội dung, luôn ở màu sáng.
- **Tệp → In…** (Print…, ⌘P) mở hộp thoại in của macOS.

### Cài đặt ứng dụng

Mở bằng **MDER → Cài đặt…** (Settings…, ⌘,) hoặc nút ⚙ ở chân thanh bên. Thay đổi áp dụng ngay cho mọi cửa sổ.

| Tab | Gồm |
|:----|:----|
| Chung (General) | Ngôn ngữ (Tiếng Việt, English, 简体中文, 日本語, 한국어 hoặc Theo hệ thống); Tự động lưu; Mở lại các tab khi khởi động; Tự động kiểm tra bản cập nhật; Gửi báo cáo lỗi (xem dưới). |
| Trình soạn thảo (Editor) | Cỡ chữ; số dòng; ngắt dòng mềm; kiểm tra chính tả; tự đóng ngoặc và dấu nháy. |
| Giao diện (Appearance) | Sáng, Tối hoặc Theo hệ thống; kiểu hiển thị Markdown (chữ, độ rộng dòng, font code), tô màu theo section, xuống dòng như khi gõ (tắt sẵn: các dòng liền nhau nối thành một đoạn như GitHub), độ rộng nội dung; bản xem trước theo đúng kiểu của khung đọc. |
| Phím tắt (Shortcuts) | Bảng phím tắt; mở nhanh bằng ⌘/. |

Đổi ngôn ngữ áp dụng ngay cho cửa sổ; thanh menu của macOS đổi theo sau khi thoát hẳn app (⌘Q) và mở lại.

#### Báo cáo lỗi

**Cài đặt → Chung → Báo cáo lỗi → Gửi báo cáo lỗi** (Send error reports) mặc định tắt; mục này có khi bản MDER đang
dùng có tính năng báo lỗi. Khi bật, mỗi lần giao diện MDER gặp lỗi, app gửi về máy chủ MDER (`api.mder.app`): thông báo
lỗi, vị trí lỗi trong mã của app, phiên bản app, hệ điều hành và thời điểm. Trước khi gửi, MDER xoá địa chỉ email, chuỗi
trông như mã truy cập, phần tham số của địa chỉ web, đường dẫn thư mục cá nhân và tên tệp. MDER không gửi nội dung tài
liệu, tên tệp, đường dẫn thư mục làm việc, thông tin tài khoản hay cookie. Mỗi lần mở app gửi tối đa 10 báo cáo, mỗi lỗi
một lần; tắt công tắc thì ngừng gửi ngay. Chi tiết trong [chính sách quyền riêng tư](https://mder.app/privacy).

### Phím tắt

| Thao tác | Phím tắt |
|:---------|:--------:|
| Mở thư mục | ⌘O |
| Tài liệu mới / Cửa sổ mới | ⌘N / ⇧⌘N |
| Tìm trong workspace | ⌘K |
| Tìm trong tài liệu | ⌘F |
| Kết quả tìm tiếp theo / trước | ⌘G / ⇧⌘G |
| Lưu | ⌘S |
| Xem / Chia đôi / Sửa | ⌘1 / ⌘2 / ⌘3 |
| Ẩn/hiện thanh bên | ⌃⌘S |
| Tab tiếp theo / trước | ⌃Tab / ⌃⇧Tab |
| Đóng tab / Đóng cửa sổ | ⌘W / ⇧⌘W |
| Đậm, nghiêng, code | ⌘B, ⌘I, ⌘E |
| Tiêu đề / Chèn liên kết | ⌥⌘H / ⇧⌘K |
| Danh sách, đánh số, việc cần làm | ⇧⌘8, ⇧⌘7, ⇧⌘9 |
| Xuất PDF (khổ A4) / In | ⇧⌘E / ⌘P |
| Mở Cài đặt | ⌘, |
| Bảng phím tắt | ⌘/ |
| Mở hướng dẫn này | ⌘? |
| Đóng hộp thoại | Esc |

### Cập nhật

App tự kiểm tra bản mới (tắt được trong Cài đặt). Kiểm tra ngay bằng **MDER → Kiểm tra cập nhật…** (Check for Updates…).
Bản cập nhật chỉ được cài khi có chữ ký số khớp với khoá của HVN GROUP.

**Cập nhật từ HVN Markdown Viewer 1.x:** sau khi cài bản cập nhật, app tự đổi tên file `HVN Markdown Viewer.app` thành
`MDER.app` ở lần mở kế tiếp; cài đặt và ngôn ngữ giữ nguyên. App giữ tên cũ khi trong cùng thư mục đã có `MDER.app`, hoặc
khi tài khoản không có quyền ghi vào thư mục đó; khi ấy có thể xoá bản cũ và cài `MDER-macOS.dmg`.

### Xử lý sự cố

| Hiện tượng | Cách xử lý |
|:-----------|:-----------|
| macOS báo không mở được app | Làm theo bước 3 phần Cài đặt. |
| Không thấy một file trong cây | File ẩn, file trong `node_modules` hoặc `target` không được liệt kê; workspace quá 20.000 file Markdown thì phần dư bị bỏ qua. |
| Ảnh không hiển thị | Kiểm tra đường dẫn ảnh tương đối so với thư mục chứa file `.md`, và ảnh phải nằm trong workspace. |
| Không gán được category của một file | Front matter có YAML app không tự sửa; sửa dòng `categories:` bằng tay ở chế độ Sửa. |
| Quick Look không hoạt động | Xem phần Xem nhanh bằng phím Space. |
| Menu chưa đổi ngôn ngữ | Thoát hẳn app (⌘Q) rồi mở lại. |

### Hỗ trợ

- Email kỹ thuật: [kythuat@mder.app](mailto:kythuat@mder.app)
- Hotline: 024.9999.7777
- Website: [mder.app](https://mder.app)

## English

MDER (Markdown Editor & Reader, formerly HVN Markdown Viewer) is an app for reading and writing Markdown documents on Macs
with Apple silicon, running macOS 13 Ventura or later. Each window works with one **folder** (called a workspace): the
folder tree on the left, documents open as tabs, quick search across the whole folder, and viewing and editing in the same
window.

### Installation

1. Download `MDER-macOS.dmg` from the [Releases](https://github.com/hvngroup/universal-mder-app-releases/releases) page.
   To check that the download is intact, compare the hash in `MDER-macOS.dmg.sha256` with the output of
   `shasum -a 256 MDER-macOS.dmg`.
2. Open the `.dmg` file and drag **MDER** onto the **Applications** shortcut next to it.
3. Open the app from **Applications**. The app is signed with the HVN GROUP Developer ID and has passed Apple's checks, so
   macOS only asks you to confirm the first time: click **Open**.
4. To make it the default app for `.md` files: right-click a `.md` file → **Get Info** → **Open with** → choose the app →
   **Change All…**.

The interface is in Vietnamese by default. Button and menu names in this guide are the English interface names; to switch
the interface to English, choose **English** under **Settings → General → Language**.

### Open folders and documents

- **Double-click a `.md` file** in Finder: the app opens the folder that contains the file as the workspace and opens the
  file as a tab. If a window already has that folder open, the file opens as a new tab in that window.
- **File → Open Folder…** (⌘O): choose a folder as the workspace. **File → Open Recent** lists the 10 folders you used most
  recently.
- Drag a folder or a `.md` file onto the app icon in the Dock.
- Open the app without a file: it reopens the most recent workspace and the tabs that were open last time (you can turn
  this off in Settings).
- **File → New Window** (⇧⌘N) opens another window so you can choose a different folder.

The app recognises the extensions `.md`, `.markdown`, `.mdown`, `.mkd` and `.mkdn`. The folder tree skips hidden folders
and files (names that start with a dot, such as `.git`), `node_modules` and `target`.

### Interface

| Area | Contents |
|:-----|:---------|
| Left sidebar | Three tabs: **Files** is the workspace's folder tree; **Contents** lists the headings of the open document, one colour per section; **Categories** lists the workspace's categories. The sidebar footer shows the file name, word count, reading time and the ⚙ Settings button. |
| Toolbar | Document name and path, the **Search** box (⌘K), the three modes **View / Split / Edit**, Print, Export as PDF, **Save** and the **⋯** button. |
| Tab bar | Each open document is a tab; a red dot means unsaved changes. Drag a tab to reorder it. |
| Row above the content | Formatting buttons (in Split and Edit), the document's categories and the **+ Category** button, and the status **Saved / Unsaved / Version conflict**. |
| Content area | The formatted document: tables, task lists, highlighted code blocks, quotes, footnotes, images. YAML front matter at the top of the file is not shown in the preview. |

The commands are also in the macOS menu bar: **File** (open, save, close, print), **Edit** (find), **View** (the three
modes, sidebar), **Format**. The appearance follows macOS Light/Dark mode, or your choice in Settings.

### View, Split and Edit

- **View** (⌘1): the formatted version only.
- **Split** (⌘2): the Markdown source on the left, the preview on the right; scrolling one side scrolls the other.
- **Edit** (⌘3): the editor only.

Split and Edit show a row of formatting buttons (also in the **Format** menu): heading, bold, italic, link, code, bulleted
list, numbered list, task list, insert table, insert code block, and **Syntax guide** with an example for each syntax.
Type Vietnamese with the macOS input methods (Telex, VNI) as in any other app.

### Save and conflicts

- **Save** (⌘S). Tabs and files in the tree show a red dot while they have unsaved changes.
- **Save automatically** is on by default: it saves 1 second after you stop typing, so changes sync without ⌘S. In
  Settings you can switch it to save when you leave the window, or turn it off.
- When the open file is changed by another program: if you have not edited anything, the app updates to the new content
  by itself. If you have unsaved changes, the app shows a yellow bar with three choices: **Compare**, **Use the disk
  version** (with Undo) or **Keep mine**. The app never overwrites a file that changed on disk without asking.
- Closing a tab (⌘W), a window (⇧⌘W) or quitting the app (⌘Q) with unsaved changes: the app asks **Save / Don't Save /
  Cancel**. ⌘W with no tab left closes the window.

### Create, rename and delete documents

- **New document** (⌘N, or the plus button next to the workspace name): creates it in the folder of the open document; the
  app adds the `.md` extension itself and tells you if the name already exists.
- **Rename** and **Move to Trash:** right-click a file in the tree, or click the ⋯ button that appears when you hover over
  the file. The file goes to the macOS Trash; right afterwards there is an **Undo** button to get it back.

### Categories

Categories sort documents independently of folders. They are stored in the file's front matter (`categories: [Projects/HVN
Cloud, Meeting minutes]`) and nest with `/`. The app also reads the `category` and `tags` keys used by Obsidian, Jekyll and Hugo.

- **Assign:** click **+ Category** above the content, type to search or create a new one; click × to remove it. The change
  is written to the file immediately. Or drag a document from the Files tab onto a category.
- **Filter:** in the Categories tab, select one or more categories; **All** or **Any**; a parent category includes its
  subcategories.
- **Rename, merge, delete, colour and icon:** click ⋯ next to a category. Each change has an **Undo** button, and the ↶
  button at the top of the Categories tab undoes the latest change, even after reopening the app.

Colours, icons and the undo log live in the workspace's hidden `.mder` folder. If the front matter has YAML the app is
not sure it can edit correctly (an `&` anchor, multi-line values, duplicate keys), the app does not edit it and tells you
to fix it by hand in Edit mode.

### Search

- **Search the workspace** (⌘K): searches file names and the contents of every document in the folder, and works without
  accents (`ke hoach` finds "Kế hoạch"). Enter opens the document and jumps to the right line. Add `category:"Projects"`
  to search within one category only.
- **Find in the document** (⌘F in View mode): every match is highlighted in yellow. ⌘G or Enter goes to the next match,
  ⇧⌘G or ⇧Enter to the previous one, Esc closes the find bar.

### Links in documents

- Web links (`https://…`) and email links (`mailto:…`) open in your default browser or mail app.
- A link to a section in the same document (`#section-name`) scrolls to that section.
- A link to another Markdown file opens it as a tab (or in the window of the folder that contains that file).
- A link to any other file (PDF, image, application…) only reveals the file in Finder; it does not open it.
- Images use paths relative to the folder that contains the `.md` file, and only images inside the workspace are shown.

### Quick Look with the Space bar

Select a `.md` file in Finder and press Space to see the formatted version without opening the app.

If Quick Look still shows raw text:

1. Make sure the app is in **Applications** and has been opened at least once.
2. Check that MDER is turned on under **System Settings → General → Login Items & Extensions → Quick Look**.
3. Run `qlmanage -r` in Terminal and try again.

In Quick Look, images that use relative paths may not appear because of macOS sandbox limits; open the file in the app to
see everything.

### Export PDF and Print

- **File → Export as PDF…** (⇧⌘E) saves the open document as an A4 PDF, with the content only, always in light colours.
- **File → Print…** (⌘P) opens the macOS print dialog.

### App settings

Open with **MDER → Settings…** (⌘,) or the ⚙ button in the sidebar footer. Changes apply immediately to every window.

| Tab | Contains |
|:----|:---------|
| General | Language (Tiếng Việt, English, 简体中文, 日本語, 한국어 or Follow System); Save automatically; Reopen tabs at start; Automatically check for updates; Send error reports (see below). |
| Editor | Text size; Line numbers; Soft wrap; Check spelling; Close brackets and quotes. |
| Appearance | Light, Dark or System; Markdown style (typeface, line width, code font), Colour by section, Line breaks as typed (off by default: lines next to each other join into one paragraph, as on GitHub), Content width; the preview uses the same style as the reading pane. |
| Shortcuts | The shortcut table; open it quickly with ⌘/. |

A language change applies to the window immediately; the macOS menu bar changes after you quit the app completely (⌘Q) and
open it again.

#### Error reports

**Settings → General → Error reports → Send error reports** is off by default; the section is there when your MDER build
has error reporting. When it is on, each time the MDER interface hits an error, the app sends the MDER server
(`api.mder.app`) the error message, where the error occurred in the app's code, the app version, the operating system and
the time. Before sending, MDER removes email addresses, strings that look like access tokens, the parameter part of web
addresses, home-folder paths and file names. MDER does not send document contents, file names, working-folder paths,
account information or cookies. The app sends at most 10 reports each time it is opened, one per error; turning the switch
off stops sending immediately. Details are in the [privacy policy](https://mder.app/privacy).

### Shortcuts

| Action | Shortcut |
|:-------|:--------:|
| Open folder | ⌘O |
| New document / New window | ⌘N / ⇧⌘N |
| Search the workspace | ⌘K |
| Find in the document | ⌘F |
| Next / previous match | ⌘G / ⇧⌘G |
| Save | ⌘S |
| View / Split / Edit | ⌘1 / ⌘2 / ⌘3 |
| Show or hide the sidebar | ⌃⌘S |
| Next / previous tab | ⌃Tab / ⌃⇧Tab |
| Close tab / Close window | ⌘W / ⇧⌘W |
| Bold, italic, code | ⌘B, ⌘I, ⌘E |
| Heading / Insert link | ⌥⌘H / ⇧⌘K |
| Bulleted, numbered, task list | ⇧⌘8, ⇧⌘7, ⇧⌘9 |
| Export as PDF (A4) / Print | ⇧⌘E / ⌘P |
| Open Settings | ⌘, |
| Keyboard shortcuts | ⌘/ |
| Open this guide | ⌘? |
| Close a dialog | Esc |

### Updates

The app checks for new versions by itself (you can turn this off in Settings). Check right away with **MDER → Check for
Updates…**. An update is installed only when its digital signature matches the HVN GROUP key.

**Updating from HVN Markdown Viewer 1.x:** after you install the update, the app renames the file `HVN Markdown
Viewer.app` to `MDER.app` the next time it opens; your settings and language stay. The app keeps the old name when the
same folder already has an `MDER.app`, or when your account cannot write to that folder; in that case you can delete the
old copy and install `MDER-macOS.dmg`.

### Troubleshooting

| Symptom | What to do |
|:--------|:-----------|
| macOS says it cannot open the app | Follow step 3 of Installation. |
| A file is missing from the tree | Hidden files and files in `node_modules` or `target` are not listed; in a workspace with more than 20,000 Markdown files, the excess is skipped. |
| An image does not show | Check that the image path is relative to the folder that contains the `.md` file, and that the image is inside the workspace. |
| Cannot assign a category to a file | The front matter has YAML the app does not edit by itself; fix the `categories:` line by hand in Edit mode. |
| Quick Look does not work | See Quick Look with the Space bar. |
| The menu is still in the old language | Quit the app completely (⌘Q) and open it again. |

### Support

- Technical email: [kythuat@mder.app](mailto:kythuat@mder.app)
- Hotline: 024.9999.7777
- Website: [mder.app](https://mder.app)

---

HVN GROUP · mder.app
