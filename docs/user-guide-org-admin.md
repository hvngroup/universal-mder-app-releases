# Quản trị tổ chức (gói Doanh nghiệp)

[Tiếng Việt](#tiếng-việt) · [English](#english)

## Tiếng Việt

Dành cho **chủ** và **quản trị** của tổ chức dùng gói Doanh nghiệp. Mọi thao tác quản trị làm trên bản web, ở
**app.mder.app → Cài đặt → Tổ chức**. Một số mục chỉ hiện khi MDER đã bật tính năng đó.

Tài liệu chi tiết: [Kho dùng chung](user-guide-shared-vaults.md) · [Đăng nhập một lần](user-guide-sso.md) ·
[Cài hàng loạt và đặt chính sách máy](user-guide-it-admin.md) · [Repo GitHub](user-guide-github.md).

### Vai trò

Mỗi người chỉ thuộc một tổ chức. Tổ chức có đúng một chủ.

| Việc | Chủ | Quản trị | Thành viên |
|---|---|---|---|
| Dùng đầy đủ Pro, rời tổ chức | có (chủ phải chuyển quyền trước khi rời) | có | có |
| Mời và xoá thành viên | có | chỉ người vai trò Thành viên | không |
| Mời quản trị, đổi vai trò, chuyển quyền chủ | có | không | không |
| Đổi tên tổ chức; gia hạn và thêm chỗ bằng chuyển khoản | có | có | không |
| Thêm chỗ khi trả bằng thẻ qua Paddle | có | không | không |
| Tạo và quản lý Kho dùng chung | có | có | không |
| Cấu hình SSO | có | có | không |
| Bật và bắt buộc SSO, tạo bộ khoá tổ chức | có | không | không |
| Kết nối repo GitHub công ty, đặt chính sách GitHub và MCP | có | có | không |

### Mua, gia hạn, thêm chỗ

Giá xem tại [trang giá](https://mder.app/pricing). Tự mua từ 5 đến 200 chỗ, theo tháng hoặc theo năm; trên 200 chỗ hoặc cần
dùng thử (30 ngày, tối đa 10 người), liên hệ kinhdoanh@mder.app.

- **Mua:** trên trang giá bấm **Mua gói Doanh nghiệp** (hoặc mở `app.mder.app/checkout?plan=business`). Nhập tên tổ chức, số chỗ
  (gồm cả bạn) và thông tin xuất hoá đơn GTGT. Chuyển khoản đúng số tiền và nội dung; tổ chức mở khi tiền về. Thanh toán thẻ
  quốc tế chỉ có ở nơi đã mở bán.
- **Gia hạn:** nút **Gia hạn**. Trả bằng chuyển khoản không tự trừ tiền; MDER gửi email nhắc trước hạn. Trả bằng thẻ thì gói
  tự gia hạn.
- **Thêm chỗ giữa kỳ:** nút **Thêm chỗ**. Chuyển khoản: tính theo số ngày còn lại của kỳ, mọi chỗ hết hạn cùng một ngày.
- **Bớt chỗ:** nút **Số chỗ kỳ sau**, áp dụng từ kỳ sau, không thấp hơn số chỗ đang dùng.
- Tổ chức do đội kinh doanh tạo (dùng thử, hợp đồng) thì gia hạn và thêm chỗ qua đội kinh doanh.

Hoàn tiền gói Doanh nghiệp theo hợp đồng hoặc đơn hàng ([Điều khoản](https://mder.app/terms)).

### Mời người và đổi vai trò

1. Ở mục **Mời thành viên**, nhập email công việc, chọn vai trò, bấm **Gửi lời mời**. Lời mời giữ một chỗ và dùng được 7 ngày;
   **Gửi lại** hoặc **Huỷ lời mời** ở danh sách đang chờ.
2. Người được mời đăng nhập bằng đúng email đó rồi bấm **Tham gia tổ chức**. Người đang trả Pro cá nhân không được hoàn tiền;
   MDER tắt gia hạn khi làm được (Paddle), còn lại người đó tự tắt.
3. Để người có tên miền công ty tự vào khi đăng nhập lần đầu, dùng [SSO](user-guide-sso.md).

### Xoá một người khỏi tổ chức

Bấm **Xoá** cạnh tên, rồi **Xoá khỏi tổ chức**. Có hiệu lực ngay:

| Dữ liệu, quyền | Điều gì xảy ra |
|---|---|
| Pro từ tổ chức | Hết ngay. Người đó về gói của riêng họ |
| Tài liệu cá nhân (**Của tôi**, tệp trên máy) | Vẫn thuộc tài khoản của họ, tổ chức không lấy lại được. Không còn gói trả phí thì Đám mây MDER chỉ đọc ([Chính sách bảo mật](https://mder.app/privacy), mục 4) |
| Kho dùng chung | Mất quyền ngay; nội dung đã đóng góp ở lại trong kho. Bản đã tải về máy họ vẫn còn |
| Repo GitHub công ty | Không lấy được quyền đọc mới; quyền đang giữ hết hạn trong tối đa 1 giờ |
| Đăng nhập SSO | Không tự vào lại; chỉ vào lại bằng lời mời mới |

Sau khi xoá, mở màn quản lý các kho: nếu báo chưa xoay khoá, bấm **Xoay khoá lại**. Xoá một quản trị thì xoay thêm bộ khoá tổ
chức (**Xoay bộ khoá**). Người nghỉ việc còn cần khoá tài khoản trên hệ thống của công ty
([cách làm](user-guide-sso.md#khi-có-người-nghỉ-việc)).

Trước khi xoá, hãy yêu cầu người đó chuyển tài liệu của công ty đang nằm trong **Của tôi** vào Kho dùng chung.

### Chuyển quyền chủ

Chủ bấm **Chuyển quyền chủ** cạnh tên một thành viên. Chủ cũ thành quản trị. Chủ mới phải xoay bộ khoá tổ chức và lưu khoá khôi
phục tổ chức mới. Tổ chức trả bằng thẻ qua Paddle không chuyển được vì thanh toán gắn với người mua: liên hệ hỗ trợ.

### Khi hết hạn gói

1. **Chuyển khoản hoặc thẻ:** quá hạn mà chưa gia hạn, tổ chức được thêm **14 ngày**, thành viên vẫn dùng Pro. Tổ chức dùng thử
   không có thời gian này; tổ chức theo hợp đồng theo ngày đã thoả thuận.
2. Sau đó thành viên về Miễn phí (ai có Pro riêng thì giữ), Kho dùng chung **chỉ đọc**, repo GitHub công ty ngừng.
3. **90 ngày** sau đó, dữ liệu Kho dùng chung bị **xoá**. MDER gửi email cho chủ và quản trị trước 30 ngày và 7 ngày. Gia hạn
   trước ngày xoá thì giữ được dữ liệu.

Chính sách GitHub và MCP vẫn áp dụng cho thành viên kể cả khi hết hạn.

### Kho dùng chung

Nội dung, tên tệp và tên kho được mã hoá đầu cuối. **Chủ và quản trị mở được mọi kho** của tổ chức (quản trị tự thêm mình vào kho
khi cần đọc), nên chỉ cấp quyền quản trị cho người anh chị tin. Chủ tạo bộ khoá một lần và giữ **khoá khôi phục tổ chức** ở nơi an
toàn, ngoài máy tính; khoá chỉ hiện một lần. Mất khoá này và mọi chủ, quản trị giữ khoá thì không ai lấy lại được dữ liệu, kể cả
HVN GROUP. Dung lượng: 30 GB mỗi chỗ, tính chung. Xem [hướng dẫn Kho dùng chung](user-guide-shared-vaults.md).

### SSO và cài hàng loạt

- [SSO](user-guide-sso.md): Google Workspace, Microsoft Entra ID, OpenID Connect, SAML 2.0.
- [Cài hàng loạt và chính sách máy](user-guide-it-admin.md): MSI, PKG, DEB và mẫu chính sách từ bản MDER 2.1.10.

### Repo GitHub của công ty

Chủ hoặc quản trị kết nối một lần ở **Cài đặt → Tổ chức**, cho các bản MDER đã có tính năng này:

1. Ở thẻ **GitHub → Repo của công ty**, bấm **Đăng nhập GitHub**. Chưa cài ứng dụng MDER cho tổ chức GitHub của công ty thì bấm
   **Cài ứng dụng cho tổ chức GitHub khác** trong hộp chọn repo (có thể cần chủ tổ chức GitHub duyệt).
2. Chọn repo, tối đa 200, rồi bấm **Chia sẻ**. Muốn sửa danh sách, bấm **Đổi repo**; sau khi **Bỏ** một repo hoặc **Ngắt kết nối**,
   thành viên mất quyền trong tối đa 1 giờ.

Người kết nối phải là **quản trị (admin) của từng repo** được chọn; repo khác không hiện trong danh sách.

**Mọi thành viên của tổ chức đọc được các repo đã chọn, kể cả người không có tài khoản GitHub.** Quyền trên GitHub không còn
chặn họ, nên chỉ chọn repo cả công ty được xem. MDER chỉ đọc. Người bị xoá khỏi tổ chức mất quyền trong tối đa 1 giờ. Bỏ một
repo hoặc ngắt kết nối được bất cứ lúc nào, không cần đăng nhập GitHub.

### Chính sách cho kết nối của thành viên

Cũng ở **Cài đặt → Tổ chức**, khi anh chị chưa chỉnh gì thì mọi thứ được cho phép.

| Chính sách | Lựa chọn | Tác dụng |
|---|---|---|
| **Cho phép thành viên kết nối GitHub riêng** | bật (mặc định) hoặc tắt | Tắt thì thành viên không kết nối được tài khoản GitHub riêng; kết nối đang có bị ngắt |
| **Giới hạn theo tài khoản GitHub** | tắt (mặc định), hoặc danh sách (tối đa 50) | App chỉ hiện repo riêng tư của các tài khoản trong danh sách. Repo công khai mở bằng đường link không bị giới hạn |
| **Trợ lý AI (MCP từ xa)** | **Đọc và ghi** (mặc định), **Chỉ đọc**, **Tắt** | Có hiệu lực ở lời gọi kế tiếp; "đọc và ghi" nghĩa là mỗi người tự chọn cho từng trợ lý |
| **Thời hạn quyền** | 7, 30, 60, 90 (mặc định), 180 hoặc 365 ngày | Hết hạn thì trợ lý xin lại qua màn Cho phép. Rút ngắn thì trợ lý đang nối hết hạn sớm hơn, trợ lý đã quá hạn mới bị ngắt ngay; tăng lại chỉ áp dụng cho quyền mới |

Mục **Trợ lý của thành viên** liệt kê ai đang cho phép trợ lý nào. Bấm **Thu hồi** để ngắt một trợ lý ngay; người đó vẫn cho phép
lại được, muốn chặn hẳn thì chọn **Tắt**. Anh chị không thấy tài liệu trợ lý đọc.

Trợ lý AI chạy trên máy và việc đọc GitHub trên máy được khoá bằng [chính sách máy](user-guide-it-admin.md).

Cần hỗ trợ: [kythuat@mder.app](mailto:kythuat@mder.app).

## English

For the **owner** and **admins** of an organization on the **Business** plan. Administration is done in the web app, at
**app.mder.app → Settings → Organization**. Some sections appear only once MDER has turned the feature on. Button names below are
described in English; the screen shows them in your interface language.

Detailed guides: [Shared vaults](user-guide-shared-vaults.md) · [Single sign-on](user-guide-sso.md) ·
[Bulk install and device policy](user-guide-it-admin.md) · [GitHub repositories](user-guide-github.md).

### Roles

A person belongs to one organization only. An organization has exactly one owner.

| Task | Owner | Admin | Member |
|---|---|---|---|
| Full Pro features, leave the organization | yes (the owner transfers ownership first) | yes | yes |
| Invite and remove people | yes | members only | no |
| Invite admins, change roles, transfer ownership | yes | no | no |
| Rename; renew and add seats by bank transfer | yes | yes | no |
| Add seats when paying by card through Paddle | yes | no | no |
| Create and manage shared vaults | yes | yes | no |
| Configure SSO | yes | yes | no |
| Turn on and require SSO, create the organization's key set | yes | no | no |
| Connect company GitHub repositories, set GitHub and MCP policies | yes | yes | no |

### Buy, renew, add seats

Prices are on the [pricing page](https://mder.app/en/pricing). You can buy 5 to 200 seats yourself, monthly or yearly. For more
seats, or a trial (30 days, up to 10 people), write to kinhdoanh@mder.app.

- **Buy:** choose the Business plan on the pricing page, or open `app.mder.app/checkout?plan=business`. Enter the organization's
  name, the number of seats (including you) and the VAT invoice details. Bank transfer (VND) activates the organization when the
  money arrives. International card payment is available only where it is on sale.
- **Renew:** bank transfer is not charged automatically; MDER emails a reminder before the end of the term. Card subscriptions
  renew automatically.
- **Add seats mid-term:** by bank transfer you pay for the days left; all seats end on the same date.
- **Fewer seats:** set the seats of the next term; not below the seats in use.
- Organizations created by sales (trial, contract) renew and add seats through sales.

Refunds for Business follow your contract or order ([Terms](https://mder.app/terms)).

### Invite people and change roles

1. Enter a work email, choose a role and send the invitation. It holds one seat and works for 7 days; you can resend or cancel it.
2. The person signs in with that exact email and accepts. A personal Pro subscription is not refunded; MDER turns off its
   renewal where it can (Paddle), otherwise the person turns it off.
3. To let people on your domain join at first sign-in, use [SSO](user-guide-sso.md).

### Remove a person

Remove them from the member list. It takes effect at once:

| Data, access | What happens |
|---|---|
| Pro from the organization | Ends now. They fall back to their own plan |
| Personal documents (My documents in MDER Cloud, files on their computer) | Stay with their account; the organization cannot take them back. Without a paid plan their MDER Cloud is read only ([Privacy Policy](https://mder.app/en/privacy), section 4) |
| Shared vaults | Access ends at once; what they wrote stays in the vault. Copies already downloaded stay with them |
| Company GitHub repositories | No new access; what they hold expires within 1 hour at most |
| SSO | They are not added again automatically; only a new invitation brings them back |

Afterwards, open each vault's management screen and rotate the key again if it says it has not been rotated. After removing an
admin, also rotate the organization's key set. For a leaver, also disable the account in your identity provider
([steps](user-guide-sso.md#when-someone-leaves)).

Before removing someone, ask them to move company documents from their personal space into a shared vault.

### Transfer ownership

The owner transfers ownership to a member. The old owner becomes an admin. The new owner must rotate the organization's key set
and save a new organization recovery key. An organization paid by card through Paddle cannot be transferred, because billing is
tied to the buyer: contact support.

### When the plan ends

1. **Bank transfer or card:** if not renewed, the organization gets **14 more days** with Pro. Trials have none; contract
   organizations follow the agreed date.
2. After that members go back to Free (their own Pro stays), shared vaults become **read only** and company GitHub repositories
   stop.
3. **90 days** later the shared vaults' data is **deleted**. MDER emails the owner and admins 30 and 7 days before. Renewing
   before that date keeps the data.

GitHub and MCP policies still apply to members after the plan ends.

### Shared vaults

Contents, file names and vault names are end-to-end encrypted. **The owner and admins can open every vault** (an admin adds
themselves to a vault to read it), so give the admin role only to people you trust. The owner creates the key set once and keeps
the **organization recovery key** somewhere safe, away from the computer; it is shown once. If it is lost together with every
owner and admin holding the keys, nobody can recover the data, HVN GROUP included. Storage: 30 GB per seat, pooled. See the
[shared vaults guide](user-guide-shared-vaults.md).

### SSO and bulk install

- [SSO](user-guide-sso.md): Google Workspace, Microsoft Entra ID, OpenID Connect, SAML 2.0.
- [Bulk install and device policy](user-guide-it-admin.md): MSI, PKG, DEB and policy templates from MDER 2.1.10.

### Company GitHub repositories

The owner or an admin connects once, in **Settings → Organization**, in MDER builds that have the feature:

1. In **GitHub → Company repositories**, click **Sign in to GitHub**. If the MDER app is not on your company's GitHub organization
   yet, click **Install the app on another GitHub organization** in the repository picker (a GitHub organization owner may have to
   approve).
2. Choose the repositories, up to 200, and share them. **Change repositories** edits the list; after **Remove** or **Disconnect**,
   members lose access within 1 hour at most.

The person connecting must be an **admin of each repository** chosen; other repositories are not listed.

**Every member of the organization can read the chosen repositories, even without a GitHub account.** GitHub permissions no longer
stop them, so choose only repositories the whole company may see. MDER only reads. A removed person loses access within 1 hour at
most. You can remove a repository or disconnect at any time without signing in to GitHub.

### Policies for members' connections

Also in **Settings → Organization**. Until you change them, everything is allowed.

| Policy | Choices | Effect |
|---|---|---|
| **Let members connect their own GitHub** | on (default) or off | When off, members cannot connect their own GitHub account; existing connections are dropped |
| **Limit to GitHub accounts** | off (default), or a list (up to 50) | The app shows private repositories of those accounts only. Public repositories opened by link are not limited |
| **AI assistants (remote MCP)** | **Read and write** (default), **Read only**, **Off** | Applies on the next call; "read and write" means each person chooses per assistant |
| **Access lasts** | 7, 30, 60, 90 (default), 180 or 365 days | After that the assistant asks again through the Allow screen. Shortening it makes connected assistants expire sooner and cuts off those already past it; raising it again only applies to new access |

**Members’ assistants** lists who allows which assistant. Choose **Revoke** to cut one off at once; the member can allow it again, so
choose **Off** to block assistants for good. You do not see the documents an assistant reads.

AI assistants on the computer and GitHub on the computer are locked with [device policy](user-guide-it-admin.md).

Support: [kythuat@mder.app](mailto:kythuat@mder.app).

---

HVN GROUP · mder.app
