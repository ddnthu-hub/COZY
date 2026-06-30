# Welcome to your Lovable project
# SecureDiary 
TODO: Document your project here
Ứng dụng nhật ký cá nhân được **mã hóa end-to-end** (AES-256-GCM), cho phép viết, lưu trữ và chia sẻ nhật ký an toàn với bạn bè qua cloud.
## Tính năng chính
### Quản lý nhật ký
- Tạo / sửa / xóa nhật ký với tiêu đề, nội dung, tâm trạng (emoji) và ảnh đính kèm
- **Tìm kiếm & lọc** theo từ khóa và tâm trạng
- **Xem theo lịch (Calendar view)** — đánh dấu ngày có bài viết
- **Sắp xếp theo thời gian** (mới nhất trước)
- **Gợi ý câu hỏi viết nhật ký** mỗi ngày (15 prompts xoay vòng)
- **Nhắc nhở viết nhật ký** nếu chưa có bài trong ngày
- **Thống kê tâm trạng** dạng biểu đồ
### Thùng rác
- Xóa mềm — giữ lại nhật ký trong **30 ngày**
- Khôi phục hoặc xóa vĩnh viễn thủ công
- Tự động xóa vĩnh viễn sau 30 ngày
### Bạn bè & Chia sẻ
- Gửi / chấp nhận lời mời kết bạn
- Chia sẻ nhật ký được mã hóa bằng **shared symmetric key** riêng cho mỗi cặp bạn
- **Hủy kết bạn** có xác nhận — tự động xóa shared key liên quan
### Bảo mật
- Mã hóa AES-256-GCM end-to-end qua Web Crypto API
- **Privacy Screen**: tự động ẩn nội dung khi chuyển tab hoặc ấn nút ẩn
- **OTP xác minh email** khi đăng ký
- **Đổi mật khẩu** yêu cầu OTP gửi qua email
### Giao diện
- **Glassmorphism** UI hiện đại
- **Dark / Light mode**
- **Responsive** — hoạt động tốt trên điện thoại (sidebar dạng hamburger)
- **Cloud sync** đa thiết bị real-time
## Công nghệ
- **Frontend**: React 18 + Vite 5 + TypeScript 5
- **UI**: Tailwind CSS v3 + shadcn/ui + Radix UI
- **State / Data**: TanStack Query
- **Backend**: Lovable Cloud (Auth, Postgres, Storage, RLS)
- **Crypto**: Web Crypto API (AES-256-GCM)
## Chạy local
Yêu cầu: Node.js 18+ và [Bun](https://bun.sh) (hoặc npm/pnpm).
```bash
# Cài dependencies
bun install
# Chạy dev server (http://localhost:8080)
bun run dev
# Build production
bun run build
# Preview build
bun run preview
```
Biến môi trường `VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`, `VITE_SUPABASE_PROJECT_ID` đã được cấu hình sẵn trong file `.env`.
## Cấu trúc thư mục
```
src/
├── components/         # Các component UI (JournalList, CalendarView, TrashBin, ...)
│   └── ui/            # shadcn/ui primitives
├── contexts/          # AuthContext
├── hooks/             # Custom hooks
├── integrations/
│   └── supabase/      # Auto-generated client & types (KHÔNG sửa)
├── lib/
│   ├── crypto.ts      # AES-GCM encrypt / decrypt
│   └── utils.ts
├── pages/             # Auth, Dashboard, Index, NotFound
└── index.css          # Design tokens (HSL semantic colors)
supabase/
└── migrations/        # Database schema & RLS policies
```
## Bảo mật & Mã hóa
- Mỗi cặp bạn bè có một **shared key 256-bit** sinh ngẫu nhiên khi kết bạn
- Nội dung nhật ký chia sẻ được mã hóa client-side trước khi gửi lên cloud
- Server **không thể đọc** nội dung đã mã hóa
- Khi hủy kết bạn, shared key bị xóa vĩnh viễn → không thể giải mã các bài cũ
## License
MIT
