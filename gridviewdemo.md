PHAN TICH LUONG CHAY VA KIEN THUC AP DUNG - GRIDVIEWDEMO

1. Tong quan du an
- Day la ung dung Android viet bang Java.
- Man hinh chinh la `MainActivity`.
- UI chinh dung `GridView` de hien thi danh sach ky tu A-Z.
- Du an khong co nut `Button` nao trong layout hien tai, nen khong co luong "bam nut -> goi ham" cu the. Tat ca du lieu duoc gan vao `GridView` ngay trong `onCreate()`.

2. Luong chay cua ung dung
- Khi ung dung duoc mo, Android se doc `AndroidManifest.xml`.
- `MainActivity` duoc khai bao la activity khoi dong (co `MAIN` va `LAUNCHER`).
- He thong goi `MainActivity.onCreate(Bundle savedInstanceState)`.
- Trong `onCreate()`:
  + Goi `super.onCreate(savedInstanceState)` de khoi tao lop cha.
  + Goi `EdgeToEdge.enable(this)` de mo che do giao dien sat canh man hinh.
  + Goi `setContentView(R.layout.activity_main)` de gan giao dien tu file XML.
  + Tao mang `arrayName` chua cac chu cai A den Z.
  + Tao `ArrayAdapter` de chuyen du lieu tu mang sang tung item hien thi.
  + Tim `GridView` bang `findViewById(R.id.gvTen)`.
  + Goi `gvTen.setAdapter(adapter)` de do du lieu len GridView.
  + Gan `ViewCompat.setOnApplyWindowInsetsListener(...)` de xu ly padding theo thanh he thong (status bar, navigation bar).
- Sau do man hinh hien thi 26 chu cai trong GridView, moi cot 4 item theo thuoc tinh `android:numColumns="4"`.

3. Neu ban hoi "bam nut nao goi ham nao?"
- Trong code hien tai khong co `Button` va khong co `setOnClickListener()`.
- Vi vay khong co ham xu ly su kien bam nut.
- Neu sau nay them nut, thuong se viet:
  + `button.setOnClickListener(...)`
  + Hoac khai bao `android:onClick` trong XML.
- Khi do moi nut se goi mot ham rieng nhu `onAddClick()`, `onDeleteClick()`, ... tuy ban cai dat.

4. Cac kien thuc/luyen tap ky thuat ap dung trong code
- Activity lifecycle:
  + `MainActivity` ke thua `AppCompatActivity`.
  + `onCreate()` la noi khoi tao giao dien va logic ban dau.
- XML layout:
  + Giao dien duoc dinh nghia trong `activity_main.xml`.
  + Su dung `ConstraintLayout` lam layout goc.
- GridView:
  + La component hien thi du lieu theo dang luoi.
  + Hien tai grid co 4 cot.
- Adapter pattern:
  + `ArrayAdapter` la cau noi giua mang du lieu va UI.
  + Adapter chiu trach nhiem tao tung view item cho GridView.
- Resource system:
  + Su dung `R.layout.activity_main`, `R.id.gvTen`.
  + Android quan ly tai nguyen thong qua thu muc `res`.
- WindowInsets / Edge-to-edge:
  + `EdgeToEdge.enable(this)` giup UI co the ve sat cac canh man hinh.
  + `ViewCompat.setOnApplyWindowInsetsListener(...)` giup tinh padding an toan, tranh bi che boi status bar/navigation bar.
- Java co ban:
  + Khai bao mang chuoi.
  + Tao doi tuong `ArrayAdapter`.
  + Su dung `findViewById()`.

5. Giai thich tung dong logic chinh trong `MainActivity`
- `setContentView(...)`: nap layout XML vao activity.
- `String[] arrayName = {...}`: tao nguon du lieu.
- `new ArrayAdapter(...)`: chuyen mang thanh danh sach co the hien thi.
- `gvTen.setAdapter(adapter)`: noi adapter voi GridView.
- `ViewCompat.setOnApplyWindowInsetsListener(...)`: xu ly khoang cach giao dien theo he thong.

6. Ket luan
- Luong chinh cua app la: mo ung dung -> `MainActivity.onCreate()` -> nap giao dien -> tao du lieu -> gan adapter vao `GridView` -> hien thi danh sach chu cai.
- App hien tai la app hien thi du lieu co ban, khong co xu ly su kien bam nut.
- Kien thuc chinh duoc ap dung: Activity, XML layout, GridView, Adapter, resource, va xu ly Insets/Edge-to-edge.

7. Bai nay co may buoc de lam?
- Co the chia thanh **4 buoc chinh**:
  1. Tao giao dien trong file XML (`activity_main.xml`).
  2. Tao du lieu trong `MainActivity` (mang chu cai A-Z).
  3. Tao `ArrayAdapter` de gan du lieu vao `GridView`.
  4. Bat `GridView` hien thi du lieu va xu ly canh le/giao dien he thong neu can.

8. Layout bai su dung la layout gi?
- Layout goc cua bai la **`ConstraintLayout`**.
- Ben trong `ConstraintLayout` co mot `GridView` dung de hien thi danh sach chu cai.
- `GridView` duoc dat `android:numColumns="4"` nen moi hang co 4 cot.

9. Neu co su kien thay doi thi ham nao phu trach?
- Trong code hien tai **khong co su kien bam nut** hoac su kien thay doi du lieu nhu `setOnItemClickListener()`.
- Ham dang phu trach xu ly callback lien quan den giao dien la:
  - `ViewCompat.setOnApplyWindowInsetsListener(...)`
- Ham nay xu ly khi co thay doi ve **window insets** (vi du: status bar, navigation bar, padding an toan cua man hinh).
- Neu sau nay ban them su kien bam item/chuot, thi thuong se can cac ham nhu:
  - `setOnItemClickListener()`
  - `setOnClickListener()`
  - Hoac mot ham xu ly rieng do ban dat ten.

10. Tom tat ngan gon de nop bai
- Bai nay lam theo 4 buoc: tao XML, tao du lieu, tao adapter, gan adapter vao `GridView`.
- Layout su dung la `ConstraintLayout` chua `GridView`.
- Su kien thay doi giao dien hien tai do `ViewCompat.setOnApplyWindowInsetsListener(...)` phu trach, con app chua co xu ly su kien bam nut.
