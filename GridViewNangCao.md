PHAN TICH LUONG HOAT DONG - GRIDVIEWNANGCAO

1) Tong quan luong chay cua ung dung
- Entry point nam trong AndroidManifest.xml: activity `.MainActivity` duoc gan intent MAIN + LAUNCHER.
- Khi app mo:
  + He thong Android tao MainActivity.
  + Android goi MainActivity.onCreate(Bundle).
  + MainActivity nap giao dien activity_main.xml qua setContentView(...).
  + MainActivity tim GridView `gvHinhAnh` bang findViewById.
  + Tao danh sach du lieu `arrayHinhAnh` gom 9 doi tuong HinhAnh.
  + Tao HinhAnhAdapter va gan vao GridView bang gvHinhAnh.setAdapter(adapter).
  + GridView yeu cau adapter tao tung item -> Adapter.getView(...) duoc goi lap lai theo so luong phan tu.
  + Moi lan getView: inflate layout `dong_hinh_anh.xml`, lay ImageView `imgHinhAnh`, set image tu du lieu.
  + Ket qua: man hinh hien GridView 3 cot, moi o hien anh `vitdonald`.

2) Cac nut button / su kien click dang co trong code
- Hien tai KHONG co view Button nao trong layout.
- Khong co doan code setOnClickListener(...) cho Button.
- Khong co xu ly onItemClick cho GridView.
=> Nghia la ung dung hien tai chi hien thi danh sach anh, chua co hanh vi khi nguoi dung bam nut hay bam item.

3) Neu nguoi dung "an" vao dau thi goi ham nao?
- Bam nut Button: khong ap dung vi chua co Button.
- Bam vao item GridView: hien tai khong co listener nen khong goi ham xu ly tuy bien nao.
- Cac ham dang duoc goi tu dong trong chu trinh hien tai:
  + MainActivity.onCreate(...)
  + HinhAnhAdapter.getCount()
  + HinhAnhAdapter.getView(position, view, parent) (goi nhieu lan de ve item)

4) Ly thuyet/kien thuc da ap dung trong code
A. Activity va vong doi (Lifecycle)
- MainActivity ke thua AppCompatActivity.
- onCreate la diem khoi tao dau tien de setup giao dien va du lieu.

B. XML Layout va View binding thu cong
- Giao dien khai bao trong XML (`activity_main.xml`, `dong_hinh_anh.xml`).
- Tim view bang findViewById(R.id...).

C. Adapter pattern voi GridView
- GridView khong tu chua du lieu, no can Adapter lam cau noi giua data va UI.
- BaseAdapter dinh nghia cac ham cot loi: getCount/getItem/getItemId/getView.
- getView chiu trach nhiem tao va bind giao dien cho tung dong/cell.

D. Model class (POJO)
- Lop `HinhAnh` dong vai tro model du lieu (ten, hinh).
- Tach model giup code ro rang, de mo rong.

E. Resource system cua Android
- Hinh anh duoc truy cap qua R.drawable.vitdonald.
- Layout duoc truy cap qua R.layout....
- ID view duoc truy cap qua R.id....

F. Edge-to-edge + WindowInsets
- EdgeToEdge.enable(this) va ViewCompat.setOnApplyWindowInsetsListener(...) duoc dung de can le noi dung tranh de len system bars.

5) Nhan xet ky thuat va cai thien de dung chuan hon
- Trong Adapter:
  + getItem(...) dang return null -> nen return hinhAnhList.get(i).
  + getItemId(...) dang return 0 -> nen return i (hoac id that neu co).
  + getView(...) dang inflate moi lan, chua tai su dung convertView -> co the toi uu bang ViewHolder pattern.
- Trong layout:
  + `activity_main.xml` dung width/height co dinh (409dp, 729dp) khong linh hoat tren nhieu thiet bi.
  + Nen dung match_parent + rang buoc ConstraintLayout day du.

6) Tat nhanh luong theo kieu "step by step"
1. Android launch app -> vao MainActivity.
2. MainActivity.onCreate setup UI + data.
3. MainActivity gan HinhAnhAdapter cho GridView.
4. GridView goi adapter.getView nhieu lan de ve tung item.
5. User hien chi xem duoc danh sach anh (chua co click handler).

Ket luan:
- Luong hien tai la luong hien thi du lieu GridView 1 man hinh.
- Chua co Button va chua co luong xu ly su kien click.
- Kien thuc trong code tap trung vao: Activity lifecycle, XML layout, Adapter pattern, model data, resource management, edge-to-edge insets.

7) Bo sung theo yeu cau bai tap
- So buoc chinh de hoan thanh va chay duoc giao dien hien tai la 3 buoc:
  1. Khoi tao du lieu anh trong `MainActivity.onCreate()`.
  2. Tao `HinhAnhAdapter` de lien ket du lieu voi giao dien tung o.
  3. Gan adapter cho `GridView` bang `gvHinhAnh.setAdapter(adapter)`.
- Layout dang su dung:
  + Man hinh chinh: `activity_main.xml`.
  + Item ben trong GridView: `dong_hinh_anh.xml`.
- Ham phu trach khi co su kien thay doi / cap nhat noi dung:
  + `HinhAnhAdapter.getView()` phu trach do du lieu ra tung item.
  + Neu du lieu thay doi sau nay, can goi them `notifyDataSetChanged()` de GridView ve lai.
  + Hien tai code chua co `setOnClickListener()` hay `setOnItemClickListener()` nen chua co xu ly su kien click rieng.
