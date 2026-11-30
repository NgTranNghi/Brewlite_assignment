# BrewLite – Cashless Coffee Ordering Application
## Bài tập lớn môn Công nghệ Phần mềm – Trường Đại học Sài Gòn (HK I, 2026–2027)
### Giảng viên hướng dẫn: ThS. Từ Lãng Phiêu

---

## 1. TỔNG QUAN DỰ ÁN

**BrewLite** là ứng dụng web đặt và thanh toán đồ uống không dùng tiền mặt (Cashless Coffee Ordering), hỗ trợ giao diện di động (Mobile-First / PWA) cho khách hàng tự chọn món, tùy biến size/topping, áp dụng mã giảm giá, thanh toán qua cổng điện tử và theo dõi tiến trình pha chế theo thời gian thực; đồng thời cung cấp màn hình quầy (Kitchen Display System - KDS) cho nhân viên pha chế (Barista) điều phối đơn hàng đã thanh toán.

### Công nghệ Cốt lõi (Core Stack)
- **Frontend:** Next.js 14/15 (App Router, React Context/Zustand, Tailwind/CSS Modules, Mobile-First PWA).
- **Backend:** NestJS 10 (TypeScript, Kiến trúc phân tầng Module/Domain, Passport JWT, class-validator).
- **Cơ sở Dữ liệu:** PostgreSQL 16 kết hợp **Prisma ORM** (Schema duy nhất, Migration có kiểm soát phiên bản, Idempotent Seed).
- **Ảo hóa & Đóng gói:** Docker, Docker Compose (Multi-stage build tối ưu kích thước image).
- **Tự động hóa CI/CD:** GitHub Actions (CI Quality Gate kiểm thử tự động, CD đóng gói GHCR và triển khai Production).
- **Hạ tầng Production:** Vercel Edge Network (Web Frontend HTTPS), Render Web Service (Backend API Container) và Render Managed PostgreSQL (Singapore Region).

---

## 2. CẤU TRÚC THƯ MỤC MONOREPO

Cấu trúc mã nguồn tuân thủ nghiêm ngặt Mục 9 của Đề bài Assignment 2:

```text
brewlite/
|-- apps/
|   |-- web/                    # Frontend Next.js mobile-first / PWA
|   |   |-- app/                # Các tuyến đường: /, /menu, /cart, /checkout, /orders, /staff
|   |   |-- components/         # Reusable UI components (Navbar, ProductCard, Skeleton, Modal)
|   |   |-- context/            # Quản lý trạng thái giỏ hàng & phiên đăng nhập
|   |   |-- services/           # Gọi REST API backend qua api.ts
|   |   |-- Dockerfile          # Multi-stage Dockerfile cho Frontend
|   |   `-- package.json
|   `-- api/                    # Backend NestJS theo module domain
|       |-- prisma/             # Lược đồ schema.prisma, migrations/, seed.ts
|       |-- src/                # Modules nghiệp vụ: auth, products, orders, payments, health
|       |-- Dockerfile          # Multi-stage Dockerfile cho Backend (ARG GIT_SHA)
|       `-- package.json
|-- docs/                       # Tài liệu kiểm soát phiên bản (Docs-as-Code)
|   |-- requirements/           # Task 1: context-and-scope, srs, user-stories, use-case-checkout
|   |-- diagrams/               # Task 2 & 3: Activity, Sequence, Class, Deployment (.puml & .svg)
|   |-- architecture/           # Task 3: architecture-overview, ADR-001 đến ADR-008
|   |-- traceability-matrix.md  # Ma trận truy vết yêu cầu bắt buộc (Mục 8)
|   |-- deployment.md           # Hướng dẫn chi tiết triển khai Production và Rollback
|   `-- sprint-retrospective.md # Biên bản Sprint Review và Retrospective
|-- tests/                      # Kiểm thử tự động tích hợp & End-to-End
|   `-- e2e/                    # Playwright E2E: Menu -> Giỏ -> Auth -> Thanh toán -> KDS
|-- .github/workflows/          # Quy trình CI/CD tự động
|   |-- ci.yml                  # Quality Gate cho Pull Request (Lint -> Test -> Build)
|   `-- cd.yml                  # Pipeline CD (GHCR image -> Deploy Render/Vercel -> Smoke Test)
|-- docker-compose.yml          # Chạy toàn bộ hệ thống ở Local (web, api, postgres)
|-- .env.example                # File biến môi trường mẫu chuẩn
|-- .gitignore                  # Bỏ qua dependencies, thư mục build và khóa bí mật
|-- CHANGELOG.md                # Lịch sử thay đổi và Release Notes
|-- TASK_4_TRIEN_KHAI_SPRINT_1.md # Tài liệu chi tiết triển khai Sprint 1
|-- TASK_5_TRIEN_KHAI_SPRINT_2.md # Tài liệu chi tiết triển khai Sprint 2, CI/CD & Delivery
`-- README.md                   # Hướng dẫn dự án tổng thể
```

---

## 3. CÁC ĐƯỜNG DẪN BÀN GIAO SẢN PHẨM (MỤC 7.4)

| Hạng mục bàn giao | Đường dẫn / Giá trị thực tế | Trạng thái |
|---|---|:---:|
| **Repository GitHub** | `https://github.com/NgTranNghi/Brewlite_assignment` | Public |
| **Web Production (HTTPS)** | [https://brew-lite-assignment2.vercel.app](https://brew-lite-assignment2.vercel.app) | Online |
| **API Production** | [https://brewlite-api-n0j4.onrender.com/api](https://brewlite-api-n0j4.onrender.com/api) | Online |
| **Health Check Endpoint** | [https://brewlite-api-n0j4.onrender.com/api/health](https://brewlite-api-n0j4.onrender.com/api/health) | 200 OK |
| **Release Tag & Release Notes** | [GitHub Release v1.0.0](https://github.com/NgTranNghi/Brewlite_assignment/releases/tag/v1.0.0) | v1.0.0 |
| **Bảng Issue / Product Backlog** | GitHub Projects: 18 issues chi tiết | Hoàn thành |

---

## 4. HƯỚNG DẪN KHỞI CHẠY HỆ THỐNG TẠI LOCAL (CLONE & RUN)

Bất kỳ người đánh giá nào không thuộc nhóm đều có thể khởi chạy nhanh toàn bộ hệ thống bằng **Docker Compose** chỉ với 3 lệnh:

### Bước 1: Clone kho mã nguồn
```bash
git clone https://github.com/NgTranNghi/Brewlite_assignment.git
cd Brewlite_assignment
```

### Bước 2: Thiết lập tệp môi trường
```bash
cp .env.example .env
```
*(Ghi chú: File `.env.example` đã cấu hình sẵn cổng, nếu cổng `5432` trên máy bạn bị chiếm bởi Postgres khác, bạn có thể chỉnh `POSTGRES_PORT=5433` trong file `.env`)*.

### Bước 3: Khởi động hệ thống với Docker Compose
```bash
docker compose up --build
```

Container sẽ tự động khởi tạo database, chạy `prisma migrate deploy` và nạp dữ liệu mẫu (seed data) với 8 loại đồ uống, voucher và tài khoản demo.

**Địa chỉ truy cập các dịch vụ:**
- **Giao diện Khách hàng (Web Next.js):** [http://localhost:3000](http://localhost:3000)
- **Màn hình Quầy Pha chế KDS (Staff):** [http://localhost:3000/staff](http://localhost:3000/staff)
- **Backend REST API:** [http://localhost:4000/api](http://localhost:4000/api)
- **Kiểm tra Sức khỏe API & DB:** [http://localhost:4000/api/health](http://localhost:4000/api/health)

---

## 5. DỮ LIỆU THỬ NGHIỆM & TÀI KHOẢN DEMO

### Tài khoản Người dùng (Mật khẩu chung: `Password123!`):
1. **Khách hàng thường (Customer):**
   - Email: `customer@brewlite.vn`
   - Vai trò: `CUSTOMER` (có sẵn 50 điểm loyalty, dùng để đặt món, thanh toán và theo dõi đơn).
2. **Nhân viên quầy pha chế (Barista):**
   - Email: `barista@brewlite.vn`
   - Vai trò: `STAFF` (dùng để đăng nhập màn hình KDS `/staff`, tiếp nhận đơn và cập nhật tiến trình pha chế).

### Mã Voucher Khuyến mãi:
- `BREW10`: Giảm 10% (tối đa 30.000 VNĐ) cho đơn hàng có giá trị từ 50.000 VNĐ trở lên.
- `BREWNEW`: Giảm ngay 15.000 VNĐ cho khách hàng mới (không vượt quá tạm tính).

---

## 6. HƯỚNG DẪN KIỂM THỬ TỰ ĐỘNG (TESTING STRATEGY)

Dự án trang bị bộ kiểm thử tự động toàn diện bao phủ 100% các tiêu chí chấp nhận trong SRS với **68/68 ca kiểm thử đạt trạng thái PASS**:

```bash
# 1. Chạy Lint và Unit Tests Backend (NestJS + Jest)
cd apps/api
npm run lint
npm test

# 2. Chạy Integration Tests trên PostgreSQL thật (Supertest)
npm run test:integration

# 3. Chạy Lint và Component Tests Frontend (Next.js + React Testing Library)
cd ../web
npm run lint
npm test

# 4. Chạy End-to-End Tests toàn diện (Playwright)
cd ../..
npm run test:e2e
```

### Bảng Phân bổ Ca Kiểm thử Tự động:
- **Unit Tests (35 tests):** State Machine (`UT-T01`), Tính giá động Size/Topping (`UT-T02`), Mã giảm giá (`UT-T03`), Optimistic Locking trừ kho (`UT-T04`), Đơn hàng (`UT-T05`), Idempotency chống trừ tiền kép (`UT-T06`), Chuẩn hóa voucher (`UT-T07`).
- **Component Tests Frontend (7 tests):** Giao diện Menu loading/empty/error (`FE-T01`), Giỏ hàng & LocalStorage (`FE-T02`).
- **Integration Tests (24 tests):** Health check (`API-T00`, `API-T05`), Menu API (`API-T01`, `API-T02`), Auth & JWT (`API-T03`, `API-T04`), Khuyến mãi (`API-T06`), Tạo đơn & Transaction (`INT-T01`..`INT-T04`), Thanh toán Idempotent & Race conditions (`INT-T05`..`INT-T09`, `INT-T13`), Phân quyền KDS & Bảo mật chủ đơn (`INT-T10`..`INT-T12`, `INT-T14`..`INT-T17`).
- **End-to-End Tests (2 scenarios):** Luồng đặt hàng hoàn chỉnh từ Menu đến Xác nhận đơn (`E2E-T01`), Luồng Barista xử lý KDS (`E2E-T02`).

---

## 7. QUY TRÌNH CI/CD & BẢO VỆ NHÁNH

### Pipeline CI Quality Gate (`.github/workflows/ci.yml`)
Tự động kích hoạt khi mở Pull Request vào `main` hoặc `develop`:
```text
Install Dependencies  -->  Lint Code  -->  Unit Test  -->  Integration Test (PostgreSQL)  -->  Build Production
```
- **Chặn Merge khi có lỗi:** Nếu bất kỳ bước lint, test hoặc build thất bại, pipeline đổi màu đỏ và nút *Merge Pull Request* bị vô hiệu hóa hoàn toàn (Minh chứng tại PR #6 pass và PR #7 bị chặn).

### Pipeline CD Tự động Triển khai (`.github/workflows/cd.yml`)
Tự động kích hoạt khi có commit đẩy lên `main` hoặc gắn tag phát hành `v*.*.*`:
```text
Quality Gate -> Build Docker Image (ARG GIT_SHA) -> Push GHCR -> Deploy Render & Vercel -> Smoke Test -> Promote / Rollback
```

---

## 8. HƯỚNG DẪN TRIỂN KHAI VÀ QUY TRÌNH ROLLBACK (MỤC 7.3 & 7.4)

### Quy trình Triển khai Production An toàn:
1. Đảm bảo toàn bộ mã nguồn trên `develop` đã pass CI Quality Gate.
2. Mở PR từ `develop` vào `main`, yêu cầu review chấp thuận từ thành viên khác.
3. Khi PR được merge, pipeline CD tự động đóng gói image gắn tag commit SHA và đẩy lên GitHub Container Registry (GHCR).
4. Container trên Render tự động chạy `npx prisma migrate deploy` an toàn (không bao giờ dùng `db push`, không làm mất dữ liệu) trước khi khởi động API.
5. Vercel tự động nhận diện và triển khai Frontend tĩnh lên Edge Network.
6. Pipeline CD thực thi Smoke Test kiểm tra `/api/health` và các trang chính; nếu pass sẽ gắn tag `stable` cho image.

### Kịch bản Rollback Hệ thống:
- **Rollback tự động:** Nếu bước Smoke Test thất bại, job `rollback` trong GitHub Actions sẽ tự động kích hoạt deploy lại image mang tag `stable` trước đó lên Render và gọi `npx vercel rollback`.
- **Rollback thủ công khẩn cấp:**
  1. Frontend: Vào Vercel Dashboard -> Chọn deployment ổn định -> Bấm *Instant Rollback* (hoặc chạy `npx vercel rollback`).
  2. Backend: Gọi Render Deploy Hook với tham số hình ảnh phiên bản ổn định:
     ```bash
     curl -X POST "https://api.render.com/deploy/srv-xxxxxx?key=yyyyyy&imgURL=ghcr.io/ngtrannghi/brewlite_assignment/api:stable"
     ```
  3. Git Level: Thực thi `git revert <commit_sha>` trên `develop`, tạo PR lên `main`.

---

## 9. DANH MỤC TÀI LIỆU VÀ TẠO PHẨM DỰ ÁN

- **Báo cáo Kỹ thuật Sprint 1:** [`TASK_4_TRIEN_KHAI_SPRINT_1.md`](TASK_4_TRIEN_KHAI_SPRINT_1.md)
- **Báo cáo Kỹ thuật Sprint 2 & CI/CD:** [`TASK_5_TRIEN_KHAI_SPRINT_2.md`](TASK_5_TRIEN_KHAI_SPRINT_2.md)
- **Ma trận Truy vết Yêu cầu Bắt buộc:** [`docs/traceability-matrix.md`](docs/traceability-matrix.md)
- **Tài liệu Đặc tả Yêu cầu (SRS):** [`docs/requirements/srs.md`](docs/requirements/srs.md)
- **Sơ đồ Hệ thống UML (.puml & .svg):** [`docs/diagrams/`](docs/diagrams/)
- **Danh sách Quyết định Kiến trúc (ADR):** [`docs/architecture/adr/`](docs/architecture/adr/)
- **Biên bản Retrospective:** [`docs/sprint-retrospective.md`](docs/sprint-retrospective.md)
- **Lịch sử Thay đổi Phiên bản:** [`CHANGELOG.md`](CHANGELOG.md)
