================================================================================
         PHÂN TÍCH CHI TIẾT LUỒNG HOẠT ĐỘNG VÀ CÁC BUTTON
         DỰ ÁN: Demo1 Android Application
================================================================================

╔════════════════════════════════════════════════════════════════════════════╗
║                      I. LUỒNG HOẠT ĐỘNG CHƯƠNG TRÌNH                       ║
╚════════════════════════════════════════════════════════════════════════════╝

1. VÒNG ĐỜI ANDROID (Android Activity Lifecycle)
   ────────────────────────────────────────────────

   onCreate() → onStart() → onResume() → [Ứng dụng chạy] → onPause()
      → onStop() → onDestroy()

   Trong project này, chúng ta chỉ override phương thức onCreate():

   • onCreate() được gọi lần đầu tiên khi Activity được tạo
   • Nơi này chúng ta:
     - Ánh xạ (map) các widget từ layout sang code (findViewById)
     - Thiết lập event listener cho các button, SeekBar, ToggleButton
     - Khởi tạo WebView


2. LUỒNG KHỞI ĐỘNG (Initialization Flow)
   ──────────────────────────────

   App Start
      ↓
   MainActivity.onCreate()
      ↓
   Ánh xạ layout (setContentView)
      ↓
   Gọi EdgeToEdge.enable()
      ↓
   Thiết lập WindowInsets (padding cho các thành phần hệ thống)
      ↓
   Ánh xạ các widget (ToggleButton, Button, SeekBar, WebView, EditText)
      ↓
   Gán Event Listeners cho tất cả widget
      ↓
   Khởi tạo WebView và load trang mặc định (https://tuoitre.vn)
      ↓
   Chương trình sẵn sàng nhận input từ người dùng


╔════════════════════════════════════════════════════════════════════════════╗
║              II. DANH SÁCH CÁC BUTTON VÀ HÀM ĐƯỢC GỌI                      ║
╚════════════════════════════════════════════════════════════════════════════╝

1. BUTTON "Show Toast" (button id: button)
   ────────────────────────────
   Khi nhấn: Gọi hàm → Show_Toast(View view)

   Code XML:
   <Button android:id="@+id/button"
           android:onClick="Show_Toast" ... />

   Code Java:
   public void Show_Toast(View view){
       Toast.makeText(this, "Bạn vừa bấm nút!", Toast.LENGTH_SHORT).show();
   }

   Kết quả: Hiển thị Toast "Bạn vừa bấm nút!" trong 2 giây


2. BUTTON "Toast 1" (button id: button2)
   ──────────────────
   Khi nhấn: Gọi hàm → onClick(View v) từ Interface View.OnClickListener

   Code XML:
   <Button android:id="@+id/button2" ... />

   Code Java:
   Button btn2 = findViewById(R.id.button2);
   btn2.setOnClickListener(this);

   @Override
   public void onClick(View v) {
       if(v.getId() == R.id.button2){
           Toast.makeText(this, "Cách 2: Interface thành công!",
                         Toast.LENGTH_SHORT).show();
       }
   }

   Kết quả: Hiển thị Toast "Cách 2: Interface thành công!"
   Cách triển khai: Using Interface (Activity implements View.OnClickListener)


3. BUTTON "Toast 2" (button id: button3)
   ──────────────────
   Khi nhấn: Gọi hàm → onClick() từ Anonymous Inner Class

   Code Java:
   Button btn3 = findViewById(R.id.button3);
   btn3.setOnClickListener(new View.OnClickListener(){
       public void onClick(View v){
           if (v.getId() == R.id.button3){
               Toast.makeText(MainActivity.this,
                            "Bạn đã chọn Cách 3 (Viết trực tiếp)!",
                            Toast.LENGTH_SHORT).show();
           }
       }
   });

   Kết quả: Hiển thị Toast "Bạn đã chọn Cách 3 (Viết trực tiếp)!"
   Cách triển khai: Anonymous Inner Class


4. TOGGLE BUTTON (toggleButton id: toggleButton)
   ─────────────────────────────────────────────
   Khi bật/tắt: Gọi hàm → onCheckedChanged() từ Lambda Expression

   Code Java:
   ToggleButton toggleBtn = findViewById(R.id.toggleButton);
   View manHinhNen = findViewById(R.id.main);
   toggleBtn.setOnCheckedChangeListener((buttonView, isChecked) -> {
       if(isChecked){
           manHinhNen.setBackgroundColor(Color.YELLOW);
           Toast.makeText(MainActivity.this, "Đã bật đèn",
                         Toast.LENGTH_SHORT).show();
       } else {
           manHinhNen.setBackgroundColor(Color.WHITE);
           Toast.makeText(MainActivity.this, "Đã tắt đèn",
                         Toast.LENGTH_SHORT).show();
       }
   });

   Kết quả:
   • Nếu bật: Nền màn hình chuyển sang VÀNG, hiển thị "Đã bật đèn"
   • Nếu tắt: Nền màn hình chuyển về TRẮNG, hiển thị "Đã tắt đèn"
   Cách triển khai: Lambda Expression (Java 8+)


5. SEEK BAR (seekBar id: seekBar)
   ──────────────────────────────
   Khi kéo thanh: Gọi hàm → onProgressChanged()

   Code Java:
   SeekBar seekBar = findViewById(R.id.seekBar);
   TextView tvGiaTri = findViewById(R.id.textView);
   seekBar.setOnSeekBarChangeListener(new SeekBar.OnSeekBarChangeListener() {
       @Override
       public void onProgressChanged(SeekBar seekBar, int progess,
                                     boolean fromUser) {
           tvGiaTri.setText("Giá Trị: " + progess);
       }
       @Override
       public void onStartTrackingTouch(SeekBar seekBar) {}
       @Override
       public void onStopTrackingTouch(SeekBar seekBar) {}
   });

   Kết quả: TextView cập nhật giá trị hiện tại (0-100) mỗi khi kéo SeekBar
   Cách triển khai: SeekBar.OnSeekBarChangeListener Interface


6. BUTTON "Facebook" (facebook id: facebook)
   ────────────────────────────────────────
   Khi nhấn: Gọi hàm → showFacaBook(View view)

   Code XML:
   <Button android:id="@+id/facebook"
           android:onClick="showFacaBook" ... />

   Code Java:
   public void showFacaBook (View view){
       imgHinh.setImageResource(R.drawable.facebook);
   }

   Kết quả: ImageView hiển thị hình ảnh Facebook


7. BUTTON "Twitter" (twitter id: twitter)
   ────────────────────────────────────────
   Khi nhấn: Gọi hàm → showTwitter(View view)

   Code XML:
   <Button android:id="@+id/twitter"
           android:onClick="showTwitter" ... />

   Code Java:
   public void showTwitter(View view){
       imgHinh.setImageResource(R.drawable.twitter);
   }

   Kết quả: ImageView hiển thị hình ảnh Twitter


8. BUTTON "Click me" (ClickMe id: ClickMe)
   ─────────────────────────────────────────
   Khi nhấn: Gọi hàm → onClick() từ Lambda Expression

   Code Java:
   EditText edtTen = findViewById(R.id.editTen1);
   Button addTen = findViewById(R.id.ClickMe);
   TextView showten = findViewById(R.id.tvKetQua);

   addTen.setOnClickListener(view -> {
       String tenDaNhap = edtTen.getText().toString();
       if(tenDaNhap.isEmpty()){
           Toast.makeText(MainActivity.this, "Bạn chưa nhập tên!",
                         Toast.LENGTH_SHORT).show();
       }else {
           showten.setText("Xin chào " + tenDaNhap);
       }
   });

   Kết quả:
   • Nếu EditText rỗng: Hiển thị Toast "Bạn chưa nhập tên!"
   • Nếu có dữ liệu: Hiển thị "Xin chào [tên người dùng]" trên TextView


9. BUTTON "Back" (btnWebBack id: btnWebBack)
   ──────────────────────────────────────────
   Khi nhấn: Gọi hàm → onClick() từ Lambda Expression

   Code Java:
   btnBack.setOnClickListener(v -> {
       if (webView.canGoBack()) {
           webView.goBack();
       } else {
           Toast.makeText(MainActivity.this,
                         "Không thể Back được nữa",
                         Toast.LENGTH_SHORT).show();
       }
   });

   Kết quả: Quay lại trang web trước đó (nếu có)


10. BUTTON "Fwd" (btnWebForward id: btnWebForward)
    ───────────────────────────────────────────────
    Khi nhấn: Gọi hàm → onClick() từ Lambda Expression

    Code Java:
    btnForward.setOnClickListener(v -> {
        if (webView.canGoForward()) {
            webView.goForward();
        } else {
            Toast.makeText(MainActivity.this,
                          "Không thể Forward được nữa",
                          Toast.LENGTH_SHORT).show();
        }
    });

    Kết quả: Tiến tới trang web tiếp theo (nếu có)


11. BUTTON "Reload" (btnWebReload id: btnWebReload)
    ────────────────────────────────────────────────
    Khi nhấn: Gọi hàm → onClick() từ Lambda Expression

    Code Java:
    btnReload.setOnClickListener(v -> {
        webView.reload();
    });

    Kết quả: Tải lại trang web hiện tại


12. BUTTON "Go" (btnWebGo id: btnWebGo)
    ───────────────────────────────────
    Khi nhấn: Gọi hàm → onClick() từ Lambda Expression

    Code Java:
    btnGo.setOnClickListener(v -> {
        String url = edtUrl.getText().toString().trim();
        if (!url.isEmpty()) {
            if (!url.startsWith("http://") && !url.startsWith("https://")) {
                url = "https://" + url;
            }
            webView.loadUrl(url);
        }
    });

    Kết quả:
    • Lấy URL từ EditText
    • Nếu URL không có "http://" hoặc "https://", thêm "https://" vào
    • Tải trang web với URL đó


╔════════════════════════════════════════════════════════════════════════════╗
║              III. BẢNG TÓMLÝ THUYẾT VỀ EVENT HANDLING TRONG ANDROID         ║
╚════════════════════════════════════════════════════════════════════════════╝

CÓ 3 CÁCH XỬ LÝ SỰ KIỆN (Event Handling) TRONG ANDROID:

┌─────────────────────────────────────────────────────────────────────────┐
│ CÁCH 1: XML Attribute (android:onClick)                                 │
├─────────────────────────────────────────────────────────────────────────┤
│ Ưu điểm:                                                                 │
│ • Đơn giản, dễ đọc                                                       │
│ • Phù hợp cho sự kiện đơn giản                                          │
│                                                                          │
│ Nhược điểm:                                                              │
│ • Chỉ nhận một tham số View                                             │
│ • Hàm phải public void                                                   │
│ • Không linh hoạt                                                        │
│                                                                          │
│ Ví dụ: Buttons: "Show Toast", "Facebook", "Twitter"                     │
│                                                                          │
│ XML: <Button android:onClick="Show_Toast" ... />                        │
│ Java: public void Show_Toast(View view) { ... }                         │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ CÁCH 2: Interface Listener                                              │
├─────────────────────────────────────────────────────────────────────────┤
│ Ưu điểm:                                                                 │
│ • Tách biệt logic xử lý                                                 │
│ • Có thể quản lý nhiều button cùng một lúc                             │
│ • Code sạch hơn                                                          │
│                                                                          │
│ Nhược điểm:                                                              │
│ • Phải implements Interface                                              │
│ • Phải override phương thức callback                                    │
│                                                                          │
│ Ví dụ: Button "Toast 1"                                                 │
│                                                                          │
│ Class: public class MainActivity extends AppCompatActivity
│        implements View.OnClickListener { ... }
│                                                                          │
│ Java: Button btn2 = findViewById(R.id.button2);                         │
│       btn2.setOnClickListener(this);                                     │
│       @Override                                                          │
│       public void onClick(View v) {                                     │
│           if(v.getId() == R.id.button2) { ... }                         │
│       }                                                                   │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ CÁCH 3: Anonymous Inner Class / Lambda Expression                       │
├─────────────────────────────────────────────────────────────────────────┤
│ Ưu điểm:                                                                 │
│ • Linh hoạt nhất                                                         │
│ • Dễ dàng truy cập biến local                                          │
│ • Lambda (Java 8+) rất ngắn gọn                                        │
│                                                                          │
│ Nhược điểm:                                                              │
│ • Code có thể dài và phức tạp                                           │
│ • Khó tái sử dụng                                                        │
│                                                                          │
│ Ví dụ: Buttons "Toast 2", "ToggleButton", "SeekBar", "Click me"        │
│                                                                          │
│ Java (Anonymous Inner Class):                                            │
│ btn3.setOnClickListener(new View.OnClickListener(){                     │
│     public void onClick(View v){ ... }                                  │
│ });                                                                      │
│                                                                          │
│ Java (Lambda - Java 8+):                                                 │
│ addTen.setOnClickListener(view -> {                                      │
│     String tenDaNhap = edtTen.getText().toString();                     │
│     if(tenDaNhap.isEmpty()){ ... }                                      │
│ });                                                                       │
└─────────────────────────────────────────────────────────────────────────┘


╔════════════════════════════════════════════════════════════════════════════╗
║                    IV. CÁC KHÁI NIỆM CHÍNH ĐƯỢC SỬ DỤNG                    ║
╚════════════════════════════════════════════════════════════════════════════╝

1. ACTIVITY (MainActivity)
   ──────────────────────
   • Là một màn hình (screen) của ứng dụng
   • Extends AppCompatActivity để hỗ trợ các tính năng cũ hơn
   • Quản lý vòng đời (lifecycle) của ứng dụng
   • Chứa tất cả logic UI


2. LAYOUT (activity_main.xml)
   ──────────────────────────
   • File XML định nghĩa giao diện người dùng (UI)
   • Sử dụng ConstraintLayout để sắp xếp các widget
   • Sử dụng ScrollView để có thể cuộn khi nội dung dài


3. WIDGET (UI Components)
   ──────────────────────
   • Button: Nút có thể nhấn
   • EditText: Ô nhập liệu text
   • TextView: Hiển thị text
   • ImageView: Hiển thị hình ảnh
   • SeekBar: Thanh trượt để chọn giá trị
   • ToggleButton: Nút bật/tắt (2 trạng thái)
   • WebView: Hiển thị nội dung web


4. TOAST
   ──────
   • Là thông báo tạm thời (popup nhỏ) ở dưới màn hình
   • Toast.LENGTH_SHORT: Hiển thị 2 giây
   • Toast.LENGTH_LONG: Hiển thị 3-4 giây
   • Cách sử dụng:
     Toast.makeText(context, message, duration).show();


5. FINDVIEWBYID
   ────────────
   • Ánh xạ (map) các widget từ layout sang code Java
   • Trả về tham chiếu đến widget để có thể thao tác
   • Ví dụ: Button btn = findViewById(R.id.button);


6. EVENT LISTENER
   ──────────────
   • Interface định nghĩa các phương thức gọi khi sự kiện xảy ra
   • Ví dụ:
     - View.OnClickListener: Khi nhấn button
     - SeekBar.OnSeekBarChangeListener: Khi kéo SeekBar
     - CompoundButton.OnCheckedChangeListener: Khi thay đổi ToggleButton


7. WEBVIEW
   ────────
   • Component hiển thị nội dung web trong ứng dụng
   • Cần thiết lập WebViewClient để các liên kết không mở Chrome
   • Cần bật JavaScript nếu trang web sử dụng
   • Các phương thức chính:
     - loadUrl(url): Tải một URL
     - goBack(): Quay lại trang trước
     - goForward(): Tiến tới trang kế tiếp
     - reload(): Tải lại trang hiện tại
     - canGoBack(): Kiểm tra có thể quay lại không
     - canGoForward(): Kiểm tra có thể tiến không


8. LAMBDA EXPRESSION (Java 8+)
   ──────────────────────────
   • Cú pháp rút gọn để viết Anonymous Inner Class
   • Cú pháp: (parameters) -> { body }
   • Ví dụ:
     (v) -> Toast.makeText(this, "Hello", Toast.LENGTH_SHORT).show();
     (seekBar, progress, fromUser) -> { ... }
     (isChecked) -> { ... }


9. CONSTRAINT LAYOUT
   ─────────────────
   • Layout hiện đại của Android
   • Giúp tạo giao diện linh hoạt mà không cần View nào cùng cấp
   • Sử dụng constraints (ràng buộc) để định vị các widget
   • Ưu điểm: Hiệu suất tốt, giao diện responsive


10. EDGE TO EDGE (Android 5.0+)
    ────────────────────────────
    • EdgeToEdge.enable(): Cho phép giao diện mở rộng đến cạnh màn hình
    • ViewCompat.setOnApplyWindowInsetsListener(): Xử lý insets (padding)
    • Giúp ứng dụng trông hiện đại hơn


╔════════════════════════════════════════════════════════════════════════════╗
║                  V. LUỒNG HOẠT ĐỘNG CHI TIẾT TỪng TÍNH NĂNG                ║
╚════════════════════════════════════════════════════════════════════════════╝

1. LUỒNG CHUYỂN CÔNG TẮC ĐÈN (Toggle Button)
   ──────────────────────────────────────────

   Người dùng nhấn ToggleButton
       ↓
   onCheckedChanged() được gọi với isChecked
       ↓
   if (isChecked == true):
       ├─ Đặt nền màn hình = Color.YELLOW
       └─ Hiển thị Toast "Đã bật đèn"
   ├─ else:
       ├─ Đặt nền màn hình = Color.WHITE
       └─ Hiển thị Toast "Đã tắt đèn"


2. LUỒNG ĐIỀU CHỈNH SEEKBAR
   ────────────────────────

   Người dùng kéo SeekBar
       ↓
   onProgressChanged() được gọi
       ↓
   Lấy giá trị progress (0-100)
       ↓
   Cập nhật TextView với text "Giá Trị: [progress]"
       ↓
   TextView tự động làm mới giao diện


3. LUỒNG NHẬP VÀ HIỂN THỊ TÊN
   ──────────────────────────

   Người dùng nhập tên vào EditText
       ↓
   Nhấn nút "Click me"
       ↓
   onClick() được gọi
       ↓
   Lấy text từ EditText
       ↓
   Kiểm tra isEmpty()?
       ├─ YES: Hiển thị Toast "Bạn chưa nhập tên!"
       └─ NO: Cập nhật TextView với "Xin chào [tên]"


4. LUỒNG DUYỆT WEB
   ───────────────

   a) Khởi động:
   onCreate() được gọi
       ↓
   WebView được tạo
       ↓
   Thiết lập WebViewClient (để liên kết không mở Chrome)
       ↓
   Bật JavaScript
       ↓
   Load trang mặc định: https://tuoitre.vn


   b) Khi nhấn Back:
   Người dùng nhấn nút "Back"
       ↓
   onClick() được gọi
       ↓
   Kiểm tra canGoBack()?
       ├─ YES: Gọi goBack()
       └─ NO: Hiển thị Toast "Không thể Back được nữa"


   c) Khi nhập URL:
   Người dùng nhập URL vào EditText
       ↓
   Nhấn nút "Go"
       ↓
   onClick() được gọi
       ↓
   Lấy URL từ EditText
       ↓
   Kiểm tra isEmpty()?
       ├─ YES: Không làm gì
       └─ NO:
           ├─ Kiểm tra có "http://" hoặc "https://" không
           ├─ Nếu không: Thêm "https://" vào đầu
           └─ Gọi webView.loadUrl(url)


╔════════════════════════════════════════════════════════════════════════════╗
║                      VI. BẢNG TÓM TẮT CÁC THÀNH PHẦN                       ║
╚════════════════════════════════════════════════════════════════════════════╝

┌───────────────────────┬──────────────────────────┬──────────────────────┐
│   ID trong XML        │   Type                   │   Chức Năng          │
├───────────────────────┼──────────────────────────┼──────────────────────┤
│ toggleButton          │ ToggleButton             │ Bật/tắt đèn nền      │
│ button                │ Button                   │ Hiển thị Toast cơ bản│
│ button2               │ Button                   │ Toast cách 2         │
│ button3               │ Button                   │ Toast cách 3         │
│ seekBar               │ SeekBar                  │ Chọn giá trị (0-100) │
│ textView              │ TextView                 │ Hiển thị giá trị     │
│ facebook              │ Button                   │ Thay đổi hình        │
│ imageView2            │ ImageView                │ Hiển thị hình        │
│ twitter               │ Button                   │ Thay đổi hình        │
│ editTen1              │ EditText                 │ Nhập tên người dùng  │
│ ClickMe               │ Button                   │ Xác nhận nhập        │
│ tvKetQua              │ TextView                 │ Hiển thị kết quả     │
│ edtUrl                │ EditText                 │ Nhập URL             │
│ btnWebBack            │ Button                   │ Quay lại trang web   │
│ btnWebForward         │ Button                   │ Tiến tới trang web   │
│ btnWebReload          │ Button                   │ Tải lại trang web    │
│ btnWebGo              │ Button                   │ Tải URL mới          │
│ webView               │ WebView                  │ Hiển thị trang web   │
└───────────────────────┴──────────────────────────┴──────────────────────┘


╔════════════════════════════════════════════════════════════════════════════╗
║                    VII. THÔNG TIN KỸ THUẬT & DEPENDENCIES                  ║
╚════════════════════════════════════════════════════════════════════════════╝

1. THÔNG TIN PROJECT:
   ───────────────────
   • Namespace: com.example.myapplication
   • Compile SDK: 36
   • Min SDK: 24 (Android 7.0)
   • Target SDK: 35 (Android 15)
   • Java Version: 11
   • Activity: MainActivity (Entry Point)

2. DEPENDENCIES:
   ──────────────
   • androidx.appcompat:appcompat (AppCompat support)
   • androidx.material:material (Material Design components)
   • androidx.activity:activity (Activity base class)
   • androidx.constraintlayout:constraintlayout (ConstraintLayout)
   • junit (Unit testing)
   • androidx.test.ext:junit (Android testing)
   • androidx.test.espresso:espresso-core (UI testing)

3. PERMISSIONS:
   ─────────────
   • android.permission.INTERNET (để sử dụng WebView)

4. THEME:
   ───────
   • Theme.MyApplication (custom theme hoặc built-in theme)

5. LỚP CHA:
   ────────
   • AppCompatActivity: Hỗ trợ các tính năng Material Design và cũ


╔════════════════════════════════════════════════════════════════════════════╗
║                 VIII. SƠ ĐỒ KIẾN TRÚC ỨNG DỤNG (MVC PATTERN)                ║
╚════════════════════════════════════════════════════════════════════════════╝

┌─────────────────────────────────────────────────────────────────────────┐
│                          ANDROID APPLICATION                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ VIEW (XML - activity_main.xml)                                   │  │
│  │ - UI Elements: Buttons, EditText, ImageView, WebView, etc.      │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                              ↑                                         │
│                         (user input)                                   │
│                              │                                         │
│                              ↓                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ CONTROLLER (Java - MainActivity.java)                            │  │
│  │ - Event Listeners                                                │  │
│  │ - Click Handlers                                                 │  │
│  │ - UI Logic                                                       │  │
│  │ - Widget Manipulation                                            │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                              ↑                                         │
│                       (business logic)                                  │
│                              │                                         │
│                              ↓                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │ MODEL (Không được sử dụng trong project này)                     │  │
│  │ - Data handling                                                  │  │
│  │ - Database operations                                            │  │
│  │ - Business logic                                                 │  │
│  └──────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘


╔════════════════════════════════════════════════════════════════════════════╗
║                        IX. KĨ NĂNG & KIẾN THỨC VẬN DỤNG                    ║
╚════════════════════════════════════════════════════════════════════════════╝

1. ANDROID FUNDAMENTALS:
   ─────────────────────
   ✓ Activity Lifecycle (onCreate, onStart, onResume, onPause, onStop)
   ✓ UI Components (Button, EditText, TextView, ImageView, WebView)
   ✓ Layout Management (ConstraintLayout, ScrollView)
   ✓ Event Handling (OnClickListener, OnSeekBarChangeListener)
   ✓ Intent Filter (MAIN action, LAUNCHER category)

2. JAVA PROGRAMMING:
   ──────────────────
   ✓ Object-Oriented Programming (Classes, Inheritance)
   ✓ Interface Implementation (View.OnClickListener)
   ✓ Anonymous Inner Classes
   ✓ Lambda Expressions (Java 8+)
   ✓ String Manipulation (getText, toString, isEmpty, trim)

3. ANDROID WIDGETS:
   ────────────────
   ✓ Button & Text Input (Button, EditText)
   ✓ Display Elements (TextView, ImageView)
   ✓ Interactive Components (SeekBar, ToggleButton)
   ✓ Web Browsing (WebView, WebViewClient)
   ✓ Notifications (Toast messages)

4. UI/UX DESIGN:
   ──────────────
   ✓ Responsive Layout Design
   ✓ View Constraints and Positioning
   ✓ User Feedback (Toast, Visual changes)
   ✓ Edge-to-Edge UI (EdgeToEdge, WindowInsets)

5. WEB INTEGRATION:
   ────────────────
   ✓ WebView Configuration
   ✓ URL Validation and Formatting
   ✓ Browser Controls (Back, Forward, Reload)
   ✓ JavaScript Enabling

6. BEST PRACTICES:
   ───────────────
   ✓ Null Checking (isEmpty, canGoBack, canGoForward)
   ✓ Resource Management (findViewById caching)
   ✓ User Validation (Input checking)
   ✓ Error Handling (Toast notifications)


╔════════════════════════════════════════════════════════════════════════════╗
║                          X. KẾT LUẬN                                       ║
╚════════════════════════════════════════════════════════════════════════════╝

Ứng dụng Demo1 là một ứng dụng Android học tập bao gồm:

1. Ba cách khác nhau để xử lý sự kiện click button (XML, Interface, Lambda)
2. Các widget tương tác: Toggle Button, SeekBar, EditText
3. Hiển thị hình ảnh động dựa vào lựa chọn người dùng
4. Một trình duyệt web đơn giản có tính năng: Back, Forward, Reload, Go
5. Toast notifications để tương tác với người dùng

Project này giới thiệu các khái niệm cơ bản nhưng quan trọng của Android:
- Lifecycle của Activity
- Event Handling mechanisms
- UI Component manipulation
- WebView integration

Đây là một ứng dụng mẫu tốt để học Android development từ cơ bản!


╔════════════════════════════════════════════════════════════════════════════╗
║            XI. PHẦN LÀM BÀI: CÓ MẤY BƯỚC? GỒM NHỮNG BƯỚC NÀO?             ║
╚════════════════════════════════════════════════════════════════════════════╝

Phần làm bài này có 7 bước chính:

1. Tạo giao diện tổng thể
   - Dùng ScrollView bọc ngoài để màn hình có thể cuộn.
   - Dùng ConstraintLayout làm layout gốc để ràng buộc vị trí các thành phần.

2. Thêm các widget tương tác
   - Thêm ToggleButton, Button, SeekBar, EditText, TextView, ImageView, WebView.
   - Đặt id rõ ràng để ánh xạ trong Java.

3. Ánh xạ view trong MainActivity
   - Dùng findViewById(...) để lấy tham chiếu tới từng widget.
   - Chuẩn bị biến cho các thành phần cần thao tác nhiều lần.

4. Gắn sự kiện cho các nút và control
   - Dùng 3 cách xử lý click: android:onClick, Interface OnClickListener, lambda/anonymous.
   - Gắn thêm listener cho ToggleButton và SeekBar.

5. Xử lý logic nhập liệu và phản hồi UI
   - Kiểm tra rỗng với EditText tên.
   - Hiển thị kết quả qua TextView hoặc Toast để phản hồi cho người dùng.

6. Cấu hình và điều khiển WebView
   - setWebViewClient(...) để mở link ngay trong app.
   - Bật JavaScript, load URL mặc định, xử lý Back/Forward/Reload/Go.

7. Hoàn thiện và kiểm thử luồng
   - Chạy app, bấm từng nút để kiểm tra đúng hàm được gọi.
   - Kiểm tra các trường hợp biên (URL rỗng, không thể Back/Forward, chưa nhập tên).


╔════════════════════════════════════════════════════════════════════════════╗
║                 XII. LAYOUT BÀI SỬ DỤNG LÀ LAYOUT GÌ?                      ║
╚════════════════════════════════════════════════════════════════════════════╝

Layout của bài đang sử dụng theo cấu trúc:

1. Layout ngoài cùng: ScrollView
   - Vai trò: cho phép cuộn toàn bộ màn hình vì nội dung dài.

2. Layout chính bên trong: ConstraintLayout (id: main)
   - Vai trò: bố trí hầu hết các thành phần UI bằng constraint.
   - Đây là layout trung tâm của bài thực hành.

3. Layout phụ trong khu vực nút WebView: LinearLayout (id: layoutWebButtons)
   - Vai trò: sắp xếp 4 nút Back/Fwd/Reload/Go theo hàng ngang bằng layout_weight.

Kết luận ngắn gọn:
- Bài dùng mô hình kết hợp: ScrollView + ConstraintLayout + LinearLayout.
- Nếu hỏi "layout chính" của bài là gì, câu trả lời là ConstraintLayout.

================================================================================
                           HẾT PHÂN TÍCH
================================================================================
Generated: 2026-04-06
Project: Demo1 Android Application
Author: AI Code Analyzer
================================================================================

