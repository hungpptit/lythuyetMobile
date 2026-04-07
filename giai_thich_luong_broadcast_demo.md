GIẢI THÍCH LUỒNG HOẠT ĐỘNG VÀ KIẾN THỨC ÁP DỤNG TRONG PROJECT BROADCAST RECEIVER DEMO

1) TỔNG QUAN LUỒNG CHẠY CỦA APP

Khi mở ứng dụng:
- Android khởi chạy `MainActivity`.
- `onCreate()` được gọi trước tiên.
- `setContentView(R.layout.activity_main)` nạp giao diện từ file `activity_main.xml`.
- `initViews()` ánh xạ các `TextView` trên giao diện:
  - `tvNetworkStatus`
  - `tvBatteryStatus`
  - `tvAirplaneStatus`
  - `tvLog`
  - `tvCustomMessage`
- Sau đó `MainActivity` tạo các đối tượng receiver:
  - `NetworkChangeReceiver`
  - `BatteryReceiver`
  - `AirplaneModeReceiver`
  - `CustomReceiver`

Tiếp theo:
- Khi Activity chuyển sang trạng thái hiển thị, `onStart()` được gọi.
- Trong `onStart()`, app đăng ký 4 receiver bằng `registerReceiver()`.
- Khi có broadcast phù hợp, `onReceive()` của từng receiver sẽ được gọi.
- Receiver xử lý dữ liệu rồi gọi callback về `MainActivity` thông qua interface listener.
- `MainActivity` cập nhật giao diện và ghi log vào `tvLog`.

Khi Activity không còn hiển thị:
- `onStop()` được gọi.
- App hủy đăng ký receiver bằng `unregisterReceiver()` để tránh leak bộ nhớ.

2) CÁC RECEIVER HOẠT ĐỘNG RA SAO

2.1. `NetworkChangeReceiver`
- Được đăng ký với `IntentFilter(ConnectivityManager.CONNECTIVITY_ACTION)`.
- Khi mạng thay đổi, `onReceive()` được gọi.
- Receiver lấy trạng thái mạng bằng `ConnectivityManager` và `NetworkInfo`.
- Sau đó xác định:
  - Có kết nối hay không
  - Loại mạng: WiFi, Mobile Data, Khác
- Kết quả được trả về Activity qua `OnNetworkChangeListener`.
- `MainActivity` cập nhật `tvNetworkStatus` và log.

2.2. `BatteryReceiver`
- Được đăng ký với `IntentFilter(Intent.ACTION_BATTERY_CHANGED)`.
- Khi trạng thái pin thay đổi, `onReceive()` chạy.
- Receiver đọc:
  - `BatteryManager.EXTRA_LEVEL`
  - `BatteryManager.EXTRA_SCALE`
  - `BatteryManager.EXTRA_PLUGGED`
- Từ đó tính phần trăm pin và trạng thái sạc/không sạc.
- Kết quả trả về `MainActivity` qua `OnBatteryChangeListener`.
- `MainActivity` cập nhật `tvBatteryStatus` và log.

2.3. `AirplaneModeReceiver`
- Được đăng ký với `IntentFilter(Intent.ACTION_AIRPLANE_MODE_CHANGED)`.
- Khi người dùng bật/tắt chế độ máy bay, `onReceive()` được gọi.
- Receiver đọc extra `state` để biết đang bật hay tắt.
- Kết quả trả về `MainActivity` qua `OnAirplaneModeListener`.
- `MainActivity` cập nhật `tvAirplaneStatus` và log.

2.4. `CustomReceiver`
- Được đăng ký với action tự định nghĩa: `com.example.broadcastreciverdemo.CUSTOM_ACTION`.
- Đây là broadcast tùy biến do chính app tạo ra.
- Khi nhận broadcast, receiver lấy `EXTRA_MESSAGE`.
- Gửi dữ liệu về `MainActivity` qua `OnCustomBroadcastListener`.
- `MainActivity` cập nhật `tvCustomMessage` và log.

3) CÁC NÚT BUTTON CÓ GỌI HÀM NÀO KHÔNG?

Theo đúng code hiện tại:
- Trong `activity_main.xml` KHÔNG có `Button` nào cả.
- Trong `MainActivity.java` có khai báo 3 biến:
  - `btnSendBroadcast`
  - `btnOpenSecondActivity`
  - `btnSendGlobalBroadcast`
- Nhưng các biến này chưa được gán `findViewById()`.
- Cũng chưa có `setOnClickListener()` cho bất kỳ nút nào.

Kết luận:
- Hiện tại không có nút nào hoạt động trong giao diện.
- Không có nút nào đang gọi hàm khi ấn.
- Các biến button trong `MainActivity` mới chỉ là khai báo, chưa được dùng.

Hàm liên quan đến broadcast thủ công có tồn tại:
- `sendCustomBroadcast(String message)`
- Nhưng hàm này chưa được gọi từ bất kỳ nút nào.

Ngoài ra:
- `btnOpenSecondActivity` gợi ý có ý định mở màn hình khác, nhưng trong project hiện tại không thấy `SecondActivity`.
- Vì vậy phần này cũng chưa hoàn chỉnh.

4) NẾU CHỈ XÉT LOGIC HIỆN TẠI THÌ LUỒNG RA SAO?

Luồng thực tế hiện tại là:
- Mở app -> Activity tạo receiver
- Vào màn hình -> receiver được đăng ký
- Hệ thống phát broadcast -> receiver nhận
- Receiver gọi callback -> Activity cập nhật `TextView`
- Rời màn hình -> receiver bị hủy đăng ký

Nói ngắn gọn:
- App đang hoạt động theo kiểu “lắng nghe sự kiện hệ thống” chứ chưa phải kiểu “bấm nút để gửi lệnh”.

5) LÝ THUYẾT CÁC KIẾN THỨC ĐƯỢC ÁP DỤNG TRONG CODE

5.1. BroadcastReceiver
- Là thành phần Android dùng để nhận các thông báo broadcast từ hệ thống hoặc từ chính ứng dụng.
- Có 2 kiểu phổ biến:
  - Static receiver: khai báo trong `AndroidManifest.xml`
  - Dynamic receiver: đăng ký bằng code qua `registerReceiver()`
- Project này dùng dynamic receiver.

5.2. Intent
- Là đối tượng mô tả một hành động cần thực hiện.
- Ở đây `Intent` dùng để:
  - Mang action broadcast
  - Mang dữ liệu kèm theo bằng `putExtra()`
- Ví dụ custom broadcast dùng `Intent(CustomReceiver.CUSTOM_ACTION)`.

5.3. IntentFilter
- Dùng để nói cho hệ thống biết receiver chỉ quan tâm đến action nào.
- Ví dụ:
  - `CONNECTIVITY_ACTION`
  - `ACTION_BATTERY_CHANGED`
  - `ACTION_AIRPLANE_MODE_CHANGED`
  - `CUSTOM_ACTION`

5.4. Dynamic Registration
- Receiver được đăng ký tại runtime trong `onStart()`.
- Bị hủy trong `onStop()`.
- Cách này phù hợp khi chỉ cần lắng nghe khi Activity đang mở.
- Giúp giảm rò rỉ bộ nhớ và tránh receiver hoạt động ngoài vòng đời UI.

5.5. Lifecycle của Activity
- `onCreate()`
  - Tạo giao diện, khởi tạo receiver.
- `onStart()`
  - Đăng ký receiver.
- `onStop()`
  - Hủy đăng ký receiver.
- Đây là cách bám theo vòng đời để quản lý broadcast an toàn.

5.6. Callback / Listener Interface
- Mỗi receiver có một interface listener riêng.
- Receiver không tự cập nhật UI trực tiếp mà gọi callback về Activity.
- Activity là nơi xử lý UI.
- Đây là cách tách logic nhận broadcast và logic giao diện.

5.7. Custom Broadcast
- App tự định nghĩa action riêng: `com.example.broadcastreciverdemo.CUSTOM_ACTION`.
- Dùng để gửi dữ liệu nội bộ hoặc giữa các phần trong app.
- Có thể giới hạn phạm vi bằng `intent.setPackage(getPackageName())`.

5.8. Quyền truy cập mạng
- Trong `AndroidManifest.xml` có khai báo:
  - `android.permission.ACCESS_NETWORK_STATE`
- Quyền này cần để kiểm tra trạng thái kết nối mạng.

5.9. `RECEIVER_EXPORTED` và `RECEIVER_NOT_EXPORTED`
- Từ Android 13+ có yêu cầu rõ hơn về bảo mật khi đăng ký receiver.
- `RECEIVER_NOT_EXPORTED`:
  - Chỉ nhận broadcast trong phạm vi nội bộ / hệ thống cho phép.
- `RECEIVER_EXPORTED`:
  - Cho phép nhận broadcast từ bên ngoài ứng dụng nếu phù hợp.
- Trong code:
  - System broadcast: dùng `RECEIVER_NOT_EXPORTED`
  - Custom broadcast: dùng `RECEIVER_EXPORTED`

6) CÁC ĐIỂM CẦN LƯU Ý TRONG CODE HIỆN TẠI

- `CONNECTIVITY_ACTION` và `NetworkInfo` là cách làm cũ, nhưng vẫn dễ dùng cho bài học/broadcast demo.
- `activity_main.xml` hiện không có button, nên phần khai báo button trong `MainActivity` đang bị dư.
- `sendCustomBroadcast()` chưa được gọi nên custom broadcast chưa có nút điều khiển.
- Không thấy `SecondActivity`, dù có biến `btnOpenSecondActivity`.
- `getResources().getColor(...)` vẫn chạy nhưng trên Android mới có thể khuyến nghị dùng cách tương thích hơn.

7) TÓM TẮT NGẮN GỌN

- App dùng BroadcastReceiver đăng ký động để lắng nghe sự kiện hệ thống.
- `onStart()` đăng ký receiver, `onStop()` hủy đăng ký.
- Receiver nhận broadcast rồi gọi callback về `MainActivity` để cập nhật giao diện.
- Hiện tại không có nút nào được gắn sự kiện trong XML và Java.
- Hàm `sendCustomBroadcast()` có sẵn nhưng chưa có nút nào gọi nó.
- Đây là một demo tốt cho kiến thức về `BroadcastReceiver`, `IntentFilter`, lifecycle và custom broadcast.

8) BỔ SUNG THEO YÊU CẦU: LUỒNG CÓ MẤY BƯỚC VÀ LAYOUT SỬ DỤNG

Luồng chính của bài này có 4 bước cơ bản:
1. `onCreate()` chạy trước để nạp giao diện bằng `setContentView(R.layout.activity_main)` và ánh xạ các view bằng `initViews()`.
2. `onStart()` đăng ký các `BroadcastReceiver` bằng `registerReceiver()` để bắt sự kiện hệ thống và broadcast tùy biến.
3. Khi có broadcast, `onReceive()` trong từng receiver được gọi, sau đó receiver gửi dữ liệu về `MainActivity` qua listener để cập nhật `TextView` và log.
4. `onStop()` hủy đăng ký receiver bằng `unregisterReceiver()` để tránh rò rỉ bộ nhớ và dừng lắng nghe khi màn hình không còn hiển thị.

Về layout của bài:
- File giao diện chính là `activity_main.xml`.
- Layout gốc đang dùng là `ScrollView`.
- Bên trong `ScrollView` là một `LinearLayout` theo chiều dọc (`orientation="vertical"`).
- Cách tổ chức này giúp màn hình cuộn được khi nội dung nhiều, đồng thời chia giao diện thành từng khối rõ ràng cho từng loại broadcast và phần log.

9) CÁC BƯỚC LÀM BÀI (Ý LÀ CÁCH THỰC HIỆN PROJECT)

Nếu hiểu theo hướng “bước làm bài”, thì project này được thực hiện theo các bước sau:
1. Tạo giao diện chính trong `activity_main.xml` với `ScrollView` và `LinearLayout` dọc để hiển thị nhiều phần nội dung trên cùng một màn hình.
2. Tạo `MainActivity` để làm màn hình chính, sau đó gọi `setContentView()` để nạp giao diện.
3. Ánh xạ các `TextView` bằng `findViewById()` để hiển thị trạng thái mạng, pin, chế độ máy bay, custom message và log.
4. Tạo các `BroadcastReceiver` riêng cho từng loại sự kiện: mạng, pin, máy bay và custom broadcast.
5. Trong `onStart()`, đăng ký các receiver bằng `registerReceiver()` để bắt broadcast khi màn hình đang mở.
6. Khi receiver nhận được broadcast, nó gọi callback về `MainActivity` để cập nhật giao diện.
7. Trong `onStop()`, hủy đăng ký receiver bằng `unregisterReceiver()` để đảm bảo an toàn và tránh rò rỉ bộ nhớ.
8. Nếu muốn gửi broadcast tự tạo, dùng hàm `sendCustomBroadcast(String message)` để tạo `Intent` và phát broadcast trong app.

