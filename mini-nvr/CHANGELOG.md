# 3.4.2

- Dùng MediaMTX v1.22.1-nvr.1 để ổn định timestamp khi ghi H.264/H.265, AAC và G.711.
- [Kiểm thử HAOS AMD64](https://github.com/binhtph/mini-nvr/actions/runs/50502430686/job/155836872762) · [Phát hành](https://github.com/binhtph/mini-nvr/releases/tag/v3.4.2)

# 3.4.1

- Phục hồi trạng thái bảo trì cũ sau reboot khi kiểm tra dịch vụ thành công. Kiểm tra để mở khóa trên cả ba nền tảng.
- Xử lý lỗi đọc JSON trạng thái, tự thử lại và dọn cảnh báo offline khi phục hồi.
- Thêm Kiểm tra phiên bản mới / Check new version và sửa bản dịch audio.
- [Kiểm thử HAOS AMD64](https://github.com/binhtph/mini-nvr/actions/runs/50233694272/job/154938379454) · [Phát hành](https://github.com/binhtph/mini-nvr/releases/tag/v3.4.1)

# 3.4.0

- Đồng bộ Mini NVR App với v3.4.0, tiếp tục dùng MediaMTX 1.22.1. Các thay đổi cron và nâng image tự động chỉ áp dụng cho Standalone.
- Cập nhật hướng dẫn cài đặt, nâng cấp, cấu hình và khôi phục. [Kiểm thử HAOS AMD64](https://github.com/binhtph/mini-nvr/actions/runs/50218325583/job/154888190929) · [Phát hành](https://github.com/binhtph/mini-nvr/releases/tag/v3.4.0)

# 3.3.0

- Live SD/HD tiếp tục qua MOT và POST. Đổi bố cục giữ phiên xem của các ô còn trên lưới. MediaMTX nhả nguồn OnDemand sau khi hết người xem và hết nhu cầu ghi.
- Lịch sử sao lưu loại các dòng kiểm tra đích tự động. Tạm dừng tải lên vẫn giữ cập nhật trạng thái và tự dọn đã cấu hình.
- Thêm **Chụp sau (giây)** từ 0–120, tính từ lúc sự kiện bắt đầu.
- HAOS AMD64 đã qua Ingress, nâng cấp, backup riêng App, restore sạch, REC SD/EVENT HD, ổ Media riêng và rollback. [Nghiệm thu HAOS](https://github.com/binhtph/mini-nvr/actions/runs/49211640225/job/151400163656) · [Release v3.3.0](https://github.com/binhtph/mini-nvr/releases/tag/v3.3.0)

# 3.2.3

- Lịch sử sao lưu hiển thị tổng theo đích và trạng thái. Mỗi trang tải 50 tác vụ.
- Bộ lọc Live lưu lựa chọn tự giữ HD theo trình duyệt. HD tiếp tục phát qua hết POST khi đang xem và lượt giữ được nhả khi ẩn tab hoặc dừng Live.
- HAOS AMD64 đạt Ingress, REC SD/EVENT HD, nâng cấp, backup riêng App, restore sạch và rollback qua Supervisor. [Nghiệm thu HAOS](https://github.com/binhtph/mini-nvr/actions/runs/49125673075/job/151123313484) · [Release v3.2.3](https://github.com/binhtph/mini-nvr/releases/tag/v3.2.3)

# 3.2.2

- Hệ thống → Tổng quan dịch thông báo thiếu cảm biến nhiệt độ sang tiếng Anh.
- Sửa lỗi ngắt kết nối khi tải bản sao ngay sau HTTP Range.
- HAOS AMD64 đạt Ingress, nâng cấp từ 3.1.5, backup riêng App, restore sạch và rollback qua Supervisor. [Nghiệm thu HAOS](https://github.com/binhtph/mini-nvr/actions/runs/48943053464/job/150542427804) · [Release v3.2.2](https://github.com/binhtph/mini-nvr/releases/tag/v3.2.2)

# 3.2.1

- Chụp JPEG từ keyframe giải mã được sau khi bỏ qua giây đầu của phiên RTSP. Giữ ảnh hồng ngoại đơn sắc có chi tiết.
- H8C thật trên HAOS 18.4 đạt ảnh mới MANUAL và Software Motion, Live SD qua HLS và ghi SD trong sự kiện. [Bằng chứng](https://github.com/binhtph/mini-nvr/pull/50)
- HAOS AMD64 đạt Ingress, nâng cấp từ 3.1.5, backup riêng App, restore sạch và rollback qua Supervisor. [Nghiệm thu HAOS](https://github.com/binhtph/mini-nvr/actions/runs/48828444338/job/150148936484) · [Release v3.2.1](https://github.com/binhtph/mini-nvr/releases/tag/v3.2.1)

# 3.2.0

- Nâng MediaMTX lên v1.22.1 trên AMD64 và ARM64.
- Kiểm tra Live WebRTC/HLS, REC SD/EVENT HD, Playback và Storage Guard trên lab. JPEG ảnh sự kiện từ luồng mô phỏng giải mã được. Camera H8C thật chưa được xác minh trên v3.2.0.
- HAOS AMD64 đạt Ingress, nâng cấp, backup riêng App, restore sạch đúng digest, REC SD/EVENT HD và rollback qua Supervisor. [Nghiệm thu HAOS](https://github.com/binhtph/mini-nvr/actions/runs/48809628442/job/150082624510) · [Bản phát hành v3.2.0](https://github.com/binhtph/mini-nvr/releases/tag/v3.2.0)

# 3.1.5

- Tự dọn bản sao kiểm tra lại camera, loại clip, tuổi, quota, chế độ xóa và bảo vệ ở thời điểm thực hiện.
- Phát hoặc tải clip đã xác minh trong khi cùng đích đang tải lên clip khác. Chỉ khóa clip đang được dọn.
- Thống nhất màu xanh dương cho tiến độ tải lên và màu đỏ cho lỗi HTTP trong Xem lại.
- HAOS AMD64 đạt Ingress, nâng cấp, backup riêng App, restore sạch đúng digest, REC SD/EVENT HD và rollback qua Supervisor. [Nghiệm thu HAOS](https://github.com/binhtph/mini-nvr/actions/runs/48792653996/job/150021485545) · [Bản phát hành v3.1.5](https://github.com/binhtph/mini-nvr/releases/tag/v3.1.5)

# 3.1.4

- Gộp trạng thái Mini NVR, MediaMTX và vòng đếm ngược 16 px vào một hàng. Bấm tên dịch vụ để mở khu vực khởi động lại tương ứng.
- Thanh tài nguyên trên mobile và khi thu gọn chỉ hiện CPU, RAM, nhiệt độ và lưu trữ.
- Hoàn thiện các nhãn EN trong bộ lọc Live, Tích hợp, Lưu trữ, Hệ thống và Diagnostics.
- HAOS AMD64 đạt nâng cấp, Ingress, backup riêng App, restore sạch đúng digest, ghi/phát và rollback qua Supervisor. [Nghiệm thu HAOS](https://github.com/binhtph/mini-nvr/actions/runs/48737741140/job/149832398916) · [Bản phát hành v3.1.4](https://github.com/binhtph/mini-nvr/releases/tag/v3.1.4)

# 3.1.3

- Trực tiếp nhớ SD/HD. Thanh bên mở hiển thị trạng thái từng dịch vụ và nút đếm ngược làm mới.
- Thêm tùy chọn thời gian khóa phiên Admin và hoàn thiện một số nhãn tiếng Anh.
- Kiểm tra Drive trả ngay thành công hoặc thất bại. Lịch sử upload theo vòng đời bản sao, các lỗi còn hiệu lực vẫn tự thử lại.
- HAOS AMD64 đạt Ingress, nâng cấp, backup riêng App, restore sạch đúng digest, ghi/phát và rollback qua Supervisor. [Nghiệm thu HAOS](https://github.com/binhtph/mini-nvr/actions/runs/48725708436/job/149793121563) · [Bản phát hành v3.1.3](https://github.com/binhtph/mini-nvr/releases/tag/v3.1.3)

# 3.1.2

- **Điều hướng:** từ thanh tài nguyên mở thẳng Camera, Tổng quan hoặc Ổ ghi.
- **Trực tiếp:** công tắc riêng cho Phóng to, Kết nối lại và Nhật ký.
- **Mật khẩu:** Admin vẫn phải nhập mật khẩu. Ingress dùng tài khoản HA. Có một ô đổi mật khẩu Viewer khi bật truy cập trực tiếp.
- **Sao lưu cấu hình:** tùy chọn xuất và nhập bản không mã hóa. Các bản mã hóa cũ vẫn dùng mật khẩu đã đặt.
- HAOS AMD64 đạt Ingress, nâng cấp, backup riêng App, restore sạch đúng digest, ghi/phát và rollback qua Supervisor. [Nghiệm thu HAOS](https://github.com/binhtph/mini-nvr/actions/runs/48714755438/job/149755420587) · [Bản phát hành v3.1.2](https://github.com/binhtph/mini-nvr/releases/tag/v3.1.2)

# 3.1.1

- **Sao lưu:** cài đặt đích chia thành Kết nối, Camera & loại clip và Chính sách lưu. Thẻ đích ước tính số ngày sao lưu và hiển thị trạng thái tải lên.
- **Trực tiếp:** bộ lọc thông tin ô camera ghi nhớ theo trình duyệt. Phóng to, Kết nối lại và Nhật ký vẫn dùng được khi tắt thông tin.
- **Nguồn sự kiện:** trạng thái nằm bên phải. Nhấp vào nguồn đang bật để mở cấu hình.
- **Hệ thống:** hiển thị phiên bản đang chạy của Mini NVR Backend và MediaMTX.
- HAOS AMD64 đạt Ingress, nâng cấp, backup riêng App, restore sạch đúng digest, ghi/phát và rollback qua Supervisor. [Nghiệm thu HAOS](https://github.com/binhtph/mini-nvr/actions/runs/48699147778/job/149702737726) · [Bản phát hành v3.1.1](https://github.com/binhtph/mini-nvr/releases/tag/v3.1.1)

# 3.1.0

- **Sao lưu:** thẻ đích Soft Flat hiển thị tiến trình và quota. **⋯ → Cài đặt** mở hộp thoại giữa màn hình. Lịch sử tác vụ lọc theo đích và có hiển thị thu gọn trên mobile.
- **Xem lại:** nút Làm mới nằm cạnh nguồn phát lại. Danh sách trống có thông báo. Hai nút Làm mới và Xóa bản ghi của kho ghi nằm trong tab Ổ ghi.
- **Nguồn sự kiện:** menu thao tác nằm ở từng nguồn. Có thể khôi phục nguồn đã tắt. Software Motion hỗ trợ hai worker đồng thời.
- HAOS AMD64 đạt nâng cấp từ 3.0.5.2, Ingress, backup riêng App, restore sạch đúng digest, ghi/phát từ Media và rollback qua Supervisor. [Nghiệm thu HAOS](https://github.com/binhtph/mini-nvr/actions/runs/48582296543/job/149301994141) · [Bản phát hành v3.1.0](https://github.com/binhtph/mini-nvr/releases/tag/v3.1.0)

# 3.0.5.2

- **Nguồn sự kiện:** chọn và kiểm tra nguồn ngay trên thanh điều khiển.
- **Sao lưu:** thêm nút **Hủy** cho đích mới và đổi nút tải lại lịch sử tác vụ thành **Làm mới**.
- **Ổ ghi:** bỏ dòng đường dẫn và trạng thái quota. Cảnh báo Storage Guard vẫn hiện khi kho ghi có lỗi.
- HAOS AMD64 đã kiểm tra nâng cấp từ v3.0.5.1, Ingress, restore sạch và rollback qua Supervisor. [CI HAOS](https://github.com/binhtph/mini-nvr/actions/runs/48550279004/job/149178132762) · [Bản phát hành v3.0.5.2](https://github.com/binhtph/mini-nvr/releases/tag/v3.0.5.2)

# 3.0.5.1

- Chuyển ba nút thêm camera xuống dưới hàng tab Camera. Bên trái hiển thị số camera, số trực tuyến và số đang ghi.
- Viewer thấy và làm mới được trạng thái MQTT Discovery. Cấu hình broker vẫn dùng phiên Admin.
- HAOS AMD64 đã qua nâng cấp từ 3.0.5, Ingress, backup riêng App, restore sạch và rollback qua Supervisor. [CI HAOS](https://github.com/binhtph/mini-nvr/actions/runs/48524293798/job/149086831526) · [Bản phát hành v3.0.5.1](https://github.com/binhtph/mini-nvr/releases/tag/v3.0.5.1)

# 3.0.5

- **Xem lại:** sửa bố cục danh sách sự kiện, hiển thị thumbnail khi có ảnh và thêm hai nút tải bản ghi gốc hoặc MP4 + AAC.
- **Trực tiếp:** lưới 1/4/9/12, nút vuông Dừng và nút tam giác Phát lại. Font và cỡ chữ tùy chỉnh theo nhóm, dùng font offline.
- **MQTT Discovery:** công tắc và icon làm mới ở tiêu đề. Nút **Lưu cấu hình** nằm cạnh ô mật khẩu khi sửa cấu hình.
- HAOS AMD64 đạt nâng cấp, Ingress, backup riêng App, restore sạch và rollback qua Supervisor. [CI HAOS](https://github.com/binhtph/mini-nvr/actions/runs/48506811439/job/149027251225) · [Bản phát hành v3.0.5](https://github.com/binhtph/mini-nvr/releases/tag/v3.0.5)

# 3.0.4

- Camera & Ghi hình bỏ tab `Chi tiết luồng`; đổi cột `SD / HD` → `Codec`, `Chế độ` → `Ghi hình`, bỏ tiền tố `CH` ở `Kênh`, thêm cột `Sự kiện / Nguồn` và `Thao tác`, bỏ `Xem log` khỏi menu `⋯`. Mỗi camera rẽ nhánh nét đứt xuống các luồng con (`SD`, `HD`) kèm chấm trạng thái xanh/đỏ, thông số luồng và 2 nút icon **Reconnect** + **Nhật ký**.
- Lưu trữ & Sao lưu → Ổ ghi (`Ước tính thời gian lưu`) bổ sung cột `Tệp`, `Dung lượng`, `File cập nhật` và rẽ nhánh nét đứt xuống từng luồng con của camera.
- Xem lại (Playback) đổi màu **Sự kiện** sang màu **hồng**, bỏ các nút tải segment bên dưới timeline; bảng **Tệp ghi** thay chữ trạng thái bằng icon (ổ đĩa xanh cục bộ, đồng hồ chờ, Drive/NAS/S3 xanh dương) và thêm cột icon **Tải** trực tiếp từng tệp.
- Sửa lỗi null-check khi camera chỉ cấu hình 1 luồng SD trong Live Nav / Storage.
- HAOS AMD64 đã qua nâng cấp, Ingress, backup riêng App, restore sạch và rollback qua Supervisor (`verify-staged-app / supervisor` PASS). Bản phát hành: https://github.com/binhtph/mini-nvr/releases/tag/v3.0.4

# 3.0.3

- Sửa lặp thông báo bản mới và tự dọn cảnh báo lỗi thời sau nâng cấp; rút gọn pill sidebar thành `↑ vX.Y.Z ×` bền vững theo phiên.
- Sửa ước tính Bitrate / Retention bị kẹt `Đang thu thập` (fallback đa cửa sổ, không để 1 camera offline/rảnh xóa dữ liệu toàn host), đưa cột `File gần nhất` sang bảng **Ước tính thời gian lưu**.
- Trực tiếp thêm nút **Toàn màn hình** thuần video và xếp 3 nút từng khung thành cột dọc bên phải; Xem lại bỏ tab Thư viện sự kiện, chuyển nút tải màu xuống dưới Timeline, tối ưu bảng Tệp ghi click trực tiếp.
- Nâng phiên Admin lên **60 phút** + icon mắt; bỏ tab Chế độ ghi & Tự dọn, đưa chỉnh chế độ/mắt xem RTSP/Test SD-HD/Giữ kết nối HD vào **Sửa camera**, chuyển **Chi tiết luồng** sang Camera & Ghi hình; bỏ Thông báo/Lịch sử thông báo ở Tích hợp, đưa `Đã lưu mật khẩu` vào placeholder MQTT và tự đổi cổng `1883 <-> 8883` khi gạt TLS.
- HAOS AMD64 đã qua nâng cấp từ 3.0.2, Ingress, backup riêng App, restore sạch và rollback qua Supervisor (`verify-staged-app / supervisor` PASS). Bản phát hành: https://github.com/binhtph/mini-nvr/releases/tag/v3.0.3

# 3.0.2

- Hoàn thiện giao diện **Soft Flat khớp 100% bản demo**: gộp nút SD/HD trên Live thành 1 nút nhấn, nút dừng kiêm kết nối lại toàn bộ camera trên view, bỏ chữ thừa dưới footer; gộp thẳng lịch bản ghi vào 1 ô chọn ngày ở Xem lại; bảng Camera thêm cột Chi tiết và menu 3 chấm (`⋯`) có mục Xem log; Chuông thông báo cạnh icon Admin; đồng hồ nhỏ & nút báo bản mới mở GitHub Release ở đáy sidebar.
- Lưu trữ & Sao lưu hiển thị `x / y GiB · ước tính z ngày`, 5 ô thống kê trong Ổ ghi, thanh tiến trình upload trực tiếp trên từng đích sao lưu, nút gạt `Log` lọc lịch sử theo từng đích, đưa `+ Thêm đích sao lưu` lên cùng dòng tiêu đề, và tắt đích sao lưu (`archive-disable`) sẽ buộc dừng + xóa sạch tiến trình & log liên quan; bỏ thẻ Dung lượng kho sao lưu trùng lặp trong Hệ thống; Cài đặt chung tự động lưu Tỷ lệ khung hình & Mặc định Live và gộp nút Nhập backup.
- HAOS AMD64 đã qua nâng cấp từ 3.0.1, Ingress, backup riêng App, restore sạch và rollback qua Supervisor (`verify-staged-app / supervisor` PASS). Bản phát hành: https://github.com/binhtph/mini-nvr/releases/tag/v3.0.2

# 3.0.1

- Hợp nhất Web UI theo đúng bố cục **6 màn hình · sub-tab gạch chân** của bản demo Soft Flat mà vẫn giữ nguyên **100% tính năng** (**GIÁM SÁT:** Live View, Xem lại; **QUẢN LÝ:** Camera & Ghi hình, Lưu trữ & Sao lưu, Tích hợp, Hệ thống).
- Chuyển card/bảng sang mặt phẳng Soft Flat không viền, gom **TÀI NGUYÊN / RESOURCES** vào chân sidebar desktop và dùng **thanh 6 tab cố định dưới đáy** trên điện thoại.
- HAOS AMD64 đã qua nâng cấp từ 3.0.0, Ingress, backup riêng App, restore sạch và rollback qua Supervisor. Bản phát hành: https://github.com/binhtph/mini-nvr/releases/tag/v3.0.1
# 3.0.0

- Thiết kế lại toàn bộ Web UI theo phong cách **Soft Flat** (bề mặt phẳng gọn, bo góc nhẹ, không đổ bóng/gradient nặng), chia sidebar thành **GIÁM SÁT / MONITORING** và **QUẢN LÝ / MANAGEMENT**, giữ nguyên 100% tính năng, 6 tab và 6 nhóm cấu hình.
- Bổ sung bộ chọn **3 màu nhấn** (**Đơn sắc / Xanh / Hổ phách**) cùng chế độ **Sáng / Tối / Hệ thống**, bảng **TÀI NGUYÊN / RESOURCES** Xanh/Vàng/Đỏ theo ngưỡng và phản hồi nhấn nút trực quan.
- HAOS AMD64 đã qua nâng cấp từ 2.9.12, Ingress, backup riêng App, restore sạch và rollback qua Supervisor. Bản phát hành: https://github.com/binhtph/mini-nvr/releases/tag/v3.0.0
# 2.9.12

- Tự phát hiện bản phát hành ổn định mới trên GitHub (kèm trạng thái catalog HAOS), không tự cài hoặc restart.
- Google Drive giữ tên file clip gốc theo camNN/YYYY/MM/DD/<tên-file-local>, giữ nguyên clip cũ và dọn an toàn thư mục rỗng từ lá lên cha khi bật tự dọn bản sao.
- Sửa lỗi 504 / OperationalError của lịch sử tác vụ (SQLite WAL, chỉ mục, giao dịch ngắn, phân trang, tách rõ mã lỗi và chống gọi trùng ở UI).
- Ngăn đưa job của đích đã gỡ về hàng đợi và thêm thao tác Admin **Dọn tác vụ mất đích** (xem trước → xác nhận).
- HAOS AMD64 đã qua nâng cấp từ 2.9.11, Ingress, backup riêng App, restore sạch và rollback qua Supervisor. Bản phát hành: https://github.com/binhtph/mini-nvr/releases/tag/v2.9.12

# 2.9.11
- Lịch sử sao lưu hiển thị tên clip, tiến độ và SHA-256 sau xác minh.
- Bản phát hành: https://github.com/binhtph/mini-nvr/releases/tag/v2.9.11

# 2.9.10.2

- Hướng dẫn chọn URI chuyển hướng Google Drive khi truy cập qua IP hoặc tên máy LAN. Nhập JSON để chọn URI đã đăng ký. Với HTTPS Ingress, App tiếp tục gợi ý callback `/local/mini-nvr-drive-oauth.html`.
- [Hướng dẫn Google Drive tiếng Việt](https://github.com/binhtph/mini-nvr/blob/v2.9.10.2/docs/ARCHIVE-STORAGE.vi.md) · [English guide](https://github.com/binhtph/mini-nvr/blob/v2.9.10.2/docs/ARCHIVE-STORAGE.en.md)
- HAOS AMD64 đã kiểm tra Ingress, nâng cấp, restore sạch và rollback qua Supervisor. [Biên bản](https://github.com/binhtph/mini-nvr/releases/download/v2.9.10.2/ACCEPTANCE-v2.9.10.2.md)

# 2.9.10.1

- Thêm **Giữ kết nối luồng HD** cho từng camera dùng **SD + Event HD**. Khi bật, HD vẫn kết nối sau POST, recorder HD dừng và SD tiếp tục ghi. Mặc định tắt vì giữ HD kết nối sẽ dùng thêm băng thông cả khi không có người xem.
- [Hướng dẫn Tiếng Việt](https://github.com/binhtph/mini-nvr/blob/v2.9.10.1/docs/USER-GUIDE.vi.md) · [English guide](https://github.com/binhtph/mini-nvr/blob/v2.9.10.1/docs/USER-GUIDE.en.md)
- HAOS AMD64 đã kiểm tra Ingress, nâng cấp, restore sạch và rollback qua Supervisor. [Biên bản](https://github.com/binhtph/mini-nvr/releases/download/v2.9.10.1/ACCEPTANCE-v2.9.10.1.md)

# 2.9.10

- Google Drive qua HA Ingress dùng callback cùng nguồn. Có nút tải tệp callback và hướng dẫn ngay trong mục Google Drive.
- Giao diện đích sao lưu và nút hiện/ẩn mật khẩu Admin đồng bộ với Standalone và Docker Compose. Gói cấu hình mã hóa chuyển MQTT và đích sao lưu sang host khác. Mật khẩu Admin và Viewer theo host đích.
- HAOS AMD64 đạt Ingress, tải tệp callback, nâng cấp, backup riêng App, restore sạch, REC SD/EVENT HD và rollback. [Biên bản](https://github.com/binhtph/mini-nvr/releases/download/v2.9.10/ACCEPTANCE-v2.9.10.md)

# 2.9.9

- Sao lưu nhiều đích NAS, SMB 3, S3-compatible và Google Drive. Phát lại bản sao đã xác minh bằng MP4 Range. Đích bắt buộc giữ clip cục bộ đến khi các bản sao cần thiết đã được xác minh.
- Google Drive nhập OAuth JSON, tái sử dụng thư mục đã liên kết và xếp clip mới vào thư mục theo luồng. Giao diện có một nút bật/tạm dừng sao lưu và lịch sử theo tên đích. [Hướng dẫn VI](https://github.com/binhtph/mini-nvr/blob/v2.9.9/docs/ARCHIVE-STORAGE.vi.md) · [English](https://github.com/binhtph/mini-nvr/blob/v2.9.9/docs/ARCHIVE-STORAGE.en.md)
- Image AMD64 và ARM64 pull công khai. HAOS AMD64 đã kiểm nghiệm nâng từ 2.9.8, Ingress, backup chỉ App, restore lạnh, REC SD, EVENT HD và rollback. [Biên bản](https://github.com/binhtph/mini-nvr/releases/download/v2.9.9/ACCEPTANCE-v2.9.9.md) · [Changelog](https://github.com/binhtph/mini-nvr/blob/v2.9.9/CHANGELOG.md)

# 2.9.8

- Cập nhật image Mini NVR App AMD64 và ARM64. Đã kiểm tra nâng cấp từ 2.9.7, Ingress, backup/restore sạch và rollback qua Supervisor trên HAOS AMD64. [Biên bản nghiệm thu](https://github.com/binhtph/mini-nvr/releases/download/v2.9.8/ACCEPTANCE-v2.9.8.md)
- Bản phát hành dùng chung có bản vá dò LAN ONVIF và tự cài Paho sau xác nhận FRESH cho Standalone. [Changelog đầy đủ](https://github.com/binhtph/mini-nvr/blob/v2.9.8/CHANGELOG.md)

# 2.9.7

- Live có lại tiêu đề và nút điều khiển gọn hơn. Enter xác nhận form Admin. Nút Smart Audio đổi sang xanh khi AAC relay chạy.
- Home Assistant App có thể kiểm tra và đóng tác vụ bảo trì chưa xác định, rồi khởi động MediaMTX đã dừng nếu kho ghi an toàn. Đã thử nâng cấp, restore VM sạch và rollback về v2.9.6 trên HAOS AMD64. [Biên bản nghiệm thu](https://github.com/binhtph/mini-nvr/releases/download/v2.9.7/ACCEPTANCE-v2.9.7.md) · [Changelog đầy đủ](https://github.com/binhtph/mini-nvr/blob/v2.9.7/CHANGELOG.md)

# 2.9.6

- Live ưu tiên video trên điện thoại. Playback đặt camera và ngày cạnh player. Sáu nhóm cấu hình giữ bản nháp khi chuyển nhóm.
- MQTT Discovery đọc lại broker, username, TLS và trạng thái có mật khẩu sau khi tải lại hoặc restart. NAS và S3 có form riêng. Notification Center nằm ở Nâng cao.
- Supervisor trên HAOS AMD64 đã xác minh restore sang VM sạch, ghi SD và phát clip EVENT HD mới, rollback về v2.9.5. [Biên bản](https://github.com/binhtph/mini-nvr/releases/download/v2.9.6/ACCEPTANCE-v2.9.6.md) · [Hướng dẫn](https://github.com/binhtph/mini-nvr/blob/v2.9.6/docs/FEATURES.vi.md)

# 2.9.5

- MQTT Discovery gom entity của hệ thống và các camera vào cùng device Mini NVR. Installation ID, `unique_id` và topic MQTT được giữ nguyên.
- Giữ Discovery bật khi nâng cấp. Rà automation và template chỉ tham chiếu device camera cũ, rồi chọn device Mini NVR hoặc entity tương ứng. [Hướng dẫn nâng cấp MQTT](https://github.com/binhtph/mini-nvr/blob/v2.9.5/docs/INTEGRATIONS.md#nâng-cấp-lên-v295--upgrade-to-v295) · [Changelog đầy đủ](https://github.com/binhtph/mini-nvr/blob/v2.9.5/CHANGELOG.md)

# 2.9.4

- Trong **Cấu hình → Home Assistant MQTT Discovery**, dùng cổng 1883 với **Dùng TLS** tắt, hoặc cổng 8883 với **Dùng TLS** bật, tùy listener của broker. Cổng tùy chỉnh vẫn dùng được. Cấu hình đã lưu tiếp tục dùng TLS và xác minh chứng chỉ.
- Khi đổi listener đang dùng, tắt Discovery và đợi trạng thái `disabled` trước khi đổi. [Hướng dẫn MQTT](https://github.com/binhtph/mini-nvr/blob/v2.9.4/docs/INTEGRATIONS.md) · [Bản phát hành](https://github.com/binhtph/mini-nvr/releases/tag/v2.9.4)

# 2.9.3

- App hỗ trợ ổ Media riêng. Đặt `recording_storage: camera` để ghi vào `/media/camera/mini-nvr`. Để trống tùy chọn để tiếp tục dùng kho hiện có. Storage Guard chặn ghi và xóa khi mất mount hoặc ổ chỉ đọc.
- Quản trị viên HA có thể bật **Show in sidebar** để người dùng thường xem live và phát lại qua Ingress. Các tác vụ quản trị vẫn yêu cầu đăng nhập Mini NVR Admin. [Hướng dẫn Home Assistant](https://github.com/binhtph/mini-nvr/blob/v2.9.3/docs/HOME-ASSISTANT.md) · [Bản phát hành](https://github.com/binhtph/mini-nvr/releases/tag/v2.9.3)

# 2.9.2.2

- WebRTC tự bật qua Ingress và UDP 8189. App tự dò IPv4 của host qua Supervisor và hỗ trợ tùy chọn `webrtc_hosts` cho LAN/VPN.
- Smart Audio thử lại khi nguồn RTSP chưa sẵn sàng. AUD hiện ba trạng thái và tooltip hiển thị codec nguồn.

# 2.9.2

- Thêm MQTT Discovery, Smart Live, Camera Wizard, Event Gallery, thông báo và sao lưu video NAS/S3. Quản trị viên bật từng tính năng theo nhu cầu.
- Đã kiểm tra upgrade từ 2.9.1, Ingress, restore lạnh, ghi SD/EVENT HD, gallery, Media chỉ đọc và rollback trên HAOS AMD64. [Biên bản](https://github.com/binhtph/mini-nvr/blob/main/TEST-RESULTS.md)

# 2.9.1

- Cập nhật image AMD64 và ARM64 cho Mini NVR App.
- Đã thử cập nhật, Ingress và restore sạch trên HAOS AMD64. Quản lý snapshot mới áp dụng cho bản Standalone.

# 2.9.0

- Mini NVR App dùng image `ghcr.io/binhtph/mini-nvr-ha:2.9.0` cho AMD64 và ARM64. Catalog tiếp tục ở mức `experimental`.
- HAOS AMD64 đã qua cài, Ingress, nâng cấp, rollback, backup riêng App và restore sạch. Sau restore, REC SD và clip EVENT HD tổng hợp đều phát được. Diagnostics 1.2 báo lỗi khi kho ghi chỉ đọc. [Kết quả kiểm thử](https://github.com/binhtph/mini-nvr/blob/main/TEST-RESULTS.md)
- Có hướng dẫn cài, mở bản ghi đầu tiên, sao lưu và rollback cho người dùng mới. [Tiếng Việt](https://github.com/binhtph/mini-nvr/blob/v2.9.0/docs/USER-GUIDE.vi.md) · [English](https://github.com/binhtph/mini-nvr/blob/v2.9.0/docs/USER-GUIDE.en.md)

# 2.9.0-beta.3

- Thêm bản App thử nghiệm dùng image GHCR cho AMD64 và ARM64. Web UI có nút VI / EN và giữ ngôn ngữ qua reload.
- Bản cài mới lưu video tại /media/mini-nvr và dữ liệu cấu hình cần khôi phục tại /data. Bản App đã chọn thư mục recordings con tiếp tục dùng kho cũ.
- HAOS install, Ingress, live/playback, Supervisor backup/restore sạch và media chỉ đọc đều **NOT RUN** cho beta.3.

# 2.9.0-beta.1

Candidate đầu tiên dùng chung Web UI và engine Mini NVR. Chờ build đa kiến trúc, xác minh Ingress, backup và nghiệm thu HAOS.
