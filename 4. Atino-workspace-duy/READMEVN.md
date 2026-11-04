# Atino Workspace

> 🇬🇧 English version: [README.md](README.md)

[![Python](https://img.shields.io/badge/Python-3.12%2B-blue.svg)](https://www.python.org/)
[![Dagster](https://img.shields.io/badge/Orchestration-Dagster%20Cloud-4F46E5.svg)](https://dagster.io/)
[![Google BigQuery](https://img.shields.io/badge/Data%20Warehouse-BigQuery-4285F4.svg)](https://cloud.google.com/bigquery)
[![Supabase](https://img.shields.io/badge/Database-Supabase%20Postgres-3ECF8E.svg)](https://supabase.com/)
[![Pandas](https://img.shields.io/badge/Data%20Engineering-Pandas%20%2F%20Polars-150458.svg)](https://pandas.pydata.org/)
[![Selenium](https://img.shields.io/badge/Automation-Selenium%20%2F%20Webcrawling-43B02A.svg)](https://www.selenium.dev/)
[![Docker](https://img.shields.io/badge/Container-Docker%20%2B%20Xvfb-2496ED.svg)](https://www.docker.com/)

Nền tảng dữ liệu doanh nghiệp và không gian làm việc tự động hóa được xây dựng bằng **Python**, sử dụng **Dagster** để điều phối luồng công việc, **Google Cloud BigQuery** làm kho dữ liệu phân tích và **Supabase PostgreSQL** làm kho dữ liệu vận hành, tích hợp API thương mại điện tử đa kênh, tính lại sổ cái tài chính theo kỳ trước (backdating) và thu thập dữ liệu web headless tự động.

---

## Tính năng

- **Pipeline dữ liệu và lịch chạy trên đám mây do Dagster điều phối**
- **ETL thương mại điện tử đa nền tảng (Shopee, TikTok Shop, Nhanh.vn)**
- **Tự động tính toán Báo cáo Kết quả kinh doanh (P&L) và Bảng cân đối kế toán**
- **Backdating sổ cái và đối soát chênh lệch**
- **Tự động hóa phê duyệt LarkSuite / Feishu và đồng bộ Bitable**
- **Tích hợp phê duyệt và chấm công OneOffice ERP**
- **Đồng bộ hai chiều tự động với Google Sheets**
- **Thu thập dữ liệu bằng trình duyệt headless qua Selenium và Undetected Chromedriver**
- **Tiếp nhận webhook ngân hàng và thanh toán (Sepay)**
- **Môi trường chạy Docker với Virtual Framebuffer (Xvfb) cho tự động hóa trình duyệt**

---

## Xem trước

![Bản xem trước 0](Preview_0.png)

---

## Cấu trúc dự án

```text
Atino-workspace-duy/
├── backdating_codes/             # Historical financial ledger backdating & recomputation
├── bigquery_sql/                 # Production SQL models & BigQuery data pipelines
├── dagster_etl/                  # Dagster asset definitions, jobs & cloud schedules
├── functions/                    # Core business logic, Supabase loaders & helper routines
├── google_sheets/                # Google Sheets API synchronization & formatting scripts
├── larksuite/                    # Lark / Feishu Open API integrations & approval exports
├── mapping/                      # Chart of accounts, category & store mapping dictionaries
├── nhanh_v3/                     # Nhanh.vn retail ERP API sync (orders, customers, stock)
├── one_office/                   # OneOffice HRM/ERP approval & timekeeping extractors
├── P_and_L/                      # Profit and Loss reporting engines & aggregation rules
├── sepay/                        # Real-time bank transaction webhook handlers
├── shopee/                       # Shopee Open Platform orders & financial data sync
├── tiktok/                       # TikTok Shop seller API pipelines & payout reconciliations
├── webcrawling/                  # Selenium, Apify & stealth scraping modules
├── Dockerfile                    # Container definition with Xvfb headless display
└── requirements.txt              # Data platform dependencies
```
