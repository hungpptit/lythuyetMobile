PHAN TICH LUONG HOAT DONG VA CAC NUT BUTTON - DU AN DemoLesson5

1) TONG QUAN LUONG APP
- Diem vao app: MainActivity (duoc khai bao LAUNCHER trong AndroidManifest.xml).
- Khi MainActivity mo len, onCreate() chay theo thu tu:
  + setContentView(activity_main)
  + init() de anh xa view
  + checkLogin() de kiem tra da dang nhap truoc do hay chua
  + gan su kien click cho nut Login
- Neu checkLogin() doc SharedPreferences thay key login = "true" thi app di thang sang MainActivity2.
- Neu chua login, nguoi dung o man hinh dang nhap (MainActivity) va bam Login de xu ly dang nhap.

2) CAC NUT BUTTON/KHI NHAN GOI HAM NAO
A. Man hinh MainActivity (layout: activity_main.xml)
- Nut Login (id: login_btn)
  + Duoc gan listener tai MainActivity.onCreate(): btnLogin.setOnClickListener(...)
  + Khi bam se vao ham onClick(View view) cua listener nay.
  + Xu ly trong onClick:
    1. Kiem tra username == "admin" va password == "123456"
    2. Neu dung va checkbox rememberMe duoc tick:
       - Luu SharedPreferences file "login_check", key "login" = "true"
    3. Tao Intent(MainActivity -> MainActivity2) va startActivity(intent)
    4. Neu sai thong tin: hien Toast "Vui long nhap lai mat khau"

- CheckBox Remember me (id: rememberMe)
  + Khong co listener rieng.
  + Chi duoc doc trang thai bang rememberMe.isChecked() khi bam nut Login.

- ImageView facebook_btn va google_btn
  + Hien tai chi la UI, CHUA duoc gan onClickListener trong code Java.

B. Man hinh MainActivity2 (layout: activity_main_2.xml)
- Nut Logout (id: logout_btn)
  + Duoc gan listener tai MainActivity2.onCreate(): logout.setOnClickListener(...)
  + Khi bam se vao onClick(View view):
    1. Mo SharedPreferences "login_check"
    2. editor.clear() de xoa du lieu login da luu
    3. editor.commit()
    4. finish() de dong MainActivity2, quay ve Activity truoc trong back stack

- Nut Thoat (id: logout_exit)
  + Duoc gan listener tai MainActivity2.onCreate(): btnThoat.setOnClickListener(...)
  + Khi bam se vao onClick(View view):
    1. startActivity(Intent(MainActivity2 -> MainActivity))
    2. Tao Intent ACTION_MAIN + CATEGORY_HOME de dua app ve man hinh Home
    3. finish() dong MainActivity2

3) SO DO LUONG CHINH
- Khoi dong app -> MainActivity.onCreate()
  -> checkLogin()
    -> neu login=true: mo MainActivity2
    -> neu khong: o lai MainActivity
- Tai MainActivity:
  -> bam Login + dung tai khoan
    -> (co the luu remember me)
    -> mo MainActivity2
  -> bam Login + sai tai khoan
    -> hien Toast bao loi
- Tai MainActivity2:
  -> bam Logout
    -> xoa trang thai dang nhap
    -> finish() (ve man hinh truoc)
  -> bam Thoat
    -> dieu huong MainActivity
    -> dua app ve Home
    -> finish()

4) LY THUYET/KIEN THUC DUOC AP DUNG TRONG CODE
- Activity va vong doi co ban
  + Ung dung dang theo mo hinh nhieu Activity (MainActivity, MainActivity2).
  + onCreate() la diem khoi tao UI, bind view, gan su kien.

- Event handling (bat su kien click)
  + Su dung setOnClickListener cho Button.
  + Moi listener co ham callback onClick(View view) de xu ly logic khi nguoi dung bam nut.

- Intent de dieu huong man hinh
  + Intent tu MainActivity sang MainActivity2: dieu huong noi bo trong app.
  + Intent ACTION_MAIN + CATEGORY_HOME: dua ung dung ra man hinh Home cua he thong.

- SharedPreferences de luu du lieu nho, don gian
  + getSharedPreferences("login_check", MODE_PRIVATE) tao/mo bo luu cuc bo.
  + Luu key-value qua Editor (putString, apply/commit).
  + checkLogin() doc gia tri de auto bo qua man hinh login.

- Kiem tra input don gian
  + So sanh chuoi username/password theo gia tri hard-code.
  + Neu sai thi thong bao bang Toast.

- Anh xa View thu cong
  + Su dung findViewById de gan id trong XML vao bien Java.

5) NHAN XET THUC TE
- Co mismatch nho trong thong bao loi: sai ca username/password nhung message noi ve mat khau.
- Dung editor.apply() o MainActivity, nhung editor.commit() o MainActivity2 (ca 2 deu hop le, nhung nen thong nhat cach dung).
- Tai khoan/mat khau dang hard-code; trong app that nen xu ly qua API/DB va ma hoa bao mat.
- Nut social login (facebook/google) chua co xu ly, chi la phan giao dien.

Tai lieu nay duoc tao tu viec doc cac file:
- app/src/main/AndroidManifest.xml
- app/src/main/java/com/tuanhung/demolesson5/MainActivity.java
- app/src/main/java/com/tuanhung/demolesson5/MainActivity2.java
- app/src/main/res/layout/activity_main.xml
- app/src/main/res/layout/activity_main_2.xml

6) PHAN TICH CRASH TU LOGCAT (2026-04-06)
- Hien tuong: App crash ngay khi vao MainActivity.onCreate() tai lenh setContentView(activity_main).
- Nguyen nhan goc: Drawable nen `@drawable/login_background` co the <gradient> voi
  android:angle="100". Android yeu cau angle phai la boi so cua 45.
- Stacktrace xac nhan: `XmlPullParserException: <gradient> tag requires 'angle' attribute to be a multiple of 45`.

Da sua:
- app/src/main/res/drawable/login_background.xml: doi angle 100 -> 90.
- app/src/main/res/drawable/buttonround.xml: doi angle dang tham chieu integer he thong -> 90
  de tranh crash neu drawable nay duoc su dung sau nay.

Luu y tranh lap lai loi:
- Chi dung cac gia tri angle hop le: 0, 45, 90, 135, 180, 225, 270, 315.
- Neu can huong gradient dac biet, dung cac gia tri tren hoac can nhac vector/shape khac.

7) PHAN TICH CRASH TU LOGCAT (2026-04-06 22:53)
- Hien tuong: `FATAL EXCEPTION: main - Canvas: trying to draw too large bitmap`
  xuat hien trong `ImageView.onDraw`.
- Nguyen nhan kha nang cao: `google.jpg` co kich thuoc lon (2560x2560) dat trong `res/drawable`.
  Trong mot so truong hop scale theo density, BitmapDrawable co the ve bitmap qua lon va gay crash.

Da sua de tranh crash:
- `activity_main.xml`: bo `android:src` truc tiep cho `facebook_btn`, `google_btn`.
- `activity_main.xml`: them `android:scaleType="fitCenter"` cho 2 ImageView.
- `MainActivity.java`: them ham decode bitmap co `inSampleSize`, sau do set icon bang code
  theo kich thuoc dich 64dp de giam bo nho va tranh ve bitmap qua lon.

Khuyen nghi bo sung:
- Nen chuyen icon social sang VectorDrawable/WebP kich thuoc nho.
- Hoac chuyen anh lon sang `drawable-nodpi` neu can giu nguyen pixel goc.

8) BO SUNG THEO YEU CAU BAI TAP

- Layout su dung trong bai:
  + `activity_main.xml` dung `RelativeLayout` lam layout goc, ben trong co `LinearLayout` de sap xep cac thanh phan theo chieu doc.
  + `activity_main_2.xml` dung `LinearLayout` voi `orientation="vertical"`.
- Khi co su kien thay doi / nhan nut, ham phu trach la:
  + `setOnClickListener(...)` de gan su kien cho Button.
  + `onClick(View view)` la callback xu ly logic khi su kien xay ra.
  + Rieng viec tu dong kiem tra trang thai dang nhap khi mo app do ham `checkLogin()` phu trach.

9) CAC BUOC DE TAO APP / LAM BAI TAP
- Buoc 1: Tao project Android va chon `Empty Activity`.
- Buoc 2: Tao 2 Activity la `MainActivity` va `MainActivity2`.
- Buoc 3: Khai bao `MainActivity` la man hinh mo dau trong `AndroidManifest.xml`.
- Buoc 4: Thiet ke giao dien `activity_main.xml` bang `RelativeLayout` o ngoai va `LinearLayout` o trong, them `EditText`, `Button`, `CheckBox`, `ImageView`.
- Buoc 5: Thiet ke giao dien `activity_main_2.xml` bang `LinearLayout` de chua nut `Logout` va nut `Thoat`.
- Buoc 6: Trong `MainActivity.onCreate()` goi `setContentView()`, `init()`, `checkLogin()` va gan `setOnClickListener()` cho nut `Login`.
- Buoc 7: Trong nut `Login`, kiem tra username/password, neu dung thi mo `MainActivity2`, neu tick `Remember me` thi luu `SharedPreferences`.
- Buoc 8: Trong `MainActivity2`, gan su kien cho `Logout` va `Thoat` de xoa trang thai dang nhap hoac thoat ve Home.
- Buoc 9: Chay app, test tung nut va kiem tra luong dang nhap / dang xuat / thoat app.
- Buoc 10: Neu co loi resource hoac crash, kiem tra lai `drawable`, `layout`, `id` va logcat.

