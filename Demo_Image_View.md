Phân tích luồng hoạt động của app DemoImageView

1) Điểm khởi chạy của ứng dụng
- Trong `AndroidManifest.xml`, `MainActivity` được khai báo là `MAIN` + `LAUNCHER`.
- Vì vậy khi mở app, Android sẽ khởi chạy `MainActivity` đầu tiên.

2) Luồng xử lý chính trong `MainActivity`
- `onCreate(Bundle savedInstanceState)`:
  - Gọi `setContentView(R.layout.activity_main)` để nạp giao diện.
  - Gọi `EdgeToEdge.enable(this)` và `ViewCompat.setOnApplyWindowInsetsListener(...)` để xử lý hiển thị sát cạnh màn hình và tránh bị che bởi thanh hệ thống.
  - Gọi hàm `init()`.

- `init()`:
  - Tìm `TextView` bằng `findViewById(R.id.textView2)`.
  - Tìm `ImageView` bằng `findViewById(R.id.imageView5)`.
  - Duyệt danh sách button gồm `button3` đến `button9`.
  - Gán cùng một listener cho tất cả button bằng `btnTemp.setOnClickListener(this)`.

- `onClick(View view)`:
  - Đây là hàm được gọi khi người dùng bấm bất kỳ button nào.
  - Trong code không có hàm riêng cho từng button; tất cả đều đi vào chung `onClick()` rồi kiểm tra `view.getId()` để phân nhánh.

3) Button nào bấm thì gọi gì?
- `button3` (Center)
  - Gọi nhánh `if (view.getId() == R.id.button3)` trong `onClick()`.
  - `imageView.setScaleType(ImageView.ScaleType.CENTER)`
  - `textView.setText("center Style")`

- `button4` (centerCrop)
  - Gọi nhánh `else if (view.getId() == R.id.button4)`.
  - `imageView.setScaleType(ImageView.ScaleType.CENTER_CROP)`
  - `textView.setText("Center crop Style")`

- `button5` (centerInside)
  - Gọi nhánh `else if (view.getId() == R.id.button5)`.
  - `imageView.setScaleType(ImageView.ScaleType.CENTER_INSIDE)`
  - `textView.setText("Center Inside Style")`

- `button6` (fitCenter)
  - Gọi nhánh `else if (view.getId() == R.id.button6)`.
  - `imageView.setScaleType(ImageView.ScaleType.FIT_CENTER)`
  - `textView.setText("Fit Center Style")`

- `button7` (fitEnd)
  - Gọi nhánh `else if (view.getId() == R.id.button7)`.
  - `imageView.setScaleType(ImageView.ScaleType.FIT_END)`
  - `textView.setText("Fit end style")`

- `button8` (fitStart)
  - Gọi nhánh `else if (view.getId() == R.id.button8)`.
  - `imageView.setScaleType(ImageView.ScaleType.FIT_START)`
  - `textView.setText("Fit Start style")`

- `button9` (fitXY)
  - Gọi nhánh `else if (view.getId() == R.id.button9)`.
  - `imageView.setScaleType(ImageView.ScaleType.FIT_XY)`
  - `textView.setText("Fit XY style")`

4) Luồng hoạt động tổng quát
- Mở app -> hệ thống mở `MainActivity`.
- `onCreate()` chạy -> nạp layout `activity_main.xml`.
- `init()` chạy -> ánh xạ các view và gắn sự kiện click cho 7 button.
- Người dùng nhấn 1 button -> Android gọi `onClick(View view)`.
- `onClick()` kiểm tra ID button vừa nhấn.
- Ứng với mỗi button, app đổi `ScaleType` của `ImageView` và cập nhật nội dung `TextView` để hiển thị tên kiểu vừa chọn.

5) Giải thích lý thuyết áp dụng trong code
- Activity
  - `MainActivity` kế thừa `AppCompatActivity`, đây là màn hình chính của app Android.
  - Activity chịu trách nhiệm quản lý giao diện và tương tác người dùng.

- Vòng đời Activity
  - `onCreate()` là hàm khởi tạo đầu tiên khi Activity được tạo.
  - Đây là nơi thường set layout, khởi tạo view, và gắn sự kiện.

- Event handling / Listener
  - `MainActivity` implements `View.OnClickListener`.
  - Khi dùng `setOnClickListener(this)`, mọi button dùng chung một hàm `onClick()`.
  - Đây là kỹ thuật xử lý sự kiện tập trung, dễ quản lý khi nhiều button có hành vi tương tự.

- `findViewById`
  - Dùng để lấy đối tượng view từ XML sang code Java.
  - Sau khi có object, ta có thể gọi các phương thức như `setText()` hoặc `setScaleType()`.

- `ImageView.ScaleType`
  - Là kiểu hiển thị ảnh trong `ImageView`.
  - Mỗi button thay đổi một `ScaleType` khác nhau để quan sát cách ảnh co giãn/căn chỉnh.
  - Các kiểu dùng trong app:
    - `CENTER`
    - `CENTER_CROP`
    - `CENTER_INSIDE`
    - `FIT_CENTER`
    - `FIT_END`
    - `FIT_START`
    - `FIT_XY`

- Resource system
  - `R.layout.activity_main`, `R.id.button3`, `R.id.imageView5` là tài nguyên được sinh tự động từ file XML.
  - Ảnh được nạp từ `@drawable/vitdonald`.
  - Tên app lấy từ `strings.xml` với `app_name = DemoImageView`.

- Layout
  - `activity_main.xml` dùng `ConstraintLayout` làm root.
  - Bên trong có `LinearLayout` ngang chia 2 cột.
  - Cột trái chứa `TextView` và 7 button.
  - Cột phải chứa `ImageView`.
  - Thuộc tính `layout_weight` giúp chia đều không gian cho hai cột.

- Edge-to-edge và Window Insets
  - `EdgeToEdge.enable(this)` và `ViewCompat.setOnApplyWindowInsetsListener(...)` được dùng để xử lý giao diện hiển thị tràn cạnh và tự động chừa khoảng an toàn cho status bar/navigation bar.

- Java / cú pháp OOP
  - Code viết bằng Java.
  - Dùng kế thừa (`extends AppCompatActivity`) và triển khai interface (`implements View.OnClickListener`).

6) Kết luận ngắn
- Đây là app 1 màn hình.
- 7 button không gọi 7 hàm riêng mà cùng gọi `onClick(View view)`.
- Mỗi nút tương ứng một kiểu `ImageView.ScaleType` khác nhau và cập nhật nội dung `TextView` để người dùng biết đang chọn kiểu nào.

7) Bài tập này có mấy bước?
- Bài tập này có thể chia thành 5 bước làm bài:
  1. Đọc yêu cầu và xác định giao diện cần có: một `TextView`, một `ImageView` và 7 button đổi kiểu hiển thị ảnh.
  2. Thiết kế layout trong `activity_main.xml`, dùng `ConstraintLayout` bên ngoài và `LinearLayout` bên trong để chia bố cục.
  3. Trong `MainActivity`, khai báo và ánh xạ các view bằng `findViewById()`.
  4. Gắn sự kiện click cho các button bằng `setOnClickListener(this)` và xử lý chung trong `onClick(View view)`.
  5. Kiểm tra kết quả chạy thử: bấm từng button để xem `ImageView.ScaleType` và nội dung `TextView` có thay đổi đúng không.

8) Layout bài sử dụng là layout gì?
- Layout chính của bài là `activity_main.xml`.
- Root layout là `ConstraintLayout`.
- Bên trong có một `LinearLayout` nằm ngang để chia bố cục thành 2 phần:
  - Bên trái: `TextView` và các button.
  - Bên phải: `ImageView`.
- Vì vậy có thể nói bài này đang kết hợp `ConstraintLayout` bên ngoài và `LinearLayout` bên trong để sắp xếp giao diện.

9) Khi có sự kiện thay đổi thì hàm nào phụ trách?
- Khi người dùng bấm button, hàm phụ trách xử lý sự kiện là `onClick(View view)`.
- Hàm `init()` chỉ có nhiệm vụ gắn listener cho các button bằng `setOnClickListener(this)`.
- Sau khi sự kiện xảy ra, `onClick()` sẽ kiểm tra ID của button vừa nhấn rồi đổi `ScaleType` tương ứng cho `ImageView` và đổi nội dung `TextView`.
