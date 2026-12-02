# ☕ Cafe Shop Management System (CSMS) — Gạch Coffee

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.4-6DB33F)
![React](https://img.shields.io/badge/React-18-61DAFB)
![Vite](https://img.shields.io/badge/Vite-5-646CFF)
![MySQL](https://img.shields.io/badge/MySQL-8.0.16%2B-4479A1)

**Language / Ngôn ngữ:** [🇬🇧 English](#english) | [🇻🇳 Tiếng Việt](#tieng-viet)

---

<a id="english"></a>
# 🇬🇧 English
A web-based platform that digitalizes the daily operations of a coffee shop: from customers ordering by **scanning a QR code at the table** or **ordering online for delivery**, to preparation in the bar, serving, **payment (cash / bank transfer / payOS QR)**, loyalty points, **inventory** and **revenue reports**.

> Course project for **SWP391** (Software Development Project). The demo brand used in the app is *Gạch Coffee*.

---

## 📖 Table of Contents

1. [What does this project do?](#-what-does-this-project-do)
2. [Who uses the system?](#-who-uses-the-system)
3. [Key features](#-key-features)
4. [Tech stack & architecture](#-tech-stack--architecture)
5. [Project structure](#-project-structure)
6. [Getting started](#-getting-started)
7. [Configuration](#-configuration)
8. [Testing](#-testing)
9. [Team](#-team)

---

## 🎯 What does this project do?

Running a coffee shop involves many people working at the same time: customers order, baristas make drinks, waiters serve, cashiers collect money, and managers keep track of stock and revenue. CSMS puts all of them on **one shared system** so that:

- Customers can **order without waiting for a waiter** (scan the QR code on the table, no account needed) or **order online** and get drinks delivered.
- Every order flows automatically: **Order → Preparation → Ready → Served → Paid**, and each staff member only sees the screens and actions of their own role.
- Payments by **payOS QR** are confirmed **automatically** (webhook + polling), so cashiers do not have to check bank statements manually.
- Managers always know **today's revenue, table occupancy, low-stock ingredients, refunds and incidents**.

## 👥 Who uses the system?

| Role | What they do |
|---|---|
| **Customer** (no account) | Scan table QR, browse menu, customize drinks (size, sugar, ice, toppings), place and track orders; or order online for delivery and pay by QR / cash on delivery. |
| **Waiter** | Take assisted orders at tables, edit/cancel pending orders, move customers to another table, mark orders as served, report spilled/broken items, deliver online orders with a proof-of-delivery photo. |
| **Barista** | See the queue of orders to prepare, view recipes, update status (Preparing → Ready), cancel items when out of ingredients, view inventory, record stock-out, report shortages and waste. |
| **Cashier** | Pay table bills and takeaway orders (cash, manual transfer, payOS QR), issue receipts, manage loyalty customers, refund unserved items, view bill history, confirm/cancel online orders and assign waiters for delivery. |
| **Manager** | Manage menu, categories, recipes, tables & QR codes, inventory, stock receipts; review incident reports and set penalties; view dashboard, revenue report and refunds. |
| **Admin** | Manage staff accounts, assign roles, activate/deactivate accounts and configure system settings. |
| **Payment Gateway (payOS)** | External system that generates QR payment links and notifies the system of the result. |

## ✨ Key features

**Ordering**
- QR self-ordering at the table (no login) with item customization, cart and live order tracking
- Waiter-assisted ordering and cashier takeaway (POS) ordering
- Online ordering website with delivery info, QR prepayment or cash on delivery, and order tracking

**Serving & kitchen**
- Barista order board with recipes and per-item status
- Waiter table map, "ready to serve" board, table change, notification bell
- Assistance requests from guests to waiters

**Payment & loyalty**
- Cash, manual bank transfer (VietQR image) and **payOS QR with automatic confirmation**
- Receipts, bill history, discounts with loyalty points (default: 10,000 VND = 1 point; 1 point = 1,000 VND, configurable)
- Refunds of unserved items with loyalty reversal and transfer-proof photo

**Online delivery**
- Cashier confirms/cancels online orders, assigns a waiter, tracks delivery status
- Waiter picks up, delivers with photo proof, or reports a failed delivery
- Configurable shipping fee per order (default 25,000 VND)

**Inventory**
- Ingredients, stock-in receipts, stock-out by barista, waste/shortage reports
- **Background job** that raises low-stock alerts on the manager dashboard

**Management & administration**
- Manager dashboard, revenue report, incident reports with penalty review
- Role-based access control, account management, system settings (shop info, sales, shipping fee, security, homepage content, homepage images)

## 🧱 Tech stack & architecture

| Layer | Technology |
|---|---|
| Frontend | React 18, Vite 5, React Router 6, React-Bootstrap / Bootstrap 5, Axios, qrcode.react |
| Backend | Java 17, Spring Boot 3.3.4 (Web, Data JPA, Validation, Actuator), BCrypt (spring-security-crypto) |
| Database | MySQL 8.0.16+ (schema `cafe_management`, 20 tables) |
| External services | [payOS](https://payos.vn) (QR payment, webhook), VietQR image API |
| Tools | Maven, Postman collection, JUnit/Spring Boot Test |

The system is a classic **three-tier web application**:

```
React SPA (browser)  ──JSON/REST──▶  Spring Boot API (controller → service → repository)  ──JPA──▶  MySQL
                                              │
                                              └── payOS (create QR link · webhook · polling)
```

- `AuthInterceptor` + `@RequireRole` protect every `/api/**` endpoint by role; `/api/public/**` needs no login.
- Schedulers: **payment QR watcher** (every 3 s) and **low-stock check** (every 60 s).

## 📂 Project structure

```
.
├── backend/                 # Spring Boot REST API
│   └── src/main/java/com/example/project/
│       ├── config/          # CORS, scheduling, upload, default data
│       ├── controller/      # REST endpoints grouped by role
│       ├── dto/             # Request / response objects
│       ├── entity/          # JPA entities
│       ├── repository/      # Spring Data repositories
│       ├── service/         # Business logic & background jobs
│       ├── security/        # Token store, role interceptor
│       └── payos/           # payOS client & signature verification
├── frontend/                # React + Vite single-page app
│   └── src/
│       ├── pages/           # Screens by role (guest, online, cashier, waiter, barista, manager, admin…)
│       ├── layouts/ routes/ components/ context/ api/ utils/ styles/
├── database/
│   ├── cafe_management.sql  # Full schema + seed data
│   └── README.md            # DB notes & upgrade scripts
└── postman/                 # Postman collection & environment
```

## 🚀 Getting started

### Prerequisites

- **JDK 17**, **Maven 3.8+**
- **Node.js 18+** and npm
- **MySQL 8.0.16+** (CHECK constraints required)

### 1. Clone

```bash
git clone https://github.com/Namerqq/SWP391-Coffe-Shop-Managerment.git
cd SWP391-Coffe-Shop-Managerment
```

### 2. Create the database

Open `database/cafe_management.sql` in MySQL Workbench (or the `mysql` CLI) and run the whole file. It creates the `cafe_management` schema, 20 tables, 5 roles, default system settings and a demo menu.

```bash
mysql -u root -p < database/cafe_management.sql
```

### 3. Configure the backend (required for new contributors)

Two things are **not shared through Git** and every new developer must set them up on their own machine:

**3.1 Connect to your own database**

Open `backend/src/main/resources/application.properties` and change the MySQL URL / username / password to match your local MySQL:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/cafe_management?useSSL=false&serverTimezone=Asia/Ho_Chi_Minh&allowPublicKeyRetrieval=true
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD
```

> 💡 If you do not want to edit the file (and risk committing your password), set the environment variables `DB_URL`, `DB_USER`, `DB_PASSWORD` instead.

**3.2 Create `application-default.properties` and fill in your payOS keys**

Create a **new file** `backend/src/main/resources/application-default.properties` (it is listed in `.gitignore`, so it does not exist after cloning and will never be pushed to GitHub) and paste your own payOS keys:

```properties
payos.client-id=YOUR_PAYOS_CLIENT_ID
payos.api-key=YOUR_PAYOS_API_KEY
payos.checksum-key=YOUR_PAYOS_CHECKSUM_KEY
```

Get the 3 keys at [my.payos.vn](https://my.payos.vn) → *Payment channel* (Kênh thanh toán). If you skip this step, payOS QR payment is simply turned off; cashiers can still use **cash** and **manual bank transfer**.

### 4. Run the backend (port 8080)

```bash
cd backend
mvn spring-boot:run
```

On first start, the backend creates a **default Admin account** if none exists:

| Username | Password |
|---|---|
| `admin` | `Admin@123` |

> ⚠️ Change this password (or set `ADMIN_USERNAME` / `ADMIN_EMAIL` / `ADMIN_PASSWORD`) before any real deployment. Log in as Admin to create Manager, Cashier, Waiter and Barista accounts; then, as Manager, add tables (each gets its own QR code).

### 5. Run the frontend (port 5173)

```bash
cd frontend
npm install
npm run dev
```

Open <http://localhost:5173>. The Vite dev server proxies `/api` and `/uploads` to the backend (`http://localhost:8080`, override with `VITE_BACKEND_URL`).

| Page | URL |
|---|---|
| Home / public menu | `/` , `/thuc-don` |
| Staff login | `/login` |
| Guest self-order (via table QR) | `/menu`, `/cart`, `/orders` |
| Online ordering | `/online-order` |
| Admin / Manager / Cashier / Waiter / Barista | `/admin`, `/manager`, `/cashier`, `/waiter`, `/barista` |

> 📱 **Testing QR ordering on a phone:** the dev server listens on the LAN and prints the address used in table QR codes. If the phone cannot connect on Windows, run `frontend/mo-firewall-5173.bat` once as Administrator, or set `VITE_PUBLIC_ORIGIN` (e.g. `http://192.168.137.1:5173`) in `frontend/.env`.

## ⚙️ Configuration

Main settings are in `backend/src/main/resources/application.properties` and can be overridden by environment variables:

| Variable | Purpose | Default |
|---|---|---|
| `DB_URL` / `DB_USER` / `DB_PASSWORD` | MySQL connection | `localhost:3306/cafe_management`, `root` / `123456` |
| `ADMIN_USERNAME` / `ADMIN_EMAIL` / `ADMIN_PASSWORD` | Default admin | `admin` / `admin@cafeshop.local` / `Admin@123` |
| `UPLOAD_DIR` | Folder for uploaded images | `uploads` |
| `PAYOS_CLIENT_ID` / `PAYOS_API_KEY` / `PAYOS_CHECKSUM_KEY` | payOS credentials (leave empty to disable payOS QR) | empty |
| `PAYOS_RETURN_URL` / `PAYOS_CANCEL_URL` / `PAYOS_ONLINE_RETURN_URL` / `PAYOS_ONLINE_CANCEL_URL` | payOS redirect pages | `http://localhost:5173/...` |

- **payOS is optional.** Without keys, cashiers can still use **cash** and **manual bank transfer**.
- **Never commit real keys.** Put them in environment variables or in `backend/src/main/resources/application-default.properties` (already git-ignored).
- To receive payOS webhooks while developing locally, expose the backend with a tunnel and register `POST /api/public/payos/webhook`; otherwise the built-in polling job confirms payments every 3 seconds.

## 🧪 Testing

```bash
cd backend
mvn test
```

Unit/integration tests cover barista flow, cashier history/items, delivery assignment, inventory, low-stock job, menu management, incident reports and payOS signature verification.

## 👨‍💻 Team

SWP391 project team (Hanoi, 2026):

| Member | Main responsibility |
|---|---|
| Mai Trung Dân (DanMT) | Barista & Waiter serving flow, incident reports, revenue |
| Bùi Minh Khôi (KhoiBM) | Customer QR self-ordering, ERD / database design |
| ThangNN | Cashier, payOS QR payment, loyalty, refunds |
| ThangDT | Online ordering & delivery |
| Phạm Gia Bảo | Requirements & documentation |


[⬆ Back to top](#)  |  [🇻🇳 Tiếng Việt](#tieng-viet)

---

<a id="tieng-viet"></a>
# 🇻🇳 Tiếng Việt
Nền tảng web số hóa toàn bộ hoạt động hằng ngày của một quán cà phê: từ khách **quét mã QR tại bàn để gọi món** hoặc **đặt món online để giao tận nơi**, đến pha chế, phục vụ, **thanh toán (tiền mặt / chuyển khoản / QR payOS)**, tích điểm khách thân thiết, **quản lý kho** và **báo cáo doanh thu**.

> Đồ án môn **SWP391** (Software Development Project). Thương hiệu demo trong ứng dụng là *Gạch Coffee*.

---

## 📖 Mục lục

1. [Dự án làm gì?](#-dự-án-làm-gì)
2. [Ai sử dụng hệ thống?](#-ai-sử-dụng-hệ-thống)
3. [Chức năng chính](#-chức-năng-chính)
4. [Công nghệ & kiến trúc](#-công-nghệ--kiến-trúc)
5. [Cấu trúc thư mục](#-cấu-trúc-thư-mục)
6. [Hướng dẫn cài đặt & chạy](#-hướng-dẫn-cài-đặt--chạy)
7. [Cấu hình](#-cấu-hình)
8. [Kiểm thử](#-kiểm-thử)
9. [Thành viên nhóm](#-thành-viên-nhóm)

---

## 🎯 Dự án làm gì?

Vận hành một quán cà phê cần nhiều người phối hợp cùng lúc: khách gọi món, pha chế làm đồ uống, phục vụ mang ra bàn, thu ngân thanh toán, quản lý theo dõi kho và doanh thu. CSMS đưa tất cả vào **một hệ thống chung** để:

- Khách **không cần chờ nhân viên**: quét QR trên bàn là gọi món được (không cần tài khoản), hoặc **đặt online** và nhận đồ uống tại nhà.
- Đơn hàng tự chạy theo luồng: **Gọi món → Pha chế → Sẵn sàng → Đã phục vụ → Thanh toán**; mỗi nhân viên chỉ thấy màn hình và thao tác thuộc vai trò của mình.
- Thanh toán **QR payOS được xác nhận tự động** (webhook + polling), thu ngân không phải tự đối chiếu sao kê ngân hàng.
- Quản lý luôn nắm được **doanh thu hôm nay, số bàn đang dùng, nguyên liệu sắp hết, hoàn tiền và sự cố**.

## 👥 Ai sử dụng hệ thống?

| Vai trò | Làm được gì |
|---|---|
| **Khách hàng** (không cần tài khoản) | Quét QR bàn, xem thực đơn, tùy chỉnh món (size, đường, đá, topping), đặt và theo dõi đơn; hoặc đặt online để giao hàng, thanh toán bằng QR / tiền mặt khi nhận. |
| **Phục vụ (Waiter)** | Gọi món hộ khách tại bàn, sửa/hủy đơn đang chờ, chuyển bàn, xác nhận đã phục vụ, báo cáo sự cố đổ vỡ, giao đơn online kèm ảnh xác nhận giao hàng. |
| **Pha chế (Barista)** | Xem hàng đợi đơn cần pha, xem công thức, cập nhật trạng thái (Đang pha → Sẵn sàng), hủy món khi hết nguyên liệu, xem kho, ghi nhận xuất kho, báo thiếu / hao hụt nguyên liệu. |
| **Thu ngân (Cashier)** | Thanh toán hóa đơn tại bàn và đơn mang đi (tiền mặt, chuyển khoản thủ công, QR payOS), in hóa đơn, quản lý khách thân thiết, hoàn tiền món chưa phục vụ, xem lịch sử đơn, xác nhận/hủy đơn online và phân công người giao. |
| **Quản lý (Manager)** | Quản lý thực đơn, danh mục, công thức, bàn & mã QR, kho nguyên liệu, phiếu nhập kho; duyệt biên bản sự cố và đặt mức phạt; xem dashboard, báo cáo doanh thu, hoàn tiền. |
| **Quản trị (Admin)** | Quản lý tài khoản nhân viên, phân quyền, kích hoạt/vô hiệu hóa tài khoản, cấu hình hệ thống. |
| **Cổng thanh toán (payOS)** | Hệ thống bên ngoài: tạo link/QR thanh toán và thông báo kết quả cho hệ thống. |

## ✨ Chức năng chính

**Gọi món**
- Khách tự gọi món qua QR tại bàn (không đăng nhập): tùy chỉnh món, giỏ hàng, theo dõi trạng thái đơn
- Phục vụ gọi món hộ và thu ngân bán mang đi (POS)
- Website đặt món online: nhập thông tin giao hàng, trả trước bằng QR hoặc trả khi nhận hàng, theo dõi đơn

**Phục vụ & pha chế**
- Bảng đơn cần pha cho barista, kèm công thức và trạng thái từng món
- Sơ đồ bàn, danh sách món đã sẵn sàng, chuyển bàn, chuông thông báo cho phục vụ
- Khách gửi yêu cầu hỗ trợ tới phục vụ

**Thanh toán & khách thân thiết**
- Tiền mặt, chuyển khoản thủ công (ảnh VietQR) và **QR payOS tự động xác nhận**
- Hóa đơn, lịch sử đơn, giảm giá bằng điểm (mặc định: 10.000đ = 1 điểm; 1 điểm = 1.000đ, có thể cấu hình)
- Hoàn tiền món chưa phục vụ, tự hoàn điểm, đính kèm ảnh chuyển khoản hoàn tiền

**Giao hàng online**
- Thu ngân xác nhận/hủy đơn, phân công phục vụ đi giao, theo dõi trạng thái giao
- Phục vụ nhận đơn, giao kèm ảnh bằng chứng hoặc báo giao thất bại kèm lý do
- Phí ship theo đơn có thể cấu hình (mặc định 25.000đ)

**Kho nguyên liệu**
- Nguyên liệu, phiếu nhập kho, xuất kho cho quầy pha chế, báo cáo thiếu / hao hụt
- **Tác vụ nền** tự cảnh báo tồn kho tối thiểu lên dashboard của quản lý

**Quản lý & quản trị**
- Dashboard quản lý, báo cáo doanh thu, biên bản sự cố và duyệt mức phạt
- Phân quyền theo vai trò, quản lý tài khoản, cấu hình hệ thống (thông tin quán, bán hàng, phí ship, bảo mật, nội dung & ảnh trang chủ)

## 🧱 Công nghệ & kiến trúc

| Tầng | Công nghệ |
|---|---|
| Frontend | React 18, Vite 5, React Router 6, React-Bootstrap / Bootstrap 5, Axios, qrcode.react |
| Backend | Java 17, Spring Boot 3.3.4 (Web, Data JPA, Validation, Actuator), BCrypt (spring-security-crypto) |
| Cơ sở dữ liệu | MySQL 8.0.16+ (schema `cafe_management`, 20 bảng) |
| Dịch vụ ngoài | [payOS](https://payos.vn) (thanh toán QR, webhook), API ảnh VietQR |
| Công cụ | Maven, Postman, JUnit / Spring Boot Test |

Hệ thống theo mô hình web **3 tầng**:

```
React SPA (trình duyệt) ──JSON/REST──▶ Spring Boot API (controller → service → repository) ──JPA──▶ MySQL
                                               │
                                               └── payOS (tạo link QR · webhook · polling)
```

- `AuthInterceptor` + `@RequireRole` bảo vệ mọi API `/api/**` theo vai trò; `/api/public/**` không cần đăng nhập.
- Tác vụ định kỳ: **theo dõi thanh toán QR** (mỗi 3 giây) và **kiểm tra tồn kho tối thiểu** (mỗi 60 giây).

## 📂 Cấu trúc thư mục

```
.
├── backend/                 # REST API Spring Boot
│   └── src/main/java/com/example/project/
│       ├── config/          # CORS, scheduling, upload, dữ liệu mặc định
│       ├── controller/      # API chia theo vai trò
│       ├── dto/             # Đối tượng request / response
│       ├── entity/          # JPA entities
│       ├── repository/      # Spring Data repositories
│       ├── service/         # Nghiệp vụ & tác vụ nền
│       ├── security/        # Token, interceptor kiểm tra vai trò
│       └── payos/           # Client payOS & xác thực chữ ký
├── frontend/                # Ứng dụng React + Vite
│   └── src/
│       ├── pages/           # Màn hình theo vai trò (guest, online, cashier, waiter, barista, manager, admin…)
│       ├── layouts/ routes/ components/ context/ api/ utils/ styles/
├── database/
│   ├── cafe_management.sql  # Schema đầy đủ + dữ liệu mặc định
│   └── README.md            # Ghi chú DB & script nâng cấp
└── postman/                 # Collection & environment Postman
```

## 🚀 Hướng dẫn cài đặt & chạy

### Yêu cầu

- **JDK 17**, **Maven 3.8+**
- **Node.js 18+** và npm
- **MySQL 8.0.16+** (cần hỗ trợ CHECK constraint)

### 1. Clone dự án

```bash
git clone https://github.com/Namerqq/SWP391-Coffe-Shop-Managerment.git
cd SWP391-Coffe-Shop-Managerment
```

### 2. Tạo cơ sở dữ liệu

Mở `database/cafe_management.sql` bằng MySQL Workbench (hoặc dòng lệnh `mysql`) rồi chạy toàn bộ file. File sẽ tạo schema `cafe_management`, 20 bảng, 5 vai trò, cài đặt hệ thống mặc định và thực đơn demo.

```bash
mysql -u root -p < database/cafe_management.sql
```

### 3. Cấu hình backend (bắt buộc với người mới)

Có 2 thứ **không được chia sẻ qua Git**, mỗi thành viên mới phải tự thiết lập trên máy của mình:

**3.1 Kết nối database của riêng bạn**

Mở file `backend/src/main/resources/application.properties` và sửa URL / username / password MySQL cho khớp với MySQL trên máy bạn:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/cafe_management?useSSL=false&serverTimezone=Asia/Ho_Chi_Minh&allowPublicKeyRetrieval=true
spring.datasource.username=root
spring.datasource.password=MAT_KHAU_MYSQL_CUA_BAN
```

> 💡 Nếu không muốn sửa file (tránh lỡ commit mật khẩu lên GitHub), hãy đặt biến môi trường `DB_URL`, `DB_USER`, `DB_PASSWORD`.

**3.2 Tự tạo file `application-default.properties` và điền key payOS**

Tạo **file mới** `backend/src/main/resources/application-default.properties` (file này nằm trong `.gitignore` nên sau khi clone sẽ không có sẵn và cũng không bao giờ bị đẩy lên GitHub) rồi điền key payOS của bạn:

```properties
payos.client-id=CLIENT_ID_PAYOS_CUA_BAN
payos.api-key=API_KEY_PAYOS_CUA_BAN
payos.checksum-key=CHECKSUM_KEY_PAYOS_CUA_BAN
```

Lấy 3 key tại [my.payos.vn](https://my.payos.vn) → *Kênh thanh toán*. Nếu bỏ qua bước này, QR payOS sẽ bị tắt; thu ngân vẫn dùng được **tiền mặt** và **chuyển khoản thủ công**.

### 4. Chạy backend (cổng 8080)

```bash
cd backend
mvn spring-boot:run
```

Lần chạy đầu, backend tự tạo **tài khoản Admin mặc định** nếu chưa có:

| Tên đăng nhập | Mật khẩu |
|---|---|
| `admin` | `Admin@123` |

> ⚠️ Hãy đổi mật khẩu này (hoặc đặt `ADMIN_USERNAME` / `ADMIN_EMAIL` / `ADMIN_PASSWORD`) trước khi triển khai thật. Đăng nhập Admin để tạo tài khoản Quản lý, Thu ngân, Phục vụ, Pha chế; sau đó dùng tài khoản Quản lý để thêm bàn (mỗi bàn có một mã QR riêng).

### 5. Chạy frontend (cổng 5173)

```bash
cd frontend
npm install
npm run dev
```

Mở <http://localhost:5173>. Vite dev server tự chuyển tiếp `/api` và `/uploads` tới backend (`http://localhost:8080`, đổi bằng `VITE_BACKEND_URL`).

| Trang | Đường dẫn |
|---|---|
| Trang chủ / thực đơn công khai | `/` , `/thuc-don` |
| Đăng nhập nhân viên | `/login` |
| Khách tự gọi món (qua QR bàn) | `/menu`, `/cart`, `/orders` |
| Đặt món online | `/online-order` |
| Admin / Quản lý / Thu ngân / Phục vụ / Pha chế | `/admin`, `/manager`, `/cashier`, `/waiter`, `/barista` |

> 📱 **Thử gọi món bằng QR trên điện thoại:** dev server mở trên mạng LAN và in ra địa chỉ dùng cho mã QR bàn. Nếu điện thoại không vào được trên Windows, chạy `frontend/mo-firewall-5173.bat` một lần với quyền Administrator, hoặc đặt `VITE_PUBLIC_ORIGIN` (ví dụ `http://192.168.137.1:5173`) trong `frontend/.env`.

## ⚙️ Cấu hình

Cấu hình chính nằm ở `backend/src/main/resources/application.properties`, có thể ghi đè bằng biến môi trường:

| Biến | Công dụng | Mặc định |
|---|---|---|
| `DB_URL` / `DB_USER` / `DB_PASSWORD` | Kết nối MySQL | `localhost:3306/cafe_management`, `root` / `123456` |
| `ADMIN_USERNAME` / `ADMIN_EMAIL` / `ADMIN_PASSWORD` | Admin mặc định | `admin` / `admin@cafeshop.local` / `Admin@123` |
| `UPLOAD_DIR` | Thư mục lưu ảnh tải lên | `uploads` |
| `PAYOS_CLIENT_ID` / `PAYOS_API_KEY` / `PAYOS_CHECKSUM_KEY` | Khóa payOS (để trống = tắt QR payOS) | trống |
| `PAYOS_RETURN_URL` / `PAYOS_CANCEL_URL` / `PAYOS_ONLINE_RETURN_URL` / `PAYOS_ONLINE_CANCEL_URL` | Trang quay về của payOS | `http://localhost:5173/...` |

- **payOS là tùy chọn.** Không có khóa thì thu ngân vẫn dùng được **tiền mặt** và **chuyển khoản thủ công**.
- **Không commit khóa thật lên GitHub.** Hãy đặt trong biến môi trường hoặc file `backend/src/main/resources/application-default.properties` (đã nằm trong `.gitignore`).
- Khi chạy local, để nhận webhook payOS cần mở backend ra internet bằng tunnel và đăng ký `POST /api/public/payos/webhook`; nếu không, tác vụ polling có sẵn vẫn xác nhận thanh toán mỗi 3 giây.

## 🧪 Kiểm thử

```bash
cd backend
mvn test
```

Bộ test gồm luồng pha chế, lịch sử/món của thu ngân, phân công giao hàng, kho, tác vụ cảnh báo tồn kho, quản lý thực đơn, biên bản sự cố và xác thực chữ ký payOS.

## 👨‍💻 Thành viên nhóm

Nhóm thực hiện đồ án SWP391 (Hà Nội, 2026):

| Thành viên | Phụ trách chính |
|---|---|
| Mai Trung Dân (DanMT) | Luồng pha chế & phục vụ, biên bản sự cố, doanh thu |
| Bùi Minh Khôi (KhoiBM) | Khách tự gọi món qua QR, ERD / thiết kế CSDL |
| ThangNN | Thu ngân, thanh toán QR payOS, khách thân thiết, hoàn tiền |
| ThangDT | Đặt món online & giao hàng |
| Phạm Gia Bảo | Phân tích yêu cầu & tài liệu |


[⬆ Về đầu trang](#)  |  [🇬🇧 English](#english)
