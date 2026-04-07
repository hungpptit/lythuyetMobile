PHÂN TÍCH LUỒNG BUTTON VÀ LÝ THUYẾT ÁP DỤNG TRONG PROJECT

1) Màn hình khởi động
- App mở vào `MainActivity`.
- Lý do: trong `AndroidManifest.xml`, `MainActivity` có intent-filter `MAIN` + `LAUNCHER`, nên đây là màn hình đầu tiên khi chạy app.

2) Giao diện chính
File giao diện: `app/src/main/res/layout/activity_main.xml`
- Giao diện dùng `LinearLayout` theo chiều dọc.
- Có 6 nút button:
  1. `btnWriteInternal`
  2. `btnReadInternal`
  3. `btnWriteCache`
  4. `btnReadCache`
  5. `btnWriteExternal`
  6. `btnReadExternal`
- Nút dùng drawable tùy biến `button_background.xml` (gradient + bo góc).
- Giao diện có `ImageView` và `TextView` tiêu đề ở phía trên.

3) Luồng hoạt động tổng thể
- Khi app mở, `onCreate()` của `MainActivity` được gọi.
- `setContentView(R.layout.activity_main)` nạp giao diện XML.
- `findViewById()` lấy các button từ layout.
- Hàm `setupClickListeners(...)` gắn sự kiện cho từng nút.
- Khi người dùng nhấn nút, `setOnClickListener` sẽ chạy lambda tương ứng.
- Mỗi nút sẽ đọc/ghi file theo một kiểu lưu trữ khác nhau và hiển thị kết quả bằng `Toast`.

4) Bảng nút bấm và hàm được gọi

| Button | Hàm/đoạn xử lý được gọi | Luồng xử lý |
|---|---|---|
| `btnWriteInternal` | `setupClickListeners(...)` -> `btnWI.setOnClickListener(...)` | Ghi chuỗi `"Data từ Internal"` vào file `internal.txt` bằng `openFileOutput(..., MODE_PRIVATE)`, sau đó hiện Toast `Đã ghi Internal!` |
| `btnReadInternal` | `setupClickListeners(...)` -> `btnRI.setOnClickListener(...)` | Mở `internal.txt` bằng `openFileInput`, đọc dữ liệu rồi hiện Toast `Đọc: ...`; nếu chưa có file thì hiện `Chưa có file!` |
| `btnWriteCache` | `setupClickListeners(...)` -> `btnWC.setOnClickListener(...)` | Tạo file `cache.txt` trong thư mục cache (`getCacheDir()`), ghi `"Data từ Cache"`, sau đó Toast `Đã ghi Cache!` |
| `btnReadCache` | `setupClickListeners(...)` -> `btnRC.setOnClickListener(...)` | Mở `cache.txt` trong cache dir, đọc bằng `FileInputStream`, rồi Toast `Data cache: ...`; nếu lỗi hoặc chưa có file thì hiện thông báo lỗi |
| `btnWriteExternal` | `setupClickListeners(...)` -> `btnWE.setOnClickListener(...)` | Tạo `external.txt` trong thư mục external riêng của app (`getExternalFilesDir(null)`), ghi `"Data từ External"`, sau đó Toast `Đã ghi External!` |
| `btnReadExternal` | `setupClickListeners(...)` -> `btnRE.setOnClickListener(...)` | Đọc `external.txt` bằng `Scanner`, ghép nội dung và hiện Toast `Data SDCard: ...`; nếu lỗi thì Toast `Lỗi đọc External!` |

5) Ý nghĩa từng luồng lưu trữ
- Internal Storage: lưu trong bộ nhớ nội bộ của app, chỉ app này đọc được.
- Cache File: lưu tạm trong thư mục cache, dùng cho dữ liệu không quan trọng, có thể bị hệ thống xóa.
- External Storage (App-specific): lưu trong thư mục riêng của app ở bộ nhớ ngoài; app khác không truy cập trực tiếp nếu không biết đường dẫn, và thường không cần xin quyền với kiểu lưu này.

6) Lý thuyết/kiến thức đang được áp dụng trong code

6.1. Activity và vòng đời cơ bản
- `MainActivity` kế thừa `AppCompatActivity`.
- `onCreate()` là nơi khởi tạo giao diện và gắn sự kiện.

6.2. Gắn sự kiện cho button
- Dùng `setOnClickListener(...)` để xử lý khi người dùng nhấn nút.
- Đây là kiến thức về event handling trong Android.

6.3. Lưu trữ dữ liệu trong Android
- `openFileOutput()` và `openFileInput()` dùng cho Internal Storage.
- `getCacheDir()` dùng để truy cập thư mục cache của app.
- `getExternalFilesDir(null)` dùng để truy cập thư mục external riêng của app.

6.4. Làm việc với file trong Java
- `File`, `FileInputStream`, `FileOutputStream`, `FileWriter`, `Scanner` được dùng để đọc/ghi dữ liệu.
- Có sử dụng `try-with-resources` để tự động đóng stream sau khi dùng xong.

6.5. Xử lý lỗi
- Dùng `try-catch` để bắt `IOException`.
- Nếu đọc file chưa tồn tại thì app hiển thị thông báo phù hợp bằng `Toast`.

6.6. Hiển thị thông báo cho người dùng
- `Toast.makeText(...).show()` được dùng để thông báo kết quả đọc/ghi.

6.7. Thiết kế giao diện XML
- Layout được viết bằng XML (`activity_main.xml`).
- Dùng `LinearLayout`, `TextView`, `ImageView`, `AppCompatButton`.
- Nút có background tùy biến bằng `shape` drawable với `gradient` và `corners`.

6.8. Thư viện và cấu hình dự án
- Dùng AndroidX (`AppCompatActivity`, `EdgeToEdge`).
- Java 11 được cấu hình trong `build.gradle`.
- App dùng `compileSdk 36`, `minSdk 24`.

7) Ghi chú quan trọng
- Toast khi đọc external có ghi `Data SDCard: ...`, nhưng code thực tế đang dùng `getExternalFilesDir(null)`.
- Nghĩa là đây là external storage theo phạm vi ứng dụng, không phải thư mục SDCard công khai cho toàn hệ thống.

8) Kết luận ngắn
Project này là bài thực hành về đọc/ghi file trong Android với 3 kiểu lưu trữ:
- Internal Storage
- Cache Storage
- External App-specific Storage

Luồng chính của app rất đơn giản:
- Mở app -> vào `MainActivity` -> nạp giao diện -> gắn sự kiện -> nhấn button -> đọc/ghi file -> hiện Toast kết quả.

9) Bài này có mấy bước để làm
Bài thực hành này có thể chia thành 5 bước chính:
- Bước 1: Tạo giao diện trong `activity_main.xml`.
- Bước 2: Mở app, `MainActivity` được chạy đầu tiên từ `AndroidManifest.xml`.
- Bước 3: Trong `onCreate()`, nạp layout bằng `setContentView(...)` và lấy các nút bằng `findViewById()`.
- Bước 4: Gọi `setupClickListeners(...)` để gắn sự kiện cho từng button.
- Bước 5: Khi người dùng nhấn nút, app thực hiện đọc/ghi file tương ứng rồi hiển thị kết quả bằng `Toast`.

10) Layout bài sử dụng là layout gì
- Layout chính của bài là `LinearLayout`.
- Cụ thể, `activity_main.xml` dùng `LinearLayout` theo chiều dọc (`android:orientation="vertical"`).
- Bên trong có một `LinearLayout` con theo chiều ngang để hiển thị logo và tiêu đề, sau đó là các `AppCompatButton` xếp theo cột.

11) Khi có sự kiện thay đổi thì do hàm nào phụ trách
- Hàm phụ trách gắn và xử lý sự kiện cho các nút là `setupClickListeners(...)`.
- Bên trong hàm này, từng nút dùng `setOnClickListener(...)` để xử lý khi người dùng nhấn.
- Nói cách khác, `onCreate()` chỉ khởi tạo và gọi hàm gắn sự kiện, còn logic phản hồi khi bấm nút nằm trong các lambda của `setOnClickListener(...)`.

