# Đọc tài liệu từ GitHub

[Tiếng Việt](#tiếng-việt) · [English](#english)

## Tiếng Việt

MDER đọc file Markdown (`.md`, `.markdown`) ngay trong repo GitHub, không cần clone về máy. Tính năng đang được chuẩn bị:
mục này chỉ hiện trong bản MDER đã bật tính năng. Tài liệu từ GitHub **chỉ đọc**; ghi ngược lên GitHub để giai đoạn sau.

- **Gói Miễn phí**: mở repo công khai bằng đường link, không cần kết nối tài khoản.
- **Gói Pro**: kết nối tài khoản GitHub để đọc cả repo riêng tư mà anh chị cấp quyền, trên Mac, Windows, Linux và web.
- **Gói Doanh nghiệp**: quản trị viên tổ chức quyết định có cho kết nối GitHub hay không.

### Mở repo công khai bằng link

1. Bấm **Đọc repo GitHub** ở thanh bên hoặc trong menu, hoặc bấm ⌘⇧G (Ctrl+Shift+G trên Windows, Linux).
2. Dán link repo hoặc link một file `.md`, ví dụ `https://github.com/chu-so-huu/repo` hoặc
   `https://github.com/chu-so-huu/repo/blob/main/docs/huong-dan.md`, rồi bấm **Mở**.

Không kết nối tài khoản thì GitHub cho mỗi địa chỉ IP 60 lượt gọi một giờ; repo lớn có thể chạm giới hạn này. Khi đó MDER
báo thời điểm thử lại và vẫn cho đọc các file đã lưu đệm.

### Kết nối tài khoản GitHub (Pro)

1. Đăng nhập tài khoản MDER gói Pro, mở **Cài đặt → Kết nối**, tới mục **GitHub** và bấm **Kết nối GitHub**.
2. **Trên Mac, Windows, Linux**: MDER hiện một **mã một lần**. Bấm **Sao chép**, rồi **Mở github.com/login/device**,
   đăng nhập GitHub và dán mã. Nhập được cả từ trình duyệt trên máy khác. Mỗi mã dùng được 15 phút; hết hạn thì bấm
   **Lấy mã mới**.
   **Trên web**: trang chuyển sang github.com; đăng nhập xong, trình duyệt đưa anh chị quay lại MDER.
3. GitHub hỏi cho ứng dụng MDER xem **tất cả repo** hay **chỉ một số repo**. Chọn theo nhu cầu; đổi lại được bất cứ lúc
   nào bằng nút **Quản lý repo trên GitHub**.
4. Khi mục GitHub hiện **Đã kết nối**, danh sách **Repo đã cấp quyền** hiện ra. Bấm **Mở** cạnh một repo để đọc.

MDER chỉ xin hai quyền **Contents: Read** và **Metadata: Read**: đọc file và xem tên repo, nhánh, tag. MDER không sửa,
không commit, không xoá gì trên GitHub, không đọc issue, pull request, secrets hay cài đặt repo, và không thấy repo anh chị
chưa chọn.

Nội dung đi thẳng từ GitHub về máy, không qua máy chủ MDER. Bản desktop cất mã truy cập GitHub trong kho khoá của hệ điều
hành (Keychain, Windows Credential Manager, Secret Service). Trên web, máy chủ MDER cất mã làm mới đã mã hoá; trang chỉ giữ
mã truy cập trong bộ nhớ. MDER không bao giờ hiển thị mã này.

### Đọc tài liệu

- **Thanh bên** liệt kê các repo đang mở và cây thư mục chỉ gồm file `.md`. Ô **Lọc file .md** lọc theo tên.
- **Nhánh và tag**: bấm tên nhánh cạnh repo để chọn nhánh hoặc tag khác.
- **Mục lục** hiện bên phải khi cửa sổ đủ rộng. Link giữa các file trong repo mở ngay trong MDER; link ra ngoài mở trong
  trình duyệt. Ảnh trong repo riêng tư được tải bằng quyền của anh chị, MDER không tạo liên kết công khai.
- **Tìm**: ⌘F tìm trong trang; ⌘⇧F tìm tên file trong mọi repo và nội dung các file đã tải.
- **Sửa** bị tắt. Để sửa, bấm **Mở trên GitHub**, hoặc clone repo về máy rồi mở thư mục trong MDER.
  **Sao chép đường dẫn trên GitHub** chép link của file đang đọc.
- Phím tắt khác: ⌘R làm mới, ⌘W đóng tài liệu đang đọc, Esc đóng màn hình GitHub.

### Làm mới và thay đổi trên GitHub

Bấm **Làm mới** để kiểm tra commit mới. Với **Tự kiểm tra thay đổi mỗi 5 phút** (bật mặc định, ở Cài đặt → Kết nối → GitHub),
MDER kiểm tra khi cửa sổ đang mở. Khi file đang đọc có commit mới, MDER hiện thông báo **Tài liệu đã thay đổi trên GitHub** với nút
**Tải lại**; trang đang đọc không tự đổi.

**Lưu đệm để đọc khi mất mạng** (bật mặc định) giữ bản sao các file đã mở trên máy này. Mất mạng thì MDER hiện bản lưu đệm
kèm thời điểm lưu. Bản lưu đệm bị xoá khi ngắt kết nối hoặc khi GitHub thu hồi quyền.

### Khi có vấn đề

- **Chưa có repo nào được cấp quyền**: trên GitHub anh chị chưa chọn repo nào. Bấm **Chọn repo trên GitHub**, chọn repo,
  rồi bấm **Kiểm tra lại**.
- **Repo của tổ chức không hiện**: nếu tổ chức yêu cầu chủ tổ chức duyệt ứng dụng, GitHub gửi yêu cầu cài cho chủ tổ chức;
  repo của tổ chức chỉ hiện sau khi được duyệt. Nhờ chủ tổ chức duyệt ứng dụng MDER trên GitHub.
- **Tổ chức yêu cầu đăng nhập SAML**: bấm **Cho phép trên GitHub**, đăng nhập SAML của tổ chức, rồi thử lại.
- **Phiên đăng nhập GitHub đã hết hạn**: bấm **Đăng nhập lại**. Trong lúc đó vẫn đọc được file đã lưu đệm.
- **MDER không còn quyền đọc repo**: ứng dụng đã bị gỡ hoặc bị thu hồi trên GitHub. MDER đã xoá bản lưu đệm; bấm **Kết nối
  lại** nếu vẫn cần.
- **GitHub tạm giới hạn lượt gọi**: MDER tự thử lại sau thời gian GitHub báo và cho đọc bản lưu đệm trong lúc chờ.

### Repo GitHub của công ty

Dành cho tổ chức dùng gói **Doanh nghiệp**, trong các bản MDER đã có tính năng này.

**Thành viên.** Sau khi quản trị kết nối, anh chị đọc được các repo công ty đã chọn khi đăng nhập MDER, **không cần tài khoản
GitHub** và không phải tự kết nối. Tài liệu chỉ đọc, như repo khác. Rời hoặc bị xoá khỏi tổ chức thì mất quyền trong tối đa 1 giờ.
Tổ chức hết hạn gói cũng ngừng. Nếu quản trị tắt kết nối GitHub riêng, anh chị vẫn đọc được repo công ty và mở được repo công khai
bằng đường link. Nếu quản trị giới hạn theo tài khoản GitHub, chỉ repo riêng tư của các tài khoản đó hiện ra.

**Quản trị.** Chủ hoặc quản trị kết nối ở **Cài đặt → Tổ chức**: đăng nhập GitHub, cài ứng dụng MDER cho tổ chức GitHub của công ty,
chọn repo mà anh chị là quản trị. Mọi thành viên đọc được các repo này, kể cả người không có quyền trên GitHub. Xem
[Quản trị tổ chức](user-guide-org-admin.md#repo-github-của-công-ty).

Không mở được repo công ty: nhờ quản trị kiểm ứng dụng MDER còn được cài và không bị tạm ngưng trên GitHub, rồi chọn lại repo.

### Ngắt kết nối

**Cài đặt → Kết nối → GitHub → Ngắt kết nối**: trên máy này, MDER xoá mã truy cập GitHub và bản lưu đệm của mọi file đã mở
từ GitHub. Repo và file trên GitHub giữ nguyên. Để thu hồi quyền hoàn toàn, gỡ cả ứng dụng MDER trên GitHub:
**Settings › Applications › Installed GitHub Apps**.

## English

MDER reads Markdown files (`.md`, `.markdown`) straight from GitHub repositories, without cloning them. The feature is
being prepared: it only shows in MDER builds that have it turned on. Documents from GitHub are **read only**; writing back
to GitHub comes later.

- **Free plan**: opens public repositories by link, no account connection needed.
- **Pro plan**: connect your GitHub account to also read the private repositories you grant, on Mac, Windows, Linux and the
  web.
- **Business plan**: your organization's administrators decide whether GitHub may be connected.

### Open a public repository by link

1. Click **Read GitHub repositories** in the sidebar or the menu, or press ⌘⇧G (Ctrl+Shift+G on Windows and Linux).
2. Paste a link to a repository or a `.md` file, for example `https://github.com/owner/repo` or
   `https://github.com/owner/repo/blob/main/docs/guide.md`, then click **Open**.

Without an account connection GitHub allows 60 requests an hour per IP address; a large repository can reach that limit.
MDER then says when it will try again and keeps cached files readable.

### Connect your GitHub account (Pro)

1. Sign in to an MDER account on the Pro plan, open **Settings → Connections**, go to **GitHub** and click **Connect
   GitHub**.
2. **On Mac, Windows and Linux**: MDER shows a **one-time code**. Click **Copy**, then **Open github.com/login/device**,
   sign in to GitHub and paste the code. You can enter it from a browser on another device too. Each code works for 15
   minutes; when it expires, click **Get a new code**.
   **On the web**: the page goes to github.com; once you sign in, the browser brings you back to MDER.
3. GitHub asks whether the MDER app may see **all repositories** or **only some**. Choose what you need; change it any time
   with **Manage repositories on GitHub**.
4. When the GitHub section shows **Connected**, the **Granted repositories** list appears. Click **Open** next to one to
   read it.

MDER asks for only two permissions, **Contents: Read** and **Metadata: Read**: read files and see repository, branch and
tag names. MDER never changes, commits or deletes anything on GitHub, never reads issues, pull requests, secrets or
repository settings, and cannot see repositories you did not choose.

Content comes straight from GitHub to your device, not through MDER's servers. The desktop app keeps the GitHub token in
the operating system's key store (Keychain, Windows Credential Manager, Secret Service). On the web, MDER's server keeps
the refresh token encrypted and the page holds the access token in memory only. MDER never shows the token.

### Reading

- The **sidebar** lists the open repositories and a folder tree with only `.md` files. **Filter .md files** filters by
  name.
- **Branches and tags**: click the branch name next to a repository to pick another branch or tag.
- **Contents** shows on the right when the window is wide enough. Links between files in the repository open inside MDER;
  outside links open in the browser. Images in private repositories load with your access; MDER never makes a public link.
- **Search**: ⌘F finds in the page; ⌘⇧F searches file names in every repository and the text of loaded files.
- **Edit** is off. To edit, click **Open on GitHub**, or clone the repository and open its folder in MDER. **Copy the path
  on GitHub** copies the link of the file you are reading.
- More shortcuts: ⌘R refreshes, ⌘W closes the current document, Esc closes the GitHub screen.

### Refreshing and changes on GitHub

Click **Refresh** to check for new commits. With **Check for changes every 5 min** (on by default, in Settings → Connections →
GitHub), MDER checks while the window is open. When the file you are reading has a new commit, MDER shows **This document changed
on GitHub** with a **Reload** button; the page never changes by itself.

**Cache for reading offline** (on by default) keeps a copy of opened files on this device. Offline, MDER shows the cached
copy with the time it was saved. The cache is cleared when you disconnect or when GitHub revokes access.

### Troubleshooting

- **No repository granted yet**: you have not chosen a repository for MDER on GitHub. Click **Choose repositories on
  GitHub**, pick some, then **Check again**.
- **An organization's repositories are missing**: if the organization requires owner approval for apps, GitHub sends the
  install request to the organization's owners; its repositories appear only once they approve. Ask an owner to approve the
  MDER app on GitHub.
- **The organization requires SAML sign-in**: click **Allow on GitHub**, sign in with the organization's SAML, then try
  again.
- **Your GitHub session expired**: click **Sign in again**. Cached files stay readable meanwhile.
- **MDER can no longer read your repositories**: the app was uninstalled or its access revoked on GitHub. MDER cleared the
  cache; click **Connect again** if you still need it.
- **GitHub is limiting requests**: MDER tries again after the time GitHub gives and shows cached copies meanwhile.

### Company GitHub repositories

For organizations on the **Business** plan, in MDER builds that have the feature.

**Members.** Once an admin has connected, signing in to MDER is enough to read the chosen company repositories: **no GitHub account**
and nothing to connect. They are read only like any other. Leaving or being removed from the organization ends access within 1 hour
at most, and it stops when the organization's plan expires. If admins turn off personal GitHub connections, you still read company
repositories and open public ones by link. If they limit GitHub accounts, only private repositories of those accounts appear.

**Admins.** The owner or an admin connects in **Settings → Organization**: sign in to GitHub, install the MDER app on the company's
GitHub organization, and choose repositories you administer. Every member can read them, including people with no GitHub permission.
See [Administering an organization](user-guide-org-admin.md#company-github-repositories).

A company repository will not open: ask an admin to check that the MDER app is still installed and not suspended on GitHub, then
choose the repositories again.

### Disconnect

**Settings → Connections → GitHub → Disconnect**: on this device, MDER deletes the GitHub token and the cached copies of
every file opened from GitHub. Repositories and files on GitHub stay as they are. To withdraw access completely, also
uninstall the MDER app on GitHub: **Settings › Applications › Installed GitHub Apps**.
