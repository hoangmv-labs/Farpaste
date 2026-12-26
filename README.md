<img src="icon.png" width="96" alt="Icon của Farpaste">

# Farpaste

Copy ở máy này, dán ở máy kia.

Farpaste chia sẻ clipboard giữa các máy Windows và Mac đã ghép với nhau: text, hình ảnh, file và cả thư mục. Bạn vẫn copy và dán như bình thường, bằng Ctrl + C và Ctrl + V (⌘C và ⌘V trên Mac). Các máy không cần ở cùng một mạng.

**[Tải bản mới nhất](https://github.com/hoangmv-labs/Farpaste/releases/latest)**

| Hệ điều hành | File cần tải |
| --- | --- |
| Windows 10 và 11 (64-bit) | `Farpaste-<phiên bản>-setup.exe` |
| macOS 13 trở lên, chip Apple và chip Intel | `Farpaste-<phiên bản>.dmg` |

## Cài đặt

Cài Farpaste trên từng máy mà bạn muốn ghép.

### Windows

1. Chạy file `.exe` vừa tải. Không cần quyền quản trị.
2. Bộ cài chưa có chữ ký số nên Windows có thể hiện cảnh báo SmartScreen. Nếu bạn tải từ trang Releases của repo này, hãy chọn **More info** rồi **Run anyway**.

Sau khi mở, icon của Farpaste nằm cạnh đồng hồ.

### Mac

1. Mở file `.dmg` rồi kéo Farpaste vào Applications.
2. App chưa được Apple xác nhận (notarize) nên macOS chặn lần mở đầu tiên. Nếu bạn tải từ trang Releases của repo này, hãy mở **Cài đặt hệ thống > Quyền riêng tư & Bảo mật** rồi chọn **Vẫn mở**.
3. Cho phép các quyền mà macOS hỏi:
   - **Dán từ ứng dụng khác:** Farpaste phải đọc nội dung bạn copy thì mới gửi đi được.
   - **Mạng cục bộ:** để kết nối trực tiếp với máy cùng mạng.
   - **Thông báo:** để báo khi file lớn đã tải xong.

Sau khi mở, icon của Farpaste nằm ở thanh menu.

## Ghép hai máy

1. Ở máy thứ nhất, bấm chuột phải vào icon Farpaste (trên Mac thì bấm vào icon), chọn **Copy mã ghép của máy này**.
2. Gửi mã đó sang máy thứ hai, ví dụ qua tin nhắn, rồi copy nó ở đó.
3. Ở máy thứ hai, chọn **Ghép bằng mã trong clipboard**.

Mỗi mã chỉ dùng được một lần và hết hạn sau 10 phút. Nếu có từ ba máy trở lên, hãy ghép từng đôi một.

Ghép xong, bạn copy ở một máy rồi dán ở máy kia. Các mục khác trong menu:

- **Tạm dừng:** ngừng gửi và nhận. Farpaste chạy tiếp khi bạn bỏ chọn mục này hoặc mở lại app.
- **Chạy cùng Windows** (trên Mac là **Mở khi đăng nhập**): tự mở Farpaste khi bật máy.
- **Bỏ ghép:** nằm trong menu con của từng máy.

## Cần biết

- **Máy đã copy phải đang bật và có mạng.** File chỉ được tải khi bạn dán.
- **Giới hạn:** kích thước file không bị giới hạn. Mỗi lần copy được tối đa 100.000 file và thư mục; text tối đa 64 MB.
- **Hình ảnh:** ảnh chụp màn hình trong clipboard hay ảnh copy từ trình duyệt được gửi từ bản 0.1.1, tối đa 64 MB. Bạn dán được vào ứng dụng nào nhận ảnh. Máy còn dùng bản 0.1.0 chỉ nhận được một file `.png`.
- **Copy có cả chữ lẫn ảnh,** như các ô trong Excel: chỉ chữ được gửi.
- **Dán ảnh lớn trên Windows:** Windows chỉ chờ trong 30 giây. Nếu ảnh cần lâu hơn, Farpaste vẫn tải tiếp và bạn chỉ cần dán lại.
- **App và script giữa hai máy Mac:** hãy nén thành file zip trước khi copy, vì quyền chạy và liên kết (symlink) không được gửi kèm.
- **Dán file lớn trên Mac:** ứng dụng đang dán phải chờ file tải xong. Quá 20 giây thì Farpaste tải tiếp ở nền và báo khi bạn dán lại được. Đừng copy gì khác trong lúc đó, nếu không việc tải sẽ dừng.
- **Mở file nhận được trên Mac:** macOS coi chúng như file tải từ mạng nên có thể hỏi lại hoặc chặn. Nếu bạn tin file đó, hãy chọn **Vẫn mở** trong **Quyền riêng tư & Bảo mật**.

## Quyền riêng tư

- Các máy kết nối với nhau qua [iroh](https://www.iroh.computer), và nội dung được mã hóa đầu cuối. Khi không kết nối trực tiếp được, dữ liệu đi qua máy chủ trung chuyển của iroh. Máy chủ này không đọc được nội dung.
- Chỉ những máy bạn đã ghép mới nhận được nội dung bạn copy.
- Nội dung mà trình quản lý mật khẩu đánh dấu là riêng tư sẽ không được gửi.

## Cập nhật và gỡ cài đặt

Các máy đã ghép vẫn được nhớ sau khi cập nhật.

- **Windows:** để cập nhật, chạy bộ cài mới đè lên bản cũ. Để gỡ, mở phần cài đặt ứng dụng của Windows và chọn Farpaste.
- **Mac:** để cập nhật, chọn **Thoát** trong menu của Farpaste rồi kéo bản mới vào Applications, đè lên bản cũ. Để gỡ, tắt **Mở khi đăng nhập**, chọn **Thoát**, rồi chuyển Farpaste vào Thùng rác.

## Báo lỗi

Hãy tạo một [issue](https://github.com/hoangmv-labs/Farpaste/issues), ghi rõ hệ điều hành, phiên bản Farpaste và các bước gây ra lỗi. Mục **Mở nhật ký** trong menu có thể giúp tìm nguyên nhân. Nhật ký có tên máy và tên file của bạn, nên hãy xem lại trước khi gửi.

Repo này chỉ chứa bản cài đặt và hướng dẫn sử dụng, không có mã nguồn.
