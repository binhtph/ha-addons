# Mini NVR trên Home Assistant

Bản App `3.3.0` đóng gói MediaMTX v1.22.1 và dùng `ghcr.io/binhtph/mini-nvr-ha:3.3.0` cho AMD64 và ARM64. OCI index `sha256:d8abe9a06da0aa85a5b227118f6f6cb7d82d36c7e908a300c166c8abe29a179b` đã được kiểm tra pull ẩn danh trên hai kiến trúc. Catalog ở mức `experimental`. [Bản phát hành v3.3.0](https://github.com/binhtph/mini-nvr/releases/tag/v3.3.0)

[Hướng dẫn theo tính năng](https://github.com/binhtph/mini-nvr/blob/v3.3.0/docs/FEATURES.vi.md) · [Feature guide](https://github.com/binhtph/mini-nvr/blob/v3.3.0/docs/FEATURES.en.md)

## Cài và mở bản ghi đầu tiên

1. Trong **Settings → Apps → App Store → Repositories**, thêm repository `https://github.com/binhtph/ha-addons`. Làm mới App Store, chọn **Mini NVR** và xác nhận phiên bản `3.3.0` khi cài.
2. Trong **Configuration**, đặt `admin_password` dài 1–256 ký tự. Chọn `quota_gib` theo dung lượng trống và `timezone` theo tên IANA. Giữ `direct_web: false` nếu dùng Ingress.
3. Bấm **Start**, bật **Show in sidebar** nếu muốn rồi chọn **Open Web UI**. Đăng nhập **Mini NVR Admin**, mở **Camera & Ghi hình → Camera → Thêm camera** và nhập RTSP SD/HD. Mở **Trực tiếp** để kiểm tra hình. Trong **Camera & Ghi hình**, sửa camera và chọn **SD** hoặc **SD + Event HD**. Chờ đoạn ghi hoàn tất rồi chọn camera, thời điểm và luồng ở **Xem lại**.

Nếu cần truy cập trực tiếp qua LAN hoặc VPN tin cậy, đặt `direct_web`, `viewer_password` và ánh xạ cổng 8088 ở phần **Network**. Dùng tài khoản `viewer` cho Basic Auth. Quản lý mật khẩu và RTSP có xác thực trong giao diện riêng.

## Sidebar và ổ Media riêng

- Quản trị viên HA vào **Settings → Apps → Mini NVR → Info** và bật **Show in sidebar**. Nếu đã bật từ bản cũ, tắt rồi bật lại để HA đăng ký lại mục Mini NVR. Tải lại trang trong phiên của tài khoản thường.
- Nếu một tài khoản vẫn chưa thấy mục Mini NVR, đăng nhập bằng tài khoản đó, mở **User profile → Appearance → Change the order and hide items from the sidebar → Edit**, bật biểu tượng con mắt cạnh **Mini NVR** rồi lưu. [Tuỳ chỉnh thanh bên theo tài khoản](https://www.home-assistant.io/docs/configuration/user-configuration/#changing-the-theme-and-organizing-your-sidebar)
- Người dùng HA thường có thể xem live và phát lại. Thay đổi cấu hình, chế độ ghi hoặc xóa clip yêu cầu đăng nhập **Mini NVR Admin**.
- Trên Home Assistant 2026.11 trở lên, thêm **Local disk storage** với loại **Media** và tên `camera` trong **Settings → System → Storage**. Trong **Configuration** của App, đặt `recording_storage: camera`, lưu rồi khởi động lại. Clip mới nằm dưới `/media/camera/mini-nvr`.
- Để trống `recording_storage` để tiếp tục dùng kho cũ. Clip ở lại kho ban đầu khi chuyển ổ. Nếu mất mount hoặc mount chỉ đọc, Storage Guard chặn ghi và xóa. Gắn lại Media, khởi động lại App rồi kiểm tra Diagnostics và Playback.
- Trong **Tích hợp → Home Assistant · MQTT Discovery**, dùng `1883` với TLS tắt hoặc nhập cổng listener TLS, thường là `8883`. Gạt **Bật Discovery** ở tiêu đề, rồi dùng icon **Làm mới trạng thái MQTT** để đọc trạng thái. Viewer có thể xem và làm mới trạng thái Discovery. Khi sửa cấu hình bằng phiên Admin, chọn **Lưu cấu hình** cạnh ô mật khẩu. Để trống mật khẩu để giữ mật khẩu đã lưu. Tắt Discovery và đợi **Đã tắt** trước khi đổi listener. [Chi tiết MQTT](https://github.com/binhtph/mini-nvr/blob/v3.3.0/docs/INTEGRATIONS.md) · [Hướng dẫn ổ Media](https://github.com/binhtph/mini-nvr/blob/v3.3.0/docs/HOME-ASSISTANT.md)

MQTT Discovery đưa các entity hệ thống và camera vào cùng device Mini NVR. Nếu đã dùng MQTT ở bản 2.9.4, hãy giữ Discovery bật khi cập nhật. Kiểm tra automation và dashboard chỉ tham chiếu device camera cũ, rồi chọn lại device Mini NVR hoặc entity tương ứng. [Hướng dẫn nâng cấp MQTT](https://github.com/binhtph/mini-nvr/blob/v3.3.0/docs/INTEGRATIONS.md#nâng-cấp-lên-v295--upgrade-to-v295)

## WebRTC qua LAN và VPN

WebRTC tự bật. Giữ cổng UDP 8189 trong mục **Network**. App lấy địa chỉ IPv4 của máy Home Assistant từ Supervisor và dùng **Auto** khi trình duyệt chưa lưu giao thức. Nếu IP VPN không xuất hiện, điền `webrtc_hosts` bằng các IPv4 có thể truy cập, phân cách bằng dấu phẩy, rồi khởi động lại App. Ingress chuyển WHEP qua HTTP và trình duyệt nhận media trực tiếp qua UDP. **Auto** sẽ chuyển sang HLS nếu đường UDP không kết nối. [Hướng dẫn WebRTC](https://github.com/binhtph/mini-nvr/blob/v3.3.0/docs/SMART-LIVE.md)

Live SD/HD tiếp tục phát qua MOT và POST. Khi đổi bố cục, các camera còn trên khung giữ phiên xem và Audio thông minh. Thu nhỏ trình duyệt vẫn giữ Live. Khi người xem cuối đóng phiên và camera không cần ghi, MediaMTX nhả nguồn OnDemand sau thời gian chờ.

Trong **Camera & Ghi hình → Nguồn sự kiện → Ảnh sự kiện**, đặt **Chụp sau (giây)** từ 0–120 giây kể từ khi sự kiện bắt đầu. Mặc định là 0.

## Google Drive qua Ingress

Nếu đang mở Home Assistant bằng IP hoặc tên máy LAN qua HTTP, dùng địa chỉ HTTPS đã đăng ký trước khi kết nối Google Drive. Khi mở Ingress đúng địa chỉ HTTPS, App gợi ý URI dưới `/local/`.

Trong **Lưu trữ & Sao lưu → Sao lưu**, mở đích Google Drive và mục **Cấu hình OAuth**, bấm **Tải tệp callback Drive**. Chép tệp mini-nvr-drive-oauth.html vào www trong thư mục cấu hình Home Assistant và giữ nguyên tên. Nếu vừa tạo www, khởi động lại Home Assistant Core.

Thêm URL HTTPS cùng địa chỉ Home Assistant, kết thúc bằng /local/mini-nvr-drive-oauth.html, vào **Authorized redirect URIs** của OAuth client. Mở Mini NVR từ sidebar. Vào **Lưu trữ & Sao lưu → Sao lưu**. Từ menu **⋯** trên thẻ Drive, chọn **Cài đặt**. Trong hộp thoại **Kết nối**, lưu cùng URI rồi chọn **Kết nối Google Drive**. [Tiếng Việt](https://github.com/binhtph/mini-nvr/blob/v3.3.0/docs/ARCHIVE-STORAGE.vi.md) · [English](https://github.com/binhtph/mini-nvr/blob/v3.3.0/docs/ARCHIVE-STORAGE.en.md)

## Sao lưu, cập nhật và rollback

**Hệ thống → Cài đặt chung → Tự khóa phiên Admin** hỗ trợ 30, 60, 90 phút hoặc không khóa khi không thao tác. Phiên Admin vẫn giới hạn 8 giờ. Trực tiếp nhớ SD/HD trong trình duyệt.

Trong **Hệ thống → Cài đặt chung**, nhập mật khẩu để mã hóa backup cấu hình hoặc để trống và xác nhận xuất bản không mã hóa. File không mã hóa có thể chứa mật khẩu camera và token tích hợp. Ingress dùng tài khoản Home Assistant. Chỉ cấu hình Viewer khi bật truy cập trực tiếp.

- Tạo backup chỉ chọn App Mini NVR trước khi cập nhật. `/data` chứa cấu hình, registry, ánh xạ SD/HD, Event Provider, quota và credential. Video của bản cài mới nằm ở `/media/mini-nvr`. App từng dùng nhánh `recordings` tiếp tục ghi vào kho đã chọn.
- Sao lưu video riêng. Backup hệ thống có chọn **Media** có thể chứa kho video cục bộ. Bảo vệ cả backup cấu hình và bản sao video.
- Sau cập nhật, kiểm tra phiên bản, Ingress, Storage Guard, trạng thái REC SD, Event Provider và Playback. Để rollback, restore backup tạo trước cập nhật trong **Settings → System → Backups** với image cũ còn khả dụng.
- Khi chuyển sang VM sạch, restore riêng App trước. Kiểm tra camera và bản ghi mới, sau đó gắn lại kho video để xem clip cũ. [Sao lưu của Home Assistant](https://www.home-assistant.io/common-tasks/general/#backups)

Nghiệm thu v3.3.0 trên HAOS AMD64 đã kiểm tra nâng cấp từ 3.1.5, Ingress, backup chỉ App, restore sạch đúng digest, REC SD/EVENT HD, ghi/phát trên ổ Media riêng và rollback qua Supervisor. ARM64 đã kiểm tra build, smoke container và pull image. Bài HAOS AMD64 dùng clip RTSP tổng hợp. Kiểm tra H8C thật thuộc nghiệm thu v3.2.1. Vòng đời Supervisor ARM64 là NOT RUN. [CI HAOS](https://github.com/binhtph/mini-nvr/actions/runs/49211640225/job/151400163656)

## MediaMTX và trạng thái bảo trì

Trong **Hệ thống → Tổng quan → Quản lý dịch vụ**, xem phiên bản đang chạy của Mini NVR Backend và MediaMTX.

Trong **Hệ thống → Tổng quan**, Admin dùng **Kiểm tra để mở khóa** khi tác vụ trước còn Chưa xác định. Sau khi App xác minh trạng thái và Storage Guard, chờ hết thời gian chờ rồi chọn **Restart MediaMTX** nếu cần khởi động dịch vụ. Xem **Hệ thống → Nhật ký → Service restart**. [Hướng dẫn VI/EN](https://github.com/binhtph/mini-nvr/blob/v3.3.0/docs/HOME-ASSISTANT.md#kiểm-tra-tác-vụ-restart--restart-maintenance)
