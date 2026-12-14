# Tài liệu Bàn giao Dự án **WatchBridge** (cho Google AI Studio)

Tài liệu này tổng hợp đầy đủ kiến trúc, giao thức Bluetooth BLE/ANCS, danh sách toàn bộ file mã nguồn, lệnh build và các giới hạn hệ điều hành để Google AI Studio tiếp tục phát triển dự án **WatchBridge** (kết nối **đồng hồ Android 8.1.0 đã root** với **iPhone chạy iOS** theo phong cách **watchOS**).

---

## 1. Mục tiêu & Thiết bị mục tiêu
* **iPhone:** iOS (build với Xcode 16.4 / SDK `iphoneos18.5`, `IPHONEOS_DEPLOYMENT_TARGET = 16.0`, Bundle ID `com.dung.watchbridge`).
* **Đồng hồ:** Đồng hồ chạy Android độc lập **Android 8.1.0 (API 27)**, **đã root (`su`)**, gói `com.dung.watchbridge`.
* **Thư mục gốc dự án:** `/Users/dung/.gemini/antigravity/scratch/WatchBridge`
* **File đóng gói sẵn:**
  * `WatchBridge.apk` (đã ký debug, xác thực bằng `apksigner verify`)
  * `WatchBridge.ipa` (unsigned IPA build bằng `xcodebuild`)
  * `WatchBridge-Android-Source.zip` & `WatchBridge-iOS-Source.zip`

---

## 2. Cấu trúc thư mục & Vai trò từng file

### A. App Đồng hồ Android 8.1.0 (`android-watch/`)
Không dùng thư viện ngoài (thuần Android SDK + Java 8, có sẵn `QrEncoder.java` tự cài đặt), biên dịch độc lập không cần tải thêm dependency.

* `app/src/main/AndroidManifest.xml` — Khai báo quyền `BLUETOOTH`, `BLUETOOTH_ADMIN`, `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `ACCESS_WIFI_STATE`, `CHANGE_WIFI_STATE`, `VIBRATE`, `WAKE_LOCK`, `RECEIVE_BOOT_COMPLETED`, `CALL_PHONE`, `MODIFY_AUDIO_SETTINGS`, `RECORD_AUDIO`, `SEND_SMS`. `WatchFaceActivity` đăng ký cả `LAUNCHER` lẫn `HOME` để có thể đặt làm Launcher chính.
* `app/src/main/java/com/dung/watchbridge/AncsBleService.java` — Foreground Service chạy nền trung tâm:
  * **Dual-role BLE:** Vừa phát BLE Peripheral (`0xFFF0`) + mở `BluetoothGattServer`, vừa chạy `BluetoothLeScanner` quét tìm iPhone (`0xFFF1`) phòng trường hợp chip đồng hồ không hỗ trợ BLE Advertising.
  * **ANCS GATT Client:** Tự động tạo Bonding (`createBond()`), xử lý lỗi xác thực GATT (`status == 5 / 15`), lắng nghe `ACTION_BOND_STATE_CHANGED` để đăng ký CCCD cho `Data Source` và `Notification Source`, dùng hàng đợi tuần tự lấy `AppIdentifier`, `Title`, `Message`.
  * **Wake-on-Notification:** Khi nhận thông báo (trừ khi bật Chế độ Rạp hát), dùng `PowerManager.WakeLock` (`FULL_WAKE_LOCK | ACQUIRE_CAUSES_WAKEUP`) bật sáng màn hình và mở `NotificationAlertActivity` (hoặc `IncomingCallActivity` nếu `categoryId == 1`).
  * **Nhận hình nền & lệnh từ iPhone:** Nhận chunk JPEG (`0x01` / `0x02` / `0x03`), `PING`, `SYNC|<timestamp>|<battery>`.
  * **Gửi lệnh về iPhone:** Gửi qua characteristic `NOTIFY_IPHONE_CHAR_UUID` (`PING_IPHONE`, `REPLY|<target>|<text>`).
* `app/src/main/java/com/dung/watchbridge/WatchFaceActivity.java` — Giao diện chính kiểu watchOS hỗ trợ **vuốt 4 hướng**:
  * **Vuốt xuống:** Trung tâm thông báo (chạm thông báo để mở `VoiceReplyActivity`).
  * **Vuốt lên:** Trung tâm điều khiển (bật/tắt Wi-Fi, 4G/Mạng qua `su`, Bluetooth, Tìm iPhone, Rạp hát, Trả lời nói, Gọi điện, Mã QR, Ứng dụng, Root Doze Whitelist + kiểm tra HFP).
  * **Vuốt trái/phải:** Đổi 4 mặt đồng hồ (Ảnh nền iPhone / Modular Activity Rings / Analog Chronograph / Số lớn).
  * **Chạm 1 lần:** Mở `HoneycombActivity`. **Nhấn giữ:** Mở `VoiceReplyActivity`.
* `app/src/main/java/com/dung/watchbridge/HoneycombActivity.java` — Menu tổ ong kiểu watchOS, kéo trượt 2D kèm hiệu ứng phóng to ở tâm màn hình.
* `app/src/main/java/com/dung/watchbridge/PairingActivity.java` — Hiển thị vòng hạt động + mã QR (`WATCHBRIDGE:<DeviceName>:1234`), tự đóng khi ANCS kết nối xong, có nút "Quét tìm iPhone".
* `app/src/main/java/com/dung/watchbridge/QrEncoder.java` — Bộ tạo QR Code Version 3, ECC Level L, Mask 0 viết thuần Java (đã test giải mã thành công bằng Apple `CIDetector`).
* `app/src/main/java/com/dung/watchbridge/NotificationAlertActivity.java` — Popup bật sáng màn hình khi có thông báo mới (tự đóng sau 8 giây), có nút Trả lời / Đóng.
* `app/src/main/java/com/dung/watchbridge/IncomingCallActivity.java` — Màn hình cuộc gọi đến từ iPhone (`Nghe` / `Từ chối` qua ANCS + HFP), tự đóng khi nhận broadcast `ACTION_CALL_ENDED` (do iPhone đã nghe/gác máy).
* `app/src/main/java/com/dung/watchbridge/DialerActivity.java` — Bàn phím quay số gọi điện qua HFP Client (nếu hỗ trợ) hoặc fallback `Intent.ACTION_DIAL`.
* `app/src/main/java/com/dung/watchbridge/VoiceReplyActivity.java` — Màn hình trả lời bằng giọng nói (`SpeechRecognizer` `vi-VN`) + câu trả lời nhanh, gửi nội dung qua BLE sang iPhone.
* `app/src/main/java/com/dung/watchbridge/HfpClientBridge.java` — Reflection kết nối profile ẩn `BluetoothProfile.HEADSET_CLIENT` (ID `16`) để kiểm tra và điều khiển `acceptCall`, `rejectCall`, `dial`, `connectAudio` nếu ROM Android 8.1 hỗ trợ.
* `app/src/main/java/com/dung/watchbridge/NotificationStore.java` — Lưu trạng thái kết nối, danh sách thông báo, % pin iPhone, Chế độ Rạp hát, lưu/đọc file `watch_wallpaper.jpg`.
* `app/src/main/java/com/dung/watchbridge/BootReceiver.java` — Tự khởi động `AncsBleService` sau khi bật đồng hồ.

### B. App Companion iOS (`ios-companion/`)
* `WatchBridge.xcodeproj/project.pbxproj` — Xcode project (`com.dung.watchbridge`, Deployment Target iOS 16.0).
* `WatchBridge/WatchBridgeApp.swift` — Entry point SwiftUI (`@StateObject WatchBLEManager`).
* `WatchBridge/ContentView.swift` — Giao diện chính: trạng thái kết nối, thẻ trả lời mới từ đồng hồ (mở `sms:&body=...`), chọn ảnh làm hình nền đồng hồ + thanh tiến trình gửi qua BLE, quét QR / tìm Bluetooth, Ping đồng hồ, đồng bộ % pin, gửi thông báo Test (local notification sau 3s).
* `WatchBridge/WatchBLEManager.swift` — Quản lý Dual-Role BLE (`CBCentralManager` + `CBPeripheralManager`):
  * Quét `[0xFFF0, watchServiceUUID]`, sau 3.5s tự mở rộng quét tất cả BLE gần đây, tự dừng sau 18s.
  * Đồng thời phát quảng bá `0xFFF1` để đồng hồ tự tìm thấy iPhone.
  * Nén ảnh đã chọn thành JPEG `300x300` (quality `0.52`), chia chunk vừa MTU và gửi tuần tự qua `didWriteValueFor`.
  * Lắng nghe `notifyCharUUID` nhận `PING_IPHONE` (phát âm thanh/rung) và `REPLY|<target>|<text>` (copy vào `UIPasteboard`, bắn local notification).
* `WatchBridge/QRScannerView.swift` — Camera `AVFoundation` quét QR ghép nối.
* `WatchBridge/PhotoPickerView.swift` — `PHPickerViewController` chọn ảnh từ Thư viện ảnh iPhone.
* `WatchBridge/Info.plist` — Quyền `NSCameraUsageDescription`, `NSBluetoothAlwaysUsageDescription`, và `UIBackgroundModes` (`bluetooth-central`, `bluetooth-peripheral`).

---

## 3. Giao thức BLE & Chuỗi dữ liệu đang dùng

| Thành phần | UUID / Giá trị | Ghi chú |
|---|---|---|
| Watch BLE Adv (16-bit) | `0000FFF0-0000-1000-8000-00805F9B34FB` | Packet 7 byte, tránh lỗi `DATA_TOO_LARGE` |
| iPhone BLE Adv (16-bit) | `0000FFF1-0000-1000-8000-00805F9B34FB` | iPhone phát khi mở app/đang quét |
| WatchBridge Service | `A1B2C3D4-E5F6-4789-ABCD-0123456789AB` | GATT Server trên đồng hồ |
| Sync Char (Write) | `A1B2C3D4-E5F6-4789-ABCD-0123456789AC` | iPhone → Đồng hồ |
| Notify Char (Notify/Read) | `A1B2C3D4-E5F6-4789-ABCD-0123456789AD` | Đồng hồ → iPhone |
| Apple ANCS Service | `7905F431-B5CE-4E99-A40F-4B1E122D00D0` | GATT Server hệ thống của iOS |
| ANCS Notification Source | `9FBF120D-6301-42D9-8C58-25E699A21DBD` | Nhận sự kiện Added/Modified/Removed |
| ANCS Control Point | `69D1D8F3-45E1-49A8-9821-9BBDFDAAD9D9` | Lấy Title/Message & PerformAction |
| ANCS Data Source | `22EAC6E9-24D6-4BB5-BE44-B36ACE7C7BFB` | Nhận payload UTF-8 thuộc tính |

### Định dạng gói dữ liệu giữa 2 máy
* **QR Payload trên đồng hồ:** `WATCHBRIDGE:<DeviceName>:1234`
* **iPhone → Đồng hồ (Text UTF-8 trên `SYNC_CHAR_UUID`):**
  * `PING` — Rung & bật sáng màn hình đồng hồ
  * `SYNC|<unixTimestamp>|<iphoneBatteryPercent>` — Đồng bộ % pin iPhone
* **iPhone → Đồng hồ (Binary chuyển ảnh nền trên `SYNC_CHAR_UUID`):**
  * Byte đầu `0x01` + 4 byte LE tổng dung lượng JPEG (bắt đầu)
  * Byte đầu `0x02` + chunk JPEG bytes (dữ liệu từng phần, chờ `didWriteValueFor`)
  * Byte đầu `0x03` (kết thúc → lưu `watch_wallpaper.jpg` và cập nhật mặt đồng hồ)
* **Đồng hồ → iPhone (Text UTF-8 trên `NOTIFY_IPHONE_CHAR_UUID`):**
  * `PING_IPHONE` — Phát chuông + rung iPhone
  * `REPLY|<target>|<spokenText>` — Copy nội dung vào Clipboard iPhone & hiện thẻ mở SMS điền sẵn

---

## 4. Các giới hạn hệ điều hành đã xác minh (Lưu ý cho AI Studio)
1. **Không thể ghép đôi qua app Apple Watch chính chủ của Apple:** App Watch dùng giao thức đóng NanoRegistry + kiểm tra phần cứng Apple Watch. Mọi ghép nối & cài hình nền phải đi qua app companion `WatchBridge`.
2. **Trả lời tin nhắn / Hey Siri:** iOS không cho app bên thứ 3 kích hoạt Siri hay tự gửi SMS/iMessage/Zalo ngầm ở chế độ nền. Giải pháp hiện tại là đồng hồ gửi text qua BLE sang iPhone để copy & mở sẵn `sms:&body=...` (hoặc có thể mở rộng tích hợp Apple Shortcuts URL scheme nếu muốn).
3. **Nghe/gọi trực tiếp qua loa-mic đồng hồ:** iOS chỉ đẩy âm thanh cuộc gọi di động qua **Bluetooth Classic HFP** (đồng hồ làm **HFP Client**, profile `16`). Tính năng này hoạt động được hay không phụ thuộc hoàn toàn vào driver Bluetooth & Audio HAL trong ROM Android 8.1 của chiếc đồng hồ. Nếu ROM đã cắt `HeadsetClient`, đồng hồ vẫn nhận/từ chối cuộc gọi qua ANCS nhưng không lấy được luồng âm thanh đàm thoại từ iPhone.
4. **Khi tắt cả Bluetooth lẫn Wi-Fi trên iPhone:** Không có cách nào đồng bộ thông báo iOS qua ANCS; chỉ có các app đa thiết bị cài trực tiếp trên đồng hồ dùng SIM 4G riêng của đồng hồ (hoặc Call Forwarding qua mạng di động) mới nhận được độc lập.

---

## 5. Cách build lại từ dòng lệnh trên máy Mac hiện tại

### Build `WatchBridge.apk` (Android Studio SDK + JBR đã cài sẵn, không cần Gradle)
```bash
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
export PATH="$JAVA_HOME/bin:$PATH"
SDK="/Users/dung/Library/Android/sdk"
BT="$SDK/build-tools/36.0.0"
ANDROID_JAR="$SDK/platforms/android-37.0/android.jar"
PROJ="/Users/dung/.gemini/antigravity/scratch/WatchBridge/android-watch/app/src/main"
BUILD="/Users/dung/.gemini/antigravity/scratch/WatchBridge/android-watch/cli-build"

rm -rf "$BUILD/obj" "$BUILD/dex" "$BUILD/unaligned.apk" "$BUILD/aligned.apk"
mkdir -p "$BUILD/gen" "$BUILD/obj" "$BUILD/dex"

"$BT/aapt2" link -I "$ANDROID_JAR" --manifest "$PROJ/AndroidManifest.xml" \
  --min-sdk-version 27 --target-sdk-version 27 --version-code 1 --version-name 1.0 \
  --java "$BUILD/gen" -o "$BUILD/unaligned.apk"

"$JAVA_HOME/bin/javac" --release 8 -cp "$ANDROID_JAR" -d "$BUILD/obj" \
  $(find "$PROJ/java" "$BUILD/gen" -name "*.java")

"$BT/d8" --min-api 27 --lib "$ANDROID_JAR" --output "$BUILD/dex" $(find "$BUILD/obj" -name "*.class")
(cd "$BUILD/dex" && zip -q "$BUILD/unaligned.apk" classes.dex)
"$BT/zipalign" -f -p 4 "$BUILD/unaligned.apk" "$BUILD/aligned.apk"

"$BT/apksigner" sign --ks "$BUILD/debug.keystore" --ks-pass pass:android \
  --key-pass pass:android --ks-key-alias androiddebugkey \
  --out /Users/dung/.gemini/antigravity/scratch/WatchBridge/WatchBridge.apk \
  "$BUILD/aligned.apk"
```

### Build `WatchBridge.ipa` (Xcode 16.4)
```bash
cd /Users/dung/.gemini/antigravity/scratch/WatchBridge/ios-companion
xcodebuild -project WatchBridge.xcodeproj -scheme WatchBridge -configuration Release \
  -sdk iphoneos -derivedDataPath build CODE_SIGN_IDENTITY="" CODE_SIGNING_REQUIRED=NO CODE_SIGNING_ALLOWED=NO clean build
rm -rf build/ipa/Payload && mkdir -p build/ipa/Payload
cp -R build/Build/Products/Release-iphoneos/WatchBridge.app build/ipa/Payload/
(cd build/ipa && zip -qry /Users/dung/.gemini/antigravity/scratch/WatchBridge/WatchBridge.ipa Payload)
```

---

## 6. Gợi ý các việc có thể nhờ Google AI Studio làm tiếp
1. **Làm đẹp giao diện watchOS hơn nữa:** Thêm mặt đồng hồ giống watchOS (Snoopy/Nike/Siri/Solar), hiệu ứng chuyển cảnh mượt khi vuốt 4 hướng (`ObjectAnimator`), hiển thị icon app đẹp hơn trong `HoneycombActivity`.
2. **Đồng bộ cảm biến sức khỏe từ đồng hồ sang iPhone (Apple HealthKit):** Đọc cảm biến nhịp tim / bước chân (`SensorManager`) trên đồng hồ Android gửi qua `NOTIFY_IPHONE_CHAR_UUID` về iOS app rồi ghi vào **HealthKit**.
3. **Tự động hóa trả lời bằng Apple Shortcuts (Phím tắt):** Mở rộng giao thức `REPLY|...` để gọi URL `shortcuts://run-shortcut?name=WatchReply&input=text` trên iPhone.
4. **Cài đặt đồng bộ thêm dữ liệu:** Đồng bộ thời tiết, điều khiển nhạc từ xa (Play/Pause/Next trên iPhone qua Bluetooth AVRCP / GATT), hoặc kiểm tra sâu `dumpsys bluetooth_manager` để làm module Magisk bật `profile_supported_hfpclient` nếu phần cứng đồng hồ hỗ trợ.
