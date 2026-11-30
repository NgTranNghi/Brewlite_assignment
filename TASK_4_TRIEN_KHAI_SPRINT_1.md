# TÀI LIỆU KỸ THUẬT VÀ TRIỂN KHAI CHI TIẾT: TASK 4
## ĐỀ TÀI: BREWLITE – ỨNG DỤNG ĐẶT CÀ PHÊ KHÔNG DÙNG TIỀN MẶT
### GIAI ĐOẠN: SPRINT 1 – THIẾT LẬP NỀN TẢNG KỸ THUẬT, QUẢN LÝ TÀI LIỆU, MVP MENU VÀ CI PIPELINE

---

## MỤC TIÊU SPRINT 1 (SPRINT GOAL)
> **Sprint Goal:** Tạo nền tảng kỹ thuật vững chắc, chuẩn hóa tài liệu dự án có kiểm soát phiên bản (Docs-as-Code) và hiện thực phiên bản MVP đầu tiên chạy được cho luồng xem thực đơn đồ uống (Menu).

---

## 1. TASK 4.1 – THIẾT LẬP REPOSITORY VÀ QUẢN LÝ DỰ ÁN

### 1.1 Khởi tạo Repository và Cấu trúc Monorepo
Dự án được khởi tạo trên nền tảng GitHub theo mô hình Monorepo chuẩn mực, bảo đảm tính toàn vẹn và khả năng truy vết xuyên suốt giữa tài liệu, thiết kế, mã nguồn frontend, backend và các kịch bản kiểm thử:

- **Tên Repository:** `BrewLite-Assignment2` (hoặc `Brewlite_assignment`)
- **Khả năng truy cập:** Public (cung cấp quyền truy cập đầy đủ cho Giảng viên nghiệm thu)
- **Cấu trúc thư mục chuẩn mực tuân thủ Mục 9 của đề bài:**

```text
brewlite/
|-- apps/
|   |-- web/                    # Frontend: Next.js mobile-first / PWA (App Router, Tailwind/CSS)
|   |   |-- app/                # Các route trang: /, /menu, /cart, /checkout, /orders, /staff
|   |   |-- components/         # Reusable UI components (Navbar, ProductCard, Skeleton, Modal)
|   |   |-- context/            # Quản lý trạng thái giỏ hàng & phiên đăng nhập (Cart, Auth)
|   |   |-- services/           # Gọi REST API backend qua api.ts
|   |   |-- public/             # Icon PWA, manifest.json, hình ảnh đồ uống
|   |   |-- Dockerfile          # Multi-stage Dockerfile cho Frontend (standalone mode)
|   |   `-- package.json
|   `-- api/                    # Backend: NestJS module-based (TypeScript, Prisma ORM, Jest)
|       |-- prisma/             # Cơ sở dữ liệu: schema.prisma, migrations/, seed.ts
|       |-- src/                # Modules nghiệp vụ: auth, products, orders, payments, health
|       |-- Dockerfile          # Multi-stage Dockerfile cho Backend (ARG GIT_SHA, HEALTHCHECK)
|       `-- package.json
|-- docs/                       # Tài liệu kiểm soát theo phiên bản (Docs-as-Code)
|   |-- requirements/           # Task 1: Bối cảnh, SRS, User Stories, Đặc tả UC-01
|   |-- diagrams/               # Task 2 & 3: Activity, Sequence, Class, Deployment (.puml & .svg)
|   |-- architecture/           # Task 3: Kiến trúc C4, Danh sách ADR-001 đến ADR-008
|   |-- traceability-matrix.md  # Ma trận truy vết yêu cầu bắt buộc (Mục 8 đề bài)
|   |-- deployment.md           # Hướng dẫn chi tiết triển khai Production, biến môi trường, Rollback
|   `-- sprint-retrospective.md # Biên bản Sprint Review và Retrospective
|-- tests/                      # Kiểm thử tích hợp và End-to-End
|   `-- e2e/                    # Kịch bản E2E kiểm thử toàn bộ luồng nghiệp vụ
|-- .github/                    # Tự động hóa CI/CD
|   `-- workflows/
|       |-- ci.yml              # Pipeline CI Quality Gate tự động cho Pull Request
|       `-- cd.yml              # Pipeline CD tự động đóng gói, deploy Production và Smoke Test
|-- docker-compose.yml          # Khởi chạy toàn bộ hệ thống ở Local (web:3000, api:4000, db:5432)
|-- .env.example                # File biến môi trường mẫu
|-- .gitignore                  # Cấu hình bỏ qua tệp tạm và thông tin nhạy cảm
|-- CHANGELOG.md                # Lịch sử thay đổi và Release Notes
`-- README.md                   # Hướng dẫn toàn diện: Chạy local, Test, Build, Deploy, Rollback
```

---

### 1.2 Chiến lược Phân nhánh (Branching Strategy) và Quy tắc Pull Request
Nhóm áp dụng mô hình phân nhánh Git kết hợp kiểm soát chất lượng qua Pull Request (PR):

1. **Nhánh `main`:**
   - Đại diện cho mã nguồn phiên bản Production ổn định nhất.
   - Được bảo vệ bằng GitHub Ruleset: Cấm push trực tiếp, cấm force-push, cấm xóa nhánh.
   - Chỉ nhận merge từ nhánh `develop` thông qua PR khi và chỉ khi 100% kiểm thử trong CI báo xanh và có ít nhất 1 thành viên review chấp thuận.
   - Mỗi lần merge vào `main` được đánh dấu thẻ phiên bản (Release Tag ngữ nghĩa SemVer, ví dụ `v1.0.0`).
2. **Nhánh `develop`:**
   - Nhánh tích hợp trung tâm của nhóm phát triển.
   - Mọi tính năng sau khi hoàn thành ở nhánh nhánh phụ đều được tích hợp vào đây qua PR.
3. **Các nhánh phụ (`feature/*`, `fix/*`, `docs/*`):**
   - Được tạo tách ra từ `develop`.
   - Đặt tên theo chuẩn: `feature/menu-api`, `feature/menu-ui`, `docs/task1-srs`, `fix/ci-lint`.
   - Sau khi hoàn thành, mở PR hướng về `develop`.

#### Bảng phân công và Thứ tự Pull Request tuần tự (Theo quy định đề bài)
Để bảo đảm quy tắc thực hiện tuần tự (Task sau chỉ làm khi tạo phẩm task trước đã hoàn thành trên Git), các PR được phân công và duyệt chéo nghiêm ngặt:

| Bước | PR | Người thực hiện | Người duyệt (Reviewer) | Nội dung công việc (Task tương ứng) |
|:---:|:---:|---|---|---|
| **01** | – | Lê Đặng Hoàng Minh | – | Khởi tạo repository, Monorepo structure, README, DoD (Task 4.1) |
| **02** | **#1** | Lê Đặng Hoàng Minh | –* | Yêu cầu nghiệp vụ, SRS (FR/NFR), User Stories, Đặc tả UC-01 (Task 1) |
| **03** | **#2** | Huỳnh Thành Nhân | Lê Đặng Hoàng Minh | Activity Diagram, Sequence Diagram, Domain Class Diagram (Task 2) |
| **04** | **#3** | Trương Đại Phát | Huỳnh Thành Nhân | Thiết kế kiến trúc C4, Danh sách ADR-001..008, Deployment Diagram (Task 3) |
| **05** | **#4** | Nguyễn Thanh Thiện | Trương Đại Phát | Backend API menu (`/products`), Prisma schema, Seed dữ liệu, Unit tests (Task 4.3) |
| **06** | **#5** | Huỳnh Thành Nhân | Nguyễn Thanh Thiện | Frontend giao diện Menu mobile-first, Skeleton, Error retry (Task 4.3) |
| **07** | **#6** | Lê Đặng Hoàng Minh | Huỳnh Thành Nhân | Pipeline CI GitHub Actions, Docker Compose Sprint 1; Minh chứng PR thành công (Task 4.4) |
| – | **#7** | Lê Đặng Hoàng Minh | – | Cố ý tạo test lỗi để minh chứng CI phát hiện lỗi và chặn merge, đóng không merge (Task 4.4) |
| **08** | **#8** | Trương Đại Phát | Nguyễn Thanh Thiện | Backend API Auth, JWT, Orders, Payments idempotent, Promotions, Loyalty (Sprint 2) |
| **09** | **#9** | Huỳnh Thành Nhân | Lê Đặng Hoàng Minh | Frontend Giỏ hàng, Đăng nhập popup, Thanh toán, Lịch sử, KDS quầy (Sprint 2) |
| **10** | **#10** | Nguyễn Thanh Thiện | Trương Đại Phát | Kịch bản kiểm thử E2E, Pipeline CD tự động đóng gói GHCR (Sprint 2) |
| – | **#11** | Lê Đặng Hoàng Minh | Nguyễn Thanh Thiện | Merge develop lên main để triển khai Production lần đầu |
| – | **#12** | Nguyễn Thanh Thiện | Trương Đại Phát | Sửa lỗi CD: Nâng cấp Vercel CLI lên phiên bản 50.44.0 |
| – | **#13** | Lê Đặng Hoàng Minh | Huỳnh Thành Nhân | Merge bản sửa lỗi CD lên main, kích hoạt deploy Production thành công |
| **11** | **#32** | Lê Đặng Hoàng Minh | Trương Đại Phát | Cập nhật hoàn thiện Ma trận truy vết, Minh chứng CI/CD, Retrospective, CHANGELOG (Task 5.4) |
| – | **#33** | Lê Đặng Hoàng Minh | Nguyễn Thanh Thiện | Phát hành chính thức phiên bản Release v1.0.0 lên nhánh main |

*\*Ghi chú: PR #1 được merge trước khi bật branch protection ruleset; từ PR #2 trở đi bắt buộc phải có review chấp thuận và điều kiện CI xanh.*

---

### 1.3 Quy ước Commit (Conventional Commits 1.0.0)
Tất cả thành viên tuân thủ nghiêm ngặt định dạng:
```text
<type>(<scope>): <mô tả ngắn gọn bằng tiếng Anh/Việt>
```
- **Các tiền tố `<type>`:**
  - `feat`: Phát triển tính năng mới cho người dùng.
  - `fix`: Sửa lỗi phần mềm.
  - `docs`: Thêm hoặc chỉnh sửa tài liệu, sơ đồ UML.
  - `test`: Bổ sung hoặc chỉnh sửa các ca kiểm thử tự động (Unit, Integration, E2E).
  - `ci`: Cấu hình hệ thống CI/CD GitHub Actions.
  - `chore`: Cập nhật cấu hình phụ trợ, dependencies.
- **Các commit tiêu biểu trong Sprint 1:**
  - `feat(api): implement GET /products and GET /products/:id with prisma`
  - `feat(web): build mobile-first menu view with loading skeleton and error retry`
  - `test(api): add integration tests API-T01 and API-T02 for products module`
  - `ci(actions): setup ci pipeline with lint, unit test, integration test and build`
  - `docs(requirements): complete context, scope, srs and user stories`

---

### 1.4 Quản lý Tệp Cấu hình Môi trường (`.env.example`) và `.gitignore`

#### Tệp `.gitignore` chuẩn mực:
Loại bỏ triệt để các thư mục dependencies, build output, cache và các khóa bí mật:
```gitignore
# Dependencies
node_modules/
/.pnp
.pnp.js

# Build Outputs
dist/
build/
.next/
out/
*.tsbuildinfo

# Environment & Secret files
.env
.env.local
.env.development.local
.env.test.local
.env.production.local

# Logs
npm-debug.log*
yarn-debug.log*
yarn-error.log*
pnpm-debug.log*

# OS Files
.DS_Store
Thumbs.db
```

#### Tệp `.env.example`:
Mẫu biến môi trường an toàn, không chứa thông tin bí mật thực tế:
```bash
# ==========================================================
# CẤU HÌNH CƠ SỞ DỮ LIỆU POSTGRESQL (LOCAL & DOCKER)
# ==========================================================
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=brewlite_db
POSTGRES_PORT=5432
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/brewlite_db?schema=public

# ==========================================================
# CẤU HÌNH BACKEND NESTJS API
# ==========================================================
PORT=4000
NODE_ENV=development
JWT_SECRET=brewlite-super-secret-jwt-key-for-local-dev-min32chars

# ==========================================================
# CẤU HÌNH FRONTEND NEXT.JS WEB
# ==========================================================
PORT=3000
NEXT_PUBLIC_API_URL=http://localhost:4000/api
```

---

### 1.5 Bảng Công việc (Issue Board / Product Backlog)
Nhóm quản lý tiến độ dự án thông qua GitHub Projects và GitHub Issues:
- **Product Backlog** gồm 18 hạng mục chi tiết: 12 User Stories (`US-01` đến `US-12`, trong đó `US-12` thuộc mức Won't ở phạm vi mở rộng) và 6 công việc kỹ thuật (`TECH-01` đến `TECH-06`).
- **Phân bổ Sprint 1:**
  - `US-01`: Khách hàng xem danh mục menu và tìm kiếm đồ uống (FR-01, Must).
  - `TECH-01`: Khởi tạo monorepo, cấu trúc thư mục, .gitignore, README.md, DoD.
  - `TECH-02`: Thiết lập Prisma ORM, kết nối PostgreSQL và script nạp seed data 8 đồ uống.
  - `TECH-03`: Xây dựng pipeline CI tự động với GitHub Actions.
- **Phân bổ Sprint 2:** `US-02` đến `US-11` và `TECH-04` đến `TECH-06`.
- Mỗi Issue trên GitHub ghi rõ: User Story, Tiêu chí chấp nhận (Acceptance Criteria), Mã ca test tương ứng, Người phụ trách và Link PR hoàn thành.

---

### 1.6 Tiêu chuẩn Hoàn thành (Definition of Done - DoD)
Một User Story hoặc tính năng trong Sprint 1 chỉ được coi là hoàn tất (**DONE**) khi thỏa mãn đầy đủ 6 tiêu chuẩn:
1. Mã nguồn đã được merge vào nhánh `develop` thông qua Pull Request có ít nhất 1 thành viên review chấp thuận.
2. Pipeline CI chạy tự động và báo Xanh 100%: Vượt qua bước cài đặt (Install), kiểm tra mã nguồn (Lint), Unit Test, Integration Test và Build thành công.
3. Có đầy đủ ca kiểm thử tự động kiểm chứng cho các tiêu chí chấp nhận đã đặc tả trong SRS.
4. Ma trận truy vết (`docs/traceability-matrix.md`) và các sơ đồ liên quan được cập nhật đồng bộ.
5. Migration cơ sở dữ liệu đã được commit vào repository và chạy thành công bằng lệnh `prisma migrate deploy`.
6. Hệ thống có khả năng khởi chạy độc lập và ổn định ở môi trường local bằng lệnh `docker compose up --build`.

---

## 2. TASK 4.2 – QUẢN LÝ TÀI LIỆU THEO PHIÊN BẢN (DOCS-AS-CODE)

Toàn bộ các tạo phẩm phân tích và thiết kế từ Task 1 đến Task 3 được đưa trực tiếp vào thư mục `docs/` của kho mã nguồn Git nhằm bảo đảm khả năng đồng bộ và tiến hóa song hành cùng mã nguồn:

### 2.1 Cấu trúc Thư mục Tài liệu `docs/`
- **`docs/requirements/` (Tạo phẩm Task 1):**
  - `context-and-scope.md`: Mô tả bối cảnh kinh doanh, 6 nhóm Stakeholder chính, bảng phạm vi chi tiết (In-scope, Out-of-scope), các giả định và ma trận rủi ro ban đầu (Bảng 5, Bảng 6 đề bài).
  - `srs.md`: Đặc tả chi tiết các yêu cầu chức năng (FR-01 đến FR-11 bắt buộc, FR-12 và FR-13 thuộc mức Won't) và yêu cầu phi chức năng (NFR-01 đến NFR-05) theo tiêu chuẩn MoSCoW kèm tiêu chí chấp nhận có thể kiểm chứng.
  - `user-stories.md`: Danh sách 12 User Stories và 6 Technical Tasks của Product Backlog.
  - `use-case-checkout.md`: Đặc tả chuyên sâu use-case trọng tâm UC-01 (Đặt và thanh toán đơn hàng) bao gồm Preconditions, Postconditions, Main Flow (9 bước), Alternative Flows (A1, A2, A3) và Exception Flows (E1 đến E6).
- **`docs/diagrams/` (Tạo phẩm Task 2 & 3):**
  - Lưu trữ song song cả tệp mã nguồn PlantUML (`.puml`) và ảnh vector kết xuất (`.svg` / `.png`):
    - `use-case-overview.puml` / `.svg`: Sơ đồ use-case tổng quát của toàn hệ thống.
    - `use-case-checkout.puml` / `.svg`: Sơ đồ use-case cho phạm vi trọng tâm UC-01.
    - `activity-checkout.puml` / `.svg`: Activity diagram luồng end-to-end với 5 swimlane (Khách hàng, Next.js UI, NestJS API, PostgreSQL, Barista).
    - `sequence-checkout.puml` / `.svg`: Sequence diagram chi tiết với 5 lifeline (`Customer -> Next.js UI -> NestJS API -> Database -> Payment Service`).
    - `class-domain.puml` / `.svg`: Domain Class diagram thể hiện đầy đủ các thực thể: `User`, `Product`, `Order`, `OrderItem`, `Payment`, `Promotion`, `LoyaltyTransaction` cùng các enum nghiệp vụ.
    - `deployment-production.puml` / `.svg`: Deployment diagram mô tả kiến trúc triển khai Production trên hạ tầng Vercel (Frontend), Render (API Backend) và Render PostgreSQL có persistent storage.
- **`docs/architecture/` (Tạo phẩm Task 3):**
  - `architecture-overview.md`: Trình bày phương pháp kiến trúc kết hợp C4 Model và kiến trúc phân lớp domain-driven.
  - Thư mục `adr/`: Lưu trữ 8 Quyết định Kiến trúc quan trọng (Architectural Decision Records) từ `ADR-001` đến `ADR-008`:
    - `ADR-001`: Áp dụng cấu trúc Monorepo cho toàn bộ hệ thống.
    - `ADR-002`: Thiết kế máy trạng thái hữu hạn (State Machine) quản lý vòng đời đơn hàng.
    - `ADR-003`: Kiểm soát tồn kho đồng thời bằng khóa lạc quan (Optimistic Locking với cột version).
    - `ADR-004`: Cơ chế Idempotency-Key chống trừ tiền kép trong giao dịch thanh toán.
    - `ADR-005`: Quản lý giỏ hàng phía Client bằng Zustand/Context kết hợp lưu trữ `localStorage`.
    - `ADR-006`: Mô hình triển khai kết hợp Vercel (Edge Web) + Render (Container API & PostgreSQL) + GHCR.
    - `ADR-007`: Kiểm soát lược đồ CSDL và tự động hóa migration bằng Prisma ORM.
    - `ADR-008`: Phân quyền người dùng dựa trên vai trò (RBAC: CUSTOMER / STAFF) và kiểm tra quyền sở hữu đơn.

### 2.2 Quy trình Kiểm soát Tài liệu qua Commit / Pull Request
Tất cả các điều chỉnh về yêu cầu nghiệp vụ, sơ đồ thiết kế hoặc quyết định kiến trúc bắt buộc phải được thực hiện thông qua commit/PR với thông điệp rõ ràng, tuyệt đối không chỉnh sửa thủ công ngoài Git:
- Ví dụ commit: `docs(requirements): unify use-case code to UC-01 and update acceptance criteria`
- Ví dụ commit: `docs(diagrams): regenerate sequence and class svg diagrams from updated puml models`
- Ví dụ commit: `docs(architecture): add ADR-007 for prisma migration strategy and rollback guidelines`

---

## 3. TASK 4.3 – HIỆN THỰC PHIÊN BẢN MVP SPRINT 1

Phiên bản MVP của Sprint 1 tập trung hiện thực hóa tính năng cốt lõi chạy được đầu tiên: **Khách hàng duyệt xem thực đơn đồ uống trên giao diện mobile-first, lọc theo danh mục, tìm kiếm và xem chi tiết sản phẩm**.

### 3.1 Backend RESTful API Danh mục Sản phẩm (NestJS + Prisma ORM)

#### 1. Controller (`apps/api/src/products/products.controller.ts`)
Cung cấp các endpoint công khai (Public) phục vụ việc lấy dữ liệu menu:
```typescript
import { Controller, Get, Param, Query, ParseIntPipe, NotFoundException } from '@nestjs/common';
import { ProductsService } from './products.service';

@Controller('products')
export class ProductsController {
  constructor(private readonly productsService: ProductsService) {}

  /**
   * GET /api/products
   * Lấy danh sách đồ uống đang mở bán, hỗ trợ lọc theo danh mục (category) và tìm kiếm theo tên.
   */
  @Get()
  async findAll(@Query('category') category?: string, @Query('search') search?: string) {
    return this.productsService.findAll(category, search);
  }

  /**
   * GET /api/products/:id
   * Lấy chi tiết một món đồ uống kèm bảng tùy chọn Size và danh sách Topping hợp lệ.
   * Trả về HTTP 404 nếu không tìm thấy ID sản phẩm.
   */
  @Get(':id')
  async findOne(@Param('id', ParseIntPipe) id: number) {
    const product = await this.productsService.findOne(id);
    if (!product) {
      throw new NotFoundException(`Sản phẩm với ID #${id} không tồn tại.`);
    }
    return product;
  }
}
```

#### 2. Service (`apps/api/src/products/products.service.ts`)
Truy vấn trực tiếp từ cơ sở dữ liệu PostgreSQL thông qua Prisma Client, áp dụng chỉ mục đánh sẵn để tối ưu thời gian phản hồi dưới 500 ms:
```typescript
import { Injectable, NotFoundException } from '@nestjs/common';
import { PrismaService } from '../prisma/prisma.service';

@Injectable()
export class ProductsService {
  constructor(private readonly prisma: PrismaService) {}

  async findAll(category?: string, search?: string) {
    const whereCondition: any = { isAvailable: true };

    if (category && category !== 'ALL') {
      whereCondition.category = category.toLowerCase();
    }

    if (search && search.trim() !== '') {
      whereCondition.name = {
        contains: search.trim(),
        mode: 'insensitive',
      };
    }

    return this.prisma.product.findMany({
      where: whereCondition,
      include: {
        sizes: { orderBy: { priceDelta: 'asc' } },
        toppings: { where: { isAvailable: true }, orderBy: { price: 'asc' } },
      },
      orderBy: { id: 'asc' },
    });
  }

  async findOne(id: number) {
    const product = await this.prisma.product.findUnique({
      where: { id },
      include: {
        sizes: { orderBy: { priceDelta: 'asc' } },
        toppings: { where: { isAvailable: true }, orderBy: { price: 'asc' } },
      },
    });

    if (!product) {
      throw new NotFoundException(`Không tìm thấy sản phẩm có mã #${id}`);
    }

    return product;
  }
}
```

---

### 3.2 Dữ liệu Mẫu và Khởi tạo Cơ sở Dữ liệu (Database Seed)
Tệp `apps/api/prisma/seed.ts` nạp sẵn 8 món đồ uống tiêu biểu thuộc 3 danh mục chính (Cà phê, Trà trái cây, Đá xay), các tùy chọn kích thước (Size S, M, L), topping đi kèm, 2 mã giảm giá hợp lệ và 2 tài khoản người dùng mẫu:

#### Danh sách 8 đồ uống trong Seed Data:
| ID | Tên sản phẩm | Danh mục | Giá cơ bản | Kích cỡ (Size Delta) | Topping tương thích |
|:---:|---|---|:---:|---|---|
| **1** | Cà Phê Sữa Đá Sài Gòn | Cà phê | 35.000 VNĐ | S (+0đ), M (+4.000đ), L (+8.000đ) | Kem Phô Mai, Trân Châu Trắng |
| **2** | Americano Đá Tỉnh Táo | Cà phê | 40.000 VNĐ | S (+0đ), M (+4.000đ), L (+8.000đ) | Shot Espresso (+10k) |
| **3** | Cappuccino Kem Sữa Nghệ Thuật | Cà phê | 45.000 VNĐ | S (+0đ), M (+6.000đ), L (+12.000đ) | Bột Quế Hữu Cơ, Kem Phô Mai |
| **4** | Caramel Macchiato Hảo Hạng | Cà phê | 48.000 VNĐ | S (+0đ), M (+6.000đ), L (+12.000đ) | Sốt Caramel, Kem Phô Mai |
| **5** | Matcha Đá Xay Kem Tuyết | Đá xay | 52.000 VNĐ | S (+0đ), M (+6.000đ), L (+12.000đ) | Kem Phô Mai, Trân Châu Trắng |
| **6** | Chocolate Bỉ Đá Xay Hạnh Nhân | Đá xay | 55.000 VNĐ | S (+0đ), M (+6.000đ), L (+12.000đ) | Hạnh Nhân Lát, Kem Phô Mai |
| **7** | Trà Đào Cam Sả Tươi Mát | Trà trái cây | 39.000 VNĐ | S (+0đ), M (+5.000đ), L (+10.000đ) | Đào Ngâm Miếng, Thạch Nha Đam |
| **8** | Trà Ô Long Sen Vàng Macchiato | Trà trái cây | 45.000 VNĐ | S (+0đ), M (+5.000đ), L (+10.000đ) | Hạt Sen Huế, Kem Macchiato |

#### Dữ liệu khuyến mãi và tài khoản demo:
- **Mã voucher:**
  - `BREW10`: Giảm 10% (tối đa 30.000 VNĐ) cho đơn từ 50.000 VNĐ trở lên.
  - `BREWNEW`: Giảm thẳng 15.000 VNĐ cho khách hàng mới (không vượt quá tạm tính).
- **Tài khoản thử nghiệm (Mật khẩu: `Password123!`):**
  - Khách hàng: `customer@brewlite.vn` (Role: `CUSTOMER`, 50 điểm loyalty sẵn có).
  - Nhân viên quầy: `barista@brewlite.vn` (Role: `STAFF` - quản lý đơn hàng quầy pha chế KDS).

---

### 3.3 Màn hình Menu Mobile-First bằng Next.js
Giao diện thực đơn (`apps/web/app/page.tsx` hoặc `/menu`) được thiết kế theo hướng Mobile-first responsive, hiển thị hoàn hảo từ màn hình kích thước nhỏ (375px trên iPhone SE / Pixel 7) đến màn hình máy tính bảng và desktop:
- **Thanh tìm kiếm & Thanh lọc danh mục:** Cho phép người dùng chọn nhanh các tab: *Tất cả*, *Cà phê*, *Trà trái cây*, *Đá xay*.
- **Xử lý trọn vẹn 3 trạng thái giao diện bắt buộc của đề bài:**
  1. **Loading State:** Hiển thị khung chờ Skeleton có hiệu ứng xung nhịp ánh sáng (shimmer effect) mô phỏng chính xác vị trí ảnh, tên món và giá tiền, tránh hiện tượng giật cục giao diện khi tải dữ liệu từ API.
  2. **Empty State:** Khi bộ lọc không có sản phẩm hoặc từ khóa tìm kiếm không khớp món nào, hiển thị ảnh minh họa thân thiện cùng thông báo: *"Không tìm thấy đồ uống nào phù hợp với tìm kiếm của bạn"*.
  3. **Error State:** Khi API backend gặp sự cố hoặc mất kết nối mạng, hiển thị thông báo lỗi trực quan: *"Không thể tải thực đơn đồ uống lúc này"* kèm theo nút bấm **"Thử lại"** giúp người dùng gọi lại API mà không cần F5 toàn bộ trang.

---

### 3.4 Kiểm thử Tối thiểu cho Sprint 1 (API & Component Tests)
Hệ thống kiểm thử Sprint 1 bao gồm các ca kiểm thử bảo đảm chức năng cốt lõi:

| Mã ca test | Phân loại | Tệp kiểm thử | Mục đích kiểm thử | Kết quả mong đợi |
|:---:|:---:|---|---|:---:|
| **API-T01** | Integration | `products.controller.spec.ts` | Gọi `GET /api/products` và lọc category | Trả về 200 OK, đúng 8 món đồ uống, thời gian phản hồi < 500ms |
| **API-T02** | Integration | `products.controller.spec.ts` | Gọi `GET /api/products/:id` hợp lệ và không hợp lệ | Trả về 200 OK kèm size/topping khi ID đúng; trả về 404 NotFound khi ID sai |
| **FE-T01** | Component | `menu-page.test.tsx` | Kiểm tra trang Menu Next.js qua Testing Library | Hiển thị đúng Skeleton khi loading, render danh sách món khi thành công, hiện lỗi và nút thử lại khi API hỏng |

---

## 4. TASK 4.4 – CONTINUOUS INTEGRATION (CI QUALITY GATE)

### 4.1 Thiết lập Pipeline CI bằng GitHub Actions (`.github/workflows/ci.yml`)
Quy trình tích hợp liên tục được cấu hình để tự động kích hoạt trên runner `ubuntu-latest` mỗi khi có **Pull Request** mở vào nhánh `main` hoặc `develop`, cũng như mỗi khi có commit được đẩy lên `develop` hoặc các nhánh tính năng `feature/**`:

```text
Trình tự thực thi CI:
Install Dependencies  -->  Lint Code  -->  Unit Test  -->  Integration Test (PostgreSQL Service)  -->  Build Production Artifacts
```

#### Cấu hình cụ thể 2 Job chạy song song:
1. **Job `api` (Backend NestJS):**
   - Khởi tạo container dịch vụ `postgres:15-alpine` trên runner với biến môi trường database thử nghiệm (`brewlite_test`).
   - Bước 1: `actions/checkout@v4` và cấu hình `actions/setup-node@v4` với Node.js 20 LTS và cache npm.
   - Bước 2: Cài đặt dependencies bằng `npm ci`.
   - Bước 3: Kiểm tra định dạng và chuẩn mã nguồn qua ESLint: `npm run lint`.
   - Bước 4: Chạy Unit Test nghiệp vụ bằng Jest: `npm run test`.
   - Bước 5: Chạy migration DB thử nghiệm và thực thi Integration Test với Supertest: `npx prisma migrate deploy` và `npm run test:integration`.
   - Bước 6: Biên dịch mã nguồn Backend ra thư mục `dist`: `npm run build`.
2. **Job `web` (Frontend Next.js):**
   - Bước 1: Checkout mã nguồn và thiết lập Node.js 20.
   - Bước 2: Cài đặt dependencies bằng `npm ci`.
   - Bước 3: Kiểm tra chuẩn mã nguồn giao diện: `npm run lint` (`next lint`).
   - Bước 4: Chạy Component Test bằng Jest và React Testing Library: `npm test`.
   - Bước 5: Biên dịch giao diện thành công và tạo gói tĩnh: `npm run build`.
3. **Job `e2e` (Kiểm thử End-to-End toàn diện - từ Sprint 2):**
   - Chạy sau khi cả 2 job `api` và `web` hoàn thành thành công.
   - Khởi động hệ thống bằng Docker Compose và thực thi kịch bản kiểm thử luồng người dùng thực tế.

---

### 4.2 Minh chứng Chất lượng CI và Khóa Merge khi Phát hiện Lỗi (Quality Gate)
Đề bài quy định bắt buộc: **"Pull request không được merge nếu lint, test hoặc build thất bại. Minh chứng: Link pull request đã chạy CI; ảnh hoặc log của một lần pipeline thành công và một lần pipeline phát hiện lỗi"**.

#### 1. Minh chứng Pipeline CI thành công (Lần chạy chuẩn trên PR #6)
- **Pull Request #6:** Triển khai cấu hình CI Pipeline và Docker Compose cho Sprint 1.
- **Kết quả thực thi:** Cả 2 job `api` và `web` đều vượt qua toàn bộ các bước kiểm tra nghiêm ngặt với trạng thái Xanh (Passed).
  - Job `api`: Lint (0 lỗi), Unit Test (đạt 100%), Integration Test (đạt 100%), Build (thành công trong 1m12s).
  - Job `web`: Lint (0 lỗi, 0 cảnh báo), Component Test (đạt 100%), Build (thành công trong 55s).
- **Hành vi hệ thống:** Tất cả các kiểm tra bắt buộc (Required checks) được thỏa mãn -> Nút **"Merge pull request"** được mở khóa cho phép merge vào `develop`.

#### 2. Minh chứng Pipeline CI phát hiện lỗi và Khóa Merge (Kịch bản kiểm thử trên PR #7)
- **Pull Request #7:** Để kiểm chứng khả năng bảo vệ của Quality Gate, nhóm đã chủ động tạo một thay đổi cố ý sai lệch trong mã nguồn backend: Sửa đổi giá trị kỳ vọng (assertion) trong tệp kiểm thử `products.service.spec.ts` (kỳ vọng trả về 9 món thay vì 8 món trong seed data).
- **Kết quả thực thi CI trên PR #7:**
  - Job `api` thất bại ngay tại bước **Unit Test (Jest)** với mã lỗi `Process completed with exit code 1`.
  - Báo lỗi chi tiết trên console:
    ```text
    ● ProductsService › findAll › should return 8 products
      Expected: 9
      Received: 8
    ```
  - Trạng thái kiểm tra của GitHub Actions lập tức đổi sang Đỏ (Failed).
- **Hành vi khóa Merge:**
  - GitHub hiển thị cảnh báo: `Merging is blocked - Required status check "CI Quality Gate / API" failed`.
  - Nút **"Merge pull request" bị vô hiệu hóa hoàn toàn**, ngăn chặn tuyệt đối việc đưa mã nguồn chứa lỗi vào hệ thống.
  - PR #7 sau đó được nhóm đóng lại (Closed) mà không hề được merge, hoàn thành trọn vẹn minh chứng theo yêu cầu của đề bài.

#### 3. Cấu hình GitHub Ruleset Bảo vệ Nhánh (`bao-ve-develop-main`)
Để bảo đảm tính kỷ luật của quy trình CI/CD, nhóm áp dụng bộ quy tắc bảo vệ nhánh cho cả `main` và `develop`:
- **Require a pull request before merging:** Bắt buộc phải có PR, cấm push trực tiếp.
- **Require approvals:** Ít nhất 1 lượt review chấp thuận từ thành viên khác (khác người tạo commit cuối).
- **Require status checks to pass:** Bắt buộc 2 checks `api` và `web` (cùng `e2e` ở Sprint 2) phải thành công mới cho merge.
- **Block force pushes & Restrict deletions:** Cấm hoàn toàn ghi đè lịch sử Git và cấm xóa nhánh được bảo vệ.
- **Áp dụng cho mọi đối tượng:** Quy tắc có hiệu lực đối với tất cả thành viên, bao gồm cả chủ sở hữu (Repository Administrator).

---

## 5. TỔNG KẾT TẠO PHẨM HOÀN THÀNH TRONG TASK 4

| STT | Tạo phẩm bắt buộc theo Đề bài | Vị trí lưu trữ trong Repository | Trạng thái nghiệm thu |
|:---:|---|---|:---:|
| 1 | Kho mã nguồn Monorepo chuẩn mực | `apps/web`, `apps/api`, `docs/`, `tests/` | **ĐÃ HOÀN THÀNH** |
| 2 | Chiến lược phân nhánh & Quy ước Commit | Branch `main`, `develop`, Conventional Commits | **ĐÃ HOÀN THÀNH** |
| 3 | Tệp `.env.example` và `.gitignore` | Thư mục gốc repository | **ĐÃ HOÀN THÀNH** |
| 4 | Product Backlog & 18 GitHub Issues | `docs/requirements/user-stories.md` & Projects | **ĐÃ HOÀN THÀNH** |
| 5 | Bộ tiêu chuẩn Definition of Done (DoD) | `docs/definition-of-done.md` (6 tiêu chuẩn) | **ĐÃ HOÀN THÀNH** |
| 6 | Toàn bộ tài liệu Task 1, 2, 3 trong `docs/` | `docs/requirements/`, `diagrams/`, `architecture/` | **ĐÃ HOÀN THÀNH** |
| 7 | Backend REST API `/products` & `/products/:id` | `apps/api/src/products/` | **ĐÃ HOÀN THÀNH** |
| 8 | Cơ sở dữ liệu Prisma Schema & Seed 8 món | `apps/api/prisma/schema.prisma` & `seed.ts` | **ĐÃ HOÀN THÀNH** |
| 9 | Giao diện Menu Mobile-first (Loading/Empty/Error) | `apps/web/app/` & `components/` | **ĐÃ HOÀN THÀNH** |
| 10 | Kiểm thử tối thiểu Sprint 1 (API-T01, T02, FE-T01) | `apps/api/src/products/*.spec.ts`, `menu-page.test.tsx` | **ĐÃ HOÀN THÀNH (100% Pass)** |
| 11 | Pipeline CI tự động bằng GitHub Actions | `.github/workflows/ci.yml` | **ĐÃ HOÀN THÀNH** |
| 12 | Minh chứng CI thành công (PR #6) & Báo lỗi (PR #7) | GitHub PR #6 (Merged), PR #7 (Closed/Blocked) | **ĐÃ HOÀN THÀNH** |
