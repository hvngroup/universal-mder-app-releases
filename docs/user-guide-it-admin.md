# Cài MDER hàng loạt và đặt chính sách

[Tiếng Việt](#tiếng-việt) · [English](#english)

Tên menu của Microsoft Intune lấy theo tài liệu Microsoft Learn, đối chiếu ngày 29/12/2026: [app MSI](https://learn.microsoft.com/en-us/intune/app-management/deployment/add-lob-windows),
[app PKG](https://learn.microsoft.com/en-us/intune/app-management/deployment/add-unmanaged-pkg-macos),
[mẫu ADMX](https://learn.microsoft.com/en-us/intune/device-configuration/settings-catalog/import-custom-admx-templates). HVN GROUP chưa chạy thử các bước này trên Intune.
Nếu tên khác, anh chị tìm mục có cùng ý nghĩa.

Intune menu names follow the Microsoft Learn pages above, checked on 29 December 2026. HVN GROUP has not run these steps in Intune yet. If a name
differs, look for the item with the same meaning.

## Tiếng Việt

Dành cho quản trị IT đưa MDER lên nhiều máy và quyết định nhân viên được dùng tính năng nào. Có từ bản MDER
2.1.10.

### Tải bộ cài

Tại trang [Releases](https://github.com/hvngroup/universal-mder-app-releases/releases/latest):

| File | Dùng cho |
|:-----|:---------|
| `MDER-windows-x64.msi` | Intune, Group Policy, `msiexec`. Cài cho mọi người dùng của máy, vào `C:\Program Files\MDER` |
| `MDER-macOS.pkg` | Jamf, Kandji, Intune, `installer`. Ký Developer ID, đã notarize. Mac chip Apple, macOS 13 trở lên. **Chưa có trong các bản đã phát hành**; trước mắt dùng file DMG |
| `MDER-linux-amd64.deb` | Ansible, Puppet, `apt`. Ubuntu, Debian |
| `MDER-policy-templates.zip` | Mẫu chính sách: ADMX và ADML, `.mobileconfig`, `policy.json` |

Mỗi file có mã kiểm tra `.sha256` đi kèm. Bản MSI **chưa được ký số**: Intune và Group Policy vẫn cài được, nhưng nếu công ty chặn phần mềm
không ký bằng AppLocker hoặc WDAC, anh chị cho phép file theo mã băm.

### Windows: cài bằng MSI

```powershell
msiexec /i MDER-windows-x64.msi /qn /norestart
```

- Cần quyền quản trị. Không hỏi gì, không tự mở app, không khởi động lại máy.
- App cần WebView2, có sẵn trên Windows 11 và Windows 10 đã cập nhật. Máy thiếu thì bộ cài tải từ Microsoft, nên lúc cài cần có
  mạng.
- Bản cài bằng MSI **không tự cập nhật**. App báo có bản mới; anh chị đẩy file MSI mới, bản cũ được thay tại chỗ. Muốn tắt cả thông báo,
  đặt chính sách `DisableUpdates`.
- Gỡ: `msiexec /x MDER-windows-x64.msi /qn /norestart`, dùng đúng file đã cài.

**Máy đã có MDER cài bằng `setup.exe`.** Bản đó nằm trong thư mục riêng của từng người, và MSI không gỡ nó. Gỡ trước, chạy trong phiên của
chính người dùng:

```powershell
& "$env:LOCALAPPDATA\MDER\uninstall.exe" /S
```

Gỡ app không xoá tài liệu của người dùng. Nếu cài MSI bằng tay khi bản cũ còn đó, bộ cài có thể chọn lại thư mục của bản cũ thay vì
`Program Files`.

**Qua Intune.** Vào **Apps → All Apps → Create**, chọn nền tảng **Windows** và loại **Line-of-business app**, rồi chọn file MSI.

- **Ignore app version:** để **No**, vì bản MSI không tự cập nhật.
- **Command-line arguments:** để trống. Intune tự thêm `msiexec` và `/i`.
- **Assignments:** thêm nhóm máy vào **Required**.
- Lên bản mới: mở app trong Intune, **Properties → Edit** cạnh **App information**, thay file ở **Select file to update**.

Có thể gói thành `.intunewin` nếu công ty quen dùng loại Win32. Microsoft khuyên không trộn hai loại này khi dùng Windows Autopilot.

**Qua Group Policy.** Đặt MSI trên thư mục chia sẻ mà tài khoản máy đọc được, rồi thêm ở **Computer Configuration → Policies →
Software Settings → Software installation**, kiểu **Assigned**. App được cài ở lần khởi động kế tiếp.

### Windows: đặt chính sách

**Qua Intune**

1. Vào **Devices → Manage devices → Configuration**, thẻ **Import ADMX**, bấm **Import**. Tải lên `windows\MDER.admx` cùng
   `windows\en-US\MDER.adml`. Intune chỉ nhận một file ADML tiếng Anh (en-US) cho mỗi ADMX. Mẫu của MDER không cần tải thêm `windows.admx`.
2. Vẫn ở **Configuration**, chọn **Create → New policy**, nền tảng **Windows 10 and later**, loại **Templates → Imported Administrative
   templates (Preview)**.
3. Đặt các mục trong nhóm **MDER**, gán cho nhóm máy.

Muốn thay mẫu bằng bản mới hơn thì xoá profile và mẫu cũ trước, vì Intune từ chối hai mẫu trùng namespace.

**Qua Group Policy.** Chép `MDER.admx` cùng hai thư mục `en-US`, `vi-VN` vào `C:\Windows\PolicyDefinitions`, hoặc vào Central Store của tên miền.
Các mục nằm ở **Computer Configuration → Administrative Templates → MDER**.

**Bằng tay, để thử trên một máy** (PowerShell quyền quản trị):

```powershell
$key = 'HKLM:\Software\Policies\HVN\MDER'
New-Item $key -Force | Out-Null
Set-ItemProperty $key SignInDomain 'congty.vn'
Set-ItemProperty $key DisableUpdates 1 -Type DWord
```

Bỏ chính sách thử: `Remove-Item 'HKLM:\Software\Policies\HVN\MDER'`.

### macOS: cài bằng PKG và đặt chính sách

```bash
sudo installer -pkg MDER-macOS.pkg -target /
```

- App nằm ở `/Applications/MDER.app`. Mac đang có bản mới hơn thì bộ cài giữ bản đó.
- App vẫn tự cập nhật như bản DMG, trừ khi anh chị đặt `DisableUpdates`. Người dùng không có quyền quản trị sẽ bị hỏi mật khẩu quản trị khi cập nhật,
  nên với các máy này anh chị nên đặt `DisableUpdates` và tự đẩy bản mới.
- Jamf, Kandji: tải PKG lên như một gói cài thông thường. Intune: **Apps → All Apps → Create**, nền tảng **macOS**, loại **macOS app (PKG)**. Ở
  **Detection rules**, danh sách **Included apps** chỉ để `vn.hvn.markdownviewer`; đặt **Ignore app version** là **Yes** nếu để app tự cập nhật.

Chính sách nằm trong configuration profile, domain `vn.hvn.markdownviewer`. Sửa mẫu `macos/MDER.mobileconfig`:

1. Thay `congty.vn` bằng tên miền của công ty, xoá các khoá không dùng.
2. Thay hai giá trị `PayloadUUID` bằng hai mã mới, tạo bằng lệnh `uuidgen`.
3. Tải lên Jamf, Kandji hoặc Intune (mục profile tuỳ biến) và gán cho nhóm máy.

Giá trị đặt bằng `defaults write` không có tác dụng: MDER chỉ nhận giá trị do profile ép.

### Linux

```bash
sudo apt install ./MDER-linux-amd64.deb
sudo install -D -m 644 policy.json /etc/mder/policy.json
```

Mẫu ở `linux/policy.json`. File phải thuộc `root` và mọi người dùng đọc được. File có mà MDER không đọc được, hoặc sai cú pháp JSON, thì **mọi hạn chế đều bật**.

### Các chính sách

| Khoá | Giá trị | Tác dụng |
|:-----|:--------|:---------|
| `SignInDomain` | `congty.vn` | Đưa nút đăng nhập SSO của công ty lên đầu. Chỉ là gợi ý, không chặn tài khoản khác. Cần [bật SSO](user-guide-sso.md) trước |
| `AllowedSignInDomains` | `congty.vn, congty.com` | Chỉ email thuộc đúng các tên miền này đăng nhập được trong app. Không gồm tên miền con. Danh sách rỗng thì không ai đăng nhập được |
| `DisableCloudSync` | bật/tắt | Tắt Đám mây MDER và cả Google Drive, vì hai tính năng dùng chung phần đồng bộ |
| `DisableGoogleDrive` | bật/tắt | Tắt Google Drive |
| `DisableGitHub` | bật/tắt | Tắt mở kho GitHub |
| `LocalMcp` | `allow`, `readOnly`, `off` | Trợ lý AI trên máy: người dùng tự quyết, chỉ đọc, tắt hẳn |
| `DisableUpdates` | bật/tắt | App không tìm, không báo, không cài bản mới |
| `DisableErrorReports` | bật/tắt | Không gửi báo cáo lỗi |

- Bật là `1` trên Windows, `true` trên macOS và Linux.
- MDER đọc chính sách khi khởi động. Đổi chính sách thì mở lại app.
- Mục bị khoá hiện mờ trong **Cài đặt**, kèm dòng **Do tổ chức quản lý**.
- Đặt một giá trị mà MDER không hiểu thì app chọn mức chặt nhất của khoá đó và nêu tên khoá trong Cài đặt.
- Gỡ chính sách thì lựa chọn trước đây của người dùng trở lại.

### Kiểm tra trên một máy trước

1. Cài im lặng, mở MDER, vào **Cài đặt**.
2. Đặt `DisableUpdates`, mở lại app: mục cập nhật phải bị khoá.
3. Đặt `AllowedSignInDomains`, thử đăng nhập bằng một email khác tên miền: MDER phải từ chối.
4. Gỡ chính sách, mở lại app: các mục dùng được như cũ.

### Giới hạn

- Chính sách áp dụng cho app máy tính, không áp dụng cho `app.mder.app` trong trình duyệt, iPhone, iPad và Android. Muốn mọi email công ty phải qua hệ
  thống đăng nhập của công ty ở mọi nơi, bật [**Bắt buộc SSO**](user-guide-sso.md).
- Người có quyền quản trị trên máy gỡ được chính sách.
- MDER 2.1.9 trở về trước không đọc chính sách.

Cần hỗ trợ: [kythuat@hvn.vn](mailto:kythuat@hvn.vn).

## English

For IT administrators who install MDER on many computers and decide which features people may use. Available from MDER
2.1.10.

### Download the installers

From the [Releases](https://github.com/hvngroup/universal-mder-app-releases/releases/latest) page:

| File | Use with |
|:-----|:---------|
| `MDER-windows-x64.msi` | Intune, Group Policy, `msiexec`. Installs for every user of the computer, in `C:\Program Files\MDER` |
| `MDER-macOS.pkg` | Jamf, Kandji, Intune, `installer`. Signed with a Developer ID and notarized. Apple silicon, macOS 13 or later. **Not in the published releases yet**; use the DMG for now |
| `MDER-linux-amd64.deb` | Ansible, Puppet, `apt`. Ubuntu, Debian |
| `MDER-policy-templates.zip` | Policy templates: ADMX and ADML, `.mobileconfig`, `policy.json` |

Each file has a `.sha256` checksum. The MSI is **not digitally signed yet**: Intune and Group Policy install it, but if your company
blocks unsigned software with AppLocker or WDAC, allow the file by its hash.

### Windows: install the MSI

```powershell
msiexec /i MDER-windows-x64.msi /qn /norestart
```

- Needs administrator rights. It asks nothing, does not open the app and does not restart the computer.
- The app needs WebView2, which is part of Windows 11 and updated Windows 10. If it is missing, the installer downloads it from Microsoft, so
  the computer must be online.
- A copy installed from the MSI **does not update itself**. The app announces new versions; you push the new MSI, which replaces the old version in place. To
  turn the announcement off too, set `DisableUpdates`.
- Remove it with `msiexec /x MDER-windows-x64.msi /qn /norestart`, using the same file you installed.

**Computers that already have MDER from `setup.exe`.** That copy lives in each person's own folder and the MSI does not remove it. Remove it first, in
that person's session:

```powershell
& "$env:LOCALAPPDATA\MDER\uninstall.exe" /S
```

Removing the app does not delete anyone's documents. If you install the MSI by hand while the old copy is still there, the installer may reuse the old
copy's folder instead of `Program Files`.

**With Intune.** Open **Apps → All Apps → Create**, choose the platform **Windows** and the type **Line-of-business app**, then the MSI.

- **Ignore app version:** **No**, because the MSI copy does not update itself.
- **Command-line arguments:** leave empty. Intune adds `msiexec` and `/i`.
- **Assignments:** add the device group under **Required**.
- For a new version, open the app in Intune, **Properties → Edit** next to **App information**, and replace the file under **Select file to update**.

You can also wrap it as `.intunewin` if your company uses Win32 apps. Microsoft advises against mixing the two types with Windows Autopilot.

**With Group Policy.** Put the MSI on a share that computer accounts can read, then add it under **Computer Configuration → Policies → Software
Settings → Software installation** as **Assigned**. It is installed at the next start.

### Windows: set policies

**With Intune**

1. Open **Devices → Manage devices → Configuration**, the **Import ADMX** tab, and choose **Import**. Upload `windows\MDER.admx` with
   `windows\en-US\MDER.adml`. Intune takes one ADML per ADMX, in English (en-US) only. The MDER template does not need `windows.admx`.
2. Still under **Configuration**, choose **Create → New policy**, the platform **Windows 10 and later** and the type **Templates → Imported
   Administrative templates (Preview)**.
3. Set the items under **MDER** and assign the profile to a device group.

To replace the template with a newer one, delete the profile and the old template first: Intune refuses two templates with the same namespace.

**With Group Policy.** Copy `MDER.admx` and the `en-US` and `vi-VN` folders to `C:\Windows\PolicyDefinitions` or to your domain's Central Store. The
settings are under **Computer Configuration → Administrative Templates → MDER**.

**By hand, to try it on one computer** (PowerShell as administrator):

```powershell
$key = 'HKLM:\Software\Policies\HVN\MDER'
New-Item $key -Force | Out-Null
Set-ItemProperty $key SignInDomain 'congty.vn'
Set-ItemProperty $key DisableUpdates 1 -Type DWord
```

Remove the test policy with `Remove-Item 'HKLM:\Software\Policies\HVN\MDER'`.

### macOS: install the PKG and set policies

```bash
sudo installer -pkg MDER-macOS.pkg -target /
```

- The app goes to `/Applications/MDER.app`. If the Mac already has a newer version, the installer keeps it.
- The app still updates itself like the DMG version unless you set `DisableUpdates`. People without administrator rights are asked for an administrator
  password when it updates, so on those Macs set `DisableUpdates` and push new versions yourself.
- Jamf, Kandji: upload the PKG like any other package. Intune: **Apps → All Apps → Create**, the platform **macOS**, the type **macOS app (PKG)**. Under
  **Detection rules**, keep only `vn.hvn.markdownviewer` in **Included apps**; set **Ignore app version** to **Yes** if the app updates itself.

Policies come from a configuration profile for the domain `vn.hvn.markdownviewer`. Edit the template `macos/MDER.mobileconfig`:

1. Replace `congty.vn` with your domain and delete the keys you do not need.
2. Replace both `PayloadUUID` values with new ones from `uuidgen`.
3. Upload it to Jamf, Kandji or Intune (custom profile) and assign it to a device group.

Values set with `defaults write` have no effect: MDER only obeys values forced by a profile.

### Linux

```bash
sudo apt install ./MDER-linux-amd64.deb
sudo install -D -m 644 policy.json /etc/mder/policy.json
```

The template is `linux/policy.json`. The file must belong to `root` and be readable by everyone. If the file exists but MDER cannot read it, or it is not valid JSON, **every
restriction is on**.

### The policies

| Key | Value | Effect |
|:----|:------|:-------|
| `SignInDomain` | `congty.vn` | Puts your company's SSO button first. It is a suggestion and blocks no other account. [Turn on SSO](user-guide-sso.md) first |
| `AllowedSignInDomains` | `congty.vn, congty.com` | Only emails on exactly these domains can sign in to the app. Subdomains are not included. An empty list lets nobody sign in |
| `DisableCloudSync` | on/off | Turns off MDER Cloud and Google Drive, which share the same sync |
| `DisableGoogleDrive` | on/off | Turns off Google Drive |
| `DisableGitHub` | on/off | Turns off opening GitHub repositories |
| `LocalMcp` | `allow`, `readOnly`, `off` | AI assistants on the computer: the user decides, read only, off |
| `DisableUpdates` | on/off | The app does not look for, announce or install new versions |
| `DisableErrorReports` | on/off | Sends no error reports |

- On is `1` on Windows and `true` on macOS and Linux.
- MDER reads policies when it starts. Reopen the app after a change.
- Locked items are dimmed in **Settings**, with the line **Managed by your organization**.
- If a value makes no sense to MDER, the app takes the strictest setting for that key and names the key in Settings.
- When you remove a policy, the person's earlier choice comes back.

### Try it on one computer first

1. Install silently, open MDER and go to **Settings**.
2. Set `DisableUpdates` and reopen the app: the update item must be locked.
3. Set `AllowedSignInDomains` and try to sign in with an email on another domain: MDER must refuse.
4. Remove the policies and reopen the app: everything works as before.

### Limits

- Policies apply to the desktop app, not to `app.mder.app` in a browser, iPhone, iPad or Android. To send every company email through your company's sign-in everywhere, turn on
  [**Require SSO**](user-guide-sso.md).
- Anyone with administrator rights on the computer can remove the policies.
- MDER 2.1.9 and earlier do not read policies.

Support: [kythuat@hvn.vn](mailto:kythuat@hvn.vn).
