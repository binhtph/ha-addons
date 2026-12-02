# Cài đặt trên HAOS lab

Bản App thử nghiệm `2.9.0-beta.3` dùng image `ghcr.io/binhtph/mini-nvr-ha:2.9.0-beta.3`. CI đã pull không cần đăng nhập trên `linux/amd64` và `linux/arm64`. OCI index digest là `sha256:872715345edf540de4cece250c76b98a460bea2b6afda5bd9d854d7cec7f191b`. [Kết quả CI](https://github.com/binhtph/mini-nvr/actions/runs/46893765447).

**HAOS NOT RUN cho beta.3.** Chưa kiểm thử cài đặt và Ingress trên HAOS, quay và phát clip từ camera thật, Supervisor backup/restore trên VM sạch, hoặc media chỉ đọc trên HAOS. Đây là ngoại lệ cho beta.3. Các kết quả container được ghi riêng trong [báo cáo source](https://github.com/binhtph/mini-nvr/blob/v2.9.0-beta.3/TEST-RESULTS.md).

Trong Settings → Apps → App Store → Repositories, thêm https://github.com/binhtph/ha-addons. Chọn Mini NVR, cài App, đặt admin_password dài từ 10 tới 256 ký tự trước lần Start đầu. Mật khẩu tạo hash trong /data/config và có thể đổi trong Mini NVR. Chọn timezone IANA và quota_gib theo dung lượng thực. Mở Show in sidebar → Open Web UI. Trong Cameras, đăng nhập Mini NVR Admin rồi thêm RTSP SD/HD của camera lab. Bắt đầu với OFF, kiểm tra Live và Storage trước khi bật ghi.

Ingress là mặc định. Nếu cần truy cập trực tiếp, đặt direct_web, viewer_password và map cổng 8088 trên trang Network. Dùng tài khoản viewer với Basic Auth qua mạng tin cậy/VPN. Control API và RTSP chỉ lắng nghe loopback. Webhook từ mạng ngoài cần đường direct phù hợp. Kiểm tra lại ACL trước khi mở cổng.

## Sao lưu, cập nhật và rollback

- Tạo partial backup chọn riêng Mini NVR. Phần có thể khôi phục của App nằm trong /data, gồm registry camera, ánh xạ SD/HD, cấu hình nguồn sự kiện, credential, quota và trạng thái. Video của App cài mới nằm trong /media/mini-nvr. App đã chọn thư mục recordings con vẫn dùng kho video đó. Backup hệ thống có chọn Media có thể chứa video.
- Trước khi cập nhật, ghi lại phiên bản, digest và tạo backup. Sau cập nhật, kiểm tra Ingress, Event Provider, ghi SD liên tục, event HD và playback.
- Để rollback, restore backup của Mini NVR qua Supervisor. Kiểm tra lại phiên bản, camera, storage guard và ghi mới. Khi kho video cũ chưa gắn, chỉ các clip hiện có mới hiển thị. Gắn lại kho video để phát bản ghi cũ.
