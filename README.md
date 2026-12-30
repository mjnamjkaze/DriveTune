# DriveTune & TiviNhà

Hai ứng dụng Android miễn phí cho hai nhu cầu riêng: **nghe/xem YouTube không quảng cáo trên Android Auto & điện thoại** (`DriveTune`) và **xem YouTube không quảng cáo + truyền hình trực tiếp trên Android TV / Google TV** (`TiviNhà`).

<p align="center">
  <a href="https://github.com/mjnamjkaze/DriveTune/releases/latest"><b>⬇️ Tải bản 4.0.0 mới nhất (DriveTune &amp; TiviNhà)</b></a>
</p>

- **`DriveTune-4.0.0.apk`** — điện thoại Android 15+ và Android Auto (hiển thị với tên **YouTube**).
- **`TiviNha-4.0.0.apk`** — Android TV / Google TV (Android 8.0+ / API 26+).

---

## Ảnh demo

### DriveTune (chụp trực tiếp trên Android Auto DHU)

| Màn hình ứng dụng Android Auto | Drive Mode phát video toàn màn hình |
| :---: | :---: |
| ![DriveTune trên Android Auto](docs/demo/drivetune_aa_drawer.png) | ![Drive Mode hiện video](docs/demo/drivetune_video_mode.png) |

| VTV1 trực tiếp kèm HUD bán trong suốt | Chạm giữa màn để ẩn HUD |
| :---: | :---: |
| ![VTV1 trên Drive Mode](docs/demo/drivetune_vtv1.png) | ![Ẩn HUD toàn màn hình](docs/demo/drivetune_fullscreen.png) |

| Chế độ chỉ nghe tiếng (tắt video) |
| :---: |
| ![Drive Mode chỉ nghe tiếng](docs/demo/drivetune_audio_only.png) |

> *Ghi chú: ảnh demo chụp trên màn hình Android Auto khi xe đỗ (`Desktop Head Unit`). Ảnh giao diện TiviNhà trên TV sẽ được bổ sung sau.*

---

## DriveTune — Android Auto & điện thoại

- **Giao diện Drive Mode tối giản**: 4 lối tắt trên cùng (**Giọng nói · Ngẫu nhiên · Yêu thích · VTV1**) kèm nút **tắt app** một chạm; hàng điều khiển to dễ chạm, nút **♥ Yêu thích**, **Menu**, **Âm lượng**, và nút bật/tắt **Video**.
- **3 tab trong Menu thư viện**: **Ngẫu nhiên · Yêu thích · VTV1** (đã lược bỏ tab tìm kiếm thủ công để thao tác nhanh gọn hơn khi lái xe).
- **18 chủ đề mở rộng liên tục trong mục Yêu thích**: hơn **1.000 từ khoá** được chọn lọc theo từng chủ đề (Khoa học, Khám phá, Lịch sử, Sách nói, Nhạc Việt, Âu Mỹ, Nhạc Trung, Lofi, Acoustic…), tự nối dài hàng chờ khi nghe gần hết.
- **Live TV — duy nhất VTV1**: mở tab hoặc lối tắt **VTV1** là phát ngay luồng VTV Go chính chủ, hiển thị chương trình đang chiếu / kế tiếp khi có lịch.
- **Hiện video ngay trong Drive Mode** (mặc định bật): phóng player toàn màn hình dưới lớp HUD bán trong suốt; chạm giữa màn hình để ẩn/hiện HUD. Tắt nút video (hoặc tắt trong Cài đặt) để chuyển về chế độ **chỉ nghe tiếng** và tự hạ luồng xuống 144p cho tiết kiệm dữ liệu.
  - *Lưu ý Android Auto*: ứng dụng sử dụng cấu hình chiếu màn hình (`appCategory="game"`), vì vậy trên các bản Android Auto nguyên bản mới (ví dụ Android Auto 17.9) hệ thống sẽ cho xem video khi **xe đỗ** và tự khoá/làm xám icon ứng dụng khi **xe di chuyển** (chỉ còn điều khiển tiếng ở thẻ media). Trên điện thoại hoặc màn hình Android chạy app trực tiếp, bật `Hiện video` vẫn xem bình thường.
- **Hiện tốc độ xe (km/h) cỡ lớn**: công tắc **Cài đặt → LÁI XE → Hiện tốc độ xe (km/h)** (mặc định bật), hiển thị tốc độ GPS cỡ lớn giữa màn hình khi ở chế độ chỉ nghe tiếng và gọn ở góc trên bên phải khi đang xem video.
- **Dùng như YouTube thường**: công tắc trong Cài đặt biến app thành trình xem YouTube gọn trên điện thoại (không quảng cáo, nút **Quay lại / Trang chủ**, tìm bằng giọng nói, nút ♥ lưu bài vào Yêu thích, xem toàn màn hình xoay ngang).
- **Chặn quảng cáo 3 lớp + SponsorBlock + chặn preview**: lọc mạng, cắt khoá quảng cáo từ JSON ở `document-start`, dọn DOM/skip tự động, bỏ qua đoạn tài trợ cộng đồng (`sponsor.ajay.app`), chặn video tự phát xem thử trong danh sách.
- **Phát nền & điều khiển vô lăng**: foreground service + `MediaSession` dùng chung, giữ phát khi tắt màn hình / chuyển app, nhận nút chuyển bài trên vô lăng và Trợ lý Google (`"Hey Google, phát … trên DriveTune"`).
- **Tự cập nhật trong app**: kiểm tra GitHub Releases định kỳ (tối đa 6 giờ/lần) hoặc bấm kiểm tra thủ công trong Cài đặt để tải và cài đè APK trực tiếp.

---

## TiviNhà — Android TV & Google TV

- **Menu dọc thân thiện điều khiển TV**: **YouTube · VTV1 · Truyền hình · Video trong máy · Tìm kiếm · Cài đặt**.
- **YouTube không quảng cáo + an toàn cho trẻ em (`KidSafe`)**: bật Chế độ hạn chế và lọc từ khoá/tiêu đề bạo lực, 18+, kinh dị, game, prank…; mặc định gồm 18 chủ đề (Khoa học vui, Khám phá khoa học, Nguyên lý hoạt động, Máy móc & Cơ khí, Phát minh vĩ đại, Quy trình chế tạo, Vật lý & Điện tử, Công nghệ & Robot, Cờ vua, Cờ tướng…), cho phép thêm/xoá/khôi phục trong **Cài đặt**.
- **VTV1 một chạm & Truyền hình VTV Go**: **VTV1** trên menu mở phát ngay; mục **Truyền hình** gồm **VTV1, VTV2, VTV3, VTV7, VTV8, VTV9**, tự ưu tiên luồng độ phân giải/bitrate cao nhất.
- **Phát video trong máy / USB (Media3)**: hỗ trợ duyệt video đã lập chỉ mục hoặc chọn thư mục qua SAF, phụ đề nhúng và phụ đề rời `SRT/ASS/SSA/VTT`, chọn audio track, chỉnh tốc độ và nhớ vị trí xem dở. *(Khả năng giải mã codec và âm thanh đa kênh phụ thuộc phần cứng/đầu ra của TV.)*
- **Chế độ Chỉ nghe tiếng**: ảnh nền không gian 4K kèm giờ, thứ ngày và thời tiết.
- **Tự cập nhật trên TV**: tự kiểm tra release mới và tải `TiviNha-x.y.z.apk` ngay trong Cài đặt.

---

## Phiên bản 4.0.0

- **DriveTune**:
  - Thêm tuỳ chọn **Hiện tốc độ xe (km/h)** cỡ lớn trong **Cài đặt → LÁI XE** (mặc định bật): số lớn ở giữa màn khi chỉ nghe tiếng, gọn góc trên phải khi xem video.
  - Sửa lỗi tự bật lại menu thư viện che video khi nhạc/video đang phát.
  - Chặn lưu nhầm mục Yêu thích có tiêu đề mặc định `"YouTube"`.
  - Hoàn thiện chế độ **Hiện video** toàn màn hình dưới lớp HUD bán trong suốt, chạm giữa màn để ẩn/hiện HUD, nút bật/tắt video nhanh ngay trên Drive Mode.
  - Gọn lại còn **3 tab (Ngẫu nhiên · Yêu thích · VTV1)**, 18 chủ đề hơn 1.000 từ khoá mở rộng liên tục, truyền hình chỉ giữ duy nhất **VTV1**.
- **TiviNhà**:
  - Đồng bộ bộ icon/banner mới, số phiên bản `4.0.0` (cùng mã `versionCode = 126` để cài đè từ bản cũ).
  - Tự bổ sung các chủ đề khoa học/kỹ thuật mới và giữ nguyên trải nghiệm VTV Go độ phân giải cao nhất.

---

## Cài đặt nhanh

### DriveTune (điện thoại & Android Auto)
1. Tải **`DriveTune-4.0.0.apk`** tại trang [Releases](https://github.com/mjnamjkaze/DriveTune/releases/latest) và cài lên điện thoại (Android 15+).
2. Mở app lần đầu và cấp quyền:
   - **Thông báo** (`POST_NOTIFICATIONS`) — giữ điều khiển phát nền.
   - **Vị trí** (`ACCESS_FINE_LOCATION`) — đo tốc độ xe `km/h` bằng GPS cho đồng hồ tốc độ.
   - **Micro** (`RECORD_AUDIO`) — chỉ hỏi khi bạn bấm nút **Giọng nói**.
3. Bật **Unknown sources** trong Android Auto:
   - Mở app **Android Auto** → kéo xuống bấm liên tục vào **Version (Phiên bản)** ~10 lần để bật Developer mode.
   - Vào **⋮ → Developer settings** → bật **Unknown sources**.
   - Cắm điện thoại vào xe (hoặc kết nối AA không dây), mở danh sách ứng dụng sẽ thấy icon **YouTube**.

### TiviNhà (Android TV / Google TV)
1. Tải **`TiviNha-4.0.0.apk`** tại trang [Releases](https://github.com/mjnamjkaze/DriveTune/releases/latest).
2. Cài lên TV qua Downloader / Send Files to TV / USB hoặc `adb install -r TiviNha-4.0.0.apk`.

---

## Hỏi đáp

**Xe đang chạy có xem được video trên màn Android Auto không?**
Phụ thuộc chính sách của Android Auto trên từng máy/xe. Khi test thực tế trên Android Auto `17.9` (DHU), video phát full màn hình bình thường khi **xe đỗ**, nhưng khi giả lập **xe đang chạy** hệ thống Android Auto sẽ tự thoát về Coolwalk, làm xám icon ứng dụng và chỉ giữ tiếng phát ở thẻ media. App không tự khoá video khi bạn bật `Hiện video`.

**Nút chuyển bài vô lăng đi theo danh sách nào?**
Đi theo hàng chờ hiện tại (chủ đề đang phát, Yêu thích hoặc kết quả giọng nói); sắp hết hàng chờ sẽ tự mở rộng thêm bài cùng chủ đề hoặc bài liên quan.

**Chế độ tiết kiệm dữ liệu dùng thế nào?**
Tắt nút video ở Drive Mode (hoặc tắt **Hiện video** trong Cài đặt) để ẩn bề mặt video và ép luồng xuống 144p (~90 MB/giờ thay vì ~700–1200 MB/giờ ở 720p).

**Cập nhật bản mới ở đâu?**
Mở **Cài đặt** (chạm logo trên thanh tìm kiếm của DriveTune hoặc mục Cài đặt trên TiviNhà) → dòng **Kiểm tra cập nhật** / **Cập nhật lên bản …** để tải và cài đè trực tiếp.

**Kênh VTV1 / VTV2 / VTV3 / VTV7 / VTV8 / VTV9 lấy từ đâu?**
Lấy trực tiếp luồng công khai, miễn phí từ máy chủ **VTV Go** (không yêu cầu đăng nhập hay DRM). Không chứa kênh trả tiền.

---

## Thông tin kỹ thuật & Build

| Ứng dụng | Package | SDK | Phiên bản |
| --- | --- | --- | --- |
| DriveTune | `com.gsvn.aamusic` | minSdk 35 · targetSdk 36 | `4.0.0` (`versionCode 126`) |
| TiviNhà | `com.gsvn.tivinha` | minSdk 26 · targetSdk 36 | `4.0.0` (`versionCode 126`) |

| Thành phần chính | Vai trò |
| --- | --- |
| `app/.../MainActivity.kt` | Host WebView, đồng bộ Drive Mode, Android Auto, tốc độ xe, fullscreen |
| `app/.../ui/DriveMode.kt` | Lớp phủ Drive Mode (video toàn màn hình, HUD bán trong suốt, tốc độ km/h cỡ lớn) |
| `app/.../ui/LibrarySheet.kt` | Bảng 3 tab **Ngẫu nhiên · Yêu thích · VTV1** (18 chủ đề mở rộng) |
| `app/.../car/DrivingState.kt` | Theo dõi kết nối xe và tốc độ GPS (`km/h`) |
| `app/.../web/VideoMode.kt` | Bật/tắt video toàn màn hình & chế độ chỉ nghe tiếng (144p) |
| `app/.../web/AdBlocker.kt` | Chặn quảng cáo 3 lớp (mạng + JSON `document-start` + CSS/JS) |
| `app/.../web/PlaybackGuard.kt` | Chống tự dừng, hồi phục buffering & ép chất lượng thấp khi ẩn hình |
| `shared/.../data/AppUpdate.kt` | Kiểm tra & tải APK tự động cho cả DriveTune và TiviNhà |
| `shared/.../data/tv/VtvGo.kt` | Lấy luồng trực tiếp VTV Go (`VTV1` cho DriveTune, `VTV1/2/3/7/8/9` cho TiviNhà) |
| `tivinha/.../HomeActivity.kt` | Giao diện TV menu dọc, YouTube `KidSafe`, VTV Go, video trong máy/USB |

```bash
# Chạy unit test cả 3 module
./gradlew :shared:testDebugUnitTest :app:testDebugUnitTest :tivinha:testDebugUnitTest

# Build APK debug
./gradlew :app:assembleDebug :tivinha:assembleDebug

# Build APK release (tự xuất DriveTune-4.0.0.apk & TiviNha-4.0.0.apk ở thư mục gốc)
./gradlew assembleRelease
```

> ⚠️ Dự án phục vụ mục đích học tập / cá nhân. Việc bọc YouTube trong WebView và chặn quảng cáo có thể vi phạm điều khoản của YouTube/Google. Luôn chú ý an toàn giao thông khi lái xe và tự chịu trách nhiệm khi sử dụng.
