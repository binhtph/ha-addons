# Cài đặt trên HAOS lab

Bản App thử nghiệm `2.9.0-beta.3` dùng image `ghcr.io/binhtph/mini-nvr-ha:2.9.0-beta.3`. CI đã pull không cần đăng nhập trên `linux/amd64` và `linux/arm64`. OCI index digest là `sha256:872715345edf540de4cece250c76b98a460bea2b6afda5bd9d854d7cec7f191b`. [Kết quả CI](https://github.com/binhtph/mini-nvr/actions/runs/46893765447).

Trong Settings → Apps → App Store → Repositories, thêm https://github.com/binhtph/ha-addons. Chọn Mini NVR, cài App, đặt admin_password dài từ 10 tới 256 ký tự trước lần Start đầu. Mật khẩu tạo hash trong /data/config và có thể đổi trong Mini NVR. Chọn timezone IANA và quota_gib theo dung lượng thực. Mở Show in sidebar → Open Web UI. Trong Cameras, đăng nhập Mini NVR Admin rồi thêm RTSP SD/HD của camera lab. Bắt đầu với OFF, kiểm tra Live và Storage trước khi bật ghi.

Ingress là mặc định. Nếu cần truy cập trực tiếp, đặt direct_web, viewer_password và map cổng 8088 trên trang Network. Dùng tài khoản viewer với Basic Auth qua mạng tin cậy/VPN. Control API và RTSP chỉ lắng nghe loopback. Webhook từ mạng ngoài cần đường direct phù hợp. Kiểm tra lại ACL trước khi mở cổng.

## Kết quả nghiệm thu beta.3

- **PASS trên HAOS VM.** Ingress, live SD/HD, ghi hình và playback trên hai camera thật. Backup Supervisor chỉ chọn Mini NVR chứa cấu hình khôi phục và không chứa video.
- **PASS sau restore trên ha2 Supervised ARM64.** Hai camera, mapping SD/HD và Event Provider khớp backup. H8C duy trì REC SD khi ghi EVENT HD và phát được clip HD mới. Tag và digest ARM64 khớp GHCR. Log Supervisor xác nhận lần restore dùng image có sẵn trên ha2.
- **NOT RUN trên HAOS.** Bỏ qua restore beta.3 trên VM sạch và phép thử pull khi máy đích chưa có image. Chưa chạy cài mới độc lập, nâng cấp và rollback HAOS, kiểm tra backup hệ thống chọn Media, kiểm tra timeline khi thiếu kho cũ và sau khi gắn lại, hoặc thử media chỉ đọc trên HAOS.

Bản App vẫn ở mức `experimental`. Báo cáo nghiệm thu chi tiết nằm trong tệp `TEST-RESULTS.md` đính kèm bản phát hành beta.3. [Bản phát hành Mini NVR](https://github.com/binhtph/mini-nvr/releases)

## Sao lưu, cập nhật và rollback

- Tạo partial backup chọn riêng Mini NVR. Phần có thể khôi phục của App nằm trong /data, gồm registry camera, ánh xạ SD/HD, cấu hình nguồn sự kiện, credential, quota và trạng thái. Video của App cài mới nằm trong /media/mini-nvr. App đã chọn thư mục recordings con vẫn dùng kho video đó. Backup hệ thống có chọn Media có thể chứa video.
- Trước khi cập nhật, ghi lại phiên bản, digest và tạo backup. Sau cập nhật, kiểm tra Ingress, Event Provider, ghi SD liên tục, event HD và playback.
- Để rollback, restore backup của Mini NVR qua Supervisor. Kiểm tra lại phiên bản, camera, storage guard và ghi mới. Khi kho video cũ chưa gắn, chỉ các clip hiện có mới hiển thị. Gắn lại kho video để phát bản ghi cũ.
