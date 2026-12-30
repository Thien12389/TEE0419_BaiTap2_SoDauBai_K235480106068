## Lê Đỗ Hoàng Thiện
## K59KTP
## K2354801060699
# Sổ Đầu Bài

## 1. Giới thiệu dự án

**Sổ Đầu Bài** là ứng dụng Android ngoại tuyến (100% offline) giúp sinh viên Việt Nam quản lý bài tập, hạn nộp và theo dõi tiến độ học tập một cách trực quan, gọn gàng và hiện đại.

Ứng dụng được thiết kế theo ngôn ngữ **Material Design 3** với tông màu **Indigo – Violet (xanh dương – tím)** trẻ trung, hỗ trợ tự động chuyển đổi giao diện Sáng / Tối theo hệ thống và sử dụng phông chữ **Be Vietnam Pro** tối ưu dấu tiếng Việt.

**Ý tưởng:** sinh viên thường phải theo dõi rất nhiều bài tập, bài kiểm tra và hạn nộp từ nhiều môn học khác nhau (trên giấy nhắc, nhóm chat, LMS…), dẫn đến dễ quên, nộp muộn hoặc không biết mình đang làm đến đâu. **Sổ Đầu Bài** thay thế cuốn sổ ghi đầu bài bằng một ứng dụng gọn nhẹ, chạy hoàn toàn ngoại tuyến trên điện thoại: ghi nhanh bài tập kèm môn học, hạn nộp, độ ưu tiên và trạng thái; tự nhóm theo *Quá hạn / Hôm nay / Ngày mai / 7 ngày tới / Sau này*; theo dõi tiến độ hoàn thành và vẽ biểu đồ theo môn học để sinh viên luôn biết việc gì cần làm trước. Toàn bộ ứng dụng được tạo ra theo phương pháp **vibe coding**: từ ý tưởng → tinh chỉnh prompt với AI trong Google AI Studio Playground → để **Google AI Studio** (chế độ Build → "Build an Android app") sinh mã nguồn → biên dịch bằng Android Studio và chạy thử thực tế trên máy ảo Android (xem chi tiết từng bước trong [nhatky.md](nhatky.md)).

---

## 2. Tính năng đã triển khai

### 2.1. Màn hình **Bài tập**
- **Thẻ tổng quan tiến độ**: Hiển thị 4 chỉ số quan trọng gồm *Tổng số*, *Đã xong*, *Sắp đến hạn* (từ hiện tại đến hết 7 ngày tới) và *Quá hạn*, kèm thanh tiến độ hoàn thành (`%`).
- **Tìm kiếm & Lọc thông minh**:
  - Tìm kiếm không phân biệt hoa/thường theo *Tên bài tập*, *Môn học* và *Ghi chú*, kèm nút xóa nhanh từ khóa.
  - Bộ lọc trạng thái dạng chip cuộn ngang: *Tất cả*, *Chưa làm*, *Đang làm*, *Đã xong*.
- **Phân nhóm bài tập theo hạn nộp**:
  - *Quá hạn* (chỉ các bài chưa xong có hạn nộp trước thời điểm hiện tại)
  - *Hôm nay*
  - *Ngày mai*
  - *7 ngày tới*
  - *Sau này*
  - *Đã xong (trước đó)* (giúp bài tập đã hoàn thành từ những ngày trước luôn dễ tra cứu mà không bị tính là quá hạn)
  - Mỗi nhóm hiển thị số lượng bài tập, tự động ẩn khi trống và sắp xếp tăng dần theo hạn nộp.
- **Thao tác nhanh trên từng thẻ bài tập**:
  - Đánh dấu nhanh hoàn thành / chưa làm và lưu ngay lập tức xuống bộ nhớ cục bộ.
  - Hiển thị môn học, ngày giờ hạn nộp (`dd/MM/yyyy • HH:mm`, cảnh báo đỏ khi quá hạn), nhãn độ ưu tiên (*Cao*, *Trung bình*, *Thấp*), trạng thái (*Chưa làm*, *Đang làm*, *Đã xong*) và tối đa 2 dòng ghi chú.
  - Nút xóa nhanh kèm hộp thoại xác nhận bằng tiếng Việt.
- **Thêm / Chỉnh sửa bài tập (`ModalBottomSheet`)**:
  - Hỗ trợ kiểm tra dữ liệu bắt buộc (*Tên bài tập \**, *Môn học \**).
  - Gợi ý nhanh các môn học đã nhập trước đó.
  - Bộ chọn ngày (`DatePickerDialog`) và chọn giờ 24h (`TimePicker`) trực quan.
  - Chọn độ ưu tiên, trạng thái và ghi chú nhiều dòng; hỗ trợ xóa bài tập trực tiếp khi chỉnh sửa.

### 2.2. Màn hình **Thống kê**
- **Tỷ lệ hoàn thành**: Biểu đồ vòng tròn vẽ bằng Jetpack Compose `Canvas` kết hợp phần trăm hoàn thành và số lượng `X / Y bài tập đã hoàn thành`.
- **Phân bố theo trạng thái**: Thống kê số lượng và tỷ lệ của *Chưa làm*, *Đang làm* và *Đã xong*.
- **Biểu đồ cột ngang theo môn học**: Xây dựng hoàn toàn bằng Jetpack Compose gốc, sắp xếp giảm dần theo số lượng bài tập của từng môn.
- **Danh sách sắp đến hạn trong 7 ngày tới**: Tổng hợp nhanh số lượng *Hôm nay*, *Ngày mai*, *7 ngày tới*, cảnh báo số bài *Quá hạn* (nếu có) và liệt kê chi tiết các bài tập sắp tới hạn.

### 2.3. Lưu trữ ngoại tuyến & Dữ liệu mẫu lần đầu
- Hoạt động **100% offline** (không khai báo quyền `INTERNET`).
- Lưu trữ toàn bộ dữ liệu bằng `SharedPreferences` (tệp `so_dau_bai_prefs.xml`) kết hợp `org.json.JSONArray` / `org.json.JSONObject`.
- Tự động khởi tạo **9 bài tập mẫu** thực tế của sinh viên CNTT ở lần mở ứng dụng đầu tiên (kiểm soát bằng cờ `"has_seeded_sample_data"`). Nếu người dùng xóa toàn bộ bài tập sau đó, ứng dụng giữ danh sách trống và **không** tự tạo lại dữ liệu mẫu.

---

## 3. Công nghệ & Kiến trúc

- **Ngôn ngữ**: Kotlin
- **Giao diện**: Jetpack Compose + Material Design 3 (`androidx.compose.material3`), phông chữ cục bộ `Be Vietnam Pro`
- **Kiến trúc**: Single-Activity (`MainActivity`), MVVM (`ViewModel` + `StateFlow`)
- **Lưu trữ cục bộ**: `SharedPreferences` + `org.json.JSONArray` / `org.json.JSONObject` (không sử dụng Room, Gson, Moshi, Firebase hay thư viện biểu đồ bên thứ ba)
- **Xử lý thời gian**: `java.util.Calendar` và `java.text.SimpleDateFormat` (`Locale("vi", "VN")`), tương thích mượt mà từ **minSdk 24** mà không cần desugaring
- **Application ID / Namespace / Package**: `com.k235480106068.sodaubai`
- **Quyền truy cập**: Không yêu cầu quyền nguy hiểm và không sử dụng quyền `INTERNET`
- **Hỗ trợ đa màn hình**: Tự động thích ứng giữa điện thoại (`NavigationBar`) và máy tính bảng / màn hình rộng (`NavigationRail`), hỗ trợ `enableEdgeToEdge()`
- **Cấu hình build**: AGP 9.1.1, Kotlin 2.4.21, Gradle 9.3.1, Compose BOM 2026.06.01, `compileSdk`/`targetSdk` 37, `minSdk` 24

---

## 4. Cấu trúc thư mục mã nguồn

```text
app/src/main/
├── AndroidManifest.xml                       # Không khai báo quyền INTERNET
├── java/com/k235480106068/sodaubai/
│   ├── MainActivity.kt                       # Single-Activity, NavigationBar/NavigationRail, FAB, Modal host
│   ├── model/
│   │   └── Assignment.kt                     # Assignment, Priority, Status
│   ├── data/
│   │   ├── DateTimeUtils.kt                  # Xử lý ngày giờ với Calendar/SimpleDateFormat (minSdk 24)
│   │   └── AssignmentRepository.kt           # SharedPreferences + org.json, seed 9 bài tập mẫu lần đầu
│   ├── ui/
│   │   ├── viewmodel/
│   │   │   └── AssignmentViewModel.kt        # StateFlow: CRUD, tìm kiếm, lọc, nhóm theo hạn nộp, thống kê
│   │   ├── theme/
│   │   │   ├── Color.kt                      # Bảng màu Indigo – Violet (Sáng / Tối)
│   │   │   ├── Theme.kt                      # Sổ Đầu Bài Theme
│   │   │   └── Type.kt                       # Typography với Be Vietnam Pro
│   │   ├── components/
│   │   │   ├── CommonComponents.kt           # Thẻ tổng quan, chip lọc, thẻ bài tập, empty state...
│   │   │   └── AssignmentEditorSheet.kt      # ModalBottomSheet thêm / sửa, DatePicker, TimePicker
│   │   └── screens/
│   │       ├── AssignmentsScreen.kt          # Màn hình Bài tập
│   │       └── StatisticsScreen.kt           # Màn hình Thống kê (vòng tròn, biểu đồ cột ngang Compose)
└── res/
    ├── font/be_vietnam_pro.ttf               # Phông chữ tiếng Việt tích hợp sẵn offline
    ├── drawable/                             # Adaptive launcher icon foreground/background
    ├── mipmap-*/                             # Icon ứng dụng đầy đủ độ phân giải (vuông & tròn)
    └── values/
        ├── strings.xml                       # Toàn bộ chuỗi giao diện tiếng Việt
        ├── colors.xml
        └── themes.xml                        # Theme.SoDauBai

app/src/test/java/com/k235480106068/sodaubai/ # ExampleUnitTest, ExampleRobolectricTest
app/src/androidTest/java/com/k235480106068/sodaubai/ # ExampleInstrumentedTest
images/                                       # Ảnh minh họa thực tế của quá trình thực hiện
nhatky.md                                     # Nhật ký 4 bước: ý tưởng → AI Studio → build → chạy máy ảo
```

---

## 5. Hướng dẫn mở và chạy dự án bằng Android Studio

1. **Chuẩn bị môi trường:** Cài đặt **Android Studio** phiên bản mới (bản đã dùng khi thực hiện: Android Studio 2026.2.3 Patch 1) và Android SDK Platform 37.
2. **Mở dự án:** Chọn **File → Open…** và trỏ tới thư mục gốc của dự án `TEE0419_BaiTap2_SoDauBai_K235480106068`.
3. **Đồng bộ Gradle:** Chờ Android Studio tải và đồng bộ các thư viện AndroidX. Dự án không dùng Firebase nên **không cần** `google-services.json` hay API key; plugin Google Services chỉ cảnh báo `File google-services.json is missing` (đã đặt `missingGoogleServicesStrategy = WARN`) và không ảnh hưởng đến APK.
4. **Chạy ứng dụng:**
   - Chọn máy ảo Android (AVD) hoặc thiết bị thật chạy **Android 7.0 (API 24)** trở lên.
   - Nhấn nút **Run ▶** (hoặc `Shift + F10`) để cài đặt và trải nghiệm ứng dụng **Sổ Đầu Bài**.
5. **Build APK bằng dòng lệnh (tuỳ chọn):**
   - Windows: `gradlew.bat :app:assembleDebug --console=plain`
   - Linux/macOS: `./gradlew :app:assembleDebug --console=plain`
   - APK đầu ra: `app/build/outputs/apk/debug/app-debug.apk`.
   - Lưu ý: cấu hình debug của dự án dùng `debug.keystore` ở thư mục gốc (đã được `.gitignore` bỏ qua). Nếu máy khác chưa có tệp này, tạo lại bằng `keytool`:
     ```bash
     keytool -genkeypair -v -keystore debug.keystore -alias androiddebugkey -storepass android -keypass android -keyalg RSA -keysize 2048 -validity 10000 -dname "CN=Android Debug,O=Android,C=US"
     ```
6. **Chạy kiểm thử đơn vị (tuỳ chọn):**
   ```bash
   gradlew.bat :app:testDebugUnitTest --console=plain
   ```

---

## 6. Kết quả kiểm thử thực tế (tóm tắt)

- **Build dòng lệnh:** `BUILD SUCCESSFUL in 1m 33s` (39 tác vụ) → `app-debug.apk` 19.073.603 byte.
- **Kiểm thử đơn vị:** `:app:testDebugUnitTest` → `BUILD SUCCESSFUL in 45s`, 2/2 bài kiểm thử đạt (`ExampleUnitTest`, `ExampleRobolectricTest`).
- **Build trong Android Studio:** **Generate APKs** → *"Build completed successfully for 1 module. Module 'So_Dau_Bai.app': locate or analyze the APK."* → `app-debug.apk` 19.081.926 byte.
- **Chạy thật trên máy ảo Android 17 (API 37), màn hình 1080×2400:** cài đặt và mở ứng dụng thành công; đã thao tác thật qua `adb` các chức năng: thêm bài tập mới, kiểm tra dữ liệu bắt buộc, mở bộ chọn ngày/giờ, tìm kiếm, lọc theo trạng thái, đánh dấu hoàn thành nhanh, chỉnh sửa, xóa có xác nhận (Hủy/Xóa), xem Thống kê và kiểm tra dữ liệu còn nguyên sau khi `force-stop` rồi mở lại. Chi tiết và ảnh minh họa ở [nhatky.md](nhatky.md).

---

## 7. Tác giả

- **Tác giả:** Lê Đỗ Hoàng Thiện
- **MSSV:** K235480106068
- **Lớp:** K59KTP
- **Học phần:** Phát triển ứng dụng trên thiết bị di động (Android) — TEE0419 — Lớp 59KMT
- **Bài tập:** Bài tập số 2 — Vibe coding ứng dụng Android với AI Studio
- **Nhật ký thực hiện:** [nhatky.md](nhatky.md)

---

## 8. Hình ảnh minh họa

### 01-y-tuong-prompt

Google AI Studio Playground: AI trả lời bằng prompt hoàn chỉnh (Gemini Hydrogen, Thinking level High)

<img width="1899" height="939" alt="01-y-tuong-prompt" src="https://github.com/user-attachments/assets/672d5752-5365-441c-8bf2-756a59605af9" />

### 01a-playground-temporary-chat

Playground mở ở chế độ Temporary chat trước khi gửi ý tưởng

<img width="1899" height="939" alt="01a-playground-temporary-chat" src="https://github.com/user-attachments/assets/0c579ab1-8d9e-4898-aed3-5852cadbd131" />


### 01b-prompt-da-mo-rong

Khung prompt hoàn chỉnh được mở rộng trong Playground

<img width="1899" height="939" alt="01b-prompt-da-mo-rong" src="https://github.com/user-attachments/assets/4465fe00-2475-41cc-8a54-f451843e5413" />


### 02-aistudio-sinh-code

AI Studio Build: Gemini Helium chạy 4m 51s, sinh xong dự án kèm preview ứng dụng "Sổ Đầu Bài"

<img width="1899" height="939" alt="02-aistudio-sinh-code" src="https://github.com/user-attachments/assets/f9271e54-76c3-4878-ae79-e6689c11b055" />


### 02b-aistudio-code

Tab Code của AI Studio: cây tệp dự án, `metadata.json`, `ic_launcher_foreground.xml` và mã nguồn Kotlin

<img width="1899" height="939" alt="02b-aistudio-code" src="https://github.com/user-attachments/assets/36b35d4d-0f23-4ae6-a3c9-f73230fc0c19" />


### 04-android-studio-build

Android Studio build APK thành công

<img width="1920" height="1080" alt="04-android-studio-build" src="https://github.com/user-attachments/assets/094e7b15-d7e5-4aa1-b6fa-9282da0594fa" />


### 05-app-chay-tren-dien-thoai

Ứng dụng chạy trên máy ảo Android

<img width="1920" height="1080" alt="05-app-chay-tren-dien-thoai" src="https://github.com/user-attachments/assets/847594e0-8736-473c-9d32-37d2fdd5b291" />


### 05b-app-tong-quan

Màn hình **Bài tập** lần mở đầu: 9 bài tập mẫu, tổng quan 9 / 2 / 5 / 1, tiến độ 22%, nhóm *Quá hạn* và *Hôm nay*

<img width="1080" height="2400" alt="05b-app-tong-quan" src="https://github.com/user-attachments/assets/075fa3fd-f4f9-470d-9159-3cbd8bdd7e53" />


### 05c-app-thong-ke

Màn hình **Thống kê học tập**: tỷ lệ hoàn thành 33%, phân bố theo trạng thái, biểu đồ cột ngang theo môn học

<img width="1080" height="2400" alt="05c-app-thong-ke" src="https://github.com/user-attachments/assets/2f7c1e86-4fd4-4a38-89ba-8e08975351dd" />


### 05d-them-bai-tap

Form **Thêm bài tập mới** đã điền đủ: "Bao cao thuc hanh Linux", môn "He dieu hanh", ưu tiên Cao, trạng thái Đang làm, hạn 31/12/2026 • 23:59

<img width="1080" height="2400" alt="05d-them-bai-tap" src="https://github.com/user-attachments/assets/9cf85352-b227-4bb7-93d9-f2dd07b8014e" />


### 05e-danh-sach-sau-khi-them

Danh sách sau khi lưu: bài tập mới nằm trong nhóm *Ngày mai* (2 bài) và nhóm *7 ngày tới* (3 bài)

<img width="1080" height="2400" alt="05e-danh-sach-sau-khi-them" src="https://github.com/user-attachments/assets/e10e87cc-b84b-4531-9fb1-dafb4086365d" />


### 05f-tim-kiem

**Tìm kiếm** từ khóa "Linux": chỉ còn đúng bài tập vừa thêm

<img src="images/05f-tim-kiem.png" width="300" alt="05f-tim-kiem">

### 05g-chinh-sua-bai-tap

Form **Chỉnh sửa bài tập**: đổi tên thành "Bao cao thuc hanh Linux - ban 2", đổi độ ưu tiên sang Trung bình

<img width="1080" height="2400" alt="05f-tim-kiem" src="https://github.com/user-attachments/assets/1d5b8406-552a-43ef-a739-14e01da05fc6" />


### 05h-xac-nhan-xoa

Hộp thoại **xác nhận xóa** bài tập kèm hai nút Hủy / Xóa

<img width="1080" height="2400" alt="05h-xac-nhan-xoa" src="https://github.com/user-attachments/assets/236be1f5-99d6-49b1-be2e-b2ccc3de5f81" />


### 05i-thong-ke-7-ngay-toi

Phần dưới màn hình Thống kê: đủ 9 môn học và thẻ *Sắp đến hạn trong 7 ngày tới*

<img width="1080" height="2400" alt="05i-thong-ke-7-ngay-toi" src="https://github.com/user-attachments/assets/19536005-3b9c-4fe6-9718-a9c5d9011f15" />


### 05j-hoan-thanh-nhanh

Sau khi bấm nút tròn đánh dấu hoàn thành nhanh: tổng quan cập nhật 10 / 3 / 6 / 0, tiến độ 30%

<img width="1080" height="2400" alt="05j-hoan-thanh-nhanh" src="https://github.com/user-attachments/assets/3100ea6b-fbcd-4385-b5c9-b2832b4793a3" />


### 05k-loc-dang-lam

**Lọc trạng thái** "Đang làm": danh sách chỉ hiển thị các bài đang thực hiện

<img width="1080" height="2400" alt="05k-loc-dang-lam" src="https://github.com/user-attachments/assets/d3e252a0-f015-4827-84a1-4e5cd64f690a" />


### 05l-loc-da-xong

**Lọc trạng thái** "Đã xong": nhóm *Đã xong (trước đó)* với 3 bài

<img width="1080" height="2400" alt="05l-loc-da-xong" src="https://github.com/user-attachments/assets/a1df7e22-56fb-40f3-9376-cc02d1cf0133" />


### 05m-kiem-tra-du-lieu-bat-buoc

Kiểm tra dữ liệu bắt buộc khi bỏ trống Tên bài tập / Môn học

<img width="1080" height="2400" alt="05m-kiem-tra-du-lieu-bat-buoc" src="https://github.com/user-attachments/assets/f9146ede-e0a4-4b78-ba94-0403386c911a" />


### 05n-chon-gio-nop

Hộp thoại **Chọn giờ nộp** (TimePicker 24h)

<img width="1080" height="2400" alt="05n-chon-gio-nop" src="https://github.com/user-attachments/assets/e0debf19-1cd6-4e8e-b84f-247431ace79d" />


