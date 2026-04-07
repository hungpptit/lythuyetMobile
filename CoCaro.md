PHÂN TÍCH LUỒNG HOẠT ĐỘNG VÀ CÁC NÚT BUTTON TRONG APP TIC TAC TOE

1) Điểm vào của ứng dụng
- App khởi động từ `MainActivity`.
- Trong `AndroidManifest.xml`, `MainActivity` được khai báo là màn hình LAUNCHER với intent-filter `MAIN` và `LAUNCHER`.
- Khi mở app, hệ thống gọi vòng đời `onCreate()` của `MainActivity`.

2) Luồng chạy khi mở màn hình
- `onCreate()` gọi `setContentView(R.layout.activity_main)` để nạp giao diện từ file `activity_main.xml`.
- Sau đó dùng `findViewById(...)` để ánh xạ các nút:
  - `bt1` -> `button`
  - `bt2` -> `button2`
  - `bt3` -> `button3`
  - `bt4` -> `button4`
  - `bt5` -> `button5`
  - `bt6` -> `button6`
  - `bt7` -> `button7`
  - `bt8` -> `button8`
  - `bt9` -> `button10`
  - `btPlayAgain` -> `button11`
  - `txtShowresult` -> `textView2`
- Nút `btPlayAgain` được gắn `setOnClickListener(...)` để xử lý sự kiện khi bấm.

3) Button nào gọi hàm nào?
A. 9 ô của bàn cờ
- Các nút `button`, `button2`, `button3`, `button4`, `button5`, `button6`, `button7`, `button8`, `button10` trong XML đều có:
  - `android:onClick="btClick"`
- Nghĩa là khi người dùng bấm một ô bất kỳ, hệ thống sẽ gọi hàm:
  - `public void btClick(View view)`

B. Nút chơi lại
- Nút `button11` không dùng `android:onClick` mà được xử lý bằng `setOnClickListener(...)` trong `onCreate()`.
- Khi bấm, nó gọi đoạn code trong `OnClickListener.onClick()` và nếu trò chơi đã bắt đầu thì gọi tiếp hàm:
  - `PlayAgain()`

4) Luồng xử lý khi bấm một ô
- `btClick(View view)` được gọi.
- Hàm kiểm tra:
  - Nếu đã có người thắng (`Winer != -1`) hoặc chưa bắt đầu game (`startGame == 0`) thì thoát ngay.
- Sau đó ép `view` thành `Button`:
  - `Button btSelected = (Button) view;`
- Lấy ID của nút được bấm để xác định ô nào trên bàn cờ.
- Ánh xạ ID sang số ô 1 đến 9:
  - `button` -> 1
  - `button2` -> 2
  - `button3` -> 3
  - `button4` -> 4
  - `button5` -> 5
  - `button6` -> 6
  - `button7` -> 7
  - `button8` -> 8
  - `button10` -> 9
- Sau đó gọi:
  - `PlayGame(CellID, btSelected)`

5) Luồng xử lý trong `PlayGame(...)`
- Hàm này quyết định lượt chơi theo biến `ActivePlayer`.
- Nếu `ActivePlayer == 1`:
  - Hiển thị chữ `X`
  - Đổi nền nút sang `round_button`
  - Tô màu nền xanh lá (`Color.GREEN`)
  - Đổi màu chữ thành đỏ (`Color.RED`)
  - Thêm ô đó vào `Player1`
  - Chuyển lượt sang người 2 (`ActivePlayer = 2`)
- Nếu `ActivePlayer == 2`:
  - Hiển thị chữ `0`
  - Đổi nền nút sang `round_button`
  - Tô màu nền xanh dương (`Color.BLUE`)
  - Đổi màu chữ thành trắng
  - Thêm ô đó vào `Player2`
  - Chuyển lượt sang người 1 (`ActivePlayer = 1`)
- Sau khi đánh xong:
  - `btSelected.setEnabled(false)` để khóa ô đó, không cho bấm lại
  - Gọi `CheckWiner()` để kiểm tra thắng/hòa

6) Luồng kiểm tra thắng trong `CheckWiner()`
- Hàm kiểm tra tất cả các tổ hợp thắng của cờ caro:
  - Hàng ngang: 1-2-3, 4-5-6, 7-8-9
  - Hàng dọc: 1-4-7, 2-5-8, 3-6-9
  - Đường chéo: 1-5-9, 3-5-7
- Kiểm tra cho `Player1` trước.
  - Nếu đúng, `Winer = 1`
- Sau đó kiểm tra cho `Player2`.
  - Nếu đúng, `Winer = 2`
- Nếu đã có người thắng (`Winer != -1`):
  - Hiện `txtShowresult`
  - Hiển thị thông báo:
    - `Player 1 thắng !` hoặc `Player 2 thắng !`
- Nếu chưa ai thắng nhưng đã đi đủ 9 ô:
  - Hiện `txtShowresult`
  - Hiển thị `Hòa!`

7) Luồng khi bấm nút Chơi lại
- Nút `button11` có nhãn `Bắt Đầu` trong XML, nhưng trong code được gắn chức năng chơi lại.
- Khi bấm:
  - Nếu `startGame == 1` thì gọi `PlayAgain()`
  - Đổi chữ nút thành `Chơi lại`
  - Gán `startGame = 1`
- Hàm `PlayAgain()` thực hiện reset:
  - `Winer = -1`
  - `ActivePlayer = 1`
  - Xóa dữ liệu 2 mảng `Player1` và `Player2`
  - Ẩn `txtShowresult`
  - Lấy toàn bộ 9 nút bàn cờ vào mảng `bts`
  - Với mỗi nút:
    - Xóa text
    - Bật lại trạng thái `enabled`
    - Gán lại background `round_button`
    - Đổi màu nền về xám mặc định

8) Tóm tắt luồng hoạt động tổng quát
- Mở app -> `MainActivity.onCreate()`
- Giao diện được nạp từ `activity_main.xml`
- Người dùng bấm vào 1 ô bàn cờ
- XML gọi `btClick(View)`
- `btClick()` xác định ô nào được bấm rồi gọi `PlayGame()`
- `PlayGame()` ghi nhận nước đi, đổi giao diện, khóa ô, chuyển lượt
- `CheckWiner()` kiểm tra thắng/hòa
- Nếu hết ván, bấm nút `Bắt Đầu/Chơi lại` để gọi `PlayAgain()` và reset bàn cờ

9) Các kiến thức / lý thuyết được áp dụng trong code
A. Vòng đời Activity
- `MainActivity` kế thừa `AppCompatActivity`.
- Dùng `onCreate()` để khởi tạo giao diện và biến.

B. Ánh xạ view (View Binding thủ công bằng `findViewById`)
- Code dùng `findViewById()` để lấy các `Button`, `TextView` từ XML.
- Đây là cách liên kết giữa Java code và giao diện Android.

C. Xử lý sự kiện (Event Handling)
- Có 2 kiểu:
  - `android:onClick="btClick"` trong XML
  - `setOnClickListener(...)` trong Java
- Đây là kiến thức cốt lõi của lập trình giao diện Android.

D. Ép kiểu (Casting)
- `View` được ép sang `Button` để thao tác trực tiếp với nút vừa bấm.

E. Quản lý trạng thái game bằng biến và cấu trúc dữ liệu
- `Winer`, `startGame`, `ActivePlayer` dùng để lưu trạng thái hiện tại.
- `ArrayList<Integer> Player1` và `Player2` dùng để lưu các ô đã đánh.

F. Điều kiện rẽ nhánh
- Dùng `if / else if / else` để:
  - kiểm tra lượt chơi
  - kiểm tra thắng/hòa
  - kiểm tra có được chơi tiếp hay không

G. Kiểm tra chiến thắng bằng tập hợp tổ hợp
- Mỗi người chơi được kiểm tra theo các tổ hợp thắng chuẩn của Tic Tac Toe.
- Đây là cách duyệt điều kiện thủ công, rõ ràng và dễ hiểu cho bài tập cơ bản.

H. Thao tác với giao diện người dùng
- Đổi text của nút bằng `setText()`
- Đổi màu bằng `setBackgroundTintList()` và `setTextColor()`
- Khóa/mở nút bằng `setEnabled()`
- Ẩn/hiện `TextView` bằng `setVisibility()`

I. Tài nguyên Android (Resources)
- `round_button.xml` là drawable hình oval dùng làm nền cho các ô bàn cờ.
- `activity_main.xml` là layout chính.
- `strings.xml`, `themes.xml` là nơi lưu chuỗi và giao diện chủ đề.

J. Bố cục giao diện
- Dùng `TableLayout` và `TableRow` để tạo bố cục 3x3 cho bàn cờ.
- Cách này phù hợp cho giao diện dạng lưới đơn giản.

K. Lập trình hướng đối tượng
- `MainActivity` là một lớp, kế thừa từ `AppCompatActivity`.
- Các hàm như `PlayGame`, `CheckWiner`, `PlayAgain` là các hành vi (methods) của lớp.

10) Ghi chú nhỏ về code hiện tại
- Ô thứ 9 trên XML dùng ID `button10` thay vì `button9`.
- Biến `Winer` đang đặt tên theo kiểu viết sai chính tả của "Winner", nhưng vẫn hoạt động bình thường.
- Nút `button11` ban đầu ghi `Bắt Đầu`, sau khi bấm lần đầu sẽ đổi sang `Chơi lại`.

11) Bổ sung theo yêu cầu: các bước làm bài, layout sử dụng và hàm xử lý sự kiện
- Bài Tic Tac Toe này có thể tóm tắt thành 5 bước chính:
  1. Khởi tạo màn hình và ánh xạ các view trong `onCreate()`.
  2. Người dùng bấm vào một ô của bàn cờ.
  3. `btClick(View)` nhận sự kiện và xác định ô vừa bấm.
  4. `PlayGame(...)` cập nhật lượt chơi, giao diện, rồi gọi `CheckWiner()` để kiểm tra thắng/hòa.
  5. Nếu muốn chơi lại thì bấm nút `button11` để gọi `PlayAgain()` và reset bàn cờ.
- Layout sử dụng trong bài là:
  - `ConstraintLayout` làm layout cha ngoài cùng.
  - Bên trong dùng `TableLayout` và `TableRow` để tạo bàn cờ 3x3.
- Khi có sự kiện thay đổi thì hàm phụ trách chính là:
  - `btClick(View view)` đối với các ô của bàn cờ (`android:onClick`).
  - `OnClickListener.onClick()` của `button11` đối với nút bắt đầu/chơi lại.
  - Sau đó `PlayGame(...)` là hàm cập nhật trạng thái game, còn `CheckWiner()` là hàm kiểm tra kết quả sau mỗi nước đi.

