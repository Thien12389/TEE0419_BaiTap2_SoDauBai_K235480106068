# Nhật ký thực hiện — Bài tập số 2: Vibe coding ứng dụng Android "Sổ Đầu Bài"

## Thông tin chung

| Mục | Nội dung |
|---|---|
| Sinh viên | **Lê Đỗ Hoàng Thiện** — MSSV **K235480106068** — Lớp **K59KTP** |
| Học phần | Phát triển ứng dụng trên thiết bị di động (Android) — Mã TEE0419 — Lớp 59KMT |
| Ứng dụng | **Sổ Đầu Bài** — quản lý bài tập, hạn nộp và tiến độ học tập cho sinh viên (`com.k235480106068.sodaubai`) |
| Repository | Chưa tạo/push trong quá trình thực hiện này — thư mục dự án được bàn giao nguyên vẹn để tác giả tự tạo repository GitHub Public và push (xem mục 2.3) |
| Ngày thực hiện | 30/12/2026 (giờ Việt Nam) |
| Công cụ | Google AI Studio (Playground + Build → "Build an Android app"), Android Studio 2026.2.3 Patch 1, Android Emulator (AVD `Medium_Phone_API_37.0`, Android 17 / API 37), `adb` |

**Tóm tắt 4 bước:**

1. **Xây dựng prompt:** từ ý tưởng "Sổ Đầu Bài" → trao đổi với AI trong Google AI Studio Playground → thu được prompt hoàn chỉnh 9.143 ký tự.
2. **Sinh mã nguồn:** dán prompt vào Google AI Studio (chế độ Build → "Build an Android app") → Gemini Helium chạy 4m 51s, sinh mã nguồn Kotlin + Jetpack Compose, README.md và preview ứng dụng → tải gói ZIP về máy.
3. **Biên dịch:** đưa mã nguồn vào thư mục dự án, sửa `namespace`, bổ sung `gradlew.bat`, `debug.keystore`, `local.properties` → build thành công bằng cả dòng lệnh lẫn Android Studio.
4. **Chạy thử:** cài APK lên máy ảo Android 17, kiểm thử thật thêm / sửa / xóa / tìm kiếm / lọc / hoàn thành nhanh / thống kê / lưu trữ offline và chụp ảnh minh họa.

---

## Bước 1. Xây dựng prompt

### 1.1. Ý tưởng ban đầu

Ứng dụng **"Sổ Đầu Bài"** giúp sinh viên quản lý bài tập về nhà, hạn nộp và tiến độ học tập: thêm / sửa / xóa bài tập (tên bài tập, môn học, hạn nộp ngày + giờ, độ ưu tiên Cao/Trung bình/Thấp, trạng thái Chưa làm/Đang làm/Đã xong, ghi chú); màn hình chính *Bài tập* có thẻ tổng quan, tìm kiếm, lọc theo trạng thái, nhóm theo hạn nộp, đánh dấu hoàn thành nhanh và xóa nhanh có xác nhận; màn hình *Thống kê* có tỷ lệ hoàn thành, số bài theo trạng thái, biểu đồ thanh ngang theo môn học và thống kê bài tập sắp đến hạn trong 7 ngày. Ứng dụng dùng giao diện tiếng Việt, tông màu xanh dương – tím (indigo/violet), hoạt động **100% offline**, viết bằng **Kotlin + Jetpack Compose Material 3**, lưu dữ liệu bằng `SharedPreferences` + `org.json`, `minSdk 24`, `applicationId` là `com.k235480106068.sodaubai`, kèm `README.md` có thông tin tác giả.

### 1.2. Trao đổi với AI để tinh chỉnh prompt

Công cụ: **Google AI Studio → Playground** (chế độ *Temporary chat*, model hiển thị trong ảnh là *Gemini Hydrogen (gemini-4-hydrogen)*, *Thinking level: High*).

**Tin nhắn đầu tiên gửi vào Playground (nguyên văn):**

```text
Tôi muốn xây dựng một ứng dụng Android bằng Google AI Studio (chế độ Build, chọn "Build an Android app"). Hãy giúp tôi biến ý tưởng dưới đây thành một prompt hoàn chỉnh, rõ ràng, duy nhất để dán thẳng vào AI Studio.

Ý tưởng: Ứng dụng "Sổ Đầu Bài" — sổ quản lý bài tập về nhà, hạn nộp và tiến độ học tập cho sinh viên, giao diện tiếng Việt, hoạt động offline.
Chức năng mong muốn:
- Thêm / sửa / xóa bài tập (tên bài tập, môn học, hạn nộp ngày + giờ, độ ưu tiên Cao/Trung bình/Thấp, trạng thái Chưa làm/Đang làm/Đã xong, ghi chú).
- Màn hình chính "Bài tập": thẻ tổng quan (tổng số bài, đã xong, sắp đến hạn, quá hạn, tiến độ hoàn thành); tìm kiếm theo tên/môn học/ghi chú; lọc theo trạng thái; danh sách nhóm theo hạn nộp (Quá hạn, Hôm nay, Ngày mai, 7 ngày tới, Sau này); đánh dấu hoàn thành nhanh; xóa nhanh có xác nhận.
- Màn hình "Thống kê": tỷ lệ hoàn thành, số bài theo trạng thái, biểu đồ thanh ngang số bài tập theo môn học, thống kê bài tập sắp đến hạn trong 7 ngày.
- Có 8–10 bài tập mẫu thực tế ở lần mở đầu tiên; nếu người dùng xóa hết thì không tự tạo lại.
Yêu cầu kỹ thuật:
- Kotlin + Jetpack Compose, Material 3, một Activity, ViewModel + StateFlow; giao diện tiếng Việt, tông màu xanh dương – tím (indigo/violet) trẻ trung, hỗ trợ sáng/tối.
- Lưu dữ liệu cục bộ bằng SharedPreferences + JSON (không dùng Room, Gson/Moshi, Firebase, Retrofit; không cần Internet, không khai báo quyền INTERNET).
- Không dùng thư viện bên thứ ba ngoài Jetpack Compose / Material 3 / Lifecycle.
- minSdk 24, applicationId com.k235480106068.sodaubai.
- Kèm README.md tiếng Việt giới thiệu dự án và tác giả: Lê Đỗ Hoàng Thiện — MSSV K235480106068 — lớp K59KTP.
```

**Prompt hoàn chỉnh do AI trả lời (9.143 ký tự, được sao chép nguyên văn và dùng trực tiếp cho Bước 2):**

```text
Build a complete, production-quality native Android application named "Sổ Đầu Bài" — an offline homework, assignment deadline, and study progress manager for Vietnamese university students.

### 1. Project Configuration & Strict Technical Constraints
- Language & UI: Kotlin + Jetpack Compose + Material 3 (`androidx.compose.material3`).
- Architecture: Single-Activity (`MainActivity`), MVVM using `ViewModel` + `StateFlow`.
- Package & Application ID: `com.k235480106068.sodaubai` (`applicationId = "com.k235480106068.sodaubai"`).
- `minSdk = 24` (use `java.util.Calendar` and `java.text.SimpleDateFormat` with `Locale("vi", "VN")` for all date/time logic instead of `java.time` so it compiles and runs cleanly on API 24+ without desugaring issues).
- Allowed Dependencies ONLY: Standard AndroidX Core, Activity Compose, Jetpack Compose UI/Foundation/Material3/Material Icons Extended, and AndroidX Lifecycle (`lifecycle-viewmodel-compose`, `lifecycle-runtime-compose`).
- Strictly FORBIDDEN: Do NOT use Room, Gson, Moshi, kotlinx-serialization, Hilt/Dagger, Koin, Retrofit, Firebase, any third-party charting library, or any external libraries.
- 100% Offline: Do NOT declare the `INTERNET` permission in `AndroidManifest.xml`.
- Localization: 100% of visible UI text, labels, buttons, placeholders, validation messages, dialogs, empty states, and date/time formatting (`dd/MM/yyyy • HH:mm`) must be in natural Vietnamese. Set `app_name` in `strings.xml` to `Sổ Đầu Bài`.

### 2. Visual Design & Theme
- Material 3 design with a youthful, modern Indigo–Violet (xanh dương – tím) color palette.
- Define explicit custom `lightColorScheme` and `darkColorScheme` (do not rely solely on dynamic colors) featuring Indigo (`#4F46E5` / `#6366F1`) as primary, Violet (`#7C3AED` / `#8B5CF6`) as secondary, clean card surfaces, and high-contrast semantic colors for priorities and statuses. Automatically adapt to system Light/Dark mode.
- Bottom Navigation Bar (`NavigationBar`) with 2 tabs:
  1. `Bài tập` (Assignments icon)
  2. `Thống kê` (BarChart/Analytics icon)

### 3. Data Model & Local Persistence
- Create an `Assignment` data class:
  - `id: String` (UUID string)
  - `title: String` (Tên bài tập)
  - `subject: String` (Môn học)
  - `dueDateMillis: Long` (Hạn nộp ngày + giờ in epoch milliseconds)
  - `priority: Priority` enum: `CAO` ("Cao"), `TRUNG_BINH` ("Trung bình"), `THAP` ("Thấp")
  - `status: Status` enum: `CHUA_LAM` ("Chưa làm"), `DANG_LAM` ("Đang làm"), `DA_XONG` ("Đã xong")
  - `notes: String` (Ghi chú)
  - `createdAtMillis: Long`
- Local Storage: Implement a repository using `SharedPreferences` and Android's built-in `org.json.JSONArray` / `org.json.JSONObject` to serialize and deserialize the list of assignments.
- First-Launch Sample Data Seeding:
  - Use a boolean flag in `SharedPreferences` (e.g., `"has_seeded_sample_data"`).
  - ONLY when `"has_seeded_sample_data"` is `false`, pre-populate 9 realistic Vietnamese student assignments (e.g., subjects like *Lập trình Android*, *Cơ sở dữ liệu*, *Mạng máy tính*, *Trí tuệ nhân tạo*, *Cấu trúc dữ liệu & Giải thuật*, *Hệ điều hành*, *Công nghệ phần mềm*, *Tiếng Anh chuyên ngành*, *Xác suất thống kê*) with deadlines relative to the current system time covering Overdue, Today, Tomorrow, Next 7 days, and Later, with mixed priorities, statuses, and helpful Vietnamese notes.
  - Immediately set `"has_seeded_sample_data"` to `true`. If the user later deletes all assignments, keep the list empty and NEVER re-create sample data on subsequent launches.

### 4. Screen 1: "Bài tập" (Main Screen)
- Top App Bar: Title `"Sổ Đầu Bài"`.
- Summary Overview Card (Thẻ tổng quan):
  - Display 4 key metrics cleanly in a 2x2 grid or 4-column stat row:
    - `Tổng số`: total assignments
    - `Đã xong`: assignments with status `DA_XONG`
    - `Sắp đến hạn`: incomplete assignments (`status != DA_XONG`) due from now through the end of the next 7 days
    - `Quá hạn`: incomplete assignments (`status != DA_XONG`) whose `dueDateMillis < System.currentTimeMillis()`
  - Display a completion progress section below the metrics: `"Tiến độ hoàn thành"` with percentage (`XX%`) and a Material 3 `LinearProgressIndicator`.
- Search & Filter Controls:
  - Search bar (`OutlinedTextField` or Material 3 search box) with placeholder `"Tìm tên bài tập, môn học, ghi chú..."` and a clear (`X`) button when non-empty. Searches case-insensitively across `title`, `subject`, and `notes`.
  - Horizontally scrollable `FilterChip` row for status filtering: `"Tất cả"`, `"Chưa làm"`, `"Đang làm"`, `"Đã xong"`.
- Grouped Assignment List (`LazyColumn`):
  - Group filtered assignments by deadline relative to today (using `Calendar` day boundaries), sorted by `dueDateMillis` ascending inside each group:
    1. `"Quá hạn"` — ONLY incomplete tasks (`status != DA_XONG`) with `dueDateMillis < now`.
    2. `"Hôm nay"` — tasks due today (excluding incomplete tasks already in `"Quá hạn"`).
    3. `"Ngày mai"` — tasks due tomorrow.
    4. `"7 ngày tới"` — tasks due from day +2 through day +7.
    5. `"Sau này"` — tasks due after day +7.
    6. `"Đã xong (trước đó)"` — completed tasks (`status == DA_XONG`) whose due date was before today (so completed past tasks remain accessible under "Tất cả" or "Đã xong" without ever being marked overdue).
  - Show section headers with group title and item count badge. Hide empty groups. Show a friendly Vietnamese empty-state UI if no assignments match or the list is empty.
- Assignment Card Design:
  - Left quick-complete toggle (`Checkbox` or circular check button): tapping toggles between `DA_XONG` and `CHUA_LAM` immediately and persists to `SharedPreferences`.
  - Content: Title (with strikethrough and muted opacity when `DA_XONG`), Subject tag, formatted due date/time (`dd/MM/yyyy • HH:mm`, highlighted in error/red color if overdue), Priority badge (`Cao`, `Trung bình`, `Thấp` with distinct colors), Status chip (`Chưa làm`, `Đang làm`, `Đã xong`), and up to 2 lines of `notes` if non-blank.
  - Quick delete icon button (`Icons.Default.DeleteOutline`) on the card: tapping opens a Vietnamese confirmation `AlertDialog` (`"Xóa bài tập"`, `"Bạn có chắc chắn muốn xóa bài tập \"...\" không?"`, `"Hủy"`, `"Xóa"`).
  - Tapping the card opens the Add/Edit bottom sheet or dialog pre-filled with that assignment.
- Add / Edit Assignment UI:
  - Triggered by a `FloatingActionButton` (`+`) for adding, or tapping a card for editing.
  - Fields inside a scrollable `ModalBottomSheet` (or full-screen Material 3 dialog):
    - `Tên bài tập *` (validation error in Vietnamese if blank)
    - `Môn học *` (validation error in Vietnamese if blank)
    - `Hạn nộp`: interactive Date button (opens Material 3 `DatePickerDialog`) + interactive Time button (opens Material 3 `TimePicker` inside an `AlertDialog`), displaying selected `dd/MM/yyyy` and `HH:mm`.
    - `Độ ưu tiên`: 3 selectable chips (`Cao`, `Trung bình`, `Thấp`)
    - `Trạng thái`: 3 selectable chips (`Chưa làm`, `Đang làm`, `Đã xong`)
    - `Ghi chú`: multi-line `OutlinedTextField`
    - Action buttons: `"Hủy"` and `"Lưu"` (and when editing, an optional `"Xóa bài tập"` text button with confirmation).

### 5. Screen 2: "Thống kê" (Statistics Screen)
- Top App Bar: Title `"Thống kê học tập"`.
- Completion Rate Card (`"Tỷ lệ hoàn thành"`):
  - Displays overall completion percentage prominently, a visual progress indicator, and `"X / Y bài tập đã hoàn thành"`.
- Status Breakdown Card (`"Theo trạng thái"`):
  - Clean 3-column summary showing counts and colored indicators for `"Chưa làm"`, `"Đang làm"`, and `"Đã xong"`.
- Subject Horizontal Bar Chart Card (`"Số bài tập theo môn học"`):
  - Built purely with native Jetpack Compose (`Row`, `Box`, `Text`, `LinearProgressIndicator` or custom `Canvas` bars — NO external libraries).
  - Lists each unique subject sorted by count descending, showing subject name, a smooth Indigo–Violet horizontal bar proportional to the highest subject count, and the numeric count (`X bài`).
- Upcoming 7 Days Card (`"Sắp đến hạn trong 7 ngày tới"`):
  - Summary counts of incomplete assignments due `"Hôm nay"`, `"Ngày mai"`, and `"Trong 7 ngày tới"` (plus an overdue reminder count if any).
  - Compact list of upcoming incomplete assignments due within the next 7 days sorted by nearest deadline, showing title, subject, and due date/time.
- Handle empty state gracefully in Vietnamese when there are 0 assignments.

### 6. Documentation (`README.md`)
- Create a `README.md` file in the root directory written entirely in Vietnamese, containing:
  - Project title (`Sổ Đầu Bài`) and concise overview of the app.
  - List of implemented features.
  - Tech stack & architecture (Kotlin, Jetpack Compose, Material 3, Single-Activity, ViewModel + StateFlow, offline `SharedPreferences` + JSON, `minSdk 24`, `applicationId com.k235480106068.sodaubai`).
  - Author section clearly stating:
    - **Tác giả:** Lê Đỗ Hoàng Thiện
    - **MSSV:** K235480106068
    - **Lớp:** K59KTP

Ensure all generated Gradle files, AndroidManifest, resources, Kotlin source files, and `README.md` compile cleanly with zero unresolved references or missing imports.
```

### 1.3. Hình ảnh

<img src="images/01-y-tuong-prompt.png" width="700" alt="Google AI Studio Playground trả lời bằng prompt hoàn chỉnh cho ứng dụng Sổ Đầu Bài">

*Hình 01 — Google AI Studio Playground (Temporary chat, Gemini Hydrogen, Thinking level High): AI trả lời bằng một prompt hoàn chỉnh để dán thẳng vào AI Studio Build.*

<img src="images/01a-playground-temporary-chat.png" width="700" alt="Google AI Studio Playground ở chế độ Temporary chat trước khi gửi ý tưởng">

*Hình 01a — Playground mở ở chế độ Temporary chat trước khi gửi ý tưởng "Sổ Đầu Bài".*

<img src="images/01b-prompt-da-mo-rong.png" width="700" alt="Khung prompt hoàn chỉnh được mở rộng trong Playground">

*Hình 01b — Khung prompt hoàn chỉnh do AI trả lời (mở rộng khung code; nội dung đầy đủ ở mục 1.2).*

---

## Bước 2. Sinh mã nguồn bằng Google AI Studio

### 2.1. Gửi prompt vào AI Studio chế độ Build

- Mở **Google AI Studio → Build → New app → "Build an Android app"**, dán nguyên văn prompt hoàn chỉnh ở mục 1.2.
- Kết quả: **Gemini Helium • Ran for 4m 51s** — AI tự đặt tên ứng dụng là **"Sổ Đầu Bài"** (*"Ứng dụng ngoại tuyến quản lý bài tập, hạn nộp và tiến độ học tập dành cho sinh viên Việt Nam."*). URL ứng dụng: <https://aistudio.google.com/apps/a0fbefbc-189b-4893-a9b2-88f72f3324ad>
- Kế hoạch thực hiện AI Studio hiển thị gồm 7 bước: thiết lập nguyên tắc dự án, nhận diện thương hiệu & icon, mô hình dữ liệu & lưu trữ offline, theme Material 3 Indigo – Violet, màn hình *Bài tập* & form soạn thảo, màn hình *Thống kê*, viết README & xác minh build.
- Khung **Preview** bên phải hiển thị ứng dụng thật đang chạy: tiêu đề *"Sổ Đầu Bài / Thứ Tư, 30/12/2026"*; thẻ tổng quan **9 Tổng số / 2 Đã xong / 5 Sắp đến hạn / 1 Quá hạn / 22% Tiến độ**; thanh tìm kiếm; các chip lọc *Tất cả / Chưa làm / Đang làm / Đã xong*; nhóm *Quá hạn* (bài "Hoàn thiện ứng dụng Quản lý chi tiêu với Jetpack Compose", môn *Lập trình Android*, 29/12/2026 • 17:00, Cao, Chưa làm) và nhóm *Hôm nay* (bài "Viết báo cáo thiết kế ERD và chuẩn hóa 3NF", môn *Cơ sở dữ liệu*).

<img src="images/02-aistudio-sinh-code.png" width="750" alt="Google AI Studio Build sinh mã nguồn ứng dụng Sổ Đầu Bài thành công, kèm preview">

*Hình 02 — Google AI Studio (Build): Gemini Helium chạy 4m 51s, sinh xong dự án; khung Preview bên phải hiển thị ứng dụng "Sổ Đầu Bài" đang hoạt động với 9 bài tập mẫu.*

<img src="images/02b-aistudio-code.png" width="750" alt="Tab Code của AI Studio với cây tệp dự án Sổ Đầu Bài">

*Hình 02b — Tab Code của AI Studio: cây tệp dự án (`app/src/main/java/com/k235480106068/sodaubai/...`), `metadata.json`, `ic_launcher_foreground.xml` và mã nguồn Kotlin.*

### 2.2. Tải gói mã nguồn từ AI Studio

- Trong AI Studio chọn **Export → Download as .zip file** để tải toàn bộ mã nguồn: tệp ZIP **763.983 byte**, **52 tệp** (tên gợi ý "sổ-đầu-bài.zip").
- Kiểm tra gói ZIP sau khi giải nén:
  - `README.md` tiếng Việt (5.057 byte) có đầy đủ thông tin tác giả **Lê Đỗ Hoàng Thiện — MSSV K235480106068 — Lớp K59KTP**.
  - `metadata.json` (tên ứng dụng "Sổ Đầu Bài"), `gradlew`, `gradle/wrapper/gradle-wrapper.jar`, `gradle-wrapper.properties` (Gradle 9.3.1), **không có `gradlew.bat`**, **không có `debug.keystore`**.
  - Mã nguồn Kotlin: `MainActivity.kt`, `model/Assignment.kt`, `data/DateTimeUtils.kt`, `data/AssignmentRepository.kt`, `ui/viewmodel/AssignmentViewModel.kt`, `ui/components/CommonComponents.kt`, `ui/components/AssignmentEditorSheet.kt`, `ui/screens/AssignmentsScreen.kt`, `ui/screens/StatisticsScreen.kt`, `ui/theme/{Color,Theme,Type}.kt`.
  - Tài nguyên: font `be_vietnam_pro.ttf`, icon launcher đầy đủ (adaptive + mipmap), `strings.xml` toàn bộ tiếng Việt, `themes.xml` (`Theme.SoDauBai`), ảnh `ic_sodaubai_foreground_1798633286328.jpg`.
  - `AndroidManifest.xml` **không khai báo quyền `INTERNET`**; `app/build.gradle.kts` có `applicationId = "com.k235480106068.sodaubai"`, `minSdk = 24`, `compileSdk`/`targetSdk = 37`, AGP 9.1.1, Kotlin 2.4.21, Compose BOM 2026.06.01; các thư viện Room/Firebase/Moshi/Retrofit… đều bị comment.
  - Điểm cần sửa: `namespace = "com.example"` (chưa khớp `applicationId`), 6 tệp dùng `import com.example.R`, các bài kiểm thử nằm trong package `com.example`, `.gitignore` chưa có `.idea/`.

### 2.3. Đóng gói bàn giao & việc tạo repository GitHub của tác giả

Theo yêu cầu bàn giao, trong quá trình thực hiện **không tạo repository GitHub và không push thay tác giả**; toàn bộ mã nguồn, tài liệu và ảnh minh họa được đóng gói trong thư mục `TEE0419_BaiTap2_SoDauBai_K235480106068`. Vì vậy ảnh `images/03-push-github.png` **chưa có** (không tạo ảnh giả) và sẽ do tác giả chụp sau khi push.

**Việc tác giả cần làm để hoàn tất Bước 2:**

1. Tạo repository **Public** trên GitHub (gợi ý tên: `TEE0419_BaiTap2_SoDauBai_K235480106068`), không khởi tạo sẵn README/gitignore để tránh xung đột.
2. Mở terminal tại thư mục dự án và chạy:
   ```bash
   git init
   git add .
   git status          # kiểm tra không có build/, .gradle/, .idea/, local.properties, debug.keystore
   git commit -m "Bai tap 2: Vibe coding ung dung So Dau Bai bang Google AI Studio"
   git branch -M main
   git remote add origin https://github.com/<tài-khoản-GitHub-của-tác-giả>/TEE0419_BaiTap2_SoDauBai_K235480106068.git
   git push -u origin main
   ```
   (`.gitignore` đã bỏ qua `.idea/`, `.gradle/`, `.kotlin/`, `build/`, `local.properties`, `debug.keystore`, `.env`.)
3. Mở trang repository trên trình duyệt, chụp ảnh toàn trang (thấy nhánh `main`, commit đầu tiên, cây thư mục `app`, `gradle`, `images`, `README.md`, `nhatky.md`) và lưu thành **`images/03-push-github.png`**.
4. Bổ sung ảnh `03-push-github.png` vào mục 8 của `README.md` và bảng danh mục ảnh cuối file này (thay dòng ghi chú "chưa có").

---

## Bước 3. Biên dịch bằng Android Studio

### 3.1. Môi trường

- Máy: Windows, RAM 8 GB; **Android Studio 2026.2.3 Patch 1** (dùng JDK đi kèm — JetBrains Runtime), Android SDK Platform 36 & 37.0, Build-Tools 36.0.0 & 37.0.0.
- Thư mục dự án: `C:\bt31\TEE0419_BaiTap2_SoDauBai_K235480106068` (sao chép từ gói ZIP đã giải nén của AI Studio).

### 3.2. Các vấn đề gặp phải khi đưa ZIP AI Studio vào build và cách xử lý

| # | Vấn đề thực tế | Cách xử lý |
|---|---|---|
| 1 | `app/build.gradle.kts` đặt `namespace = "com.example"` trong khi `applicationId = "com.k235480106068.sodaubai"`; 6 tệp mã nguồn chính dùng `import com.example.R`; 3 tệp kiểm thử nằm trong package `com.example`. | Đổi `namespace` thành `"com.k235480106068.sodaubai"`, đổi 6 dòng import thành `import com.k235480106068.sodaubai.R` (`MainActivity.kt`, `AssignmentEditorSheet.kt`, `CommonComponents.kt`, `AssignmentsScreen.kt`, `StatisticsScreen.kt`, `Type.kt`) và chuyển 3 tệp kiểm thử (`ExampleUnitTest.kt`, `ExampleRobolectricTest.kt`, `ExampleInstrumentedTest.kt`) sang package `com.k235480106068.sodaubai` cho khớp cấu trúc dự án. |
| 2 | Gói ZIP AI Studio **không có `gradlew.bat`** (chỉ có `gradlew` cho Linux/macOS) nên không chạy được wrapper trên Windows. | Sao chép `gradlew.bat` tương thích Gradle 9.3.1 từ dự án Android trước đó trên cùng máy (wrapper `gradle-wrapper.jar`/`gradle-wrapper.properties` của dự án mới cũng là Gradle 9.3.1), sau đó chạy thử `gradlew.bat :app:assembleDebug` → thành công. |
| 3 | Gói ZIP **không có `debug.keystore`** để ký APK debug (cấu hình debug của AI Studio trỏ tới `${rootDir}/debug.keystore`). | Tạo bằng `keytool` của JBR: `keytool -genkeypair -v -keystore debug.keystore -alias androiddebugkey -storepass android -keypass android -keyalg RSA -keysize 2048 -validity 10000 -dname "CN=Android Debug,O=Android,C=US"`. Tệp này và `local.properties` (`sdk.dir=C\:\\Users\\vilas\\AppData\\Local\\Android\\Sdk`) đã nằm trong `.gitignore`. |
| 4 | `.gitignore` của AI Studio chưa có `.idea/`. | Bổ sung `.idea/` vào `.gitignore` để không đưa cấu hình IDE lên repository. |
| 5 | Plugin Google Services cảnh báo `File google-services.json is missing`. | Ứng dụng không dùng Firebase nên không tạo tệp này; dự án đặt `missingGoogleServicesStrategy = WARN` nên build vẫn thành công, cảnh báo không ảnh hưởng APK. |
| 6 | Kotlin cảnh báo deprecated: `Icons.Filled.Assignment`, `Icons.Outlined.Assignment` (`MainActivity.kt`, `AssignmentsScreen.kt`) và `Icons.Outlined.MenuBook` (`CommonComponents.kt`, `StatisticsScreen.kt`). | Chỉ là cảnh báo (gợi ý dùng `Icons.AutoMirrored...`), không ảnh hưởng biên dịch và chạy; giữ nguyên mã nguồn do AI Studio sinh. |
| 7 | Cảnh báo `SDK processing. This version only understands SDK XML versions up to 3 but an SDK XML file of version 4 was encountered...`. | Cảnh báo lệch phiên bản công cụ dòng lệnh/SDK, không ảnh hưởng kết quả build. |

### 3.3. Kết quả biên dịch

- **Build dòng lệnh (Git Bash, JBR của Android Studio):** `./gradlew :app:assembleDebug --console=plain` → **`BUILD SUCCESSFUL in 1m 33s`** (39 tác vụ: 33 thực thi, 6 lấy từ cache), sinh `app/build/outputs/apk/debug/app-debug.apk` (**19.073.603 byte**, lúc 19:35 ngày 30/12/2026).
- **Kiểm thử đơn vị:** `./gradlew :app:testDebugUnitTest --console=plain` → **`BUILD SUCCESSFUL in 45s`**; kết quả 2/2 bài kiểm thử đạt (`ExampleUnitTest`: 1 test, `ExampleRobolectricTest`: 1 test, 0 lỗi/0 thất bại).
- **Build trong Android Studio:**
  1. Mở Android Studio → **Open** → chọn thư mục `TEE0419_BaiTap2_SoDauBai_K235480106068` → **Trust Project** → bật *Enable parallel sync* (đồng bộ Gradle thành công, dùng JBR đi kèm và Android SDK khai báo trong `local.properties`).
  2. Mở **Search Everywhere / Find Action**, gõ `Build APK` → chọn hành động **Generate APKs**.
  3. Kết quả: thông báo **"Generate APKs — Build completed successfully for 1 module. Module 'So_Dau_Bai.app': locate or analyze the APK."**; APK debug mới được ghi lúc 19:50:49 ngày 30/12/2026, kích thước **19.081.926 byte**.

<img src="images/04-android-studio-build.png" width="750" alt="Android Studio build thành công APK cho module So_Dau_Bai.app">

*Hình 04 — Android Studio: dự án đã sync, README.md đang mở và thông báo Generate APKs "Build completed successfully for 1 module".*

---

## Bước 4. Chạy thử ứng dụng trên máy ảo Android

### 4.1. Chuẩn bị máy ảo (Android Emulator)

- AVD **`Medium_Phone_API_37.0`**: thiết bị `medium_phone`, **Android 17 (API 37)**, màn hình 1080×2400 (420 dpi), RAM 2048 MB.
- Sau khi build xong, đóng Android Studio để giải phóng RAM (máy chỉ có 7.831 MB RAM), sau đó khởi động emulator:
  ```bash
  emulator -avd Medium_Phone_API_37.0 -no-snapshot-load -no-boot-anim -gpu auto -no-audio
  ```
- Kết quả: `adb devices` → `emulator-5554  device`; `sys.boot_completed = 1` sau khoảng 18 giây; `wm size` = `1080x2400`, `wm density` = `420`.

### 4.2. Cài đặt và khởi chạy

```bash
adb install -r app/build/outputs/apk/debug/app-debug.apk      # -> Success
adb shell am start -W -n com.k235480106068.sodaubai/.MainActivity
# -> Status: ok, LaunchState: COLD, Activity: com.k235480106068.sodaubai/.MainActivity,
#    TotalTime: 6293, WaitTime: 6303
```

- Lần mở đầu tiên, ứng dụng hiển thị đúng giao diện tiếng Việt: tiêu đề **"Sổ Đầu Bài"**, ngày **"Thứ Tư, 30/12/2026"**, thẻ tổng quan **9 Tổng số / 2 Đã xong / 5 Sắp đến hạn / 1 Quá hạn / 22% Tiến độ hoàn thành**, thanh tìm kiếm, 4 chip lọc và danh sách 9 bài tập mẫu chia nhóm *Quá hạn*, *Hôm nay*, *Ngày mai*, *7 ngày tới*, *Sau này*, *Đã xong (trước đó)*.

<img src="images/05-app-chay-tren-dien-thoai.png" width="750" alt="Ứng dụng Sổ Đầu Bài đang chạy trong cửa sổ Android Emulator trên máy tính">

*Hình 05 — Ứng dụng "Sổ Đầu Bài" đang chạy trong cửa sổ Android Emulator (`Android Emulator - Medium_Phone_API_37.0:5554`) ở phía trước; phía sau là File Explorer đang mở thư mục `bt31` chứa thư mục dự án `TEE0419_BaiTap2_SoDauBai_K235480106068`.*

<img src="images/05b-app-tong-quan.png" width="270" alt="Ảnh chụp màn hình Bài tập của ứng dụng Sổ Đầu Bài">

*Hình 05b — Ảnh chụp trực tiếp màn hình máy ảo (1080×2400): màn hình **Bài tập** lần mở đầu với 9 bài tập mẫu, tổng quan 9 / 2 / 5 / 1, tiến độ 22%, nhóm Quá hạn và Hôm nay.*

### 4.3. Kiểm thử các chức năng chính (thao tác thật trên máy ảo qua `adb`)

| Chức năng | Thao tác thực tế | Kết quả quan sát được |
|---|---|---|
| **Thêm bài tập** | Bấm nút nổi `+` → form "Thêm bài tập mới": nhập tên `Bao cao thuc hanh Linux`, môn `He dieu hanh`, chọn ưu tiên *Cao*, trạng thái *Đang làm*, ghi chú `Nop file PDF qua LMS truoc 23h59`, giữ hạn mặc định 31/12/2026 • 23:59 → bấm **Lưu**. | Bài tập mới xuất hiện trong nhóm **Ngày mai** (số lượng 1 → 2), hiển thị đủ môn học, hạn nộp, nhãn *Cao*, *Đang làm* và ghi chú. Tổng quan cập nhật **10 Tổng số / 2 Đã xong / 6 Sắp đến hạn / 1 Quá hạn**, tiến độ **22% → 20%**. |
| **Kiểm tra dữ liệu bắt buộc** | Mở lại form thêm mới, bấm **Lưu** khi để trống. | Hiện đồng thời hai lỗi tiếng Việt màu đỏ: *"Vui lòng nhập tên bài tập"* và *"Vui lòng nhập tên môn học"*. |
| **Chọn giờ / ngày** | Bấm ô "Giờ nộp" trong form thêm mới; sau đó ở form chỉnh sửa bấm ô "Ngày nộp". | Mở hộp thoại **"Chọn giờ nộp"** (TimePicker 24h, đang chọn 23 : 59, có Hủy / Xác nhận) và hộp thoại lịch Material 3 ("Select date", tháng 12/2026, ngày 31 được chọn sẵn, có Hủy / Xác nhận). |
| **Đánh dấu hoàn thành nhanh** | Bấm nút tròn ở thẻ bài tập quá hạn "Hoàn thiện ứng dụng Quản lý chi tiêu với Jetpack Compose". | Bài tập chuyển sang trạng thái *Đã xong*, nhóm *Quá hạn* biến mất; tổng quan cập nhật **10 / 3 / 6 / 0**, tiến độ **30%**. |
| **Tìm kiếm** | Gõ `Linux` vào thanh tìm kiếm. | Danh sách chỉ còn đúng bài "Bao cao thuc hanh Linux" (nhóm *Ngày mai*, số lượng 1); nút `X` xóa từ khóa xuất hiện, bấm xóa thì danh sách đầy đủ trở lại. |
| **Lọc theo trạng thái** | Bấm chip *Đang làm*, sau đó *Đã xong*, rồi trở lại *Tất cả*. | *Đang làm*: còn 2 bài (ERD — Cơ sở dữ liệu hôm nay và Linux — Hệ điều hành ngày mai). *Đã xong*: hiện nhóm *Đã xong (trước đó)* gồm 3 bài. |
| **Chỉnh sửa** | Chạm vào thẻ "Bao cao thuc hanh Linux" → form "Chỉnh sửa bài tập" hiện đúng dữ liệu cũ (kèm nút *Xóa bài tập*) → thêm ` - ban 2` vào tên, đổi ưu tiên sang *Trung bình*, mở bộ chọn ngày và bấm *Xác nhận* (31/12/2026) → bấm **Lưu**. | Thẻ bài tập đổi thành "Bao cao thuc hanh Linux - ban 2", nhãn ưu tiên *Trung bình*, vẫn *Đang làm*, hạn 31/12/2026 • 23:59. |
| **Xóa có xác nhận** | Bấm biểu tượng thùng rác của bài vừa sửa → hộp thoại "Xóa bài tập": *"Bạn có chắc chắn muốn xóa bài tập \"Bao cao thuc hanh Linux - ban 2\" không?"* → bấm **Hủy**; mở lại hộp thoại → bấm **Xóa**. | Bấm *Hủy*: bài tập vẫn còn. Bấm *Xóa*: bài tập bị xóa khỏi danh sách; tổng quan trở về **9 Tổng số / 3 Đã xong / 5 Sắp đến hạn / 0 Quá hạn**, tiến độ **33%**. |
| **Thống kê** | Chuyển sang tab **Thống kê**. | *Tỷ lệ hoàn thành*: vòng tròn **33%**, "3 / 9 bài tập đã hoàn thành". *Theo trạng thái*: Chưa làm 4 (44%), Đang làm 2 (22%), Đã xong 3 (33%). *Số bài tập theo môn học*: 9 môn, mỗi môn 1 bài, thanh ngang màu Indigo – Violet. *Sắp đến hạn trong 7 ngày tới*: Hôm nay 1, Ngày mai 1, 7 ngày tới 5 kèm danh sách chi tiết. |
| **Lưu trữ offline** | `adb shell am force-stop com.k235480106068.sodaubai` rồi mở lại ứng dụng; kiểm tra bộ nhớ ứng dụng bằng `run-as`. | Mở lại (COLD, 4748 ms) dữ liệu vẫn còn nguyên, bài "Bao cao thuc hanh Linux" vẫn nằm trong nhóm *Ngày mai*. Trong bộ nhớ ứng dụng có tệp `shared_prefs/so_dau_bai_prefs.xml` (5.127 byte sau khi thêm bài; 4.739 byte sau khi sửa/xóa). `AndroidManifest.xml` không khai báo quyền `INTERNET`. |

**Ghi chú trung thực:** logic không tự tạo lại dữ liệu mẫu khi người dùng xóa hết được kiểm chứng qua mã nguồn (`AssignmentRepository` chỉ seed khi cờ `has_seeded_sample_data` còn `false`, sau đó đặt `true` và không bao giờ đặt lại); trong buổi chạy thử này chưa thao tác xóa thủ công toàn bộ 9 bài để quan sát trên giao diện. Chế độ tối và bố cục `NavigationRail` cho máy tính bảng cũng chưa được chụp ảnh kiểm thử.

<img src="images/05c-app-thong-ke.png" width="270" alt="Ảnh chụp màn hình Thống kê học tập của ứng dụng Sổ Đầu Bài">

*Hình 05c — Tab **Thống kê học tập**: tỷ lệ hoàn thành 33% (3/9 bài), phân bố theo trạng thái và biểu đồ cột ngang số bài tập theo môn học.*

<img src="images/05i-thong-ke-7-ngay-toi.png" width="270" alt="Phần dưới màn hình Thống kê với thẻ Sắp đến hạn trong 7 ngày tới">

*Hình 05i — Phần dưới màn hình **Thống kê**: đủ 9 môn học và thẻ "Sắp đến hạn trong 7 ngày tới" (Hôm nay 1, Ngày mai 1, 7 ngày tới 5) kèm danh sách bài tập.*

<img src="images/05d-them-bai-tap.png" width="270" alt="Form Thêm bài tập mới đã nhập đủ thông tin">

*Hình 05d — Form **Thêm bài tập mới** trước khi bấm Lưu: "Bao cao thuc hanh Linux", môn "He dieu hanh", hạn 31/12/2026 • 23:59, ưu tiên Cao, trạng thái Đang làm, ghi chú "Nop file PDF qua LMS truoc 23h59".*

<img src="images/05e-danh-sach-sau-khi-them.png" width="270" alt="Danh sách sau khi thêm bài tập mới vào nhóm Ngày mai">

*Hình 05e — Danh sách sau khi lưu: bài tập mới nằm trong nhóm **Ngày mai** (2 bài), bên dưới là nhóm **7 ngày tới** (3 bài).*

<img src="images/05f-tim-kiem.png" width="270" alt="Kết quả tìm kiếm từ khóa Linux">

*Hình 05f — **Tìm kiếm** với từ khóa "Linux": chỉ còn đúng bài tập vừa thêm, kèm nút `X` xóa nhanh từ khóa.*

<img src="images/05k-loc-dang-lam.png" width="270" alt="Lọc trạng thái Đang làm">

*Hình 05k — **Lọc trạng thái "Đang làm"**: chỉ hiển thị 2 bài đang thực hiện (ERD — Cơ sở dữ liệu và Linux — Hệ điều hành).*

<img src="images/05l-loc-da-xong.png" width="270" alt="Lọc trạng thái Đã xong">

*Hình 05l — **Lọc trạng thái "Đã xong"**: nhóm "Đã xong (trước đó)" gồm 3 bài, hiển thị gạch ngang tiêu đề và màu xanh.*

<img src="images/05g-chinh-sua-bai-tap.png" width="270" alt="Form Chỉnh sửa bài tập với dữ liệu đã thay đổi">

*Hình 05g — Form **Chỉnh sửa bài tập**: đổi tên thành "Bao cao thuc hanh Linux - ban 2" và đổi độ ưu tiên sang Trung bình (có nút Xóa bài tập phía dưới).*

<img src="images/05h-xac-nhan-xoa.png" width="270" alt="Hộp thoại xác nhận xóa bài tập">

*Hình 05h — Hộp thoại **xác nhận xóa** bài tập với hai nút Hủy / Xóa.*

<img src="images/05j-hoan-thanh-nhanh.png" width="270" alt="Màn hình sau khi đánh dấu hoàn thành nhanh bài tập quá hạn">

*Hình 05j — Sau khi bấm nút tròn đánh dấu hoàn thành nhanh bài tập quá hạn: tổng quan cập nhật 10 / 3 / 6 / 0, tiến độ 30%.*

<img src="images/05m-kiem-tra-du-lieu-bat-buoc.png" width="270" alt="Kiểm tra dữ liệu bắt buộc khi bỏ trống tên bài tập và môn học">

*Hình 05m — Kiểm tra dữ liệu bắt buộc: báo lỗi "Vui lòng nhập tên bài tập" và "Vui lòng nhập tên môn học" khi bấm Lưu với form trống.*

<img src="images/05n-chon-gio-nop.png" width="270" alt="Hộp thoại Chọn giờ nộp dạng đồng hồ 24 giờ">

*Hình 05n — Hộp thoại **Chọn giờ nộp** (TimePicker 24h) đang chọn 23 : 59.*

---

## Kết quả đạt được và bài học kinh nghiệm

### Kết quả

- Thư mục dự án `TEE0419_BaiTap2_SoDauBai_K235480106068` chứa đầy đủ mã nguồn do Google AI Studio sinh ra, `README.md`, `nhatky.md` và 20 ảnh minh họa thực tế trong `images/` (ảnh `03-push-github.png` do tác giả bổ sung sau khi tạo repository GitHub Public và push).
- Ứng dụng **Sổ Đầu Bài** biên dịch thành công bằng cả dòng lệnh (`gradlew.bat :app:assembleDebug` — 1m 33s) lẫn Android Studio (**Generate APKs**), cho ra `app-debug.apk` (~19 MB); 2/2 bài kiểm thử đơn vị đạt.
- Ứng dụng cài đặt và chạy ổn định trên máy ảo Android 17 (API 37); các chức năng thêm, kiểm tra dữ liệu, chọn ngày/giờ, sửa, xóa có xác nhận, tìm kiếm, lọc trạng thái, đánh dấu hoàn thành nhanh, thống kê và lưu trữ offline đều hoạt động đúng như prompt.

### Bài học kinh nghiệm

1. **Prompt càng ràng buộc kỹ thuật rõ thì mã nguồn sinh ra càng sát yêu cầu:** nêu rõ `SharedPreferences + org.json`, cấm Room/Gson/Moshi/Firebase/Retrofit/INTERNET, `minSdk 24`, `applicationId`, tên tác giả… giúp AI Studio không tự thêm thư viện ngoài và tạo đúng cấu trúc dự án.
2. **Prompt tiếng Anh kỹ thuật + UI tiếng Việt hoạt động tốt:** AI hiểu chính xác các ràng buộc kỹ thuật (Calendar/SimpleDateFormat, không desugaring) trong khi toàn bộ chuỗi giao diện vẫn được sinh tự nhiên bằng tiếng Việt.
3. **Gói ZIP của AI Studio chưa đủ để build ngay trên Windows:** cần sửa `namespace` từ `com.example` cho khớp `applicationId` (kéo theo import `R` và package kiểm thử), bổ sung `gradlew.bat` và tạo `debug.keystore`; không đưa các tệp máy cá nhân (`local.properties`, `debug.keystore`, `.idea/`, `build/`) lên repository.
4. **Máy cấu hình thấp (RAM 8 GB) nên đóng Android Studio khi chạy emulator** để emulator boot nhanh và thao tác mượt hơn.
5. **Kiểm thử thật bằng thao tác trên máy ảo** (thêm → kiểm tra lỗi → chọn ngày/giờ → tìm → lọc → sửa → hoàn thành nhanh → xóa → thống kê → tắt/mở lại ứng dụng) giúp xác nhận đúng hành vi, số liệu cập nhật tức thì và dữ liệu được lưu bền vững trong `SharedPreferences`.

### Danh mục ảnh minh họa trong thư mục `images/`

| Tệp | Nội dung |
|---|---|
| `01-y-tuong-prompt.png` | Google AI Studio Playground: AI trả lời bằng prompt hoàn chỉnh (Bước 1) |
| `01a-playground-temporary-chat.png` | Playground mở ở chế độ Temporary chat trước khi gửi ý tưởng |
| `01b-prompt-da-mo-rong.png` | Khung prompt hoàn chỉnh được mở rộng trong Playground |
| `02-aistudio-sinh-code.png` | AI Studio Build sinh mã nguồn xong kèm preview ứng dụng "Sổ Đầu Bài" (Bước 2) |
| `02b-aistudio-code.png` | Tab Code của AI Studio với cây tệp dự án và mã nguồn Kotlin |
| `03-push-github.png` | **Chưa có** — tác giả chụp và bổ sung sau khi tạo repository GitHub Public và push (xem mục 2.3) |
| `04-android-studio-build.png` | Android Studio build thành công APK (Bước 3) |
| `05-app-chay-tren-dien-thoai.png` | Ứng dụng chạy trên máy ảo Android trong cửa sổ Android Emulator (Bước 4) |
| `05b-app-tong-quan.png` | Ảnh chụp màn hình Bài tập lần mở đầu (9 bài tập mẫu) |
| `05c-app-thong-ke.png` | Ảnh chụp màn hình Thống kê học tập |
| `05d-them-bai-tap.png` | Form thêm bài tập mới đã nhập thông tin |
| `05e-danh-sach-sau-khi-them.png` | Danh sách sau khi thêm bài tập mới (nhóm Ngày mai, 7 ngày tới) |
| `05f-tim-kiem.png` | Kết quả tìm kiếm theo từ khóa "Linux" |
| `05g-chinh-sua-bai-tap.png` | Form chỉnh sửa bài tập sau khi đổi tên và độ ưu tiên |
| `05h-xac-nhan-xoa.png` | Hộp thoại xác nhận xóa bài tập |
| `05i-thong-ke-7-ngay-toi.png` | Thẻ "Sắp đến hạn trong 7 ngày tới" trong màn hình Thống kê |
| `05j-hoan-thanh-nhanh.png` | Tổng quan sau khi đánh dấu hoàn thành nhanh |
| `05k-loc-dang-lam.png` | Lọc trạng thái "Đang làm" |
| `05l-loc-da-xong.png` | Lọc trạng thái "Đã xong" |
| `05m-kiem-tra-du-lieu-bat-buoc.png` | Kiểm tra dữ liệu bắt buộc khi bỏ trống form |
| `05n-chon-gio-nop.png` | Hộp thoại chọn giờ nộp (TimePicker 24h) |
