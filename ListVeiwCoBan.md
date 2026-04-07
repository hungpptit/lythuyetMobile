PHAN TICH LUONG HOAT DONG - DEMOLISTVIEWCOBAN

1) Tong quan app
- Day la ung dung Android su dung `MainActivity` la man hinh chinh.
- Giao dien gom:
  + `EditText` nhap du lieu.
  + Nut `Thêm` de them phan tu vao danh sach.
  + Nut `Cập nhật` de sua phan tu dang duoc chon.
  + `ListView` hien thi danh sach mon hoc.

2) Nut / su kien / ham nao duoc goi

A. Nut `Thêm`
- Duoc gan su kien trong `btnThem.setOnClickListener(...)`.
- Khi bam nut:
  1. Lay chuoi tu `EditText` bang `editText.getText().toString()`.
  2. Them chuoi do vao `arrayMonhoc` bang `arrayMonhoc.add(...)`.
  3. Goi `adapter.notifyDataSetChanged()` de `ListView` cap nhat giao dien.
  4. Xoa noi dung `EditText` bang `editText.setText("")`.

B. Chon 1 item trong `ListView`
- Duoc gan su kien trong `lsView.setOnItemClickListener(...)`.
- Khi bam vao 1 dong trong danh sach:
  1. Lay gia tri tai vi tri `i` bang `arrayMonhoc.get(i)`.
  2. Gan gia tri do vao `EditText` de nguoi dung sua.
  3. Luu vi tri vua chon vao bien `pos = i`.
- Bien `pos` dung de nho item nao se duoc cap nhat sau nay.

C. Nut `Cập nhật`
- Duoc gan su kien trong `btnCapnhat.setOnClickListener(...)`.
- Khi bam nut:
  1. Kiem tra `if (pos != -1)`.
  2. Neu da chon item truoc do, lay noi dung moi trong `EditText`.
  3. Cap nhat phan tu trong danh sach: `arrayMonhoc.set(pos, editText.getText().toString())`.
  4. Goi `adapter.notifyDataSetInvalidated()` de danh sach duoc ve lai.
  5. Dat lai `pos = -1`.
  6. Xoa `EditText` bang `editText.setText("")`.
- Neu `pos == -1` thi khong cap nhat item nao, chi reset va xoa o nhap.

3) Luong hoat dong tong the cua app
- Buoc 1: `onCreate()` duoc goi khi man hinh mo len.
- Buoc 2: `setContentView(R.layout.activity_main)` nap giao dien XML.
- Buoc 3: `findViewById(...)` lien ket cac view voi bien Java.
- Buoc 4: Tao `ArrayList<String>` va them san du lieu mau: Android, Java, PHP, Hadoop, Sap, Python, Ajax, C++, Ruby, Rails.
- Buoc 5: Tao `ArrayAdapter` de noi `ArrayList` voi `ListView`.
- Buoc 6: Gan adapter cho `ListView` bang `lsView.setAdapter(adapter)`.
- Buoc 7: Dang ky cac su kien:
  + bam `Thêm` -> them item moi
  + bam 1 item trong `ListView` -> chon item va dua len `EditText`
  + bam `Cập nhật` -> thay doi item da chon
- Buoc 8: Moi khi du lieu thay doi, adapter thong bao de giao dien cap nhat.

4) Kien thuc / ly thuyet duoc ap dung trong code

- `Activity`:
  + `MainActivity` ke thua `AppCompatActivity`.
  + `onCreate()` la ham khoi tao giao dien chinh.

- XML Layout:
  + Giao dien duoc khai bao trong `activity_main.xml`.
  + Su dung `ConstraintLayout`, `LinearLayout`, `EditText`, `Button`, `ListView`.

- `findViewById`:
  + Dung de gan view trong XML vao bien Java de xu ly.

- `ArrayList`:
  + Luu du lieu dong cua danh sach mon hoc.
  + Co the them, sua, doc theo vi tri.

- `ListView`:
  + Hien thi danh sach du lieu theo tung dong.

- `ArrayAdapter`:
  + Cau noi giua `ArrayList<String>` va `ListView`.
  + Hien thi tung phan tu cua danh sach len giao dien.

- Xu ly su kien (`OnClickListener`, `OnItemClickListener`):
  + Bat su kien bam nut va bam item trong danh sach.

- Cap nhat giao dien:
  + `notifyDataSetChanged()` dung khi du lieu thay doi va can ve lai danh sach.
  + `notifyDataSetInvalidated()` cung lam ListView cap nhat, nhung trong truong hop thong thuong `notifyDataSetChanged()` hay duoc dung hon.

- Bien trang thai `pos`:
  + Luu vi tri item dang duoc chon.
  + Giup biet luc bam `Cập nhật` se sua dong nao.

- `EdgeToEdge` va `ViewCompat.setOnApplyWindowInsetsListener(...)`:
  + Dung de giao dien hien thi tot hon tren man hinh hien dai, tranh bi che boi system bars.

5) Tom tat ngan gon bang `Button -> ham -> tac dung`
- `Thêm` -> `btnThem.setOnClickListener(...)` -> them chuoi moi vao danh sach va cap nhat ListView.
- Chon 1 item trong `ListView` -> `setOnItemClickListener(...)` -> dua gia tri item len EditText va luu vi tri `pos`.
- `Cập nhật` -> `btnCapnhat.setOnClickListener(...)` -> sua item tai vi tri `pos` neu da chon truoc do.

6) Nhan xet nhanh ve code
- Code dang theo kieu demo co ban, de hieu va phu hop hoc ListView.
- Neu muon chuan hon, co the them kiem tra rong truoc khi `Thêm` hoac `Cập nhật`.
- Khi cap nhat danh sach, `notifyDataSetChanged()` thuong la lua chon de doc hon so voi `notifyDataSetInvalidated()`.

7) Cac buoc lam bai

- Bai nay co the lam theo 8 buoc sau:
  1. Mo `MainActivity` va vao ham `onCreate()`.
  2. Gan giao dien bang `setContentView(R.layout.activity_main)`.
  3. Lay cac thanh phan tren giao dien bang `findViewById(...)`.
  4. Tao `ArrayList<String>` chua du lieu mon hoc.
  5. Tao `ArrayAdapter` de noi du lieu voi `ListView`.
  6. Gan adapter cho `ListView` bang `lsView.setAdapter(adapter)`.
  7. Gan su kien cho `Thêm`, chon item trong `ListView`, va `Cập nhật`.
  8. Khi du lieu thay doi thi goi `notifyDataSetChanged()` hoac `notifyDataSetInvalidated()` de cap nhat giao dien.

- Layout su dung trong app:
  + Layout goc la `ConstraintLayout` trong `activity_main.xml`.
  + Ben trong co `LinearLayout` theo chieu doc de chua `EditText`, 2 `Button` va `ListView`.
  + `ListView` dang dung layout co san cho tung dong la `android.R.layout.simple_list_item_1` thong qua `ArrayAdapter`.

- Khi co su kien thay doi, ham phu trach chinh la:
  + `btnThem.setOnClickListener(...)`: xu ly khi bam nut `Thêm`.
  + `lsView.setOnItemClickListener(...)`: xu ly khi chon 1 dong trong `ListView`.
  + `btnCapnhat.setOnClickListener(...)`: xu ly khi bam nut `Cập nhật`.
  + `adapter.notifyDataSetChanged()`: thong bao `ListView` cap nhat lai du lieu sau khi them moi.
  + `adapter.notifyDataSetInvalidated()`: duoc goi sau khi cap nhat item trong code hien tai de ve lai danh sach.

- Tom tat ngan gon:
  + `Thêm` -> ham trong `btnThem.setOnClickListener(...)` -> them du lieu moi.
  + Chon item -> ham trong `lsView.setOnItemClickListener(...)` -> dua du lieu len `EditText` va luu vi tri `pos`.
  + `Cập nhật` -> ham trong `btnCapnhat.setOnClickListener(...)` -> sua phan tu dang duoc chon.

File nay duoc tao de luu phan tra loi phan tich luong hoat dong cua app.
