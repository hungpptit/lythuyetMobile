═════════════════════════════════════════════════════════════════════════════
                    PHÂN TÍCH DEMO_NETWORKING APPLICATION
═════════════════════════════════════════════════════════════════════════════

I. GIỚI THIỆU DỰ ÁN
═══════════════════════════════════════════════════════════════════════════
- Tên ứng dụng: Demo Networking (Ứng dụng Thời tiết)
- Chức năng: Hiển thị dự báo thời tiết từ API WeatherAPI
- Platform: Android
- Ngôn ngữ: Java


II. LUỒNG HOẠT ĐỘNG TỔNG QUÁT
═══════════════════════════════════════════════════════════════════════════

1. LUỒNG KHỞI ĐỘNG (App Startup Flow)
──────────────────────────────────────
   User mở ứng dụng
          ↓
   Android tìm Activity có intent-filter MAIN
          ↓
   MainActivity được khởi tạo
          ↓
   onCreate() được gọi
          ↓
   Ánh xạ các UI elements (findViewById)
          ↓
   Khởi tạo ListView và Adapter
          ↓
   Gọi getWeatherData("Ho Chi Minh") mặc định
          ↓
   Hiển thị dữ liệu thời tiết cho thành phố mặc định


2. LUỒNG KHI NGƯỜI DÙNG NHẤN NÚT SEARCH
────────────────────────────────────────
   User nhấn nút Search (imgSearch)
          ↓
   onClickListener được trigger
          ↓
   Lấy nội dung từ EditText (edtCity)
          ↓
   Kiểm tra nội dung có rỗng không?
          ├─ Rỗng → Hiển thị Toast cảnh báo
          └─ Có dữ liệu → Gọi getWeatherData(city)
          ↓
   Gửi HTTP GET request tới API WeatherAPI
          ↓
   [LUỒNG MẠNG - Chạy ngoài UI Thread]
   API trả về JSON response
          ↓
   Phân tích JSON (JSONObject/JSONArray)
          ↓
   Cập nhật giao diện UI
          ├─ Tên thành phố (txtCityName)
          ├─ Nhiệt độ hiện tại (txtTemperature)
          ├─ Điều kiện thời tiết (txtCityTemperature)
          ├─ Tải icon thời tiết (imgSeasonForecast)
          └─ Cập nhật danh sách dự báo theo giờ (ListView)
          ↓
   ListView hiển thị dữ liệu thông qua WeatherAdapter


III. CÁC NÚT BUTTON VÀ HÀM ĐƯỢC GỌI
═══════════════════════════════════════════════════════════════════════════

1. NÚT SEARCH (imgSearch)
──────────────────────────
   ID: imgSearch (ImageView)

   Sự kiện: setOnClickListener()

   Hàm được gọi:
   ├─ edtCity.getText().toString() - Lấy text từ input
   ├─ trim() - Bỏ khoảng trắng đầu cuối
   ├─ isEmpty() - Kiểm tra xem có rỗng không
   ├─ Toast.makeText() - Hiển thị thông báo nếu rỗng
   └─ getWeatherData(city) - Gọi hàm lấy dữ liệu thời tiết

   Hàm này được thực hiện trên UI Thread vì nó là xử lý sự kiện giao diện.


2. HÀNG ĐỢI DANH SÁCH (ListView)
─────────────────────────────────
   ID: lvWeatherForecast

   Adapter: WeatherAdapter

   Mỗi item được hiển thị bằng R.layout.layout_weather_items

   Khi có dữ liệu mới:
   → weatherAdapter.notifyDataSetChanged() được gọi
   → Adapter cập nhật giao diện của tất cả các item


IV. LUỒNG MẠNG (Network Threading)
═══════════════════════════════════════════════════════════════════════════

1. VOLLEY LIBRARY
──────────────────
   - Thư viện: com.android.volley.toolbox
   - Chức năng: Quản lý HTTP requests

2. HỌ CỤ KHÁCH (RequestQueue)
──────────────────────────────
   RequestQueue requestQueue = Volley.newRequestQueue(this);

   Chức năng:
   ├─ Quản lý các request HTTP
   ├─ Cấp phát thread pool cho requests
   ├─ Cache kết quả
   └─ Tự động retry nếu lỗi mạng

   Luồng hoạt động:
   - UI Thread: Tạo request
   - Background Thread (Volley): Xử lý mạng
   - UI Thread: Callback Response (onResponse/onErrorResponse)


3. JSON OBJECT REQUEST
──────────────────────
   JsonObjectRequest jsonObjectRequest = new JsonObjectRequest(
       Request.Method.GET,
       url,
       null,
       new Response.Listener<JSONObject>() {...},  // Success callback
       new Response.ErrorListener() {...}           // Error callback
   );

   Luồng:
   Main Thread → Gửi request → Background Thread
               ← Response ← Gọi listener trên Main Thread


V. LÝ THUYẾT VỀ THREADING TRONG ANDROID
═══════════════════════════════════════════════════════════════════════════

1. KHÁI NIỆM CƠ BẢN
────────────────────
   - Main Thread (UI Thread): Xử lý tất cả các sự kiện giao diện
   - Background Thread: Xử lý các tác vụ nặng (mạng, I/O)

   ❌ NGUYÊN TẮC QUAN TRỌNG:
   "Chỉ Main Thread mới được cập nhật giao diện"

   Nếu cập nhật UI từ Background Thread → Crash (CalledFromWrongThreadException)


2. VOLLEY THREAD MODEL
───────────────────────

   Chu kỳ yêu cầu:

   UI Thread (Main)
   ────────────────────────────────────────────────
   │ 1. Tạo JsonObjectRequest
   │ 2. requestQueue.add(request)
   │ 3. Trả về control - không block
   │
   └─→ RequestQueue (Worker Thread Pool)
        │ 4. Thực hiện HTTP GET request
        │ 5. Chờ response từ server
        │ 6. Phân tích JSON
        │ 7. Gọi Response.Listener trên Main Thread
        │
        └─→ Main Thread (UI)
             8. onResponse(JSONObject response) - Cập nhật UI
             9. notifyDataSetChanged() - Làm mới ListView


3. ƯỚI HẠN THREAD
─────────────────
   - ANR (Application Not Responding): Nếu Main Thread bị block > 5 giây
   - Giải pháp: Chuyển tác vụ nặng sang Background Thread
   - Volley tự động xử lý điều này


VI. LÝ THUYẾT KIẾN TRÚC (MVVM - Model View ViewModel)
═══════════════════════════════════════════════════════════════════════════

1. MODEL LAYER (Dữ liệu)
─────────────────────────
   - Lớp: WeatherItem.java
   - Chứa: time, temperature, windSpeed, iconUrl
   - Chức năng: Lưu trữ dữ liệu thời tiết từ API

   Quan hệ:
   API Response → JSON Parsing → WeatherItem objects → ArrayList


2. VIEW LAYER (Giao diện)
──────────────────────────
   - Chính: MainActivity.java
   - XML: activity_main.xml, layout_weather_items.xml
   - Chứa các UI components:
     ├─ EditText: edtCity (nhập thành phố)
     ├─ ImageView: imgSearch (nút tìm kiếm)
     ├─ ImageView: imgSeasonForecast (icon thời tiết)
     ├─ TextViews: Hiển thị tên thành phố, nhiệt độ, điều kiện
     └─ ListView: Danh sách dự báo theo giờ


3. ADAPTER LAYER (Chuyển đổi dữ liệu)
──────────────────────────────────────
   - Lớp: WeatherAdapter.java
   - Kế thừa: ArrayAdapter<WeatherItem>
   - Chức năng:
     ├─ Chuyển đổi WeatherItem object → View item
     ├─ Ánh xạ dữ liệu vào các UI components
     ├─ Tải hình ảnh bằng Glide
     └─ Làm mới ListView khi dữ liệu thay đổi


VII. CÁC THƯ VIỆN VÀ CÔNG NGHỆ SỬ DỤNG
═══════════════════════════════════════════════════════════════════════════

1. ANDROID FRAMEWORK
─────────────────────
   - AppCompatActivity: Base class cho Activities
   - Bundle: Lưu trữ state của Activity
   - Toast: Hiển thị thông báo tạm thời
   - Log: Ghi nhật ký


2. VOLLEY - HTTP LIBRARY
──────────────────────────
   - JsonObjectRequest: Yêu cầu HTTP với response là JSON
   - RequestQueue: Quản lý hàng đợi requests
   - Response.Listener: Callback khi thành công
   - Response.ErrorListener: Callback khi lỗi


3. GLIDE - IMAGE LOADING LIBRARY
──────────────────────────────────
   - Tải hình ảnh từ URL
   - Cache tự động
   - Xử lý lỗi tự động
   - Hỗ trợ các định dạng khác nhau

   Ví dụ:
   Glide.with(MainActivity.this).load(iconUrl).into(imgSeasonForecast);


4. JSON PARSING
────────────────
   - org.json library (built-in Android)
   - JSONObject: Phân tích object JSON
   - JSONArray: Phân tích mảng JSON

   Ví dụ:
   JSONObject location = response.getJSONObject("location");
   String cityName = location.getString("name");


VIII. LUỒNG DỮ LIỆU CHI TIẾT
═══════════════════════════════════════════════════════════════════════════

1. API ENDPOINT
────────────────
   URL: https://api.weatherapi.com/v1/forecast.json

   Tham số:
   ├─ key: API key để xác thực
   ├─ q: Tên thành phố cần tìm kiếm
   ├─ days: Số ngày dự báo
   ├─ aqi: Air quality index
   └─ alerts: Cảnh báo thời tiết

   Response JSON:
   {
     "location": {
       "name": "Ho Chi Minh",
       ...
     },
     "current": {
       "temp_c": 28,
       "condition": {
         "text": "Sunny",
         "icon": "//cdn.weatherapi.com/..."
       }
     },
     "forecast": {
       "forecastday": [
         {
           "hour": [
             {"time": "2024-01-01 00:00", "temp_c": 25, "wind_kph": 10, ...},
             ...
           ]
         }
       ]
     }
   }


2. JSON PARSING TRONG CODE
────────────────────────────

   Dòng code:
   JSONObject location = response.getJSONObject("location");
   Lấy object "location" từ root response

   JSONObject current = response.getJSONObject("current");
   Lấy object "current" - chứa thời tiết hiện tại

   JSONObject forecast = response.getJSONObject("forecast");
   Lấy object "forecast" - chứa dự báo

   JSONArray forecastday = forecast.getJSONArray("forecastday");
   Lấy mảng "forecastday" - chứa dự báo từng ngày

   JSONObject day0 = forecastday.getJSONObject(0);
   Lấy dự báo của ngày đầu tiên (index 0)

   JSONArray hourArray = day0.getJSONArray("hour");
   Lấy mảng "hour" - chứa dự báo từng giờ


3. CẬP NHẬT GIAO DIỆN
──────────────────────
   Sau khi phân tích JSON:

   ├─ Thông tin thành phố:
   │  └─ txtCityName.setText(location.getString("name"));
   │
   ├─ Thời tiết hiện tại:
   │  ├─ txtTemperature.setText(current.getString("temp_c") + "°C");
   │  └─ txtCityTemperature.setText(condition.getString("text"));
   │
   ├─ Icon thời tiết:
   │  └─ Glide.with(MainActivity.this).load(iconUrl).into(imgSeasonForecast);
   │
   └─ Dự báo theo giờ:
      ├─ weatherList.clear(); // Xóa dữ liệu cũ
      ├─ for loop duyệt qua hourArray
      ├─ Tạo WeatherItem và thêm vào weatherList
      └─ weatherAdapter.notifyDataSetChanged(); // Làm mới ListView


IX. SỬ DỤNG GLIDE - HÌNH ẢNH LOADING LIBRARY
═══════════════════════════════════════════════════════════════════════════

Lý thuyết:
──────────
- Glide tự động chạy trên background thread để tải hình
- Nó cache hình trên disk và memory
- Nó xử lý lỗi nếu URL không hợp lệ
- Nó tự động cancel request nếu ImageView bị destroy

Cách sử dụng:
──────────────
Glide.with(context)          // Liên kết với lifecycle
     .load(imageUrl)         // URL hoặc resource
     .into(targetImageView);  // ImageView đích


X. XỬ LỸ LỖI VÀ NGOẠI LỆ
═══════════════════════════════════════════════════════════════════════════

1. JSON PARSING ERROR
──────────────────────
   try {
       // Phân tích JSON
   } catch (JSONException e) {
       e.printStackTrace(); // In lỗi ra Logcat
   }


2. NETWORK ERROR
─────────────────
   new Response.ErrorListener() {
       @Override
       public void onErrorResponse(VolleyError error) {
           Toast.makeText(MainActivity.this,
                         "Lỗi khi tải dữ liệu!",
                         Toast.LENGTH_SHORT).show();
       }
   }


3. INVALID INPUT
──────────────────
   if (city.isEmpty()) {
       Toast.makeText(MainActivity.this,
                     "Vui lòng nhập thành phố",
                     Toast.LENGTH_SHORT).show();
       return; // Không gọi getWeatherData
   }


XI. CÁC KHÁI NIỆM QUAN TRỌNG
═══════════════════════════════════════════════════════════════════════════

1. ACTIVITY LIFECYCLE
──────────────────────
   onCreate() → onStart() → onResume() → [Running] → onPause() → onStop() → onDestroy()

   onCreate():
   - Được gọi khi Activity lần đầu tiên được tạo
   - Khởi tạo UI components, listeners, data
   - Gọi getWeatherData() để load dữ liệu mặc định


2. VIEW BINDING (findViewById)
───────────────────────────────
   edtCity = findViewById(R.id.editTextTextPersonName);

   R.id được tạo tự động từ layout XML file
   Ánh xạ giữa Java code và XML UI elements


3. LISTENERS VÀ CALLBACKS
──────────────────────────
   imgSearch.setOnClickListener(new View.OnClickListener() {
       @Override
       public void onClick(View v) {
           // Code thực hiện khi nút được nhấn
       }
   });

   Callback Pattern:
   - Request được gửi
   - Code tiếp tục chạy (non-blocking)
   - Khi response về, callback được gọi


4. ARRAY ADAPTER
─────────────────
   ArrayList<WeatherItem> weatherList = new ArrayList<>();
   WeatherAdapter weatherAdapter = new WeatherAdapter(this, weatherList);
   lvWeatherForecast.setAdapter(weatherAdapter);

   Khi weatherList thay đổi:
   weatherAdapter.notifyDataSetChanged();

   Adapter sẽ:
   - Gọi getView() cho mỗi item
   - Tạo/tái sử dụng View (convertView)
   - Ánh xạ dữ liệu vào UI components


XII. QUYỀN CẦN THIẾT
═══════════════════════════════════════════════════════════════════════════

AndroidManifest.xml:
<uses-permission android:name="android.permission.INTERNET" />

Lý do: Ứng dụng cần kết nối internet để gọi API WeatherAPI


XIII. TÓM TẮT LUỒNG HOÀN CHỈNH
═══════════════════════════════════════════════════════════════════════════

1. Khởi động:
   ├─ MainActivity.onCreate() được gọi
   ├─ findViewById() - ánh xạ UI elements
   ├─ Tạo ArrayList<WeatherItem> và WeatherAdapter
   ├─ Gắn adapter vào ListView
   ├─ Gắn OnClickListener cho nút Search
   └─ Gọi getWeatherData("Ho Chi Minh") mặc định

2. User tương tác:
   ├─ User nhấn nút Search
   ├─ OnClickListener được kích hoạt (Main Thread)
   ├─ Kiểm tra input validation
   ├─ Gọi getWeatherData(city)

3. Lấy dữ liệu mạng:
   ├─ Tạo JsonObjectRequest
   ├─ Thêm vào RequestQueue
   ├─ Volley xử lý trên background thread
   ├─ API trả về JSON response
   ├─ Callback được gọi trên Main Thread

4. Cập nhật giao diện:
   ├─ Phân tích JSON (onResponse callback)
   ├─ Tạo WeatherItem objects
   ├─ Thêm vào ArrayList
   ├─ Gọi notifyDataSetChanged()
   ├─ Adapter cập nhật ListView
   ├─ Tải hình ảnh bằng Glide
   └─ User nhìn thấy kết quả


XIV. BÀI TẬP NÀY CÓ MẤY BƯỚC? CÁC BƯỚC LÀ GÌ?
═══════════════════════════════════════════════════════════════════════════

Bài tập này có thể chia thành 6 bước thực hiện chính:

1. Chuẩn bị giao diện (XML)
   ├─ Tạo màn hình chính trong activity_main.xml
   ├─ Tạo item dự báo trong layout_weather_items.xml
   └─ Khai báo các id để Java code ánh xạ

2. Khởi tạo trong MainActivity
   ├─ findViewById() cho các View
   ├─ Tạo ArrayList<WeatherItem>
   └─ Gắn WeatherAdapter cho ListView

3. Xử lý thao tác người dùng
   ├─ Gắn imgSearch.setOnClickListener(...)
   ├─ Đọc dữ liệu từ edtCity
   └─ Validate rỗng trước khi gọi API

4. Gọi API thời tiết
   ├─ Tạo URL forecast.json của WeatherAPI
   ├─ Tạo JsonObjectRequest (Volley)
   └─ add request vào RequestQueue

5. Phân tích dữ liệu trả về
   ├─ Đọc location/current/forecast từ JSON
   ├─ Lấy dữ liệu theo giờ (hour array)
   └─ Chuyển thành WeatherItem và add vào weatherList

6. Cập nhật UI
   ├─ setText() cho thành phố, nhiệt độ, trạng thái
   ├─ Glide.load() để hiển thị icon
   └─ weatherAdapter.notifyDataSetChanged() để refresh ListView


XV. LAYOUT BÀI SỬ DỤNG LÀ GÌ?
═══════════════════════════════════════════════════════════════════════════

1. activity_main.xml (màn hình chính)
   ├─ Layout gốc: LinearLayout (vertical)
   ├─ Có 1 LinearLayout ngang cho ô nhập thành phố + nút search
   ├─ Thành phần chính: TextView, EditText, ImageView, ListView
   └─ Dùng layout_weight để chia không gian giữa EditText và ImageView

2. layout_weather_items.xml (mỗi dòng dự báo)
   ├─ Layout gốc: LinearLayout (horizontal)
   ├─ Chia 2 cụm trái/phải bằng 2 LinearLayout con + layout_weight
   ├─ Cụm trái: giờ + icon thời tiết
   └─ Cụm phải: nhiệt độ + tốc độ gió

=> Kết luận: Bài này đang dùng LinearLayout là chủ đạo (vertical + horizontal),
   kết hợp ListView để hiển thị danh sách dữ liệu động.


XVI. KHI CÓ SỰ KIỆN THAY ĐỔI THÌ HÀM NÀO PHỤ TRÁCH?
═══════════════════════════════════════════════════════════════════════════

1. Sự kiện người dùng nhấn Search
   ├─ Hàm phụ trách: onClick(View v) trong imgSearch.setOnClickListener(...)
   └─ Nhiệm vụ: lấy city, kiểm tra rỗng, gọi getWeatherData(city)

2. Sự kiện dữ liệu mạng trả về thành công
   ├─ Hàm phụ trách: onResponse(JSONObject response)
   └─ Nhiệm vụ: parse JSON và cập nhật toàn bộ giao diện

3. Sự kiện lỗi mạng
   ├─ Hàm phụ trách: onErrorResponse(VolleyError error)
   └─ Nhiệm vụ: thông báo lỗi bằng Toast

4. Sự kiện dữ liệu danh sách thay đổi
   ├─ Hàm phụ trách trực tiếp: weatherAdapter.notifyDataSetChanged()
   └─ Hàm render từng item: WeatherAdapter.getView(...)

5. Điểm vào xử lý mạng
   ├─ Hàm trung tâm: getWeatherData(String cityName)
   └─ Vai trò: tạo request, gửi request, gắn callback thành công/thất bại


═════════════════════════════════════════════════════════════════════════════
                                HẾT PHÂN TÍCH
═════════════════════════════════════════════════════════════════════════════

