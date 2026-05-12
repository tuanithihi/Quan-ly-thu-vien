dotnet ru# QuanLyThuVien / LibraHub - Tài liệu dự án chi tiết

> Tài liệu này được viết theo hướng **báo cáo đồ án chi tiết** để bạn có thể chuyển sang Word dễ dàng.
>
> **Lưu ý về tên dự án:** mã nguồn hiện dùng namespace/chuỗi cấu hình `QuanLyThuVien` (thư viện số), dù thư mục làm việc/repo có thể đặt tên khác.

---

## 1. Tổng quan dự án

## 1.1. Tên hệ thống
- **Tên codebase:** `QuanLyThuVien`
- **Tên hiển thị thương hiệu trong một số view:** `LibraHub`

## 1.2. Mục tiêu
Xây dựng hệ thống quản lý thư viện số gồm:
- Cổng người dùng: tra cứu sách, mượn sách, xem lịch sử mượn, đọc bài viết.
- Cổng quản trị: quản lý danh mục, sách, tác giả, nhà xuất bản, người dùng, phiếu mượn, bài viết, thống kê.
- Tích hợp AI và tiện ích số: chatbot hỏi đáp dữ liệu thực tế, phân tích PDF, text-to-speech, gửi email.

## 1.3. Phạm vi chính
- Quản lý tài nguyên thư viện (book metadata + file PDF + ảnh bìa)
- Quản lý nghiệp vụ mượn/trả
- Quản lý người dùng và phân quyền Admin/User
- Quản lý nội dung (Blog/Post)
- Hỗ trợ vận hành qua dashboard thống kê

---

## 2. Kiến trúc và công nghệ

## 2.1. Kiến trúc tổng thể
- Kiến trúc **ASP.NET Core MVC** (server-rendered)
- Tầng dữ liệu: **Entity Framework Core + SQL Server**
- Giao diện: Razor Views + Bootstrap + JavaScript
- Có cả phần API riêng cho chatbot (`/api/chatbot/send`)

## 2.2. Nền tảng và framework
- .NET: `net8.0`
- ASP.NET Core MVC
- EF Core SQL Server

## 2.3. Thư viện chính (từ `.csproj`)
- `Microsoft.EntityFrameworkCore.SqlServer`
- `PagedList.Core.Mvc`
- `MailKit`, `MimeKit`, `SendGrid`
- `PdfPig` (đọc PDF)
- `Google.Cloud.TextToSpeech.V1`
- `elFinder.NetCore` (file manager upload)
- `SlugGenerator`
- `Microsoft.VisualStudio.Web.CodeGeneration.Design`

---

## 3. Cấu trúc thư mục

```text
QuanLyThuVien/
|-- Areas/
|   `-- Admin/
|       |-- Controllers/
|       |-- Models/
|       `-- Views/
|-- Attributes/
|   `-- AdminOnlyAttribute.cs
|-- Components/
|   |-- MenuViewComponent.cs
|   `-- PostComponent.cs
|-- Controllers/
|-- Models/
|-- Services/
|   |-- ChatbotService.cs
|   |-- PdfAnalysisService.cs
|   `-- TextToSpeechService.cs
|-- Utilities/
|   |-- Functions.cs
|   `-- EmailHelper.cs
|-- Views/
|-- wwwroot/
|-- Program.cs
|-- appsettings.json
`-- QuanLyThuVien.csproj
```

---

## 4. Luồng ứng dụng và routing

## 4.1. Routing mặc định (`Program.cs`)
- Route area:
  - `{area:exists}/{controller=Home}/{action=Index}/{id?}`
- Route thường:
  - `{controller=Home}/{action=Index}/{id?}`

## 4.2. Nhóm controller phía người dùng
- `HomeController`: Trang chủ, privacy, access denied.
- `BookController`: danh sách sách, lọc, mượn sách, chi tiết, AI PDF/TTS.
- `BorrowController`: trang mượn và lịch sử mượn.
- `BlogController`: danh sách bài viết + chi tiết theo slug.
- `AuthorController`, `CategoryController`, `PublisherController`: danh sách + chi tiết.
- `AccountController`: đăng ký, đăng nhập, hồ sơ, đổi mật khẩu, quên mật khẩu/reset.
- `ChatbotController` (API): xử lý hỏi đáp chatbot.
- `ContactController`, `FAQController`, `PrivacyController`: trang thông tin.

## 4.3. Nhóm controller khu vực Admin (`Areas/Admin`)
- Quản trị dữ liệu: `Book`, `Author`, `Category`, `Publisher`, `User`, `Post`, `Borrow`
- Hệ thống: `Home` (dashboard), `Statistic` (báo cáo), `FileManager`, `Login/Register/Account`

---

## 5. Mô hình dữ liệu và CSDL

## 5.1. DataContext
File: `Models/DataContext.cs`

`DbSet` chính:
- `tblUser` - người dùng
- `tblCategory` - danh mục sách
- `tblAuthor` - tác giả
- `tblPublisher` - nhà xuất bản
- `tblBook` - sách
- `tblBookAuthor` - liên kết N-N sách/tác giả
- `tblBorrow` - phiếu mượn
- `tblBorrowDetail` - chi tiết phiếu mượn
- `tblPost` - bài viết
- `tblMenu` - menu điều hướng
- `tblStatBookRank` - mô hình thống kê
- `viewPostMenu`, `viewRecentBook` - ánh xạ view SQL
- `AdminMenu` - menu admin

## 5.2. Một số bảng nghiệp vụ trọng tâm

### `tblUser`
- Khóa: `UserID`
- Trường chính: `UserName`, `Password`, `FullName`, `Email`, `Role`, `IsActive`, `Avatar`, `Phone`

### `tblBook`
- Khóa: `BookID`
- Trường chính: `Title`, `PublishedYear`, `Quantity`, `CategoryID`, `PublisherID`, `CoverImage`, `BookFile`, `IsActive`, `CreatedAt`

### `tblBorrow`
- Khóa: `BorrowID`
- Trường chính: `UserID`, `BorrowDate`, `DueDate`, `Status`

### `tblBorrowDetail`
- Khóa: `BorrowDetailID`
- Trường chính: `BorrowID`, `BookID`, `BorrowStatus`, `ReturnDate`, `Quantity`, `Note`

---

## 6. Nghiệp vụ cốt lõi

## 6.1. Đăng ký/đăng nhập
- Đăng ký có validate:
  - Username chữ thường + số (4-100)
  - Email đúng định dạng, không trùng
  - Password tối thiểu 6 ký tự
  - Phone theo định dạng VN (nếu nhập)
- Có upload avatar (giới hạn type + size)
- Password được băm qua `Functions.MD5Password(...)`
- Sau đăng nhập, phân luồng:
  - Admin -> `/Admin/Home/Index`
  - User -> `/Home/Index`

## 6.2. Mượn sách
- Người dùng phải đăng nhập.
- Chặn mượn mới nếu còn sách quá hạn chưa trả.
- Kiểm tra tồn kho theo số lượng yêu cầu.
- Tạo phiếu mượn + chi tiết, trừ tồn kho.
- Hạn mượn mặc định: **14 ngày**.

## 6.3. Trả sách
- Admin có thể:
  - Trả từng cuốn
  - Trả toàn bộ phiếu
- Khi trả: cập nhật `ReturnDate`, `BorrowStatus`, cộng lại `Book.Quantity`.
- Nếu tất cả chi tiết đã trả -> `Borrow.Status = Returned`.

## 6.4. Gợi ý sách liên quan (AI rule-based trong code)
Tại chi tiết sách, hệ thống tính điểm tương đồng theo:
- Cùng danh mục
- Cùng NXB
- Cùng tác giả
- Năm xuất bản gần nhau
- Tiêu đề có từ chung

---

## 7. Module AI và tích hợp ngoài

## 7.1. Chatbot (`/api/chatbot/send`)
- Controller: `ChatbotController`
- Service: `ChatbotService`
- Đọc dữ liệu thật từ DB để tạo ngữ cảnh trả lời.
- Dùng cấu hình `OpenRouter` trong `appsettings.json`.

## 7.2. Phân tích PDF
- Service: `PdfAnalysisService`
- Luồng xử lý:
  1. Cố OCR (OCR.space) nếu có API key
  2. Fallback đọc text bằng PdfPig
- Chức năng:
  - Analyze PDF
  - Extract text
  - Quick summary

## 7.3. Text-to-Speech
- Service: `TextToSpeechService`
- Tự nhận diện ngôn ngữ (vi/en)
- Google Cloud TTS + fallback Web Speech phía client nếu lỗi

## 7.4. Email
- Utility: `EmailHelper`
- Dùng SendGrid (API key, sender email/name từ config)

---

## 8. Bảo mật và phân quyền

## 8.1. Phân quyền
- Dùng `Role` trong `tblUser` (`Admin`, `User`)
- Attribute `AdminOnly` bảo vệ route admin.

## 8.2. Session/Auth hiện tại
- Hệ thống đang dùng biến tĩnh trong `Utilities/Functions.cs` (`_UserID`, `_Role`, ...)
- Cách này hoạt động nhanh cho đồ án nhưng có hạn chế khi scale nhiều user đồng thời.

## 8.3. CSRF
- Nhiều form POST có `[ValidateAntiForgeryToken]`.

## 8.4. Khuyến nghị cải tiến bảo mật
- Thay MD5 bằng `ASP.NET Identity PasswordHasher`.
- Thay auth tự triển khai bằng Cookie Auth/Identity chuẩn.
- Tách session theo user thực (không dùng static global fields).

---

## 9. Quản trị nội dung và file

## 9.1. Blog/Post
- Quản lý bài viết ở Admin (`PostController`)
- Frontend đọc qua `viewPostMenu`.
- Có route SEO cho bài chi tiết: `/post-{slug}-{id}.html`

## 9.2. File Manager
- Admin upload/quản lý file qua `elFinder`
- Route:
  - `/Admin/file-manager`
  - `/Admin/connector`
  - `/Admin/thumb/{hash}`
- File vật lý lưu trong thư mục `uploads`
- Public URL: `/files/...` (map ở `Program.cs`)

---

## 10. Cấu hình môi trường

## 10.1. `appsettings.json`
Các mục quan trọng:
- `ConnectionStrings:DefaultConnection`
- `SendGrid:ApiKey/SenderEmail/SenderName`
- `OcrSpaceApiKey`
- `OpenRouter:ApiKey/Model/...`
- `Chatbot:*`

## 10.2. Mẫu kết nối SQL Server
```json
"ConnectionStrings": {
  "DefaultConnection": "Data Source=YOUR_SERVER;Initial Catalog=QUANLYTHUVIEN;Integrated Security=True;TrustServerCertificate=True"
}
```

## 10.3. Biến/cấu hình bổ sung
- Google TTS cần credential runtime phù hợp (service account).

---

## 11. Hướng dẫn chạy dự án

## 11.1. Yêu cầu
- .NET SDK 8.0+
- SQL Server (Express/Developer đều được)
- CSDL `QUANLYTHUVIEN` đã có schema và dữ liệu ban đầu

## 11.2. Các bước
1. Clone source code.
2. Cập nhật `appsettings.json` (connection string + API keys).
3. Khôi phục package:
   ```bash
   dotnet restore
   ```
4. Build:
   ```bash
   dotnet build
   ```
5. Run:
   ```bash
   dotnet run
   ```
6. Truy cập:
   - User site: `https://localhost:<port>/`
   - Admin site: `https://localhost:<port>/Admin`

---

## 12. Danh sách chức năng theo vai trò

## 12.1. Người dùng (User)
- Đăng ký/đăng nhập/đăng xuất
- Cập nhật thông tin cá nhân, avatar
- Đổi/quên/reset mật khẩu
- Tìm sách, lọc theo danh mục/NXB/tác giả/năm
- Mượn sách nhiều cuốn trong 1 lần
- Xem lịch sử mượn và trạng thái
- Đọc blog, xem tác giả/NXB/danh mục
- Chatbot hỏi đáp
- AI phân tích PDF + nghe TTS

## 12.2. Quản trị viên (Admin)
- Dashboard tổng quan
- CRUD sách/tác giả/NXB/danh mục/người dùng/bài viết
- Quản lý phiếu mượn, đánh dấu trả sách
- Theo dõi thống kê theo khoảng thời gian
- Quản lý file qua File Manager

---

## 13. Báo cáo thống kê

`Areas/Admin/Controllers/StatisticController.cs`:
- Bộ lọc từ ngày/đến ngày
- KPI tổng quan:
  - Tổng sách (ước tính theo tồn + đang mượn)
  - Sách đang mượn
  - Người đang mượn
  - Số phiếu quá hạn
- Bảng xếp hạng:
  - Top sách mượn nhiều
  - Top độc giả mượn nhiều
- Có phân trang riêng cho từng bảng thống kê.

---

## 14. Hạn chế hiện tại

1. Định danh dự án chưa đồng nhất (thư mục/repo và namespace khác nhau).
2. Chưa thấy migration EF đi kèm trong repo (cần DB đã có schema sẵn).
3. Cơ chế auth dùng biến tĩnh `Functions` chưa tối ưu cho production.
4. Một số chuỗi giao diện và cấu hình vẫn mang nhãn cũ `LibraHub`.

---

## 15. Đề xuất nâng cấp

1. Chuẩn hóa tên dự án (solution, namespace, appsettings, branding).
2. Chuyển sang ASP.NET Identity + Role policy.
3. Bổ sung EF Core migrations + script seed chính thức.
4. Tách Service layer rõ hơn (domain/service/repository).
5. Bổ sung test:
   - Unit test cho nghiệp vụ mượn/trả
   - Integration test cho API chatbot
6. Log tập trung + audit trail cho thao tác admin.

---

## 16. Checklist phục vụ viết báo cáo Word

Bạn có thể dùng trực tiếp các mục sau làm chương báo cáo:
- Chương 1: Giới thiệu và mục tiêu
- Chương 2: Phân tích yêu cầu nghiệp vụ
- Chương 3: Thiết kế kiến trúc hệ thống
- Chương 4: Thiết kế cơ sở dữ liệu
- Chương 5: Thiết kế giao diện và luồng người dùng
- Chương 6: Cài đặt chức năng chính
- Chương 7: Kiểm thử và đánh giá kết quả
- Chương 8: Hạn chế và hướng phát triển

---

## 17. Phụ lục: endpoint tiêu biểu

## 17.1. Public
- `GET /Home/Index`
- `GET /Book/Index`
- `POST /Book/Index` (mượn sách)
- `GET /Borrow/History`
- `GET /Blog/Index`
- `GET /post-{slug}-{id}.html`
- `POST /api/chatbot/send`

## 17.2. AI/PDF
- `POST /Book/AnalyzePdf`
- `POST /Book/ExtractPdfText`
- `POST /Book/TextToSpeech`
- `POST /Book/GetQuickSummary`

## 17.3. Admin
- `/Admin/Home/Index`
- `/Admin/Book/*`
- `/Admin/Borrow/*`
- `/Admin/Author/*`
- `/Admin/Category/*`
- `/Admin/Publisher/*`
- `/Admin/User/*`
- `/Admin/Post/*`
- `/Admin/file-manager`

---

## 18. Ghi chú bổ sung cho dữ liệu seed

Trong repository hiện có file dữ liệu JSON mẫu:
- `data/seed-rooms.json` (phục vụ nhập dữ liệu theo nhu cầu mở rộng)

Nếu bạn muốn, có thể tạo thêm script SQL `OPENJSON` tương ứng để import tự động từ file JSON.

