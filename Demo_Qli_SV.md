================================================================================
          PHÂN TÍCH LUỒNG HOẠT ĐỘNG VỀ CÁC NÚT BUTTON VÀ LÝ THUYẾT
          Ứng Dụng: Demo Quản Lý Sinh Viên (Demo_QLi_SinhVien)
================================================================================

📱 I. TỔNG QUAN ỨNG DỤNG
================================================================================
- Tên ứng dụng: Quản Lý Sinh Viên (QLSinhVien)
- Mục đích: Quản lý thông tin lớp học và sinh viên
- Nền tảng: Android (Java + SQLite)
- Kiến trúc: MVC (Model-View-Controller) + DAO (Data Access Object)

================================================================================
📊 II. LUỒNG HOẠT ĐỘNG CHÍNH CỦA ỨNG DỤNG
================================================================================

┌─────────────────────────────────────────────────────────────────┐
│                    BƯỚC 1: MÀN HÌNH CHÍNH (MainActivity)        │
└─────────────────────────────────────────────────────────────────┘

Khi ứng dụng khởi động:
  1. onCreate() được gọi
  2. setContentView(R.layout.activity_main) - Nạp giao diện từ activity_main.xml
  3. Ánh xạ (findViewById) 2 nút button:
     - btnDanhMucLopHoc (Danh mục Lớp học)
     - btnQuanLySinhVien (Quản lý Sinh Viên)
  4. Gán sự kiện OnClickListener cho cả 2 nút

┌─────────────────────────────────────────────────────────────────┐
│         BƯỚC 2: CHỌN CHỨC NĂNG - LUỒNG CHUYỂN MÀN HÌNH          │
└─────────────────────────────────────────────────────────────────┘

KHI NHẤN NÚT "Danh mục Lớp học" (btnDanhMucLopHoc):
  ├─> onClick() được gọi với view.getId() == R.id.btnDanhMucLopHoc
  ├─> Tạo Intent: Intent(MainActivity.this, DanhMucLopHocActivity.class)
  ├─> startActivity(intent)
  └─> Chuyển sang DanhMucLopHocActivity

KHI NHẤN NÚT "Quản lý Sinh Viên" (btnQuanLySinhVien):
  ├─> onClick() được gọi với view.getId() == R.id.btnQuanLySinhVien
  ├─> Tạo Intent: Intent(MainActivity.this, QuanLySinhVienActivity.class)
  ├─> startActivity(intent)
  └─> Chuyển sang QuanLySinhVienActivity

================================================================================
🏫 III. CHI TIẾT: MÀN HÌNH DANH MỤC LỚP HỌC (DanhMucLopHocActivity)
================================================================================

┌─────────────────────────────────────────────────────────────────┐
│                     KHỞI TẠO MÀN HÌNH                           │
└─────────────────────────────────────────────────────────────────┘

Các thành phần giao diện:
  - edtTenLopHoc (EditText): Ô nhập tên lớp học
  - lvDanhSachLopHoc (ListView): Danh sách các lớp học
  - btnLuuLopHoc (Button): Nút lưu
  - btnThoatLopHoc (Button): Nút thoát

Khởi tạo:
  1. onCreate() được gọi
  2. setContentView(R.layout.activity_danh_muc_lop_hoc)
  3. fillLopHocListView() được gọi để:
     - Lấy dữ liệu từ Database qua LopHocDAO
     - Hiển thị danh sách lên ListView bằng LopHocAdapter
     - Gán sự kiện OnItemClickListener (click thường) cho ListView
     - Gán sự kiện OnItemLongClickListener (nhấn giữ) cho ListView

┌─────────────────────────────────────────────────────────────────┐
│              NÚT BUTTON TRONG MÀN HÌNH DANH MỤC LỚP            │
└─────────────────────────────────────────────────────────────────┘

NÚT 1: btnLuuLopHoc (Nút LƯU)
───────────────────────────────
Hàm xử lý: onClick(View view) - if (view.getId() == R.id.btnLuuLopHoc)

Luồng hoạt động:
  1. Lấy text từ edtTenLopHoc
  2. Kiểm tra giá trị currentLopHocId:

     TRƯỜNG HỢP 1: currentLopHocId == -1 (Chế độ THÊM MỚI)
       ├─> Tạo LopHoc mới: new LopHoc()
       ├─> setTenlophoc(nhập từ EditText)
       ├─> Gọi dao.insert(lopHoc) để thêm vào Database
       ├─> Hiển thị Toast: "Đã thêm mới"
       └─> fillLopHocListView() - Làm mới danh sách

     TRƯỜNG HỢP 2: currentLopHocId != -1 (Chế độ CẬP NHẬT)
       ├─> Tạo LopHoc: new LopHoc()
       ├─> setId(currentLopHocId) - Đặt ID của dòng được chọn
       ├─> setTenlophoc(nhập từ EditText)
       ├─> Gọi dao.update(lopHoc) để cập nhật Database
       ├─> Hiển thị Toast: "Đã cập nhật thành công"
       ├─> Reset currentLopHocId = -1
       └─> fillLopHocListView() - Làm mới danh sách

  3. Xóa trắng EditText: edtTenLopHoc.setText("")

NÚT 2: btnThoatLopHoc (Nút THOÁT)
──────────────────────────────────
Hàm xử lý: onClick(View view) - if (view.getId() == R.id.btnThoatLopHoc)
Hành động: Quay lại MainActivity (finish())

┌─────────────────────────────────────────────────────────────────┐
│        SỰ KIỆN CLICK TRÊN DANH SÁCH (LISTVIEW LISTENERS)        │
└─────────────────────────────────────────────────────────────────┘

SỰ KIỆN 1: Click Thường (setOnItemClickListener)
─────────────────────────────────────────────────
Khi người dùng CLICK (NHẤn ngắn) vào một dòng trong ListView:

Luồng xử lý:
  1. Lấy LopHoc tại vị trí được chọn
  2. Đổ dữ liệu vào EditText: edtTenLopHoc.setText(lopHoc.getTenlophoc())
  3. Lưu ID của dòng được chọn: currentLopHocId = lopHoc.getId()
  4. Hiển thị Toast: "Sửa tên lớp rồi nhấn LƯU"

Mục đích: Chuẩn bị chế độ CẬP NHẬT
  - Khi nhấn nút LƯU sau đó, sẽ là cập nhật (vì currentLopHocId != -1)

SỰ KIỆN 2: Nhấn Giữ (setOnItemLongClickListener)
─────────────────────────────────────────────────
Khi người dùng NHẤn GIỮ (long press) vào một dòng trong ListView:

Luồng xử lý:
  1. Lấy LopHoc tại vị trí được nhấn giữ
  2. Tạo LopHocDAO
  3. Gọi dao.delete(lopHoc.getId()) để XÓA khỏi Database
  4. Gọi fillLopHocListView() để cập nhật giao diện
  5. Hiển thị Toast: "Đã xóa: [tên lớp]"
  6. Return true - Báo đã xử lý xong sự kiện

Mục đích: XÓA lớp học khỏi hệ thống

================================================================================
👥 IV. CHI TIẾT: MÀN HÌNH QUẢN LÝ SINH VIÊN (QuanLySinhVienActivity)
================================================================================

┌─────────────────────────────────────────────────────────────────┐
│                     KHỞI TẠO MÀN HÌNH                           │
└─────────────────────────────────────────────────────────────────┘

Các thành phần giao diện:
  - spLopHoc (Spinner): Chọn lớp học
  - edtMaSV (EditText): Mã sinh viên
  - edtHotenSV (EditText): Họ tên sinh viên
  - edtNgaySinhSV (EditText): Ngày sinh (dd/MM/yyyy)
  - lvDanhsachSinhvien (ListView): Danh sách sinh viên
  - btnLuuSinhVien (Button): Nút lưu
  - btnThoatSinhVien (Button): Nút thoát

Khởi tạo:
  1. onCreate() được gọi
  2. setContentView(R.layout.activity_quan_ly_sinhvien)
  3. fillLopHocToSpinner() - Nạp danh sách lớp vào Spinner
  4. Gán sự kiện OnItemSelectedListener cho Spinner:
     - Khi chọn lớp, gọi fillSinhVienToListView()

┌─────────────────────────────────────────────────────────────────┐
│          NÚT BUTTON TRONG MÀN HÌNH QUẢN LÝ SINH VIÊN            │
└─────────────────────────────────────────────────────────────────┘

NÚT 1: btnLuuSinhVien (Nút LƯU)
───────────────────────────────
Hàm xử lý: onClick(View view) - if (view.getId() == R.id.btnLuuSinhVien)

Luồng hoạt động:
  1. Tạo SinhVien: new SinhVien()
  2. Lấy dữ liệu từ các EditText:
     - id = edtMaSV.getText()
     - hoten = edtHotenSV.getText()
     - ngaysinh = DateTimeHelper.toDate(edtNgaySinhSV.getText()) [Chuyển String -> Date]
  3. Lấy ID lớp học từ Spinner: spLopHoc.getSelectedItemPosition()
  4. Kiểm tra trạng thái EditText edtMaSV:

     TRƯỜNG HỢP 1: edtMaSV.isEnabled() == false (Chế độ CẬP NHẬT)
       ├─> Gọi svDAO.update(sv) để cập nhật Database
       ├─> Hiển thị Toast: "Cập nhật thành công"
       ├─> edtMaSV.setEnabled(true) - Mở khóa lại
       └─> fillSinhVienToListView() - Làm mới danh sách

     TRƯỜNG HỢP 2: edtMaSV.isEnabled() == true (Chế độ THÊM MỚI)
       ├─> Gọi svDAO.insert(sv) để thêm vào Database
       ├─> Hiển thị Toast: "Thêm mới thành công"
       └─> fillSinhVienToListView() - Làm mới danh sách

  5. Xóa trắng tất cả EditText

Xử lý lỗi: Nếu định dạng ngày sai -> Toast: "Lỗi định dạng ngày!"

NÚT 2: btnThoatSinhVien (Nút THOÁT)
────────────────────────────────────
Hàm xử lý: onClick(View view) - if (view.getId() == R.id.btnThoatSinhVien)
Hành động: Quay lại MainActivity (finish())

┌─────────────────────────────────────────────────────────────────┐
│              SPINNER - CHỌN LỚP HỌC                              │
└─────────────────────────────────────────────────────────────────┘

SỰ KIỆN: onItemSelected (Khi chọn item trong Spinner)
──────────────────────────────────────────────────────

Luồng hoạt động:
  1. Lấy vị trí item được chọn: pos = spLopHoc.getSelectedItemPosition()
  2. Lấy ID lớp học: lopHocId = lopHocList.get(pos).getId()
  3. Gọi fillSinhVienToListView():
     ├─> Lấy danh sách sinh viên của lớp: svDAO.getAllByLophoc(lopHocId)
     ├─> Tạo adapter và gán cho ListView
     └─> Gán sự kiện OnItemClickListener và OnItemLongClickListener

Mục đích: Hiển thị danh sách sinh viên thuộc lớp được chọn

┌─────────────────────────────────────────────────────────────────┐
│        SỰ KIỆN CLICK TRÊN DANH SÁCH SINH VIÊN (LISTVIEW)       │
└─────────────────────────────────────────────────────────────────┘

SỰ KIỆN 1: Click Thường (setOnItemClickListener)
─────────────────────────────────────────────────
Khi người dùng CLICK (NHẤn ngắn) vào một dòng trong ListView:

Luồng xử lý:
  1. Lấy SinhVien tại vị trí được chọn
  2. Đổ dữ liệu vào EditText:
     - edtMaSV.setText(sv.getId())
     - edtHotenSV.setText(sv.getHoten())
     - edtNgaySinhSV.setText(DateTimeHelper.toString(sv.getNgaysinh()))
  3. Khóa EditText Mã SV: edtMaSV.setEnabled(false)
  4. Hiển thị Toast: "Mời bạn sửa thông tin"

Mục đích: Chuẩn bị chế độ CẬP NHẬT
  - Vì edtMaSV bị khóa, nên sẽ gọi update() khi nhấn nút LƯU

SỰ KIỆN 2: Nhấn Giữ (setOnItemLongClickListener)
─────────────────────────────────────────────────
Khi người dùng NHẤn GIỮ (long press) vào một dòng trong ListView:

Luồng xử lý:
  1. Lấy SinhVien tại vị trí được nhấn giữ
  2. Tạo SinhVienDAO
  3. Gọi dao.delete(sv.getId()) để XÓA khỏi Database
  4. Gọi fillSinhVienToListView() để cập nhật giao diện
  5. Hiển thị Toast: "Đã xóa sinh viên: [tên sinh viên]"
  6. Return true - Báo đã xử lý xong sự kiện

Mục đích: XÓA sinh viên khỏi hệ thống

================================================================================
🏗️ V. LÝ THUYẾT & KIẾN THỨC ĐƯỢC ÁP DỤNG
================================================================================

┌─────────────────────────────────────────────────────────────────┐
│ 1. ANDROID ACTIVITY LIFECYCLE (VÒNG ĐỜI CỦA ACTIVITY)          │
└─────────────────────────────────────────────────────────────────┘

onCreate():
  - Được gọi một lần duy nhất khi Activity được tạo
  - Dùng để khởi tạo giao diện, ánh xạ view, gán sự kiện
  - setContentView() được gọi để nạp layout từ XML

Trong ứng dụng:
  - MainActivity.onCreate(): Nạp activity_main.xml, gán sự kiện button
  - DanhMucLopHocActivity.onCreate(): Nạp layout, gọi fillLopHocListView()
  - QuanLySinhVienActivity.onCreate(): Nạp layout, gọi fillLopHocToSpinner()

┌─────────────────────────────────────────────────────────────────┐
│ 2. EVENT HANDLING (XÁCH LỰ SỰ KIỆN)                             │
└─────────────────────────────────────────────────────────────────┘

View.OnClickListener:
  - Interface để xử lý sự kiện click button
  - Implement onClick(View v) để định nghĩa hành động
  - Gán bằng setOnClickListener(this)

Cách dùng trong ứng dụng:
  1. Lớp implements View.OnClickListener
  2. Override onClick(View view)
  3. Kiểm tra view.getId() để biết button nào được nhấn
  4. Thực hiện hành động tương ứng

┌─────────────────────────────────────────────────────────────────┐
│ 3. INTENT & ACTIVITY TRANSITION (CHUYỂN GIỮA CÁC MÀN HÌNH)     │
└─────────────────────────────────────────────────────────────────┘

Intent:
  - Dùng để chuyển giữa các Activity
  - Có thể truyền dữ liệu qua Intent (Bundle)
  - startActivity(intent) - Khởi động Activity mới
  - finish() - Đóng Activity hiện tại

Ví dụ trong ứng dụng:
  Intent intent = new Intent(MainActivity.this, DanhMucLopHocActivity.class);
  startActivity(intent);

┌─────────────────────────────────────────────────────────────────┐
│ 4. SQLITE DATABASE & DAO PATTERN (CƠ SỞ DỮ LIỆU VÀ TRUY CẬP)   │
└─────────────────────────────────────────────────────────────────┘

SQLiteOpenHelper:
  - Lớp cơ sở để quản lý SQLite Database
  - onCreate(): Tạo bảng lần đầu
  - onUpgrade(): Nâng cấp phiên bản database

DAO (Data Access Object) Pattern:
  - LopHocDAO.java: Xử lý tất cả thao tác với bảng lophocs
  - SinhVienDAO.java: Xử lý tất cả thao tác với bảng sinhviens
  - Cung cấp các phương thức: insert(), update(), delete(), getAll()

Phương thức trong DAO:

  insert(Object):
    - Tạo ContentValues chứa dữ liệu
    - Gọi db.insert(tableName, null, values)
    - Trả về ID của dòng vừa thêm (hoặc -1 nếu thất bại)

  update(Object):
    - Tạo ContentValues chứa dữ liệu cần cập nhật
    - Gọi db.update(tableName, values, where_clause, args)
    - Trả về số dòng bị ảnh hưởng

  delete(ID):
    - Gọi db.delete(tableName, where_clause, args)
    - Trả về số dòng bị xóa

  getAll() hoặc getAllByLophoc(id):
    - Thực thi SQL query
    - Duyệt Cursor để lấy dữ liệu
    - Map dữ liệu vào Object Model
    - Trả về List

Bảng Database:

  lophocs:
    ├─ ID (INTEGER PRIMARY KEY AUTOINCREMENT)
    └─ tenlop (TEXT NOT NULL)

  sinhviens:
    ├─ id (TEXT PRIMARY KEY) - Mã sinh viên do người dùng nhập
    ├─ hoten (TEXT NOT NULL)
    ├─ ngaysinh (TEXT)
    ├─ lophocid (INTEGER)
    └─ FOREIGN KEY (lophocid) -> lophocs(ID)

Khóa ngoại (Foreign Key):
  - lophocid trong sinhviens tham chiếu đến ID trong lophocs
  - Đảm bảo tính toàn vẹn dữ liệu (một sinh viên phải thuộc một lớp)

┌─────────────────────────────────────────────────────────────────┐
│ 5. ADAPTER & LISTVIEW (HIỂN THỊ DANH SÁCH)                      │
└─────────────────────────────────────────────────────────────────┘

BaseAdapter:
  - Lớp trừu tượng để tạo custom adapter
  - Cần implement các phương thức:
    * getCount(): Trả về số lượng item
    * getItem(int): Trả về item tại vị trí
    * getItemId(int): Trả về ID của item
    * getView(int, View, ViewGroup): Tạo/cập nhật view cho item

LopHocAdapter & SinhVienAdapter:
  - Kế thừa BaseAdapter
  - getView(): Nạp layout item từ XML, ánh xạ TextView, đổ dữ liệu
  - View reusable: if(view == null) để tái sử dụng view đã tạo

ListView Listeners:

  OnItemClickListener:
    - Được gọi khi click thường (nhấn ngắn)
    - onItemClick(parent, view, position, id)

  OnItemLongClickListener:
    - Được gọi khi nhấn giữ (long press)
    - onItemLongClick(parent, view, position, id)
    - Return true để báo đã xử lý, false để cho phép xử lý mặc định

┌─────────────────────────────────────────────────────────────────┐
│ 6. SPINNER (DROPDOWN CHỌN LỰA)                                  │
└─────────────────────────────────────────────────────────────────┘

OnItemSelectedListener:
  - onItemSelected(parent, view, position, id): Khi chọn item
  - onNothingSelected(parent): Khi không có item nào được chọn

Phương thức:
  - getSelectedItemPosition(): Lấy vị trí item được chọn
  - getSelectedItem(): Lấy object của item được chọn
  - setAdapter(): Gán adapter cho Spinner

┌─────────────────────────────────────────────────────────────────┐
│ 7. MODEL CLASS & ENCAPSULATION (ĐÓNG GÓI DỮ LIỆU)              │
└─────────────────────────────────────────────────────────────────┘

LopHoc.java:
  - Private fields: id, tenlophoc
  - Getter & Setter: getId(), setId(), getTenlophoc(), setTenlophoc()
  - Constructor mặc định và có tham số

SinhVien.java:
  - Private fields: id, hoten, ngaysinh, lophocid
  - Getter & Setter cho từng field
  - Constructor mặc định và có tham số

Lợi ích:
  - Bảo vệ dữ liệu (encapsulation)
  - Kiểm soát quyền truy cập
  - Dễ bảo trì và mở rộng

┌─────────────────────────────────────────────────────────────────┐
│ 8. DATE & TIME HANDLING (XỬ LÝ NGÀY THÁNG)                     │
└─────────────────────────────────────────────────────────────────┘

SimpleDateFormat:
  - Dùng để chuyển đổi giữa Date và String
  - Pattern: "dd/MM/yyyy"

DateTimeHelper.java:
  - toDate(String): Chuyển String -> Date (dùng khi load từ DB)
  - toString(Date): Chuyển Date -> String (dùng khi hiển thị)

Lý do:
  - Database lưu dữ liệu dạng TEXT
  - Java dùng Object Date
  - Adapter cần String để hiển thị
  - Helper giúp chuyển đổi thống nhất

┌─────────────────────────────────────────────────────────────────┐
│ 9. EXCEPTION HANDLING (XỬ LÝ NỎI LỖI)                           │
└─────────────────────────────────────────────────────────────────┘

try-catch:
  - Bắt exception để tránh crash ứng dụng
  - e.printStackTrace(): In lỗi để debug
  - Toast: Hiển thị thông báo lỗi cho người dùng

Ví dụ:
  try {
    sinhVien.setNgaysinh(DateTimeHelper.toDate(edtNgaySinhSV.getText()));
  } catch (ParseException e) {
    Toast.makeText(this, "Lỗi định dạng ngày!", Toast.LENGTH_SHORT).show();
  }

┌─────────────────────────────────────────────────────────────────┐
│ 10. UI COMPONENTS (CÁC THÀNH PHẦN GIAO DIỆN)                   │
└─────────────────────────────────────────────────────────────────┘

EditText:
  - Ô nhập dữ liệu văn bản
  - getText(): Lấy text hiện tại
  - setText(): Đặt text
  - setEnabled(): Kích hoạt/vô hiệu hóa ô nhập
  - isEnabled(): Kiểm tra trạng thái

Button:
  - Nút nhấn để kích hoạt hành động
  - setOnClickListener(): Gán sự kiện click

ListView:
  - Hiển thị danh sách dữ liệu
  - setAdapter(): Gán adapter
  - setOnItemClickListener(): Xử lý click
  - setOnItemLongClickListener(): Xử lý nhấn giữ

Spinner:
  - Dropdown để chọn từ danh sách
  - setAdapter(): Gán adapter
  - setOnItemSelectedListener(): Xử lý khi chọn
  - getSelectedItemPosition(): Lấy vị trí chọn

TextView:
  - Hiển thị text (read-only)
  - setText(): Đặt text

Toast:
  - Thông báo ngắn hạn tạm thời
  - Toast.makeText(context, message, duration).show()
  - Duration: Toast.LENGTH_SHORT, Toast.LENGTH_LONG

================================================================================
🔄 VI. LUỒNG DỮ LIỆU TỪ ĐẦU ĐẾN CUỐI
================================================================================

THÊM LỚPỌC MỚI:
  Nhập tên lớp -> Nhấn LƯU -> onClick() -> Kiểm tra currentLopHocId == -1
  -> LopHocDAO.insert() -> SQLite insert -> Reload ListView
  -> LopHocAdapter.getView() -> Hiển thị trên ListView

CHỈNH SỬA LỚP HỌC:
  Click dòng trong ListView -> onItemClick() -> Đổ dữ liệu vào EditText
  -> currentLopHocId = ID của dòng được chọn
  -> Nhập lại tên -> Nhấn LƯU -> onClick() -> Kiểm tra currentLopHocId != -1
  -> LopHocDAO.update() -> SQLite update -> Reload ListView

XÓA LỚP HỌC:
  Nhấn giữ dòng trong ListView -> onItemLongClick() -> LopHocDAO.delete()
  -> SQLite delete -> Reload ListView

THÊM SINH VIÊN:
  Chọn lớp (Spinner) -> Nhập thông tin -> Nhấn LƯU
  -> onClick() -> Kiểm tra edtMaSV.isEnabled() == true
  -> Chuyển String ngày thành Date -> SinhVienDAO.insert()
  -> SQLite insert -> Reload ListView

CẬP NHẬT SINH VIÊN:
  Click dòng trong ListView -> onItemClick() -> Đổ dữ liệu vào EditText
  -> Khóa edtMaSV -> Chỉnh sửa thông tin
  -> Nhấn LƯU -> onClick() -> Kiểm tra edtMaSV.isEnabled() == false
  -> SinhVienDAO.update() -> SQLite update -> Reload ListView

XÓA SINH VIÊN:
  Nhấn giữ dòng trong ListView -> onItemLongClick() -> SinhVienDAO.delete()
  -> SQLite delete -> Reload ListView

================================================================================
📋 VII. BẢNG TÓM TẮT NÚT BUTTON & SỰ KIỆN
================================================================================

MÀN HÌNH CHÍNH (MainActivity):
┌────────────────┬──────────┬─────────────────────────────────┐
│ Tên Button     │ ID       │ Hành Động                       │
├────────────────┼──────────┼─────────────────────────────────┤
│ Danh mục Lớp   │ btnDanh- │ Mở DanhMucLopHocActivity        │
│ Học            │ MucLopHoc │                                 │
├────────────────┼──────────┼─────────────────────────────────┤
│ Quản lý Sinh   │ btnQuan- │ Mở QuanLySinhVienActivity       │
│ Viên           │ LySinhVien│                                 │
└────────────────┴──────────┴─────────────────────────────────┘

MÀN HÌNH DANH MỤC LỚP HỌC (DanhMucLopHocActivity):
┌────────────────┬──────────┬─────────────────────────────────┐
│ Tên Button     │ ID       │ Hành Động                       │
├────────────────┼──────────┼─────────────────────────────────┤
│ LƯU            │ btnLuuLo │ Insert hoặc Update lớp học      │
│                │ pHoc     │ (tùy currentLopHocId)           │
├────────────────┼──────────┼─────────────────────────────────┤
│ THOÁT          │ btnThoat │ Quay lại MainActivity           │
│                │ LopHoc   │                                 │
└────────────────┴──────────┴─────────────────────────────────┘

MÀN HÌNH QUẢN LÝ SINH VIÊN (QuanLySinhVienActivity):
┌────────────────┬──────────┬─────────────────────────────────┐
│ Tên Button     │ ID       │ Hành Động                       │
├────────────────┼──────────┼─────────────────────────────────┤
│ LƯU            │ btnLuuSi │ Insert hoặc Update sinh viên    │
│                │ nhVien   │ (tùy edtMaSV.isEnabled())       │
├────────────────┼──────────┼─────────────────────────────────┤
│ THOÁT          │ btnThoat │ Quay lại MainActivity           │
│                │ SinhVien │                                 │
└────────────────┴──────────┴─────────────────────────────────┘

SỰ KIỆN LISTVIEW:
┌───────────────┬──────────────┬──────────────────────────────┐
│ Kiểu Sự Kiện  │ Hành Động    │ Hàm Xử Lý                   │
├───────────────┼──────────────┼──────────────────────────────┤
│ Click thường  │ Chuẩn bị     │ onItemClick()               │
│ (1 lần)       │ chế độ sửa    │                             │
├───────────────┼──────────────┼──────────────────────────────┤
│ Nhấn giữ      │ Xóa dữ liệu  │ onItemLongClick()           │
│ (long press)  │              │                             │
└───────────────┴──────────────┴──────────────────────────────┘

================================================================================
📌 VIII. ĐIỀU KHIỂN CỦA TRẠNG THÁI CHẾ ĐỘ (Phân biệt THÊM vs SỬA)
================================================================================

MÀN HÌNH DANH MỤC LỚP:
  Biến điều khiển: currentLopHocId (int)

  ├─ currentLopHocId = -1 (Mặc định) -> Chế độ THÊM MỚI
  │   └─ Khi nhấn LƯU: Gọi insert()
  │
  └─ currentLopHocId != -1 -> Chế độ CẬP NHẬT (sau khi click một dòng)
     └─ Khi nhấn LƯU: Gọi update(currentLopHocId)

MÀN HÌNH QUẢN LÝ SINH VIÊN:
  Biến điều khiển: edtMaSV.isEnabled() (boolean)

  ├─ edtMaSV.isEnabled() = true (Mặc định) -> Chế độ THÊM MỚI
  │   └─ Khi nhấn LƯU: Gọi insert()
  │
  └─ edtMaSV.isEnabled() = false -> Chế độ CẬP NHẬT (sau khi click một dòng)
     └─ Khi nhấn LƯU: Gọi update()

Lý do sử dụng edtMaSV.isEnabled() làm cách phân biệt:
  - Vì Mã Sinh Viên (ID) không nên sửa, nên khóa nó khi chỉnh sửa
  - Việc khóa/mở khóa cũng làm rõ cho người dùng là đang ở chế độ nào

================================================================================
🔐 IX. BẢNG MAPPING: ID VIEW - HÀNH ĐỘNG
================================================================================

┌───────────────────────────────────────────────────────────────────┐
│ LISTVIEW / SPINNER CALLBACK MAPPING                               │
└───────────────────────────────────────────────────────────────────┘

DanhMucLopHocActivity:
  ListView lvDanhSachLopHoc
  ├─ onClick (click thường):
  │  └─> Đổ dữ liệu vào EditText, set currentLopHocId, chế độ sửa
  │
  └─ onLongClick (nhấn giữ):
     └─> Xóa khỏi Database

QuanLySinhVienActivity:
  Spinner spLopHoc
  ├─ onItemSelected:
  │  └─> Load sinh viên của lớp được chọn
  │
  ListView lvDanhsachSinhvien
  ├─ onClick (click thường):
  │  └─> Đổ dữ liệu vào EditText, khóa edtMaSV, chế độ sửa
  │
  └─ onLongClick (nhấn giữ):
     └─> Xóa khỏi Database

================================================================================
✅ X. TÓM TẮT CÁC KHÁI NIỆM CHÍNH
================================================================================

1. ARCHITECTURE PATTERN:
   - MVC (Model-View-Controller): Tách biệt logic, giao diện, dữ liệu
   - DAO (Data Access Object): Tách biệt code database từ business logic

2. LIFECYCLE:
   - Android Activity Lifecycle: onCreate() -> onStart() -> onResume() -> ...
   - Biết khi nào khởi tạo giao diện, khi nào load dữ liệu

3. EVENT-DRIVEN PROGRAMMING:
   - Listener: Lắng nghe và phản ứng với sự kiện user
   - onClick, onItemClick, onItemLongClick, onItemSelected

4. DATABASE OPERATIONS (CRUD):
   - Create (Insert): Thêm dữ liệu mới
   - Read (Select): Lấy dữ liệu từ DB
   - Update: Cập nhật dữ liệu hiện có
   - Delete: Xóa dữ liệu

5. STATE MANAGEMENT:
   - Kiểm tra biến trạng thái (currentLopHocId, isEnabled()) để quyết định hành động
   - Giúp phân biệt giữa THÊM MỚI và CẬP NHẬT

6. DATA BINDING:
   - Ánh xạ View từ XML -> Java (findViewById)
   - Đổ dữ liệu từ Object -> View (setText, setAdapter)
   - Lấy dữ liệu từ View -> Object (getText)

7. ADAPTER PATTERN:
   - Chuyển đổi dữ liệu từ một định dạng (List) sang định dạng khác (View)
   - Tái sử dụng View để tiết kiệm memory

8. FOREIGN KEY CONSTRAINT:
   - Đảm bảo tính toàn vẹn dữ liệu (Sinh viên phải thuộc một lớp)
   - Tự động xóa sinh viên nếu xóa lớp (nếu cấu hình ON DELETE CASCADE)

================================================================================
Ngày phân tích: 06/04/2026
Phiên bản ứng dụng: 1.0
================================================================================

================================================================================
🧩 XI. PHẦN BỔ SUNG TRẢ LỜI NHANH THEO YÊU CẦU
================================================================================

1. BÀI TẬP CÓ MẤY BƯỚC?
   Nếu tính theo luồng màn hình chính, bài này có 3 bước chính:

   Bước 1: Vào `MainActivity`
     - Hiển thị 2 nút: Danh mục Lớp học và Quản lý Sinh Viên.
     - Người dùng chọn 1 chức năng để đi tiếp.

   Bước 2: Chuyển sang màn hình chức năng
     - `DanhMucLopHocActivity`: quản lý lớp học.
     - `QuanLySinhVienActivity`: quản lý sinh viên.

   Bước 3: Thực hiện thao tác dữ liệu
     - Thêm mới, cập nhật, xóa, và load lại danh sách từ SQLite.

2. LAYOUT BÀI SỬ DỤNG LÀ GÌ?
   Ứng dụng sử dụng nhiều loại layout khác nhau:

   - `activity_main.xml`:
     + Dùng `ConstraintLayout` làm layout gốc.
     + Bên trong có các `Button` và `ImageView`.

   - `activity_danh_muc_lop_hoc.xml`:
     + Dùng `LinearLayout` làm layout gốc.
     + Bố cục theo chiều dọc, bên trong có `EditText`, `Button`, `ListView`.

   - `activity_quan_ly_sinhvien.xml`:
     + Dùng `ConstraintLayout` làm layout gốc.
     + Bên trong có một `LinearLayout` chứa `Spinner`, `EditText`, `Button`, `ListView`.

   - Layout item của danh sách:
     + `layout_danh_muc_lop_hoc_items.xml` và `layout_sinhvien_items.xml`
     + Thường dùng `LinearLayout` để hiển thị từng dòng dữ liệu trong `ListView`.

3. KHI CÓ SỰ KIỆN THAY ĐỔI THÌ HÀM NÀO PHỤ TRÁCH?
   Tùy loại sự kiện thay đổi mà sẽ có hàm xử lý khác nhau:

   - Thay đổi khi nhấn nút:
     + Hàm `onClick(View view)` phụ trách.
     + Ví dụ: bấm LƯU, THOÁT, mở màn hình mới.

   - Thay đổi khi chọn item trong `Spinner`:
     + Hàm `onItemSelected(AdapterView<?> adapterView, View view, int i, long l)` phụ trách.
     + Trong bài này, nó dùng để load danh sách sinh viên theo lớp được chọn.

   - Thay đổi khi chọn 1 dòng trong `ListView`:
     + Hàm `onItemClick(...)` phụ trách.
     + Mục đích là đổ dữ liệu lên form để sửa.

   - Thay đổi khi nhấn giữ 1 dòng trong `ListView`:
     + Hàm `onItemLongClick(...)` phụ trách.
     + Mục đích là xóa dữ liệu.

4. KẾT LUẬN NGẮN
   - Luồng chính của bài xoay quanh 3 màn hình/bước.
   - Layout được dùng chủ yếu là `ConstraintLayout` và `LinearLayout`.
   - Sự kiện thay đổi giao diện và dữ liệu được xử lý bởi các hàm listener như `onClick()`, `onItemSelected()`, `onItemClick()`, `onItemLongClick()`.

