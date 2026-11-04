# QandaStudy Booking Web App

> 🇬🇧 English version: [README.md](README.md)

[![React](https://img.shields.io/badge/React-19-blue.svg)](https://react.dev/)
[![NestJS](https://img.shields.io/badge/Backend-NestJS%2011-E0234E.svg)](https://nestjs.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6.x-blue.svg)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-38B2AC.svg)](https://tailwindcss.com/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF.svg)](https://vitejs.dev/)
[![Kysely](https://img.shields.io/badge/SQL%20Builder-Kysely-00C4CC.svg)](https://kysely.dev/)
[![Supabase](https://img.shields.io/badge/Database-Supabase%20Postgres-3ECF8E.svg)](https://supabase.com/)
[![Swagger](https://img.shields.io/badge/API%20Docs-Swagger%20OpenAPI-85EA2D.svg)](https://swagger.io/)

Ứng dụng web full-stack quản lý đặt tài nguyên và không gian theo thời gian thực, được xây dựng bằng **React 19**, **Vite 8**, **Tailwind CSS v4** và **NestJS 11**, sử dụng **Kysely** và **Supabase PostgreSQL** để lập lịch cho không gian học tập, phòng livestream, studio và các dịch vụ thiết kế sáng tạo.

---

## Tính năng

- **Lịch đặt Studio & Phòng tương tác**
- **Quản lý lịch Livestream & Thiết bị**
- **Quy trình yêu cầu Thiết kế & Sản xuất Video**
- **Kiểm tra tình trạng trống & Phát hiện xung đột theo thời gian thực**
- **Tự động khóa ngày & Quản lý ngày nghỉ lễ**
- **Lập lịch nhân viên bán thời gian & Phân ca làm việc**
- **Phân quyền theo vai trò (Admin, Nhân viên, Học viên)**
- **Kích hoạt thông báo Slack & Push theo sự kiện**
- **Báo cáo & Thống kê toàn diện về mức độ sử dụng không gian**
- **Giao diện responsive trên di động, hỗ trợ giao diện Tối & Sáng**

---

## Hình ảnh minh họa

![Ảnh minh họa 0](Preview_0.png)

![Ảnh minh họa 1](Preview_1.png)

![Ảnh minh họa 2](Preview_2.png)

![Ảnh minh họa 3](Preview_3.png)

![Ảnh minh họa 4](Preview_4.png)

![Ảnh minh họa 5](Preview_5.png)

![Ảnh minh họa 6](Preview_6.png)

---

## Cấu trúc dự án

```text
QandaStudy-booking-webapp/
├── frontend/                     # React 19 Client Application
│   ├── src/
│   │   ├── app/                  # Application layout, root shell & router config
│   │   ├── features/
│   │   │   ├── admin/            # Admin controls, system configurations & auditing
│   │   │   ├── auth/             # Login, authentication guards & profile sessions
│   │   │   ├── block-dates/      # Facility closure dates & holiday scheduling
│   │   │   ├── design-booking/   # Graphic design service requests & approvals
│   │   │   ├── edit-requests/    # Booking modification & cancellation workflows
│   │   │   ├── livestream/       # Livestream room allocation & equipment presets
│   │   │   ├── notifications/    # In-app alerts, activity log & push messaging
│   │   │   ├── parttime/         # Staff shift assignments & attendance tracking
│   │   │   ├── personnel/        # Team member directory & role assignments
│   │   │   ├── reports/          # Space utilization analytics & booking statistics
│   │   │   ├── studio-booking/   # Audio/video studio reservations & time slots
│   │   │   └── video-booking/    # Video shooting & editing schedule requests
│   │   ├── shared/               # Shared components, date pickers, modals & UI hooks
│   │   ├── index.css             # Tailwind CSS v4 design tokens & base rules
│   │   └── main.tsx              # Frontend bootstrap entry point
│   ├── package.json              # Frontend dependencies & scripts
│   └── vite.config.ts            # Vite 8 configuration
├── backend/                      # NestJS 11 Microservice Backend
│   ├── src/
│   │   ├── core/                 # Database connection, interceptors & auth guards
│   │   ├── features/
│   │   │   ├── accounts/         # User accounts & credentials service
│   │   │   ├── auth/             # JWT auth strategy & authentication modules
│   │   │   ├── blocked-dates/    # Blackout dates CRUD & validation logic
│   │   │   ├── design-booking/   # Design reservation domain logic & endpoints
│   │   │   ├── livestream/       # Livestream scheduling & conflict checks
│   │   │   ├── notifications/    # Notification dispatcher & email alerts
│   │   │   ├── parttime/         # Staff scheduling & roster management
│   │   │   ├── slack-notification/# Slack webhook integrations & event triggers
│   │   │   ├── studio-booking/   # Studio room calendar engine
│   │   │   └── video-booking/    # Video facility booking controllers & services
│   │   ├── integrations/         # Supabase & third-party API clients
│   │   └── main.ts               # NestJS bootstrap & Swagger OpenAPI setup
│   ├── package.json              # Backend dependencies & NestJS CLI scripts
│   └── tsconfig.json             # TypeScript compiler configuration
└── package.json                  # Root npm workspace configuration
```
