PHAN TICH LUONG HOAT DONG DU AN ViewPaperNNavigation
Ngay phan tich: 2026-04-06

1) Tong quan hien trang code
- App co 1 Activity chinh: MainActivity.
- Co 3 Fragment: FirstFragment, SecondFragment, ThirdFragment.
- Manifest dat MainActivity la man hinh khoi dong (LAUNCHER).
- Layout hien tai rat co ban, chua co ViewPager, chua co BottomNavigation, chua co Button.

2) Luong khoi dong va luong hoat dong hien tai
B1. Nguoi dung mo app.
B2. Android doc AndroidManifest.xml va tim Activity co intent-filter MAIN + LAUNCHER.
B3. He thong tao MainActivity va goi onCreate(...).
B4. Trong MainActivity.onCreate:
    - goi super.onCreate(savedInstanceState)
    - goi EdgeToEdge.enable(this)
    - goi setContentView(R.layout.activity_main)
    - gan ViewCompat.setOnApplyWindowInsetsListener cho view id "main"
      de set padding theo system bars (status bar, navigation bar)
B5. Man hinh hien tai chi la 1 ConstraintLayout rong, chua add fragment nao vao UI.
=> Ket qua: app chay len duoc, nhung chua co noi dung tuong tac tren man hinh.

3) Cac button va ham duoc goi khi an
- Hien tai KHONG co Button nao trong:
  + activity_main.xml
  + fragment_first.xml
  + fragment_second.xml
  + fragment_third.xml
- Trong code Java cung KHONG co setOnClickListener(...) hoac ham xu ly onClick.

=> Vi vay: khong co luong "an nut -> goi ham" trong phien ban hien tai.

4) Luong cua Fragment (neu duoc su dung)
Moi fragment (First/Second/Third) dang theo template mac dinh:
- newInstance(param1, param2): tao fragment + dong goi tham so vao Bundle.
- onCreate(...): doc tham so tu getArguments().
- onCreateView(...): inflate layout fragment_*.

Luu y quan trong:
- Cac fragment chi duoc "dinh nghia class", nhung chua duoc gan vao Activity (khong thay FragmentTransaction, khong thay NavHostFragment, khong thay ViewPager2 adapter).
- Nen thuc te runtime hien tai, cac fragment nay chua chac da duoc hien thi.

5) Ly thuyet/kien thuc Android da ap dung trong code
5.1 Activity lifecycle (co ban)
- onCreate la diem khoi tao UI va du lieu ban dau cho Activity.
- setContentView lien ket file XML voi man hinh runtime.

5.2 Fragment architecture (co ban)
- Fragment la thanh phan UI tai su dung duoc ben trong Activity.
- Mau newInstance + Bundle giup truyen du lieu vao fragment an toan hon viec dung constructor co tham so.

5.3 XML layout system
- UI duoc mo ta bang XML (ConstraintLayout/FrameLayout), tach biet giao dien va logic Java.

5.4 Edge-to-Edge + WindowInsets
- EdgeToEdge.enable(this) cho phep app ve sat mep man hinh.
- OnApplyWindowInsetsListener dung de them padding tranh UI bi de len status/navigation bar.

5.5 Manifest & app entry point
- AndroidManifest quy dinh thanh phan app va diem vao khoi dong.
- MAIN + LAUNCHER quyet dinh icon app mo Activity nao dau tien.

6) Ket luan nhanh
- Code hien tai la bo khung ban dau cua app Android dung Activity + Fragment.
- Chua co luong dieu huong ViewPager/Navigation va chua co button click handling.
- Neu muon co luong "an nut goi ham" can bo sung widget Button trong XML va setOnClickListener trong Java/Kotlin, hoac dung Navigation Component/ViewPager2 + adapter.

7) Bai tap nay co may buoc lam va cac buoc do la gi
De phan tich/lam bai cho du an nay, co the chia thanh 4 buoc chinh:
- Buoc 1: Xac dinh diem vao ung dung trong `AndroidManifest.xml`.
  + Tim `MainActivity` co `MAIN` + `LAUNCHER`.
- Buoc 2: Kiem tra `MainActivity` de biet app khoi tao giao dien nhu the nao.
  + `onCreate(...)` goi `setContentView(...)` va gan cac xu ly he thong can ban.
- Buoc 3: Kiem tra 3 `Fragment` de biet moi man hinh con nap layout nao.
  + `FirstFragment` nap `fragment_first.xml`.
  + `SecondFragment` nap `fragment_second.xml`.
  + `ThirdFragment` nap `fragment_third.xml`.
- Buoc 4: Xac dinh co hay khong co xu ly su kien.
  + Neu co button/listener/navigation thi se tim ham xu ly su kien.
  + Trong source hien tai chua co button va chua co ham chuyen trang.

8) Layout bai dang su dung la layout gi
- Layout chinh cua Activity: `ConstraintLayout` trong `activity_main.xml`.
  + Day la layout container co ban de lam khung man hinh chinh.
- Layout cua cac Fragment: `FrameLayout` trong:
  + `fragment_first.xml`
  + `fragment_second.xml`
  + `fragment_third.xml`
- Nghia la:
  + Activity dung `ConstraintLayout` lam nen.
  + Moi Fragment chi la mot `FrameLayout` rong de lam khung giao dien rieng.

9) Khi co su kien thay doi thi ham nao phu trach
- Trong code hien tai, khong co su kien thay doi do nguoi dung an button, vi khong co button va khong co `setOnClickListener(...)`.
- Su kien thay doi dang co trong project chi la su kien window inset/he thong, va no do:
  + `ViewCompat.setOnApplyWindowInsetsListener(...)` trong `MainActivity.onCreate(...)` phu trach.
  + Ham callback nay nhan `insets`, tinh `systemBars`, va cap padding cho view `main`.
- Neu xet theo vong doi giao dien cua Fragment thi:
  + `onCreate(...)` phu trach khoi tao du lieu/nhan tham so.
  + `onCreateView(...)` phu trach nap layout vao giao dien.
- Neu sau nay ban them button hoac chuyen trang:
  + ham phu trach se la `setOnClickListener(...)`, hoac callback cua `ViewPager2`, hoac navigation action tuy cach cai dat.

10) Tom tat ngan de ghi vao bai lam
- App hien tai moi co khung Activity + Fragment.
- Layout su dung la `ConstraintLayout` cho Activity va `FrameLayout` cho Fragment.
- Chua co button click, chua co xu ly chuyen trang.
- Ham dang xu ly su kien thay doi hien tai la `setOnApplyWindowInsetsListener(...)`.

