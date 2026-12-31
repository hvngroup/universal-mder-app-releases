# Đăng nhập một lần (SSO) cho tổ chức

[Tiếng Việt](#tiếng-việt) · [English](#english)

Tên menu trên trang quản trị của nhà cung cấp lấy theo tài liệu của [Google](https://knowledge.workspace.google.com/admin/apps/set-up-your-own-custom-saml-app),
Microsoft ([đồng ý của người dùng](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/configure-user-consent),
[đồng ý của quản trị](https://learn.microsoft.com/en-us/entra/identity/enterprise-apps/grant-admin-consent)) và Okta
([OIDC](https://developer.okta.com/docs/guides/create-an-app-integration/openidconnect/main/),
[issuer](https://developer.okta.com/docs/concepts/auth-servers/),
[SAML](https://help.okta.com/en-us/content/topics/apps/apps_app_integration_wizard_saml.htm)), đối chiếu ngày 29/12/2026.
Nếu tên khác, anh chị tìm mục có cùng ý nghĩa.

## Tiếng Việt

SSO cho phép nhân viên đăng nhập MDER bằng tài khoản công ty (Google Workspace, Microsoft Entra ID, Okta hoặc nhà cung cấp
OIDC khác, hoặc SAML 2.0). Tính năng nằm trong gói **Doanh nghiệp**. **Chủ** và **quản trị** cùng cấu hình và đăng nhập
thử; chỉ **chủ** bật được SSO và bật được bắt buộc SSO, vì người chọn nhà cung cấp quyết định ai đăng nhập được vào tài khoản
của tổ chức.
Chỉ hiện ở **app.mder.app → Cài đặt → Tổ chức**, mục **Đăng nhập một lần (SSO)**, khi MDER đã bật cho tổ chức của anh chị.

SSO chỉ quyết định **ai được đăng nhập**. SSO không mở khoá dữ liệu mã hoá: khoá tài khoản và kho dùng chung vẫn cần cụm mật
khẩu của từng người, vì máy chủ MDER không giữ khoá. Xem [Kho dùng chung](user-guide-shared-vaults.md).

### Trước khi bắt đầu

- Anh chị là chủ hoặc quản trị của tổ chức, và tổ chức còn hạn gói Doanh nghiệp. Hết hạn thì mục SSO chỉ xem, không sửa được;
  anh chị vẫn tắt được SSO và gỡ kết nối.
- Anh chị sửa được bản ghi DNS của tên miền email công ty (để chứng minh tên miền là của công ty).
- Anh chị có quyền quản trị trên nhà cung cấp danh tính của công ty.
- Mỗi tổ chức có một kết nối SSO. Tên miền email công cộng (gmail.com, outlook.com...) không dùng được.

### Ba bước trong MDER

Mục SSO chia ba bước, bước sau mở khi bước trước xong.

**Bước 1. Tên miền.**

1. Nhập tên miền email của công ty, ví dụ `congty.vn`, bấm **Thêm tên miền**. Nhập đúng tên miền người dùng dùng trong email;
   MDER kiểm tra theo tên miền chính xác, không gồm tên miền con. Thêm được tối đa 10 tên miền.
2. MDER hiện một bản ghi **TXT** dạng `mder-verify=...`. Dùng nút sao chép, rồi tạo bản ghi TXT có giá trị đó ở gốc tên miền
   (host là `@` hoặc để trống, tuỳ nhà cung cấp DNS).
3. Chờ DNS cập nhật, bấm **Kiểm tra ngay**. Trạng thái chuyển từ **Chờ xác minh** sang **Đã xác minh**. Nếu báo chưa thấy bản
   ghi, thường là DNS chưa kịp cập nhật hoặc giá trị chép thiếu; thử lại sau ít phút.
4. Giữ bản ghi TXT lại. MDER kiểm lại hằng ngày. Nếu mất bản ghi, MDER báo email cho chủ và quản trị; sau 14 ngày liên tục
   không thấy, tên miền mất xác minh và SSO của tên miền đó ngừng áp dụng.

Công ty đổi tên miền: thêm tên miền mới và **giữ** tên miền cũ đã xác minh. Gỡ tên miền cũ thì người có tài khoản email cũ không vào lại tài khoản đó bằng
SSO được, mà vào một tài khoản mới theo email mới.

Một tên miền chỉ thuộc một tổ chức. Nếu báo tên miền đã thuộc tổ chức khác, liên hệ đội hỗ trợ MDER.

**Bước 2. Nhà cung cấp.** Chọn một trong bốn cách bên dưới, bấm **Lưu kết nối**.

**Bước 3. Bật.** Bấm **Đăng nhập thử**, đăng nhập bằng tài khoản quản trị của chính anh chị. Thử thành công mới bật được
công tắc **Bật SSO**, và chỉ chủ gạt được công tắc này; quản trị thử xong thì nhờ chủ bật. Trước khi
bật, MDER hiện nhà cung cấp, chứng chỉ, ai cấu hình và ai đã thử: chủ so với hệ thống của công ty rồi mới xác nhận. Mỗi lần sửa cấu hình, SSO tự
tắt, cần thử lại và chủ bật lại.

### Google Workspace

1. Ở bước 2 chọn **Google Workspace**, bấm **Lưu kết nối**. Không cần tạo ứng dụng hay nhập khoá.
2. Bấm **Đăng nhập thử** bằng tài khoản Google Workspace của tên miền đã xác minh.

MDER chỉ nhận tài khoản Google Workspace thuộc tên miền đã xác minh của tổ chức. Tài khoản Gmail cá nhân không vào được bằng
cách này.

### Microsoft Entra ID

1. Ở bước 2 chọn **Microsoft**, bấm **Lưu kết nối**. Anh chị không tạo ứng dụng trong Entra.
2. Bấm **Đăng nhập thử** bằng tài khoản công việc Microsoft của anh chị. MDER ghi lại **tenant** của tài khoản này và từ đó
   chỉ nhận tài khoản của tenant đó, với email thuộc tên miền đã xác minh.
3. Mặc định Microsoft cho người dùng tự đồng ý với các quyền không cần quản trị. Nếu công ty đã tắt việc này, Microsoft đòi quản trị duyệt: nhờ
   người có vai trò **Cloud Application Administrator** trở lên vào **Entra ID → Enterprise apps → All applications**, chọn ứng dụng MDER,
   **Permissions → Grant admin consent**.

Cách này dùng ứng dụng đăng nhập của MDER. Nếu công ty muốn dùng ứng dụng đăng ký riêng trong Entra, chọn **OpenID Connect**
và làm theo phần dưới.

### Okta hoặc nhà cung cấp OpenID Connect khác

Dùng cho Okta, Keycloak, Auth0 và các nhà cung cấp theo chuẩn OpenID Connect (OIDC).

1. Ở bước 2 chọn **OpenID Connect**. MDER hiện **Redirect URI** (địa chỉ trả về). Sao chép nó.
2. Trên nhà cung cấp, tạo một ứng dụng **web** dùng OIDC (luồng authorization code) và dán Redirect URI vào danh sách địa chỉ
   trả về được phép.
   Okta: **Applications → Create App Integration → OIDC**, loại **Web Application**, ô **Sign-in redirect URIs**.
3. Lấy từ nhà cung cấp ba giá trị: **issuer** (địa chỉ gốc, dạng `https://...`, bắt buộc là HTTPS), **client ID**, **client
   secret**. Okta: issuer là địa chỉ tổ chức Okta, dạng `https://<công ty>.okta.com`. Công ty dùng authorization server riêng (API Access
   Management) thì issuer là `https://<công ty>.okta.com/oauth2/<mã máy chủ>`, ví dụ `/oauth2/default`.
4. Dán ba giá trị vào MDER, bấm **Lưu kết nối**. MDER kiểm tra địa chỉ issuer bằng cách đọc cấu hình công khai của nó.
5. Cho phép các phạm vi (scope) `openid`, `email`, `profile` nếu nhà cung cấp có mục này,
   và gán ứng dụng cho những người sẽ đăng nhập MDER. Okta: thẻ **Assignments → Assign**.
6. Bấm **Đăng nhập thử**.

Client secret được mã hoá khi lưu và **không bao giờ hiện lại**: ô secret luôn trống, trạng thái ghi **Đã lưu**. Muốn giữ
nguyên, để trống khi lưu lại. Đổi issuer hoặc client ID thì phải nhập secret mới.

Nếu nhà cung cấp trả email có cờ `email_verified` là sai, MDER từ chối đăng nhập.

### SAML 2.0

Dùng khi nhà cung cấp danh tính của công ty chỉ hỗ trợ SAML. MDER hỗ trợ đăng nhập bắt đầu từ MDER (SP-initiated); đăng nhập
bắt đầu từ nhà cung cấp (IdP-initiated) và assertion mã hoá thì chưa.

1. Ở bước 2 chọn **SAML 2.0**.
2. Trên nhà cung cấp, tạo một ứng dụng SAML 2.0 mới. Okta: **Applications → Create App Integration → SAML 2.0**. Google Workspace: **Apps → Web and
   mobile apps → Add App → Add custom SAML app**.
3. Nhà cung cấp hỏi các giá trị của MDER (Service Provider): **Entity ID**, **ACS URL** (địa chỉ nhận phản hồi, còn gọi
   Assertion Consumer Service) và địa chỉ metadata của MDER. Các giá trị này hiện sẵn trong MDER, mỗi ô có nút sao chép, và
   không đổi khi sửa kết nối.
4. Từ nhà cung cấp lấy metadata của họ và đưa cho MDER bằng một trong hai cách: dán **địa chỉ metadata** (HTTPS), hoặc dán
   **XML metadata**. Google Workspace cho tải metadata dạng tệp: mở tệp và dán nội dung XML.
5. Nếu email của người dùng nằm trong một thuộc tính riêng, nhập tên thuộc tính ở ô **Thuộc tính chứa email**. Để trống thì
   MDER dùng NameID dạng email, hoặc các tên thuộc tính quen thuộc (`email`, `mail`).
6. Bấm **Lưu kết nối**, rồi **Đăng nhập thử**.

Lưu ý khi cài:

- **Keycloak:** tạo client bằng cách nhập metadata của MDER, và để **Canonicalization method** ở **EXCLUSIVE** (mặc định). Ở **INCLUSIVE**, chữ ký assertion của
  Keycloak không hợp lệ và MDER từ chối.
- Phản hồi hoặc assertion phải được **ký**. MDER lấy khoá chỉ từ chứng chỉ trong metadata, bỏ chứng chỉ đã hết hạn, từ chối chữ ký SHA-1.
- Mục kết nối hiện ngày hết hạn của chứng chỉ; MDER báo email cho chủ và quản trị trước 30 ngày và 7 ngày. Khi nhà cung cấp đổi chứng chỉ, dán lại metadata
  mới.

### Bật, bắt buộc, tự tham gia

Sau khi đăng nhập thử thành công, mục **Bật** có ba công tắc. Hai công tắc đầu chỉ chủ bật được; quản trị tắt được cả ba và
bật được công tắc thứ ba.

| Công tắc | Tác dụng |
|---|---|
| **Bật SSO** | Người có email thuộc tên miền đã xác minh bấm **Đăng nhập bằng SSO** trên trang đăng nhập, gõ email công việc, và được chuyển tới trang đăng nhập của công ty. Chưa ai bị ép dùng |
| **Bắt buộc đăng nhập bằng SSO** | Mọi email thuộc tên miền đã xác minh chỉ còn đăng nhập bằng SSO của công ty, kể cả người chưa là thành viên và cả Google, Apple, liên kết email. MDER hỏi xác nhận trước khi bật |
| **Tự thêm người đăng nhập SSO lần đầu** | Người đăng nhập SSO lần đầu, chưa thuộc tổ chức nào, được thêm làm thành viên nếu còn chỗ |

Nên để SSO chạy ổn một thời gian và có vài người đã đăng nhập thử bằng SSO rồi mới bật bắt buộc.

**Khi bật bắt buộc:**

- Người đang đăng nhập bằng cách cũ **không** bị đăng xuất. Muốn thu hồi ngay, bấm **Đăng xuất mọi người**: thao tác này đăng
  xuất mọi thành viên có email thuộc tên miền đã xác minh, trừ anh chị, và ngắt các trợ lý AI họ đã kết nối; họ đăng nhập lại bằng SSO.
- Nút **Google** bình thường vẫn dùng được với tài khoản Google Workspace của đúng tên miền, nếu kết nối là Google
  Workspace; tương tự với Microsoft. Với OIDC và SAML, mọi người dùng nút **Đăng nhập bằng SSO**.
- Ứng dụng máy tính và điện thoại không đổi: chúng mở trang đăng nhập trên web, SSO nằm ở đó.

**Khi hết hạn gói:** người dùng vẫn đăng nhập được bằng SSO, nhưng MDER thôi bắt buộc và thôi tự thêm người, để không ai bị
khoá khỏi tài khoản cá nhân của mình vì công ty chưa gia hạn.

### Khi có người nghỉ việc

1. Khoá hoặc xoá tài khoản của họ trên nhà cung cấp danh tính của công ty. Họ không còn đăng nhập SSO được nữa.
2. Nếu cần đăng xuất ngay các máy của họ, bấm **Đăng xuất mọi người** **trước khi** gỡ họ: nút này chỉ tác dụng với người
   còn là thành viên, và đăng xuất cả những thành viên khác.
3. Gỡ họ khỏi tổ chức MDER ở mục **Thành viên**. Người bị gỡ **không tự tham gia lại** qua SSO, kể cả khi bật tự thêm
   người; mời lại thì họ vào được.
4. Nếu người đó có trong kho dùng chung, gỡ họ khỏi kho để MDER xoay khoá. Xem [Kho dùng chung](user-guide-shared-vaults.md).

### Khi SSO hỏng và không ai vào được

Khi bắt buộc SSO, **chủ** tổ chức vẫn đăng nhập được bằng **liên kết gửi qua email**. Đây là lối vào lại duy nhất.

1. Chủ vào trang đăng nhập, nhập email. Vì email thuộc tên miền bắt buộc SSO, MDER hiện nút **Đăng nhập bằng SSO** và nút phụ
   **Tôi là chủ tổ chức**. Bấm nút phụ này để nhận liên kết.
2. Mỗi lần chủ dùng lối này, MDER ghi nhật ký và báo email cho chủ và quản trị.
3. Chủ vào **Cài đặt → Tổ chức → SSO**, sửa cấu hình hoặc tắt **Bắt buộc**, rồi đăng nhập thử lại.

Nếu chính chủ không vào được (mất email, người rời công ty), nhờ đội hỗ trợ MDER: nhân viên MDER có thể **tắt bắt buộc SSO**
với lý do ghi vào nhật ký kiểm toán, và MDER báo email cho chủ. Nhân viên MDER xem được loại kết nối, trạng thái và tên
miền, nhưng không sửa được cấu hình và không xem được secret.

Quản trị (không phải chủ) không có lối này. Hãy bảo đảm tổ chức luôn có một chủ dùng được email của mình.

### Thông báo lỗi hay gặp

| MDER báo | Nghĩa là gì, cần làm gì |
|---|---|
| Công ty chưa bật SSO cho email này | Tên miền chưa có SSO đang bật. Nhận liên kết qua email, hoặc nhờ quản trị của công ty bật |
| Công ty bắt buộc đăng nhập bằng SSO cho email này | Email này bắt buộc SSO. Bấm **Đăng nhập bằng SSO** |
| Email của tài khoản không thuộc tên miền của công ty | Nhà cung cấp trả về email ngoài tên miền đã xác minh. Đăng nhập đúng tài khoản công việc |
| Đăng nhập thử bằng tài khoản khác | Lúc thử, phải dùng đúng tài khoản quản trị đang đăng nhập MDER |
| Nhà cung cấp danh tính chưa xác nhận được lần đăng nhập | Thử lại. Nếu vẫn lỗi, nhờ quản trị kiểm tra cấu hình |

Câu chữ chính xác nằm trong giao diện.

## English

Single sign-on (SSO) lets employees sign in to MDER with their company account (Google Workspace, Microsoft Entra ID, Okta or
another OIDC provider, or SAML 2.0). It is part of the **Business** plan and is for the organization's owner and
admins. It appears at **app.mder.app → Settings → Organization**, in the **Single sign-on (SSO)** section, once MDER has
turned it on for your organization. Owners and admins both set it up and test it; only the **owner** can turn SSO on or require
it, because whoever picks the provider decides who can get into the organization's accounts.

SSO only decides **who can sign in**. It does not unlock encrypted data: the account key and shared vaults still need each
person's passphrase, because MDER's servers do not hold keys. See [Shared vaults](user-guide-shared-vaults.md).

Menu names on the providers' admin pages follow the Google, Microsoft and Okta documentation linked at the top of this page, checked on 29 December
2026. If a name differs, look for the item with the same meaning.

### Before you start

- You are the owner or an admin of the organization, and the Business plan is current. After it expires the SSO section is
  read-only; you can still turn SSO off and remove the connection.
- You can edit the DNS records of your company email domain (to prove the domain is yours).
- You have admin rights on your company's identity provider.
- An organization has one SSO connection. Public email domains (gmail.com, outlook.com...) cannot be used.

### The three steps in MDER

The SSO section has three steps; each opens when the previous one is done.

**Step 1. Domain.**

1. Enter your company email domain, for example `congty.vn`, and choose **Add domain**. Enter the domain people use in their
   email; MDER checks the exact domain, not subdomains. You can add up to 10 domains.
2. MDER shows a **TXT** record like `mder-verify=...`. Copy it with the copy button and create a TXT record with that value at
   the root of the domain (host `@` or empty, depending on your DNS provider).
3. Wait for DNS to update, then choose **Check now**. The state changes from **Waiting for verification** to **Verified**. If it
   says the record is not found, DNS has usually not caught up or the value was copied incompletely; try again in a few minutes.
4. Keep the TXT record. MDER re-checks daily. If the record disappears, MDER emails the owner and admins; after 14 days in a
   row without it, the domain loses verification and SSO stops applying to it.

If your company changes its domain, add the new one and **keep** the old one verified. If you remove it, people whose account has the old email can no longer reach that
account with SSO; they arrive in a new account with the new email.

A domain belongs to one organization. If MDER says it belongs to another one, contact MDER support.

**Step 2. Provider.** Pick one of the four options below and choose **Save connection**.

**Step 3. Turn on.** Choose **Test sign-in** and sign in with your own admin account. Only after a successful test can you
switch on **Turn on SSO**, and only the owner can flip that switch; an admin asks the owner once the test passes. Before it turns on, MDER shows the
provider, its certificates, who set it up and who tested it: compare them with your company's system, then confirm. Every change
to the settings turns SSO off: it needs a new test and the owner turns it on again.

### Google Workspace

1. In step 2 pick **Google Workspace** and choose **Save connection**. You do not create an app or enter keys.
2. Choose **Test sign-in** with a Google Workspace account on the verified domain.

MDER accepts only Google Workspace accounts on a verified domain of the organization. Personal Gmail accounts cannot sign in
this way.

### Microsoft Entra ID

1. In step 2 pick **Microsoft** and choose **Save connection**. You do not create an app in Entra.
2. Choose **Test sign-in** with your Microsoft work account. MDER records this account's **tenant** and from then on accepts
   only accounts of that tenant, with an email on a verified domain.
3. By default Microsoft lets people consent to permissions that need no administrator. If your company turned that off, Microsoft asks for an
   administrator's approval: someone who is at least **Cloud Application Administrator** opens **Entra ID → Enterprise apps → All applications**, picks
   the MDER app and chooses **Permissions → Grant admin consent**.

This uses MDER's own sign-in application. If your company wants to use an app registered in its own Entra, pick **OpenID
Connect** and follow the next section.

### Okta or another OpenID Connect provider

For Okta, Keycloak, Auth0 and other OpenID Connect (OIDC) providers.

1. In step 2 pick **OpenID Connect**. MDER shows the **Redirect URI**. Copy it.
2. At the provider, create a **web** application that uses OIDC (authorization code flow) and paste the Redirect URI into its
   list of allowed redirect addresses.
   In Okta: **Applications → Create App Integration → OIDC**, type **Web Application**, field **Sign-in redirect URIs**.
3. Take three values from the provider: the **issuer** (base address, `https://...`, HTTPS required), the **client ID** and the
   **client secret**. For Okta the issuer is your Okta organization address, `https://<company>.okta.com`. If your company uses
   its own authorization server (API Access Management), it is `https://<company>.okta.com/oauth2/<server id>`, for example `/oauth2/default`.
4. Paste them into MDER and choose **Save connection**. MDER checks the issuer by reading its public configuration.
5. Allow the scopes `openid`, `email` and `profile` if the provider has such a setting, and
   assign the app to the people who will sign in to MDER. In Okta: the **Assignments** tab, **Assign**.
6. Choose **Test sign-in**.

The client secret is encrypted when saved and **never shown again**: the secret field is always empty and its state reads
**Saved**. To keep it, leave it empty when saving again. If you change the issuer or client ID you must enter a new secret.

If the provider returns an email with `email_verified` set to false, MDER refuses the sign-in.

### SAML 2.0

Use this when your identity provider only supports SAML. MDER supports sign-in started from MDER (SP-initiated); sign-in
started from the provider (IdP-initiated) and encrypted assertions are not supported.

1. In step 2 pick **SAML 2.0**.
2. At the provider, create a new SAML 2.0 application. Okta: **Applications → Create App Integration → SAML 2.0**. Google Workspace: **Apps → Web and
   mobile apps → Add App → Add custom SAML app**.
3. The provider asks for MDER's (Service Provider) values: **Entity ID**, **ACS URL** (Assertion Consumer Service, where the
   response is sent) and MDER's metadata address. MDER shows them from the start, with a copy button on each, and they
   do not change when you edit the connection.
4. Get the provider's metadata and give it to MDER in one of two ways: paste the **metadata address** (HTTPS) or paste the
   **metadata XML**. Google Workspace gives the metadata as a file: open it and paste the XML.
5. If users' email is in a dedicated attribute, enter its name in **Attribute holding the email**. Left empty, MDER uses an
   email-format NameID or common attribute names (`email`, `mail`).
6. Choose **Save connection**, then **Test sign-in**.

Notes:

- **Keycloak:** create the client by importing MDER's metadata, and leave **Canonicalization method** at **EXCLUSIVE** (the default). With **INCLUSIVE**, Keycloak's
  assertion signature is not valid and MDER refuses it.
- The response or the assertion must be **signed**. MDER takes the key only from the certificate in the metadata, ignores expired
  certificates and rejects SHA-1 signatures.
- The connection shows the certificate's expiry date; MDER emails the owner and admins 30 and 7 days before it. When the provider rotates the certificate,
  paste the new metadata.

### Turn on, require, auto-join

After a successful test, the **Turn on** step has three switches. Only the owner can turn on the first two; an admin can turn
off all three and turn on the third.

| Switch | What it does |
|---|---|
| **Turn on SSO** | People with an email on a verified domain choose **Sign in with SSO** on the sign-in page, enter their work email and are sent to the company's sign-in page. Nobody is forced yet |
| **Require SSO sign-in** | Every email on a verified domain can only sign in with the company SSO, including people who are not members yet, and including Google, Apple and email link. MDER asks you to confirm first |
| **Auto-add people who sign in with SSO for the first time** | A person who signs in with SSO for the first time and belongs to no organization is added as a member if there is room |

Let SSO run for a while, with a few people already signed in through it, before you require it.

**When you require SSO:**

- People already signed in the old way are **not** signed out. To revoke them now, choose **Sign everyone out**: it signs out
  every member whose email is on a verified domain, except you, and disconnects their AI assistants; they sign in again with SSO.
- The regular **Google** button still works for Google Workspace accounts of the exact domain when the connection is Google
  Workspace; the same for Microsoft. With OIDC and SAML, everyone uses **Sign in with SSO**.
- Desktop and phone apps do not change: they open the web sign-in page, and SSO lives there.

**When the plan expires:** people can still sign in with SSO, but MDER stops requiring it and stops auto-adding people, so
nobody is locked out of their own account because the company has not renewed.

### When someone leaves

1. Disable or delete their account at your company's identity provider. They can no longer sign in with SSO.
2. To sign their devices out right away, choose **Sign everyone out** **before** removing them: it only reaches people who are
   still members, and it signs out the other members too.
3. Remove them from the MDER organization under **Members**. A removed person does **not** rejoin on their own through SSO,
   even with auto-join on; inviting them again lets them in.
4. If they are in a shared vault, remove them from the vault so MDER rotates the key. See
   [Shared vaults](user-guide-shared-vaults.md).

### When SSO is broken and nobody can get in

While SSO is required, the organization **owner** can still sign in with the **link sent by email**. It is the only way back.

1. The owner goes to the sign-in page and enters their email. Because the email is on a domain that requires SSO, MDER shows
   **Sign in with SSO** and a secondary button, **I am the organization owner**. Choose the secondary button to get the link.
2. Every time the owner uses this, MDER logs it and emails the owner and admins.
3. The owner goes to **Settings → Organization → SSO**, fixes the settings or turns off **Require**, and tests again.

If the owner cannot get in either (lost email, left the company), ask MDER support: MDER staff can **turn off required SSO**
with a reason that goes in the audit log, and MDER emails the owner. MDER staff see the kind of connection, its state and the
domains, but cannot change the settings or see the secret.

Admins who are not the owner do not have this route. Make sure the organization always has an owner who can use their email.

### Common messages

| MDER says | What it means, what to do |
|---|---|
| The company has not turned on SSO for this domain | The domain has no active SSO. Use another way to sign in, or ask a company admin to turn it on |
| The company requires SSO sign-in | This email requires SSO. Choose **Sign in with SSO** |
| The account's email is not on the company's domain | The provider returned an email outside the verified domains. Sign in with the right work account |
| Signed in with a different account | During the test, use the admin account that is signed in to MDER |
| The company's identity provider did not confirm the sign-in | Try again. If it still fails, ask an admin to check the settings |

The exact wording is in the app.
