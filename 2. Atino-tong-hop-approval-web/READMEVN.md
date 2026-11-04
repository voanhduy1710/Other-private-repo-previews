# Atino Tong Hop Approval Web

> 🇬🇧 English version: [README.md](README.md)

[![Node.js](https://img.shields.io/badge/Node.js-22%2B-green.svg)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19-blue.svg)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue.svg)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-38B2AC.svg)](https://tailwindcss.com/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF.svg)](https://vitejs.dev/)
[![Turborepo](https://img.shields.io/badge/Monorepo-Turborepo-EF4444.svg)](https://turbo.build/)
[![TanStack Query](https://img.shields.io/badge/State-TanStack%20Query%20v5-FF4154.svg)](https://tanstack.com/query)
[![TanStack Table](https://img.shields.io/badge/Table-TanStack%20Table%20v8-2563EB.svg)](https://tanstack.com/table)

Ứng dụng web hiện đại, hiệu năng cao phục vụ quản lý tài chính và phê duyệt, được xây dựng bằng **React 19**, **TypeScript**, **Tailwind CSS** và **Vite** trong monorepo **Turborepo**, tích hợp **TanStack Query** và **TanStack Table** để đối soát sổ cái theo thời gian thực, phê duyệt nhiều cấp, phân tích dòng tiền và phân quyền truy cập chi tiết theo vai trò.

---

## Tính năng

- **Quy trình phê duyệt nhiều cấp & theo dõi trạng thái trực tiếp**
- **Kiểm thử API phê duyệt, kiểm tra & xem trước payload**
- **Kế toán sổ cái & đối soát số dư tự động**
- **Phân tích dòng tiền chi & theo dõi chi phí theo danh mục**
- **Kiểm toán dòng tiền thu & quản lý quy trình chứng từ thu**
- **Dashboard KPI điều hành & chỉ số tài chính thời gian thực**
- **Hiệu quả sản phẩm, phân tích biên lợi nhuận & lợi nhuận theo SKU**
- **Chat KOC & không gian cộng tác nhóm**
- **Phân quyền chi tiết theo vai trò (RBAC)**
- **Xuất báo cáo Excel & PDF có định dạng chất lượng cao**

---

## Xem trước

![Xem trước 0](Preview_0.png)

![Xem trước 1](Preview_1.png)

![Xem trước 2](Preview_2.png)

![Xem trước 3](Preview_3.png)

![Xem trước 4](Preview_4.png)

---

## Cấu trúc dự án

```text
Atino-tong-hop-approval-web/
├── apps/
│   ├── web/                      # Core React 19 web application
│   │   ├── src/
│   │   │   ├── app/              # Root App, routing configuration & layout wrappers
│   │   │   ├── assets/           # Static icons & UI graphics
│   │   │   ├── features/
│   │   │   │   ├── admin/        # Admin management & system configuration
│   │   │   │   ├── approval-api-preview/ # API endpoint testing & payload debugger
│   │   │   │   ├── approval-summary/     # Approval status tracking & filter tables
│   │   │   │   ├── auth/         # Authentication provider & session guards
│   │   │   │   ├── balance-summary/      # Balance position & account reconciliations
│   │   │   │   ├── cashflow/     # Cash outflow, expense logs & category breakdowns
│   │   │   │   ├── cashflow-in/  # Cash inflow, revenue pipelines & receipt audits
│   │   │   │   ├── dashboard/    # Executive KPI metrics, summary charts & widgets
│   │   │   │   ├── koc-chat/     # Internal communication & real-time messaging
│   │   │   │   ├── ledger/       # General ledger records, entries & discrepancies
│   │   │   │   ├── permission-management/ # User roles, permissions & access policies
│   │   │   │   ├── product-dashboard/    # SKU margins, product sales & inventory KPIs
│   │   │   │   └── report/       # Exportable financial statements & audit reports
│   │   │   ├── shared/           # Reusable UI components, hooks & table primitives
│   │   │   ├── index.css         # Global Tailwind CSS styles and theme variables
│   │   │   └── main.tsx          # Frontend entry point
│   │   ├── package.json          # Web app dependencies & Vite build scripts
│   │   └── vite.config.ts        # Vite build & proxy configuration
│   └── mobile/                   # Mobile-optimized client application
├── packages/                     # Shared monorepo packages & common types
├── public/                       # Public static assets & preview images
├── turbo.json                    # Turborepo task pipeline orchestration
└── package.json                  # Root monorepo workspace configuration
```
