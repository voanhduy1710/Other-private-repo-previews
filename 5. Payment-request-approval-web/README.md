# Payment Request Approval Web App

> 🇻🇳 Tiếng Việt: [READMEVN.md](READMEVN.md)

[![React](https://img.shields.io/badge/Frontend-React-blue.svg)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/Language-TypeScript-blue.svg)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Build-Vite-646CFF.svg)](https://vitejs.dev/)
[![Express](https://img.shields.io/badge/Backend-Express-black.svg)](https://expressjs.com/)
[![Kysely](https://img.shields.io/badge/SQL%20Builder-Kysely-00C4CC.svg)](https://kysely.dev/)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-336791.svg)](https://www.postgresql.org/)
[![TanStack Query](https://img.shields.io/badge/Data-TanStack%20Query-FF4154.svg)](https://tanstack.com/query)

Live demo (sample data): [demo-dntt.vercel.app](https://demo-dntt.vercel.app)

An internal payment-request and approval workflow app: staff file payment, advance and purchase requests on
configurable forms, and each request moves through a multi-step approval flow (department head, accounting, finance)
until it is paid and booked to the ledger. The source code is private; this page shows the public demo, where every
name, company and number is invented.

---

## Features

- **Configurable request forms**: tables, money fields, attachments and per-company forms
- **Multi-step approval engine**: sequential and parallel steps, conditions, return, reject and re-submit
- **Approval process designer** with a sandbox test run before publishing a new version
- **Inbox, sent, following and draft views** with overdue tracking and an approver dashboard
- **Organization and permissions**: companies, departments, people, roles and who may create each form
- **Accounting booking**: paid requests produce journal entries through a configurable field mapping
- **Master data**: expense items, business units, suppliers and bank accounts
- **Demo role switcher**: see the app as requester, department head, accountant, process manager or admin

---

## Preview

![Approver dashboard](Preview_0.png)

![Approval inbox and request](Preview_1.png)

![Request detail](Preview_2.png)

![Approval process management](Preview_3.png)

![New request: choose a form](Preview_4.png)
