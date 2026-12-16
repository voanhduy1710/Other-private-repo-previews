# Web Đề nghị Thanh toán

> 🇬🇧 English version: [README.md](README.md)

[![React](https://img.shields.io/badge/Frontend-React-blue.svg)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/Language-TypeScript-blue.svg)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Build-Vite-646CFF.svg)](https://vitejs.dev/)
[![Express](https://img.shields.io/badge/Backend-Express-black.svg)](https://expressjs.com/)
[![Kysely](https://img.shields.io/badge/SQL%20Builder-Kysely-00C4CC.svg)](https://kysely.dev/)
[![PostgreSQL](https://img.shields.io/badge/Database-PostgreSQL-336791.svg)](https://www.postgresql.org/)
[![TanStack Query](https://img.shields.io/badge/Data-TanStack%20Query-FF4154.svg)](https://tanstack.com/query)

Bản demo (dữ liệu mẫu): [demo-dntt.vercel.app](https://demo-dntt.vercel.app)

Ứng dụng nội bộ cho đề nghị thanh toán và quy trình phê duyệt: nhân viên lập đề nghị thanh toán, tạm ứng, mua sắm
theo biểu mẫu cấu hình được; mỗi đề nghị đi qua quy trình duyệt nhiều bước (trưởng phòng, kế toán, tài chính) đến khi
được chi và hạch toán. Mã nguồn là riêng tư; trang này giới thiệu bản demo công khai, mọi tên, công ty và số liệu đều
là hư cấu.

---

## Tính năng

- **Biểu mẫu đề nghị cấu hình được**: bảng, trường số tiền, tệp đính kèm, biểu mẫu theo công ty
- **Engine phê duyệt nhiều bước**: bước tuần tự và song song, điều kiện, trả lại, từ chối và gửi lại
- **Trình thiết kế quy trình duyệt** có chạy thử (sandbox) trước khi phát hành phiên bản mới
- **Hộp thư chờ duyệt, đã gửi, đang theo dõi, bản nháp**, theo dõi quá hạn và dashboard cho người duyệt
- **Tổ chức và phân quyền**: công ty, phòng ban, nhân sự, vai trò và quyền tạo từng biểu mẫu
- **Hạch toán kế toán**: đề nghị đã chi tạo bút toán qua bảng ánh xạ trường cấu hình được
- **Dữ liệu danh mục**: khoản mục phí, cơ sở kinh doanh, nhà cung cấp, tài khoản ngân hàng
- **Chuyển vai trò trong bản demo**: xem ứng dụng dưới góc nhìn người lập, trưởng phòng, kế toán, quản lý quy trình, quản trị

---

## Hình ảnh

![Dashboard người duyệt](Preview_0.png)

![Hộp thư chờ duyệt và đề nghị](Preview_1.png)

![Chi tiết đề nghị](Preview_2.png)

![Quản lý quy trình phê duyệt](Preview_3.png)

![Lập đề nghị: chọn biểu mẫu](Preview_4.png)
