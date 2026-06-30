# SecureDiary

SecureDiary là ứng dụng nhật ký cá nhân cho phép người dùng ghi chú, lưu trữ và chia sẻ nhật ký một cách an toàn với cơ chế mã hóa end-to-end sử dụng AES-256-GCM. Dữ liệu được mã hóa hoàn toàn ở phía client trước khi gửi lên cloud, đảm bảo server không thể đọc nội dung người dùng.

---

## Tổng quan hệ thống

SecureDiary được thiết kế như một ứng dụng ghi chú cá nhân có bảo mật cao, kết hợp giữa trải nghiệm người dùng hiện đại và cơ chế mã hóa dữ liệu đầu cuối.

Mỗi người dùng có thể:
- Viết nhật ký cá nhân hằng ngày
- Quản lý cảm xúc theo thời gian
- Chia sẻ nhật ký với bạn bè một cách an toàn

---

## Tính năng chính

### 1. Quản lý nhật ký

Hệ thống cho phép người dùng quản lý toàn bộ nhật ký cá nhân:

- Tạo nhật ký mới với các trường:
  - Tiêu đề
  - Nội dung
  - Tâm trạng (emoji hoặc trạng thái cảm xúc)
  - Ảnh đính kèm
- Chỉnh sửa và cập nhật nội dung bất kỳ lúc nào
- Xóa nhật ký (chuyển vào thùng rác)
- Tìm kiếm theo từ khóa trong nội dung hoặc tiêu đề
- Lọc theo tâm trạng (mood filter)
- Sắp xếp theo thời gian (mới nhất hoặc cũ nhất)
- Thống kê cảm xúc theo thời gian bằng biểu đồ trực quan

---

### 2. Chế độ lịch (Calendar View)

- Hiển thị nhật ký theo dạng lịch tháng
- Đánh dấu những ngày có bài viết
- Cho phép truy cập nhanh nhật ký theo từng ngày cụ thể
- Hỗ trợ điều hướng nhanh giữa các tháng

---

### 3. Thùng rác (Trash System)

- Khi xóa nhật ký, dữ liệu không bị xóa ngay lập tức mà chuyển vào thùng rác
- Dữ liệu được giữ lại trong 30 ngày
- Người dùng có thể:
  - Khôi phục nhật ký
  - Xóa vĩnh viễn thủ công
- Hệ thống tự động xóa vĩnh viễn sau 30 ngày

---

### 4. Bạn bè và chia sẻ

- Gửi và chấp nhận lời mời kết bạn
- Chia sẻ nhật ký giữa các người dùng
- Mỗi cặp bạn bè có một shared encryption key riêng biệt
- Dữ liệu chia sẻ được mã hóa bằng key chung giữa hai người
- Khi hủy kết bạn:
  - Shared key bị xóa hoàn toàn
  - Dữ liệu chia sẻ trước đó không thể giải mã

---

### 5. Hệ thống bảo mật

SecureDiary được xây dựng theo mô hình zero-trust với bảo mật end-to-end:

- Mã hóa AES-256-GCM sử dụng Web Crypto API
- Mã hóa xảy ra hoàn toàn ở client trước khi gửi lên server
- Server chỉ lưu dữ liệu đã mã hóa, không thể giải mã nội dung
- Privacy Screen:
  - Tự động ẩn nội dung khi người dùng chuyển tab
  - Có thể bật/tắt thủ công
- OTP xác minh email khi đăng ký tài khoản
- OTP bắt buộc khi thay đổi mật khẩu

---

### 6. Giao diện người dùng

- Thiết kế theo phong cách Glassmorphism hiện đại
- Hỗ trợ Dark Mode và Light Mode
- Giao diện responsive tối ưu cho cả mobile và desktop
- Sidebar dạng hamburger menu trên thiết bị nhỏ
- Trải nghiệm đồng bộ real-time giữa nhiều thiết bị

---

## Kiến trúc hệ thống

### Frontend
- React 18
- Vite
- TypeScript

### UI Layer
- Tailwind CSS
- shadcn/ui
- Radix UI

### State Management
- TanStack Query

### Backend
- Supabase:
  - Authentication
  - PostgreSQL database
  - Storage
  - Row Level Security (RLS)

### Security Layer
- Web Crypto API
- AES-256-GCM encryption
- Client-side encryption trước khi gửi dữ liệu

---

## Cách chạy dự án

### Yêu cầu hệ thống
- Node.js >= 18
- Bun (khuyến nghị) hoặc npm/pnpm

---

### Cài đặt dependencies

```bash
bun install
