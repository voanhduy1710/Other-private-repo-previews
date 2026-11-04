# Atino Approval Webapp FastAPI

> 🇬🇧 English version: [README.md](README.md)

[![Python](https://img.shields.io/badge/Python-3.12%2B-blue.svg)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.135-009688.svg)](https://fastapi.tiangolo.com/)
[![Uvicorn](https://img.shields.io/badge/ASGI-Uvicorn-499848.svg)](https://www.uvicorn.org/)
[![Supabase](https://img.shields.io/badge/Database-Supabase%20Postgres-3ECF8E.svg)](https://supabase.com/)
[![Google BigQuery](https://img.shields.io/badge/Data%20Warehouse-BigQuery-4285F4.svg)](https://cloud.google.com/bigquery)
[![Pydantic](https://img.shields.io/badge/Validation-Pydantic%20v2-E92063.svg)](https://docs.pydantic.dev/)
[![Docker](https://img.shields.io/badge/Container-Docker-2496ED.svg)](https://www.docker.com/)

Microservice RESTful API và background worker hiệu năng cao, đạt chuẩn doanh nghiệp, được xây dựng bằng **FastAPI**, **Uvicorn** và **Pydantic v2**, điều phối các quy trình phê duyệt tài chính phức tạp, kho dữ liệu **Google Cloud BigQuery**, lưu trữ thời gian thực trên **Supabase PostgreSQL** và tích hợp tự động với **LarkSuite Webhook**.

> [!NOTE]
> **Bối cảnh kiến trúc & tái cấu trúc:**
> Dự án này là nền tảng ban đầu của [Atino Tong Hop Approval Web](../2.%20Atino-tong-hop-approval-web). Ban đầu, ứng dụng và các dịch vụ backend được xây dựng bằng **Python với FastAPI**. Để thống nhất hệ thống kiểu dữ liệu, tăng tốc độ phát triển và hỗ trợ hệ sinh thái monorepo web/mobile, hệ thống sau đó được tái cấu trúc sang **TypeScript**. Repository này lưu lại thiết kế microservice FastAPI ban đầu, các endpoint và luồng xử lý dữ liệu.

---

## Tính năng

- **Các endpoint RESTful bất đồng bộ hiệu năng cao**
- **Tự động tiếp nhận webhook phê duyệt từ LarkSuite / Feishu**
- **Pipeline ETL worker, đồng bộ định kỳ và tác vụ batch chạy nền**
- **Streaming và trích xuất dữ liệu từ kho dữ liệu BigQuery**
- **Lưu trữ thời gian thực trên Supabase PostgreSQL và connection pooling cho truy vấn**
- **Xác thực JWT và kiểm tra phân quyền RBAC chi tiết**
- **Giới hạn tốc độ truy cập bằng SlowAPI và chống lạm dụng**
- **Engine tự động cân đối sổ cái và đối soát**
- **Correlation ID cho từng request và structured logging toàn diện**
- **Triển khai container trên Google Cloud Run với khả năng tự động mở rộng**

---

## Xem trước

![Xem trước 0](Preview_0.png)

---

## Cấu trúc dự án

```text
Atino-approval-webapp-FastApi/
├── app/
│   ├── core/                     # Application settings, DB connections, exceptions & filters
│   │   ├── config.py             # Environment configurations & secret management
│   │   ├── database.py           # Supabase & PostgreSQL client connection poolers
│   │   ├── exceptions.py         # Global error handlers and standardized responses
│   │   └── logging_filters.py    # Structured logging & proxy access log filters
│   ├── features/
│   │   ├── approval/             # Approval ticket processing & validation logic
│   │   ├── approval_api_preview/ # Endpoint mocks & debug inspection utilities
│   │   ├── auth/                 # JWT validation, password hashing & auth dependencies
│   │   ├── balance/              # Balance calculations & bank account reconciliation
│   │   ├── cashflow/             # Cash outflow auditing & expense aggregation
│   │   ├── cashflow_in/          # Inbound payment verification & invoice matching
│   │   ├── dashboard/            # High-speed cached metric aggregation endpoints
│   │   ├── etl/                  # ETL pipeline runners, sync workers & batch jobs
│   │   ├── koc_chat/             # Real-time discussion & notification endpoints
│   │   ├── lark_webhook/         # Lark / Feishu interactive webhook listeners
│   │   ├── ledger/               # Ledger journal entry indexing & balance checking
│   │   ├── permissions/          # Granular role & permission verification hooks
│   │   └── report/               # Analytical queries & data export generation
│   ├── integrations/             # External SDKs (BigQuery, Google Sheets, LarkSuite)
│   ├── models/                   # Pydantic schemas & database transfer models
│   └── main.py                   # FastAPI app instance, lifespan & router mounts
├── tests/                        # Unit tests & integration test suites
├── Dockerfile                    # Containerization for Google Cloud Run
└── requirements.txt              # Production Python dependencies
```
