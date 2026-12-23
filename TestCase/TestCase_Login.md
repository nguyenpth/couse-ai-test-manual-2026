# Test Case — Module Đăng nhập / Xác thực (`LOGIN`)

> **Nguồn:** [REQUIREMENTS_LOGIN_SUMMARY.md](REQUIREMENTS_LOGIN_SUMMARY.md)
> **Người soạn:** Senior Manual Tester (hỗ trợ bởi Claude)
> **Ngày soạn:** 23-12-2026
> **Phạm vi:** 40/44 REQ trong phạm vi viết TC (loại trừ `REQ-LOGIN-27, 34, 35, 40` theo quyết định PO)
>
> ⚠️ **Lưu ý quan trọng:** File chi tiết `web/requirements_login_web.md` (chứa đặc tả trường, business rule, validation, luồng xử lý, evidence) **không tồn tại trong repo hiện tại** — chỉ có file tóm tắt/index. Bộ test case dưới đây được suy ra từ nội dung đã ghi trong file tóm tắt (ma trận phân quyền, ma trận trạng thái, bảng Story, bảng Ambiguity & Risk, Nhật ký thay đổi). Khi file chi tiết được khôi phục, cần rà soát lại để bổ sung các ca biên (độ dài trường, ký tự đặc biệt...) mà file tóm tắt không có đủ dữ liệu.

---

## 1. Tóm tắt các yêu cầu chức năng chính

Module Đăng nhập là **cổng vào duy nhất** của khu quản trị `/admin`, gồm 4 màn hình/điểm cuối:

| Màn hình | Route | Chức năng chính |
|---|---|---|
| Đăng nhập | `/admin/authentication` | Nhập email + mật khẩu, tuỳ chọn "Ghi nhớ đăng nhập" (checkbox, **không hoạt động** — chỉ cấp cookie, không tự đăng nhập lại) |
| Quên mật khẩu | `/admin/authentication/forgot_password` | Nhập email để nhận liên kết đặt lại mật khẩu |
| Đặt lại mật khẩu | `/admin/authentication/reset_password/<id>/<key>` | Liên kết gửi qua email, đặt mật khẩu mới |
| Đăng xuất | `/admin/authentication/logout` | Kết thúc phiên, qua dropdown avatar (desktop) hoặc `mobile-navbar` (mobile) |

**Các nghiệp vụ chính trong phạm vi:**
1. Xác thực email + mật khẩu, email **không phân biệt hoa/thường**.
2. Đăng nhập sai → báo lỗi chung `Invalid email or password`; **không khoá tài khoản**, không giới hạn số lần thử, không CAPTCHA, không chính sách độ mạnh mật khẩu (toàn bộ là rủi ro bảo mật đã được PO chấp nhận, không phải phạm vi sửa của QA).
3. Bảo vệ CSRF trên form đăng nhập — sai mã CSRF trả nội dung `419 Page Expired!` (header thật là 403).
4. Chặn truy cập URL nội bộ `/admin/...` khi chưa đăng nhập → chuyển hướng về trang đăng nhập; ngược lại, đã đăng nhập mà mở lại trang đăng nhập/quên mật khẩu → bị đẩy về Dashboard.
5. Phiên đăng nhập sống **1 giờ tính theo thời gian không hoạt động** (mỗi thao tác gia hạn lại).
6. Bắt buộc **HTTPS** — truy cập qua `http://` phải tự chuyển sang `https://` kèm HSTS (hiện **chưa đạt**, bug đang mở).
7. Phân quyền: 3 vai trò `Admin`, `Project Manager`, `Customer`. Chỉ `Admin`/`PM` đăng nhập được vào `/admin`; `Customer` đăng nhập ở cổng riêng `/login`, hành xử như khách đối với `/admin` dù đang có phiên khách hàng hợp lệ.
8. Logout xoá phiên; cookie `autologin` còn sót lại sau logout nhưng **không** tự đăng nhập lại.
9. Quên mật khẩu: bỏ trống email hiện trả sai thông báo (`Email not found` thay vì lỗi bắt buộc nhập) — **lỗi đã xác nhận**, cần test để FAIL và gắn bug.
10. Sau đăng nhập sai, email đã nhập **bị xoá khỏi ô input** — **lỗi đã xác nhận** (đúng ra phải giữ lại), cần test để FAIL và gắn bug.

**Các lỗi hệ thống đã biết (test sẽ FAIL có chủ đích, phải gắn kèm bug, không phải lỗi của TC):**
- `REQ-LOGIN-16`: email bị xoá sau đăng nhập sai (phải giữ lại).
- `REQ-LOGIN-25`: bỏ trống email ở Quên mật khẩu báo sai thông báo.
- `REQ-LOGIN-28`: link reset password sai mã khoá trả HTTP 500 trắng trang (được PO chấp nhận giữ nguyên hiện trạng — TC chỉ xác nhận đúng hiện trạng, không kỳ vọng trang thân thiện).
- `REQ-LOGIN-44`: HTTP không tự chuyển HTTPS, không HSTS (bug `BUG_login_1785678750_TC039` đang mở).

**Ngoài phạm vi viết TC:** gửi mail đặt lại thật (`REQ-27`), xoá cookie `autologin` sau logout (`REQ-34`), cờ `HttpOnly` của cookie (`REQ-35`), tính năng tự đăng nhập của Ghi nhớ đăng nhập (`REQ-40`).

---

## 2. Điểm mơ hồ / thiếu thông tin cần hỏi lại BA

Tài liệu nguồn tự báo "Ambiguity còn treo: 0" (đã xử lý 20/20), nhưng với vai trò tester độc lập rà soát lại, vẫn còn các điểm sau cần làm rõ/xác nhận thêm trước hoặc trong khi chạy bộ TC này:

| # | Câu hỏi cho BA/PO | Vì sao cần hỏi |
|---|---|---|
| 1 | File `web/requirements_login_web.md` (đặc tả trường, validation chi tiết, evidence ảnh) đang không có trong repo — xin cấp lại file này? | Không có đặc tả trường (độ dài, ký tự đặc biệt cho phép...) thì không viết được TC biên cho ô email/mật khẩu; TC hiện tại chỉ dựa trên hành vi mô tả ở file tóm tắt |
| 2 | Cookie `autologin` có thời hạn sống (expire) bao lâu? | `AMB-LOGIN-13` chỉ chốt phiên server-side 1 giờ; vế cookie riêng "không được trả lời" theo chính tài liệu — ảnh hưởng TC kiểm tra hành vi khi phiên hết hạn tự nhiên mà còn cookie |
| 3 | Hệ thống có cho phép đăng nhập đồng thời nhiều phiên/nhiều thiết bị với cùng 1 tài khoản không? | Tài liệu xác nhận câu hỏi này "không được trả lời" (AMB-LOGIN-13) — cần biết để viết hoặc loại bỏ TC đa phiên |
| 4 | Dòng cuối mục 7 (Ma trận Trạng thái) vẫn ghi "⚪ Chưa xác định — REQ-LOGIN-40" dù AMB-LOGIN-13 và AMB-LOGIN-15 đã có kết luận — xác nhận trạng thái đúng là "ngoài phạm vi" chứ không phải "còn treo"? | Tránh hiểu nhầm vẫn còn ambiguity mở |
| 5 | `AMB-LOGIN-14` (popup cảnh báo timer khi logout) đã chuyển trách nhiệm kiểm chứng đầu-cuối sang module `TASK` — ai/khi nào sẽ quay lại cập nhật `REQ-LOGIN-30`? | Hiện không có cơ chế theo dõi, dễ bị quên vĩnh viễn |
| 6 | Môi trường test hiện tại (3 tài khoản trong `.env`) có đủ để tái lập ca "phiên hết hạn tự nhiên" (chờ > 1 giờ) không, hay cần công cụ giả lập thời gian? | Case `TC_LOGIN_SESSION_TIMEOUT` tốn thời gian thật — cần biết có được phép rút ngắn bằng cách chỉnh server/DB không |
| 7 | Mã HTTP cho CSRF lỗi (`403` ở header vs `419` ở nội dung) và cho redirect chưa đăng nhập (`307` thay vì `302/303`) — có kế hoạch đồng bộ lại không, hay giữ nguyên vĩnh viễn? | Ảnh hưởng đến việc TC nên assert theo status code hay theo nội dung hiển thị (hiện BA đã tạm chốt assert theo nội dung, nhưng cần xác nhận đây là quyết định lâu dài) |

---

## 3. Bộ Test Case — Chức năng Đăng nhập

### 3.1. Giao diện trang Đăng nhập (STORY-LOGIN-01)

| ID | Mục tiêu | Tiền điều kiện | Các bước thực hiện | Dữ liệu test | Kết quả mong đợi | Độ ưu tiên |
|---|---|---|---|---|---|---|
| TC_LOGIN_001 | Kiểm tra giao diện trang đăng nhập hiển thị đầy đủ thành phần | Chưa đăng nhập, trình duyệt sạch cookie | 1. Mở `/admin/authentication` | — | Hiển thị đủ: ô Email, ô Mật khẩu, checkbox "Remember me", nút Login, link "Quên mật khẩu". Không có nút đăng nhập mạng xã hội | Cao |
| TC_LOGIN_002 | Kiểm tra trang đăng nhập không có lỗi tải script | Chưa đăng nhập | 1. Mở `/admin/authentication`<br>2. Mở DevTools tab Console/Network | — | 0 script lỗi (404/500) khi tải trang | Trung |
| TC_LOGIN_003 | Kiểm tra checkbox "Remember me" tích/bỏ tích bình thường | Chưa đăng nhập | 1. Mở trang đăng nhập<br>2. Click vào checkbox Remember me<br>3. Click lại lần nữa | — | Trạng thái tích/bỏ tích thay đổi đúng theo thao tác click. **Không** assert theo `value="estimate"` của checkbox (giá trị này vô nghĩa, chỉ test trạng thái checked/unchecked) | Thấp |
| TC_LOGIN_004 | Kiểm tra không có cơ chế CAPTCHA trên form đăng nhập | Chưa đăng nhập | 1. Mở trang đăng nhập<br>2. Quan sát toàn bộ form | — | Không xuất hiện CAPTCHA (reCAPTCHA, hình ảnh xác thực...) ở bất kỳ bước nào kể cả sau nhiều lần đăng nhập sai | Trung |

### 3.2. Đăng nhập thành công (STORY-LOGIN-02)

| ID | Mục tiêu | Tiền điều kiện | Các bước thực hiện | Dữ liệu test | Kết quả mong đợi | Độ ưu tiên |
|---|---|---|---|---|---|---|
| TC_LOGIN_005 | Đăng nhập thành công với tài khoản Admin hợp lệ | Chưa đăng nhập, có tài khoản Admin hợp lệ (lấy từ `.env`) | 1. Mở `/admin/authentication`<br>2. Nhập email + mật khẩu Admin đúng<br>3. Click Login | Email/mật khẩu Admin (`.env`) | Chuyển hướng vào Dashboard; tiêu đề tab **chứa** chuỗi `Dashboard` (không assert khớp tuyệt đối vì có tiền tố số thông báo động); menu trái hiển thị đủ 14 mục | Cao |
| TC_LOGIN_006 | Đăng nhập thành công với tài khoản Project Manager hợp lệ | Chưa đăng nhập, có tài khoản PM hợp lệ | 1. Mở `/admin/authentication`<br>2. Nhập email + mật khẩu PM đúng<br>3. Click Login | Email/mật khẩu PM (`.env`) | Chuyển hướng vào Dashboard; menu trái hiển thị **9** mục (thiếu Subscriptions, Expenses, Estimate Request, Knowledge Base, Reports) | Cao |
| TC_LOGIN_007 | Email đăng nhập không phân biệt hoa/thường | Chưa đăng nhập, có tài khoản Admin hợp lệ | 1. Mở trang đăng nhập<br>2. Nhập email Admin nhưng đổi toàn bộ thành CHỮ HOA (hoặc xen kẽ Hoa/thường)<br>3. Nhập đúng mật khẩu<br>4. Click Login | Email Admin viết hoa toàn bộ + mật khẩu đúng | Đăng nhập thành công, vào Dashboard bình thường | Trung |
| TC_LOGIN_008 | Tích "Remember me" khi đăng nhập thành công sẽ được cấp cookie `autologin` | Chưa đăng nhập, trình duyệt sạch cookie (trạng thái sạch, không còn cookie từ phiên trước) | 1. Mở trang đăng nhập<br>2. Nhập đúng email/mật khẩu<br>3. Tích checkbox Remember me<br>4. Click Login<br>5. Kiểm tra DevTools → Application → Cookies | Email/mật khẩu hợp lệ | Sau đăng nhập, cookie `autologin` được cấp (chứa `user_id` + `key`) | Trung |
| TC_LOGIN_009 | **Không** tích "Remember me" thì **không** được cấp cookie `autologin` | Chưa đăng nhập, trình duyệt sạch cookie | 1. Mở trang đăng nhập<br>2. Nhập đúng email/mật khẩu<br>3. **Không** tích Remember me<br>4. Click Login<br>5. Kiểm tra DevTools → Application → Cookies | Email/mật khẩu hợp lệ | Sau đăng nhập, **không** có cookie `autologin` nào được cấp | Trung |

### 3.3. Validate dữ liệu & Đăng nhập thất bại (STORY-LOGIN-03)

| ID | Mục tiêu | Tiền điều kiện | Các bước thực hiện | Dữ liệu test | Kết quả mong đợi | Độ ưu tiên |
|---|---|---|---|---|---|---|
| TC_LOGIN_010 | Đăng nhập với email đúng nhưng mật khẩu sai | Chưa đăng nhập | 1. Mở trang đăng nhập<br>2. Nhập email hợp lệ, mật khẩu sai<br>3. Click Login | Email hợp lệ + mật khẩu bất kỳ sai | Hiển thị thông báo lỗi chung `Invalid email or password`. **Không** tiết lộ email đúng hay sai | Cao |
| TC_LOGIN_011 | Đăng nhập với email không tồn tại trong hệ thống | Chưa đăng nhập | 1. Mở trang đăng nhập<br>2. Nhập email không tồn tại + mật khẩu bất kỳ<br>3. Click Login | `khongtontai@example.com` / bất kỳ | Hiển thị thông báo lỗi chung `Invalid email or password` (giống hệt trường hợp sai mật khẩu — không phân biệt để tránh lộ email tồn tại) | Cao |
| TC_LOGIN_012 | Bỏ trống cả email và mật khẩu rồi submit | Chưa đăng nhập | 1. Mở trang đăng nhập<br>2. Để trống cả 2 ô<br>3. Click Login | (trống) | Hiển thị lỗi bắt buộc nhập cho cả 2 trường; form **không** được submit lên server | Cao |
| TC_LOGIN_013 | Bỏ trống email, chỉ nhập mật khẩu | Chưa đăng nhập | 1. Mở trang đăng nhập<br>2. Để trống email, nhập mật khẩu bất kỳ<br>3. Click Login | Email trống / mật khẩu bất kỳ | Hiển thị lỗi bắt buộc nhập ở ô email | Trung |
| TC_LOGIN_014 | Nhập email sai định dạng (không có `@`) | Chưa đăng nhập | 1. Mở trang đăng nhập<br>2. Nhập `abcgmail.com` vào ô email, mật khẩu bất kỳ<br>3. Click Login | `abcgmail.com` | Hiển thị lỗi định dạng email không hợp lệ (validate ngay trên client trước khi submit) | Trung |
| TC_LOGIN_015 | 🐞 [Test theo bug đã biết] Email đã nhập **bị xoá** sau đăng nhập thất bại | Chưa đăng nhập | 1. Mở trang đăng nhập<br>2. Nhập email hợp lệ + mật khẩu sai<br>3. Click Login<br>4. Quan sát lại ô email sau khi trang hiện lỗi | Email hợp lệ + mật khẩu sai | **Kỳ vọng đúng (theo REQ-LOGIN-16):** ô email vẫn giữ nguyên giá trị đã nhập. **Thực tế hệ thống hiện tại:** ô email bị xoá trắng → TC **FAIL**, cần gắn kèm bug đã mở, không coi là lỗi của TC | Trung |
| TC_LOGIN_016 | Thử đăng nhập sai nhiều lần liên tiếp — xác nhận hệ thống không khoá tài khoản | Chưa đăng nhập, dùng tài khoản test thật (không có cơ chế khoá nên an toàn để thử) | 1. Mở trang đăng nhập<br>2. Nhập đúng email, sai mật khẩu, submit — lặp lại **10 lần liên tiếp**<br>3. Sau đó nhập đúng mật khẩu thật, submit | Email thật + mật khẩu sai x10, rồi mật khẩu đúng | Không xuất hiện CAPTCHA, không bị khoá tài khoản ở bất kỳ lần thử nào; lần cuối với mật khẩu đúng vẫn đăng nhập thành công bình thường (xác nhận hiện trạng `REQ-LOGIN-41`, không phải mở bug) | Trung |
| TC_LOGIN_017 | Kiểm tra không có ràng buộc độ dài tối thiểu/ký tự bắt buộc cho mật khẩu ở form đăng nhập | Chưa đăng nhập, có tài khoản test với mật khẩu hợp lệ | 1. Mở trang đăng nhập<br>2. Nhập email hợp lệ + mật khẩu chỉ 1 ký tự<br>3. Click Login | Email hợp lệ / mật khẩu `a` | Form vẫn submit lên server (không chặn bởi validate độ dài phía client); server trả lỗi `Invalid email or password` như bình thường (không có thông báo riêng về độ dài) vì hệ thống không quy định chính sách mật khẩu | Thấp |

### 3.4. Bảo vệ phiên & Điều hướng (STORY-LOGIN-04)

| ID | Mục tiêu | Tiền điều kiện | Các bước thực hiện | Dữ liệu test | Kết quả mong đợi | Độ ưu tiên |
|---|---|---|---|---|---|---|
| TC_LOGIN_018 | Truy cập URL nội bộ khi chưa đăng nhập bị chặn và chuyển hướng | Chưa đăng nhập | 1. Mở trực tiếp URL `/admin/clients` khi chưa có phiên | `/admin/clients` | Bị chuyển hướng về `/admin/authentication`. Chỉ assert điểm dừng cuối cùng, **không** assert mã redirect (ghi nhận là 307, chưa xác nhận với header server thật) | Cao |
| TC_LOGIN_019 | Đã đăng nhập mà mở lại trang đăng nhập sẽ bị đẩy về Dashboard | Đã đăng nhập (Admin hoặc PM) | 1. Đăng nhập thành công<br>2. Mở lại `/admin/authentication` | — | Tự động chuyển hướng về Dashboard, không hiển thị lại form đăng nhập | Cao |
| TC_LOGIN_020 | Đã đăng nhập mà mở trang Quên mật khẩu sẽ bị đẩy về Dashboard | Đã đăng nhập (Admin hoặc PM) | 1. Đăng nhập thành công<br>2. Mở `/admin/authentication/forgot_password` | — | Tự động chuyển hướng về Dashboard | Trung |
| TC_LOGIN_021 | Submit form đăng nhập với mã CSRF sai/thiếu | Chưa đăng nhập | 1. Mở trang đăng nhập<br>2. Can thiệp/xoá giá trị token CSRF trong form (qua DevTools hoặc gửi request trực tiếp)<br>3. Submit form | Email/mật khẩu hợp lệ + CSRF token sai | Nội dung phản hồi hiển thị `419 Page Expired!`. **Không** assert theo mã HTTP (thực tế header trả 403, lệch với nội dung, đã được PO chấp nhận là hiện trạng) | Cao |
| TC_LOGIN_022 | Mã CSRF giữ nguyên trong cùng một phiên khi tải lại trang | Chưa đăng nhập | 1. Mở trang đăng nhập, ghi nhận giá trị CSRF token (cookie `csrf_cookie_name`)<br>2. Tải lại trang (F5)<br>3. So sánh lại giá trị token | — | Token CSRF **không đổi** sau khi tải lại trang trong cùng phiên trình duyệt | Thấp |
| TC_LOGIN_023 | Phiên đăng nhập tự hết hạn sau 1 giờ không hoạt động | Đã đăng nhập (Admin) | 1. Đăng nhập thành công<br>2. Để trình duyệt **không thao tác** trong hơn 1 giờ<br>3. Thử mở lại một URL nội bộ bất kỳ, ví dụ `/admin/`  | Chờ > 60 phút không thao tác | Bị đẩy về trang đăng nhập (phiên đã hết hạn) | Trung *(tốn thời gian thật — cần xác nhận với BA cách rút ngắn, xem mục 2.6)* |
| TC_LOGIN_024 | Phiên **không** hết hạn nếu có thao tác liên tục trong hơn 1 giờ | Đã đăng nhập (Admin) | 1. Đăng nhập thành công<br>2. Thực hiện 1 thao tác (ví dụ mở lại 1 trang bất kỳ) mỗi 15 phút, lặp lại liên tục quá tổng thời gian 1 giờ kể từ lúc đăng nhập<br>3. Kiểm tra vẫn còn phiên hợp lệ ở lần thao tác cuối | Thao tác định kỳ > 1 giờ | Không bị đăng xuất ở bất kỳ lần thao tác nào, dù **tổng thời gian** từ lúc đăng nhập đã vượt 1 giờ (AC2 — phiên gia hạn theo hoạt động, không theo tổng thời gian) | Trung |
| TC_LOGIN_025 | 🐞 [Test theo bug đã biết] Truy cập trang đăng nhập qua `http://` phải tự chuyển sang `https://` | Chưa đăng nhập | 1. Dùng công cụ không tự nâng cấp HTTP (ví dụ `curl -I http://<domain>/admin/authentication`, **không** dùng trình duyệt Chrome vì Chrome tự nâng cấp URL gây PASS giả)<br>2. Quan sát mã trạng thái trả về và header | `http://<domain>/admin/authentication` | **Kỳ vọng đúng (REQ-LOGIN-44):** redirect sang `https://` (mã 301/308) kèm header HSTS. **Thực tế hệ thống hiện tại:** trả thẳng `200` qua HTTP, không chuyển hướng, không HSTS → TC **FAIL**, đối chiếu bug `BUG_login_1785678750_TC039` đang mở | Cao |
| TC_LOGIN_026 | Gọi điểm cuối đăng xuất khi chưa đăng nhập không gây lỗi | Chưa đăng nhập | 1. Mở trực tiếp `/admin/authentication/logout` khi chưa có phiên | `/admin/authentication/logout` | Không có lỗi hệ thống (500/exception); dừng ở trang đăng nhập bình thường | Thấp |

### 3.5. Quên mật khẩu (STORY-LOGIN-05)

| ID | Mục tiêu | Tiền điều kiện | Các bước thực hiện | Dữ liệu test | Kết quả mong đợi | Độ ưu tiên |
|---|---|---|---|---|---|---|
| TC_LOGIN_027 | 🐞 [Test theo bug đã biết] Bỏ trống email ở form Quên mật khẩu | Chưa đăng nhập | 1. Mở `/admin/authentication/forgot_password`<br>2. Để trống ô email<br>3. Click Submit | (trống) | **Kỳ vọng đúng (REQ-LOGIN-25):** báo lỗi trường bắt buộc nhập. **Thực tế hệ thống hiện tại:** báo `Email not found` → TC **FAIL**, cần gắn kèm bug, không coi là lỗi TC | Trung |
| TC_LOGIN_028 | Nhập email không tồn tại ở form Quên mật khẩu | Chưa đăng nhập | 1. Mở `/admin/authentication/forgot_password`<br>2. Nhập email không tồn tại<br>3. Click Submit | `khongtontai@example.com` | Hiển thị thông báo `Email not found` | Trung |
| TC_LOGIN_029 | Nhập email sai định dạng ở form Quên mật khẩu | Chưa đăng nhập | 1. Mở `/admin/authentication/forgot_password`<br>2. Nhập `khongphailaemail`<br>3. Click Submit | `khongphailaemail` | Hiển thị lỗi định dạng email không hợp lệ | Thấp |
| TC_LOGIN_030 | Mở link đặt lại mật khẩu với mã khoá (key) sai | Chưa đăng nhập, có link reset với `<id>` hợp lệ nhưng `<key>` sai | 1. Mở trực tiếp `/admin/authentication/reset_password/<id>/<key_sai>` | id hợp lệ + key sai | **Ghi nhận đúng hiện trạng (REQ-LOGIN-28, đã PO chấp nhận):** trả về HTTP 500 trang trắng. TC xác nhận đúng hiện trạng này, **không** kỳ vọng trang thông báo thân thiện (rủi ro UX đã được chấp nhận, không mở bug mới) | Thấp |

### 3.6. Đăng xuất & vòng đời cookie "Ghi nhớ đăng nhập" (STORY-LOGIN-06)

| ID | Mục tiêu | Tiền điều kiện | Các bước thực hiện | Dữ liệu test | Kết quả mong đợi | Độ ưu tiên |
|---|---|---|---|---|---|---|
| TC_LOGIN_031 | Đăng xuất qua dropdown avatar (desktop) | Đã đăng nhập, viewport desktop | 1. Đăng nhập thành công<br>2. Click avatar góc phải → chọn Logout | — | Kết thúc phiên, chuyển về trang đăng nhập; truy cập lại URL nội bộ bị chặn | Cao |
| TC_LOGIN_032 | Đăng xuất qua `mobile-navbar` (viewport mobile) | Đã đăng nhập, viewport mobile (ví dụ 375×812) | 1. Đăng nhập thành công ở viewport mobile<br>2. Mở menu mobile-navbar → chọn Logout | — | Kết thúc phiên thành công, chuyển về trang đăng nhập (xác nhận `mobile-navbar` dùng được ở mobile dù `display:none` trên desktop) | Trung |
| TC_LOGIN_033 | Sau đăng xuất, cookie `autologin` **không** tự đăng nhập lại | Đã đăng nhập với "Remember me" được tích (đã có cookie `autologin`) | 1. Đăng nhập với Remember me tích<br>2. Đăng xuất chủ động<br>3. Mở lại `/admin/` (không nhập lại email/mật khẩu) | — | Bị đẩy về trang đăng nhập — **không** tự động đăng nhập lại dù cookie `autologin` vẫn còn trong trình duyệt (xác nhận `REQ-LOGIN-39`) | Cao |
| TC_LOGIN_034 | Logout khi có popup cảnh báo timer đang chạy (nếu dựng được dữ liệu) | Đã đăng nhập, có 1 task với timer đang chạy | 1. Bật timer cho 1 task<br>2. Thử đăng xuất qua dropdown avatar | — | Hiện popup xác nhận trước khi đăng xuất thật sự; click "Logout" trong popup mới kết thúc phiên | Thấp *(bằng chứng hiện tại chỉ ở mức đọc mã nguồn — `assumption-based`, cần dựng dữ liệu task+timer trên môi trường test, tham chiếu AMB-LOGIN-14)* |

### 3.7. Ma trận phân quyền (cắt ngang các Story)

| ID | Mục tiêu | Tiền điều kiện | Các bước thực hiện | Dữ liệu test | Kết quả mong đợi | Độ ưu tiên |
|---|---|---|---|---|---|---|
| TC_LOGIN_035 | Tài khoản `Customer` không đăng nhập được vào khu `/admin` | Có tài khoản Customer hợp lệ (dùng ở cổng `/login`) | 1. Mở `/admin/authentication`<br>2. Nhập đúng email/mật khẩu của tài khoản Customer<br>3. Click Login | Email/mật khẩu Customer (`.env`) | Form gửi được nhưng **luôn** bị từ chối với thông báo `Invalid email or password` (xác nhận `REQ-LOGIN-43`) | Cao |
| TC_LOGIN_036 | Tài khoản `Customer` không vào được `/admin` kể cả khi đang có phiên hợp lệ ở cổng khách hàng | Đã đăng nhập thành công ở `/login` với tài khoản Customer | 1. Đăng nhập Customer tại `/login`<br>2. Mở trực tiếp `/admin/clients` trong cùng trình duyệt (cùng phiên) | — | Bị chặn, chuyển về `/admin/authentication` — **không** được coi là đã đăng nhập dù đang có phiên khách hàng hợp lệ | Cao |
| TC_LOGIN_037 | Tài khoản `Admin`/`Project Manager` không mở được khu Setup | Đã đăng nhập (Admin hoặc PM) | 1. Đăng nhập thành công<br>2. Mở `/admin/staff` hoặc `/admin/roles` | — | Chuyển tới `/admin/access_denied` (403) | Trung |

---

## Ghi chú chung khi chạy bộ test case này

- **Môi trường dùng chung:** tuyệt đối không thực hiện case nào gửi email đặt lại mật khẩu thật (`REQ-LOGIN-27` đã ngoài phạm vi).
- **Bảo mật dữ liệu:** không ghi email/mật khẩu thật của tài khoản test vào kết quả test/ảnh chụp màn hình — chỉ dùng biến tham chiếu tới `.env`.
- Các TC đánh dấu 🐞 **được kỳ vọng FAIL** trên hệ thống hiện tại — đây là kết quả đúng, phải đính kèm bug đã mở hoặc mở bug mới, không chỉnh sửa TC để PASS giả.
- Chưa có đủ đặc tả trường (độ dài tối đa, ký tự đặc biệt cho phép) do thiếu file `web/requirements_login_web.md` — bổ sung TC biên khi có file này.
