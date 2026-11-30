# TÀI LIỆU KỸ THUẬT VÀ TRIỂN KHAI CHI TIẾT: TASK 5
## ĐỀ TÀI: BREWLITE – ỨNG DỤNG ĐẶT CÀ PHÊ KHÔNG DÙNG TIỀN MẶT
### GIAI ĐOẠN: SPRINT 2 – HOÀN THIỆN MVP END-TO-END, 4 BÀI TOÁN BACKEND TRỌNG TÂM, CI/CD PIPELINE VÀ BÀN GIAO PRODUCTION

---

## MỤC TIÊU SPRINT 2 (SPRINT GOAL)
> **Sprint Goal:** Hoàn thành trọn vẹn luồng nghiệp vụ end-to-end từ chọn món đến thanh toán không tiền mặt và theo dõi đơn, giải quyết triệt để 4 bài toán backend chuyên sâu, tự động hóa đóng gói container, kiểm thử hồi quy và triển khai phiên bản production sẵn sàng bàn giao.

---

## 1. TASK 5.1 – HOÀN THIỆN MVP VỚI ĐẦY ĐỦ CÁC TÍNH NĂNG NGHIỆP VỤ

Sprint 2 hoàn thành toàn bộ hành trình trải nghiệm người dùng theo đúng luồng nghiệp vụ cốt lõi quy định trong Mục 1.1 của Đề bài:
```text
Xem menu  -->  Chọn tùy chọn  -->  Giỏ hàng  -->  Đặt đơn  -->  Thanh toán  -->  Theo dõi đơn
```

---

### 1.1 Chi tiết Sản phẩm, Tùy biến Kích thước (Size) và Topping (Tính giá động)
- **Tập tin giao diện:** `apps/web/app/product/[id]/page.tsx`
- **Mô-đun tính giá:** `apps/web/app/product/[id]/priceUtils.ts` (kết hợp `order-pricing.ts` tại backend)
- **Cơ chế hoạt động:**
  - Khách hàng có thể chuyển đổi kích cỡ linh hoạt: Size S (mặc định +0đ), Size M (+4.000đ đến +6.000đ tùy món), Size L (+8.000đ đến +12.000đ theo cấu hình món trong CSDL).
  - Chọn đồng thời nhiều loại topping: Kem Phô Mai (+10.000đ), Trân Châu Trắng (+5.000đ), Bột Quế (+5.000đ)...
  - Đơn giá từng ly đồ uống được cập nhật tức thời theo công thức:
    ```text
    Đơn giá 1 ly = Giá cơ bản + Phụ thu Size + Tổng giá các Topping đã chọn
    ```
  - Tính năng tính giá này được kiểm thử chặt chẽ bằng bộ test `priceUtils.test.mjs` (FE) và `order-pricing.spec.ts` (API).

---

### 1.2 Quản lý Giỏ hàng Phía Client (Cart State & LocalStorage)
- **Tập tin nguồn:** `apps/web/context/CartContext.tsx` (hoặc `cartStore.ts` với Zustand)
- **Tính năng nổi bật:**
  - Trạng thái giỏ hàng được quản lý tập trung và đồng bộ tự động vào `localStorage` của trình duyệt. Khi khách hàng tải lại trang (F5) hoặc mở lại trình duyệt, giỏ hàng vẫn được bảo lưu nguyên vẹn (đáp ứng `ADR-005` và `FR-03`).
  - Tự động gộp dòng sản phẩm nếu trùng ID món, cùng mã size và cùng danh sách topping đã chọn.
  - Hỗ trợ thao tác tăng/giảm số lượng (+/-) và nút xóa dòng sản phẩm.
  - Hiển thị huy hiệu (Badge) số lượng ly trực quan trên thanh điều hướng đầu trang (Navbar).
  - Tạm tính đơn hàng được tính toán chính xác bằng tổng đơn giá nhân số lượng từng món.

---

### 1.3 Hệ thống Đăng ký, Đăng nhập và Bảo mật JWT
- **Đăng ký tài khoản (`POST /api/auth/register`):**
  - Kiểm tra tính hợp lệ của email, mật khẩu bắt buộc từ 6 ký tự trở lên.
  - Băm mật khẩu một chiều an toàn bằng thuật toán `bcrypt` với Salt Rounds = 10 (thỏa mãn `NFR-02`).
  - Mặc định cấp vai trò người dùng là `CUSTOMER`.
- **Đăng nhập (`POST /api/auth/login`):**
  - So khớp mật khẩu đã băm bằng `bcrypt.compare()`.
  - Phát hành chuỗi mã hóa JSON Web Token (`JWT`) có thời hạn, ký bằng khóa bí mật `JWT_SECRET` được cấu hình từ biến môi trường (thiếu secret thì API từ chối khởi động).
- **Popup đăng nhập thông minh (Luồng thay thế A1):**
  - Nếu khách hàng bấm *Tiến hành Thanh toán* khi chưa đăng nhập, hệ thống hiển thị popup đăng nhập ngay tại chỗ, giữ nguyên giỏ hàng và mã voucher đã nhập, sau khi đăng nhập thành công sẽ tự động chuyển hướng đến `/checkout`.
- **Bảo vệ Endpoint bằng Guard (`JwtAuthGuard` & `RolesGuard`):**
  - Kiểm tra Bearer Token trong header `Authorization: Bearer <token>`.
  - Từ chối truy cập với mã lỗi chuẩn `401 Unauthorized` nếu token thiếu hoặc hết hạn.
  - Từ chối với mã lỗi `403 Forbidden` nếu vai trò không đáp ứng yêu cầu (ví dụ khách thường truy cập màn hình quầy).

---

### 1.4 Tạo Đơn hàng Ban đầu (`POST /api/orders`)
- **Tập tin Controller:** `apps/api/src/orders/orders.controller.ts`
- **Cơ chế an toàn:**
  - Nhận payload giỏ hàng và validate chặt chẽ qua DTO `CreateOrderDto` bằng `ValidationPipe({ whitelist: true, forbidNonWhitelisted: true })`.
  - **Tính toán lại giá độc lập từ cơ sở dữ liệu:** Backend tự động đối chiếu giá gốc của sản phẩm, giá chênh lệch của Size và giá của từng Topping từ PostgreSQL. Hệ thống tuyệt đối không tin tưởng giá gửi lên từ máy khách để chống hành vi gian lận sửa đổi giá.
  - Khởi tạo đơn hàng với mã định danh duy nhất hiển thị cho khách dạng `#ORD-XXXXXX` (ví dụ `#ORD-173701`) và trạng thái ban đầu là `PENDING`.
  - Nếu số lượng đặt vượt quá tồn kho hiện tại trong kho, API lập tức phản hồi mã lỗi `409 Conflict`.

---

### 1.5 Thanh toán Không Tiền mặt Đa Kênh (`POST /api/payments`)
Hệ thống hỗ trợ song song 2 giải pháp thanh toán điện tử:
1. **Cổng thanh toán mô phỏng (Mock Payment Gateway):**
   - Mô phỏng quá trình thanh toán qua Ví điện tử MoMo, Cổng VNPay hoặc Thẻ Ngân hàng / Quốc tế.
   - Hỗ trợ cờ `simulateFailure` phục vụ cho việc kiểm thử các kịch bản ngoại lệ trong CI/CD (khi thanh toán thất bại, đơn chuyển thành `PAYMENT_FAILED`, giỏ hàng được giữ nguyên cho khách thử lại hoặc hủy đơn).
2. **Cổng thanh toán thực tế VNPay Sandbox:**
   - Sử dụng thuật toán ký số bảo mật `HMAC-SHA512` kết hợp chuỗi băm an toàn `vnp_SecureHash`.
   - Sinh liên kết URL thanh toán chuẩn của VNPay chuyển hướng người dùng tới trang quét mã QR hoặc nhập thẻ thử nghiệm ngân hàng NCB.
   - Endpoint IPN / Webhook xác thực chữ ký máy chủ, đối soát số tiền và cập nhật trạng thái đơn hàng tự động.

---

### 1.6 Xác nhận Đơn và Theo dõi Trạng thái Pha chế theo Thời gian Thực
- **Màn hình xác nhận đơn:** Sau khi giao dịch thành công, hệ thống xóa rỗng giỏ hàng và chuyển hướng khách hàng tới trang chi tiết đơn hàng `/orders/:id` hiển thị mã đơn `#ORD-XXXXXX` cùng thanh tiến trình trực quan 4 bước: *Đã nhận đơn -> Đã thanh toán -> Đang chuẩn bị món -> Sẵn sàng lấy nước*.
- **Cơ chế tự động cập nhật trạng thái:** Trang web tự động gửi request kiểm tra định kỳ (polling mỗi 5 giây) để cập nhật trạng thái mới nhất mà khách hàng không cần phải tải lại trang.
- **Bảo mật quyền riêng tư:** Nếu người dùng khác cố tình truy cập vào đơn hàng không thuộc sở hữu của mình, API lập tức trả về mã lỗi `404 Not Found`.
- **Lịch sử đơn cá nhân (`GET /api/orders/me`):** Khách hàng có thể tra cứu toàn bộ các đơn hàng đã đặt trong quá khứ kèm chi tiết từng cốc, topping, tổng tiền thực trả và trạng thái hiện tại.

---

### 1.7 Màn hình Quầy Pha chế KDS dành cho Barista (`/staff`)
- **Tập tin giao diện:** `apps/web/app/staff/page.tsx`
- **Quyền hạn truy cập:** Chỉ tài khoản có vai trò `STAFF` mới được phép truy cập (người chưa đăng nhập bị trả về 401, khách hàng `CUSTOMER` bị trả về 403).
- **Tính năng nghiệp vụ:**
  - Màn hình KDS hiển thị các thẻ đơn hàng đã thanh toán thành công theo thứ tự thời gian từ cũ đến mới.
  - Nhân viên chỉ cần một thao tác chạm nút để chuyển trạng thái theo đúng quy trình pha chế:
    - Bấm *"Nhận Đơn & Bắt Đầu Pha Chế"* -> Chuyển đơn sang `PREPARING`.
    - Bấm *"Pha Xong & Báo Khách Lấy Nước"* -> Chuyển đơn sang `READY`.
    - Bấm *"Giao Nước Cho Khách"* -> Chuyển đơn sang `COMPLETED`.
  - Hệ thống kiểm soát ma trận trạng thái chặt chẽ, nghiêm cấm tuyệt đối hành vi bấm nhảy cóc bước pha chế.

---

### 1.8 Xử lý Lỗi và Xác thực Dữ liệu Toàn diện (Validation & Error Handling)
- **Phía Frontend:** Validate biểu mẫu (Form Validation) trước khi gửi; tự động vô hiệu hóa nút bấm (Disable Button) trong khi request đang gửi đi để chống bấm đúp; hiển thị thông báo lỗi thân thiện nhận từ server.
- **Phía Backend:** 
  - Áp dụng `class-validator` cho toàn bộ các DTO.
  - Cấu hình `ValidationPipe` toàn cục từ chối mọi thuộc tính lạ không khai báo trong DTO (`forbidNonWhitelisted: true`).
  - Bộ mã lỗi HTTP chuẩn hóa xuyên suốt hệ thống:
    - `400 Bad Request`: Dữ liệu đầu vào sai định dạng hoặc yêu cầu chuyển trạng thái không hợp lệ.
    - `401 Unauthorized`: Chưa đăng nhập hoặc token JWT hết hạn/không hợp lệ.
    - `403 Forbidden`: Người dùng không có quyền truy cập vào tài nguyên (ví dụ khách thường vào trang `/staff`).
    - `404 Not Found`: Đồ uống hoặc đơn hàng không tồn tại, hoặc không phải đơn của mình.
    - `409 Conflict`: Sản phẩm hết tồn kho, xung đột cập nhật đồng thời, hoặc vi phạm tính idempotent.

---

## 2. HIỆN THỰC 4 BÀI TOÁN NGHIỆP VỤ BACKEND CHUYÊN SÂU

---

### 2.1 Bài toán 1: Máy Trạng thái Vòng đời Đơn hàng (Order State Machine)
- **Tập tin nguồn:** `apps/api/src/orders/order-state-machine.ts`
- **Vấn đề giải quyết:** Ngăn chặn tuyệt đối tình trạng đổi sai luồng hoặc nhảy cóc trạng thái đơn hàng (ví dụ: đơn chưa trả tiền lại nhảy sang hoàn tất, hoặc đơn đã hủy lại được pha chế).

#### Sơ đồ Chuyển dịch Trạng thái Hợp lệ:
```text
           +-------------------> [CANCELLED] <-------------------+
           |                          ^                          |
           |                          | (Hủy trước khi pha chế)  |
           | (Khách hủy)              |                          | (STAFF hủy)
           |                          |                          |
[PENDING] -+-> [PAID] --------------> [PREPARING] -----------> [READY] ---> [COMPLETED]
   |             ^
   |             | (Thử lại thành công)
   +-> [PAYMENT_FAILED]
```

#### Mã nguồn hiện thực:
```typescript
import { ConflictException } from '@nestjs/common';
import { OrderStatus } from '@prisma/client';

export const VALID_TRANSITIONS: Readonly<
  Partial<Record<OrderStatus, OrderStatus[]>>
> = {
  PENDING: ['PAID', 'PAYMENT_FAILED', 'CANCELLED'],
  PAID: ['PREPARING', 'CANCELLED'],
  PREPARING: ['READY'],
  READY: ['COMPLETED'],
};

export function assertTransition(from: OrderStatus, to: OrderStatus): void {
  const allowed = VALID_TRANSITIONS[from] ?? [];
  if (!allowed.includes(to)) {
    throw new ConflictException(
      `Không thể chuyển trạng thái đơn từ ${from} sang ${to}. Trạng thái hợp lệ tiếp theo: [${allowed.join(', ') || 'không có'}].`
    );
  }
}
```
- **Xử lý đặc biệt khi Hủy đơn đã thanh toán (`PAID -> CANCELLED`):** Nếu nhân viên quầy bắt buộc phải hủy một đơn đã thanh toán do hết nguyên liệu, trong cùng một database transaction hệ thống sẽ tự động hoàn lại tồn kho cho sản phẩm và ghi một bản ghi `LoyaltyTransaction` âm để thu hồi số điểm thưởng đã cộng cho khách.

---

### 2.2 Bài toán 2: Thanh toán Idempotent Chống Trừ Tiền Kép (`Idempotency-Key`)
- **Tập tin nguồn:** `apps/api/src/payments/payments.service.ts`
- **Vấn đề giải quyết:** Tránh trường hợp trừ tiền hai lần khi mạng chập chờn khiến khách hàng bấm thanh toán nhiều lần hoặc trình duyệt tự động gửi lại request.

#### Quy trình xử lý Idempotency 3 bước:
1. **Bắt buộc Header:** Yêu cầu client phải đính kèm header `Idempotency-Key` (chuỗi UUID). Nếu thiếu, API lập tức phản hồi `400 Bad Request`.
2. **Kiểm tra Replay:** Truy vấn bảng `Payment` theo `idempotencyKey`:
   - Nếu đã tồn tại và thuộc về cùng đơn hàng đó: Trả về ngay kết quả giao dịch cũ kèm cờ `idempotentReplay: true`, tuyệt đối không gọi cổng thanh toán và không trừ tiền lần thứ hai.
   - Nếu key đã được sử dụng cho một đơn hàng khác: Ném lỗi `409 Conflict`.
3. **Transaction Cập nhật Trạng thái Có Điều kiện (Claim Order):**
   - Sử dụng lệnh `UPDATE` có điều kiện trên bảng `Order`:
   ```typescript
   const result = await tx.order.updateMany({
     where: { id: order.id, status: { in: ['PENDING', 'PAYMENT_FAILED'] } },
     data: { status: 'PAID' },
   });
   if (result.count !== 1) {
     throw new ConflictException('Đơn hàng đã được thanh toán hoặc trạng thái đã thay đổi.');
   }
   ```
   - Câu lệnh này khóa dòng đơn hàng tại tầng CSDL PostgreSQL. Nếu có 2 request thanh toán đồng thời gửi lên cho cùng 1 đơn với 2 key khác nhau, chỉ có đúng 1 request cập nhật thành công (count = 1), request còn lại nhận `count = 0` và bị từ chối với mã lỗi `409 Conflict`.

---

### 2.3 Bài toán 3: Kiểm soát Tồn kho Đồng thời bằng Khóa Lạc quan (Optimistic Locking)
- **Tập tin nguồn:** `apps/api/src/products/products.service.ts`
- **Vấn đề giải quyết:** Ngăn chặn hiện tượng bán vượt tồn kho (Overselling / Race Condition) khi có nhiều khách hàng cùng tranh mua một món đồ uống sắp hết vào giờ cao điểm mà không cần phải khóa bảng dữ liệu menu.

#### Cơ chế hiện thực với cột `version`:
```typescript
async deductStockWithOptimisticLock(tx: Prisma.TransactionClient, productId: number, qty: number, maxRetries = 5) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    const product = await tx.product.findUnique({ where: { id: productId } });
    if (!product || product.stock < qty) {
      throw new ConflictException(`Sản phẩm #${productId} không đủ số lượng tồn kho.`);
    }

    const result = await tx.product.updateMany({
      where: {
        id: productId,
        version: product.version, // Điều kiện so khớp version
        stock: { gte: qty },
      },
      data: {
        stock: { decrement: qty },
        version: { increment: 1 }, // Tăng version đánh dấu thay đổi
      },
    });

    if (result.count === 1) {
      return; // Cập nhật thành công
    }

    // Nếu xung đột (count === 0), vòng lặp tự động đọc lại version mới và thử lại (tối đa 5 lần)
  }

  throw new ConflictException(`Xung đột ghi đồng thời khi trừ kho sản phẩm #${productId}. Vui lòng thử lại.`);
}
```

---

### 2.4 Bài toán 4: Quản lý Khuyến mãi Voucher và Tích lũy Điểm Thưởng Loyalty
- **Tập tin nguồn:** `apps/api/src/promotions/promotions.service.ts`
- **Quy tắc Voucher:**
  - Backend là nguồn sự thật duy nhất xác thực mã và tính toán số tiền giảm giá thông qua endpoint `GET /api/promotions/:code?subtotal=...`.
  - Cả API tạo đơn (`POST /api/orders`) và màn hình Giỏ hàng đều dùng chung logic này.
  - Mã `BREW10`: Giảm 10%, trần giảm tối đa 30.000 VNĐ, áp dụng cho đơn từ 50.000 VNĐ.
  - Mã `BREWNEW`: Giảm thẳng 15.000 VNĐ cho khách hàng mới (không được vượt quá tạm tính).
  - Từ chối với mã lỗi `400 Bad Request` nếu mã không tồn tại, đã hết hạn, bị tắt kích hoạt hoặc đơn hàng chưa đạt giá trị tối thiểu.
- **Tích lũy Điểm thưởng Loyalty:**
  - Khi đơn hàng hoàn tất thanh toán chuyển sang trạng thái `PAID`, hệ thống tự động cộng điểm thưởng cho khách hàng theo tỷ lệ:
    ```text
    Số điểm cộng = Số tiền thực trả / 10.000 VNĐ (làm tròn xuống)
    ```
  - Lưu trữ một bản ghi lịch sử vào bảng `loyalty_transactions` với loại `EARN` kèm mã đơn hàng liên kết.

---

## 3. TASK 5.2 – TÍCH HỢP VÀ KIỂM THỬ TOÀN DIỆN HỆ THỐNG

### 3.1 Bảng Danh mục Unit Test Nghiệp vụ (Jest)
Bảng tổng hợp chi tiết các ca kiểm thử đơn vị bao phủ toàn bộ các hàm nghiệp vụ cốt lõi:

| Mã test | Tệp kiểm thử | Số ca | Nội dung kiểm thử trọng tâm | Kết quả |
|:---:|---|:---:|---|:---:|
| **UT-T01** | `order-state-machine.spec.ts` | 4 | Chặn chuyển trạng thái sai ma trận; cho phép thử lại khi thanh toán lỗi; kiểm tra luồng hủy đơn | **PASS** |
| **UT-T02** | `order-pricing.spec.ts` | 4 | Tính đơn giá: Giá gốc + phụ thu size theo cấu hình món + tổng tiền topping | **PASS** |
| **UT-T03** | `order-pricing.spec.ts` | 4 | Tính giảm giá voucher: Giảm 10% trần 30k (BREW10), giảm 15k (BREWNEW) | **PASS** |
| **UT-T04** | `products.service.spec.ts` | 9 | Lọc menu theo category, tìm kiếm, bắt lỗi 404, trừ tồn kho bằng optimistic locking có cơ chế thử lại | **PASS** |
| **UT-T05** | `orders.service.spec.ts` | 6 | Tính giá độc lập tại backend, kiểm tra điều kiện áp voucher, trả về 409 khi vượt tồn kho | **PASS** |
| **UT-T06** | `payments.service.spec.ts` | 5 | Bắt lỗi thiếu Idempotency-Key, phát hiện replay trả kết quả cũ, chặn thanh toán đơn đã PAID, phát hiện key dùng cho đơn khác | **PASS** |
| **UT-T07** | `promotions.service.spec.ts` | 3 | Chuẩn hóa mã hoa/thường, bắt lỗi mã sai/hết hạn/chưa đủ giá trị tối thiểu | **PASS** |
| **FE-T01** | `menu-page.test.tsx` | 4 | Giao diện menu Next.js: Kiểm tra hiển thị Skeleton khi tải, danh sách khi thành công, lỗi kèm nút thử lại, bộ lọc category | **PASS** |
| **FE-T02** | `cart-store.test.ts` | 3 | Giỏ hàng: Tính đơn giá theo size/topping, tự động gộp món trùng, tính tổng tiền, lưu trữ localStorage | **PASS** |

---

### 3.2 Bảng Danh mục Integration Test và End-to-End Test (Supertest + PostgreSQL thật)

| Mã test | Kịch bản kiểm thử | Kết quả mong đợi | Trạng thái |
|:---:|---|---|:---:|
| **API-T00** | Gọi endpoint kiểm tra sức khỏe `GET /api/health` | HTTP 200 OK, database: connected, trả commit SHA của image | **PASS** |
| **API-T01** | Lấy danh mục menu `GET /api/products`, lọc category | HTTP 200 OK, trả đúng 8 đồ uống, thời gian phản hồi < 500ms | **PASS** |
| **API-T02** | Lấy chi tiết món `GET /api/products/:id` đúng và sai ID | HTTP 200 kèm size/topping khi ID đúng; HTTP 404 khi ID không tồn tại | **PASS** |
| **API-T03** | Đăng ký tài khoản mới, đăng nhập và lấy hồ sơ `GET /api/auth/me` | HTTP 200/201, cấp token JWT hợp lệ, mật khẩu được băm bcrypt | **PASS** |
| **API-T04** | Đăng ký email trùng, mật khẩu < 6 ký tự, gửi token giả | Bị từ chối với HTTP 400 Bad Request hoặc 401 Unauthorized | **PASS** |
| **API-T05** | Kiểm tra endpoint Health trên môi trường triển khai thực tế | Trả về mã commit SHA chính xác trùng khớp với image được build | **PASS** |
| **API-T06** | Kiểm tra mã voucher `GET /api/promotions/:code` với các điều kiện | Trả về số tiền giảm chính xác; trả 400 nếu mã sai hoặc chưa đủ minOrderTotal | **PASS** |
| **INT-T01** | Tạo đơn hàng `POST /api/orders` khi không có Bearer JWT | Bị từ chối với HTTP 401 Unauthorized | **PASS** |
| **INT-T02** | Tạo đơn PENDING: Backend tự tính lại giá topping và áp voucher | HTTP 201 Created kèm mã `#ORD-XXXXXX`, tổng tiền khớp tuyệt đối | **PASS** |
| **INT-T03** | Giỏ hàng rỗng, size không hợp lệ, topping lạ, thuộc tính không khai báo | Bị từ chối với HTTP 400 Bad Request | **PASS** |
| **INT-T04** | Đặt đồ uống với số lượng vượt quá tồn kho thực tế trong CSDL | Bị từ chối với HTTP 409 Conflict | **PASS** |
| **INT-T05** | Thanh toán thành công `POST /api/payments` với Idempotency-Key | HTTP 200 OK, đơn chuyển sang PAID, kho bị trừ, tài khoản được cộng điểm | **PASS** |
| **INT-T06** | Gửi lại request thanh toán với cùng Idempotency-Key cũ | Trả lại kết quả giao dịch cũ kèm cờ `idempotentReplay: true`, không trừ tiền lần 2 | **PASS** |
| **INT-T07** | Mô phỏng thanh toán lỗi 2 lần rồi thử lại lần 3 thành công | Đơn chuyển sang PAID ở lần thứ 3 với key mới, giỏ hàng không bị mất | **PASS** |
| **INT-T08** | Lỗi xảy ra giữa chừng trong database transaction thanh toán | Toàn bộ giao dịch bị Rollback, trạng thái đơn và tồn kho giữ nguyên | **PASS** |
| **INT-T09** | 5 khách hàng gửi yêu cầu thanh toán đồng thời tranh mua 2 cốc tồn | Đúng 2 đơn thành công chuyển sang PAID, 3 đơn còn lại bị từ chối 409 Conflict | **PASS** |
| **INT-T10** | Tài khoản STAFF xem toàn bộ đơn tại `/staff` và cập nhật pha chế | Chuyển trạng thái tuần tự PREPARING -> READY -> COMPLETED thành công | **PASS** |
| **INT-T11** | Khách hàng tra cứu lịch sử đơn cá nhân `GET /api/orders/me` | Chỉ hiển thị các đơn hàng do chính tài khoản đó đặt, sắp xếp mới nhất lên đầu | **PASS** |
| **INT-T12** | Khách hàng thường cố tình vào KDS hoặc cố tình đặt trạng thái PAID | Bị chặn với HTTP 403 Forbidden hoặc HTTP 400 Bad Request | **PASS** |
| **INT-T13** | Nhiều request khác Idempotency-Key gửi cùng lúc cho 1 đơn hàng | Đúng 1 request thành công, các request còn lại nhận 409 Conflict | **PASS** |
| **INT-T14** | Khách hàng A cố tình xem hoặc hủy đơn hàng của khách hàng B | Bị từ chối với HTTP 404 Not Found (Bảo mật thông tin đơn hàng) | **PASS** |
| **INT-T15** | Dùng Idempotency-Key đã thành công của đơn A đem thanh toán cho đơn B | Bị từ chối với HTTP 409 Conflict | **PASS** |
| **INT-T16** | Khách hủy đơn PENDING/PAYMENT_FAILED; Cố tình hủy đơn đã PAID | Hủy đơn chưa thanh toán thành công (200); Hủy đơn đã PAID bị từ chối (400) | **PASS** |
| **INT-T17** | Barista hủy đơn đã PAID do hết nguyên liệu tại quầy | Đơn chuyển sang CANCELLED, hoàn lại tồn kho và ghi điểm thưởng âm | **PASS** |
| **E2E-T01** | Luồng khách hàng hoàn chỉnh: Xem Menu -> Tùy biến Size/Topping -> Giỏ hàng (nhập voucher sai rồi đúng) -> Popup đăng nhập -> Thanh toán -> Nhận mã đơn | Hoàn tất đặt đơn thành công, tổng tiền đúng sau giảm giá, nhận mã tra cứu `#ORD-XXXXXX` | **PASS** |
| **E2E-T02** | Luồng Barista: Đăng nhập KDS -> Nhận đơn và đổi trạng thái pha chế | Đơn chuyển sang PREPARING; Màn hình theo dõi của khách tự cập nhật không cần F5 | **PASS** |

---

### 3.3 Bảng Tổng hợp Kết quả Chạy Kiểm thử Toàn bộ Hệ thống (Local & CI)
Kết quả thực thi toàn bộ các bộ kiểm thử tự động (khớp với Bảng 16 trong báo cáo chuẩn):

| Lệnh thực thi | Suite kiểm thử | Số ca kiểm thử | Kết quả đạt được |
|---|:---:|:---:|:---:|
| `apps/api: npm run lint` | ESLint | Toàn bộ codebase backend | **0 lỗi** |
| `apps/api: npm test` | 6 Test Suites (Jest) | 35 Unit tests | **35/35 ĐẠT** |
| `apps/api: npm run test:integration` | 2 Test Suites (Supertest + DB) | 24 Integration tests | **24/24 ĐẠT** |
| `apps/api: npm run build` | NestJS Compiler | Toàn bộ backend | **Thành công (dist/)** |
| `apps/web: npm run lint` | Next.js Lint | Toàn bộ codebase frontend | **0 lỗi, 0 cảnh báo** |
| `apps/web: npm test` | 2 Test Suites (Jest + RTL) | 7 Component tests | **7/7 ĐẠT** |
| `apps/web: npm run build` | Next.js Build | 9 Routes tĩnh và động | **Thành công (9 route)** |
| `docker compose up --build` | Docker Compose | 3 Containers (web, api, postgres) | **Healthy 100%** |
| `npm run test:e2e` | Playwright E2E Runner | 2 Kịch bản luồng chính | **2/2 ĐẠT** |
| **TỔNG CỘNG KIỂM THỬ TỰ ĐỘNG** | **10 Test Suites** | **68 Ca kiểm thử tự động** | **68/68 ĐẠT (100% PASS)** |

---

### 3.4 Giám sát Sức khỏe với Health Check Endpoint (`GET /api/health`)
- **Tập tin Controller:** `apps/api/src/health/health.controller.ts`
- **Cơ chế:** Thực hiện truy vấn `SELECT 1` xuống cơ sở dữ liệu PostgreSQL.
- **Dữ liệu phản hồi chuẩn:**
  ```json
  {
    "service": "BrewLite API",
    "version": "1.0.0",
    "commit": "35a047c",
    "timestamp": "2026-11-25T14:40:00.000Z",
    "status": "healthy",
    "database": "up"
  }
  ```
- Nếu mất kết nối cơ sở dữ liệu, endpoint trả về mã lỗi `503 Service Unavailable`, giúp pipeline CD phát hiện sự cố và hủy bỏ quá trình triển khai lỗi.

---

## 4. TASK 5.3 – CONTINUOUS DELIVERY / DEPLOYMENT (CD PIPELINE)

### 4.1 Quy trình Pipeline CD Tự động (`.github/workflows/cd.yml`)
Quy trình triển khai tự động được kích hoạt mỗi khi có commit được đẩy lên nhánh `main` hoặc khi gắn thẻ phiên bản phát hành `v*.*.*`:

```text
Trình tự 7 bước trong CD Pipeline:
Push/Tag -> Quality Gate -> Build Docker Image -> Push GHCR -> Deploy (Render & Vercel) -> Smoke Test -> Promote Stable / Rollback
```

#### Chi tiết 7 Job trong Pipeline CD (Thỏa mãn 7 yêu cầu của đề bài):
| STT | Tên Job | Nội dung thực thi chi tiết | Đáp ứng yêu cầu đề |
|:---:|---|---|:---:|
| **1** | `quality-gate` | Gọi lại toàn bộ quy trình CI: Lint mã nguồn, chạy 35 unit tests, 24 integration tests, 7 component tests, 2 E2E tests và build production. Bất kỳ bước nào fail đều dừng pipeline lập tức. | Yêu cầu 1 |
| **2** | `image` | Biên dịch `apps/api/Dockerfile` truyền biến `ARG GIT_SHA=${{ github.sha }}`, gắn thẻ kép: mã commit SHA rút gọn và thẻ phiên bản semver khi push tag; đẩy container image lên GitHub Container Registry (GHCR). | Yêu cầu 2, 3 |
| **3** | `deploy-api` | Kích hoạt Render Deploy Hook thông qua secret `RENDER_DEPLOY_HOOK_URL` để cập nhật image theo SHA vừa build. Container tự động chạy lệnh `npx prisma migrate deploy` an toàn trước khi khởi động tiến trình API; chờ `/api/health` trả về đúng mã commit SHA mới. | Yêu cầu 4, 5 |
| **4** | `deploy-web` | Triển khai giao diện Next.js lên nền tảng Vercel Edge Network bằng lệnh `vercel build --prod` và `vercel deploy --prebuilt --prod` sử dụng token xác thực trong GitHub Secrets. | Yêu cầu 4 |
| **5** | `smoke-test` | Tự động gửi HTTP request kiểm tra môi trường Production: Kiểm tra `/api/health` trả về đúng mã commit SHA vừa deploy, kiểm tra API `/api/products` trả về 8 món đồ uống, kiểm tra trang chủ `/` và trang `/menu` phản hồi HTTP 200 OK. | Yêu cầu 6 |
| **6** | `promote` | Khi bước Smoke Test đạt kết quả hoàn hảo, tự động gắn nhãn (tag) `stable` cho image container trên GHCR để đánh dấu phiên bản ổn định phục vụ cho việc khôi phục dự phòng. | Quy chuẩn bàn giao |
| **7** | `rollback` | Chỉ kích hoạt khi một trong các bước từ 3 đến 5 gặp lỗi: Tự động kích hoạt deploy lại image có nhãn `stable` trước đó lên Render, gọi lệnh `vercel rollback` để khôi phục giao diện frontend, gửi thông báo cảnh báo và kết thúc pipeline với trạng thái thất bại. | Yêu cầu 7 |

---

### 4.2 Cơ chế Migration An toàn và Hướng dẫn Rollback

#### 1. Chiến lược Migration Cơ sở Dữ liệu An toàn
- Trong môi trường Production, hệ thống tuyệt đối **không dùng `prisma db push`** (vì có nguy cơ làm mất dữ liệu).
- Chỉ sử dụng lệnh `prisma migrate deploy` được nhúng trực tiếp vào entrypoint của container Docker API. Lệnh này chỉ áp dụng các tệp migration đã được commit vào mã nguồn Git theo thứ tự lịch sử, không bao giờ reset hoặc xóa bảng dữ liệu hiện có.
- Mọi thay đổi cấu trúc bảng CSDL được thiết kế theo nguyên tắc **Tương thích ngược (Backward-Compatible)**: Bổ sung cột mới có giá trị mặc định (`DEFAULT`) hoặc cho phép `NULL`, giúp phiên bản container cũ (`stable`) vẫn hoạt động bình thường nếu xảy ra tình huống phải Rollback.

#### 2. Kịch bản Rollback Hệ thống
- **Rollback tự động:** Job `rollback` trong `cd.yml` tự động gọi Deploy Hook với URL của image mang tag `stable` và thực hiện `npx vercel rollback`.
- **Rollback thủ công (khi cần can thiệp khẩn cấp):**
  1. Frontend (Vercel): Truy cập Vercel Dashboard -> Chọn Deployment ổn định gần nhất -> Bấm *Instant Rollback*, hoặc thực thi lệnh qua CLI:
     ```bash
     npx vercel rollback --token $VERCEL_TOKEN
     ```
  2. Backend (Render): Gọi Render Deploy Hook đính kèm tham số hình ảnh commit SHA ổn định trước đó:
     ```bash
     curl -X POST "https://api.render.com/deploy/srv-xxxxxx?key=yyyyyy&imgURL=ghcr.io/ngtrannghi/brewlite_assignment/api:stable"
     ```
  3. Git Level: Thực thi `git revert <commit_sha>` trên nhánh `develop`, mở PR lên `main` để CD pipeline tự động chạy lại từ đầu.

---

### 4.3 Minh chứng Thực tế: Xử lý Lỗi và Triển khai Thành công
Trong quá trình đưa mã nguồn từ `develop` lên `main` lần đầu tiên tại **Pull Request #11**, nhóm đã ghi nhận 3 sự cố thực tế và khắc phục triệt để:

1. **Sự cố 1 (GHCR 403 Forbidden):** Quá trình push Docker image lên GitHub Container Registry bị từ chối do package `brewlite-api` chưa được cấp quyền Write cho repository mới -> Khắc phục: Vào cài đặt Package Settings trên GitHub, kết nối package với repository và cấp quyền `Read/Write` cho workflow.
2. **Sự cố 2 (Thiếu Secret Render):** Job `deploy-api` báo lỗi thiếu biến `RENDER_DEPLOY_HOOK_URL` -> Khắc phục: Khởi tạo Web Service trên Render, lấy URL Deploy Hook và cấu hình vào mục GitHub Repository Secrets. Lúc này, job `rollback` tự động nhận biết chưa từng có image `stable` nào trước đó nên đã bỏ qua việc rollback API, hoàn toàn đúng theo thiết kế.
3. **Sự cố 3 (Vercel CLI Không Tương Thích):** Quá trình deploy frontend bị Vercel từ chối do phiên bản `vercel@39` đã ngừng hỗ trợ -> Khắc phục: Nhóm tạo **Pull Request #12** nâng cấp phiên bản Vercel CLI lên `vercel@50.44.0`.

Sau khi hợp nhất bản sửa lỗi qua **Pull Request #13** và lượt phát hành phiên bản **Pull Request #33**, toàn bộ 6 giai đoạn của CD Pipeline đều báo **Xanh hoàn toàn**:
- Image container được gắn tag commit `35a047c` và `v1.0.0`.
- API khởi chạy ổn định, endpoint `GET /api/health` phản hồi đúng mã commit SHA `35a047c`.
- Giao diện web được triển khai toàn cầu trên Vercel Edge Network với chứng chỉ bảo mật HTTPS.

---

## 5. TASK 5.4 – TRIỂN KHAI PRODUCTION VÀ BÀN GIAO HỆ THỐNG

### 5.1 Bảng Thông tin Bàn giao Hệ thống và Trạng thái Nghiệm thu (Bảng 18 Đề bài)

| Hạng mục bàn giao theo Đề bài | Địa chỉ truy cập / Giá trị thực tế | Trạng thái nghiệm thu |
|---|---|:---:|
| **URL Frontend Production (HTTPS)** | [https://brew-lite-assignment2.vercel.app](https://brew-lite-assignment2.vercel.app) | **HOẠT ĐỘNG TỐT** |
| **URL API Production** | [https://brewlite-api-n0j4.onrender.com/api](https://brewlite-api-n0j4.onrender.com/api) | **HOẠT ĐỘNG TỐT** |
| **URL Health Check Endpoint** | [https://brewlite-api-n0j4.onrender.com/api/health](https://brewlite-api-n0j4.onrender.com/api/health) | **HOẠT ĐỘNG (200 OK)** |
| **Cơ sở dữ liệu Production** | Managed PostgreSQL trên Render (Singapore Region) | **BẢO MẬT (Chỉ kết nối nội bộ qua Internal URL, không mở public ra Internet)** |
| **Quản lý Khóa bí mật (Secrets)** | Quản lý độc lập tại Render, Vercel và GitHub Secrets | **BẢO MẬT (Không xuất hiện trong git repo hay log CI)** |
| **Phiên bản Phát hành & Release Notes** | Release Tag: **`v1.0.0`** kèm ghi chú phát hành tại GitHub Releases | **ĐÃ PHÁT HÀNH** |
| **Tài liệu README chuẩn mực** | Hướng dẫn chạy local, test, build, deploy và rollback | **ĐÃ HOÀN TẤT** |
| **Video / Demo trực tiếp luồng end-to-end** | Trình diễn trực tiếp trên Production tại buổi báo cáo ngày 25/11/2026 | **SẴN SÀNG** |
| **Biên bản Sprint Review & Retrospective** | Đầy đủ nội dung đánh giá và cải tiến cho cả 2 Sprint | **ĐÃ HOÀN TẤT** |

---

### 5.2 Hướng dẫn Khởi chạy Hệ thống tại Local cho Người Đánh giá (Clone & Run)
Người đánh giá không thuộc nhóm có thể dễ dàng khởi chạy toàn bộ hệ thống ở máy cá nhân theo 3 bước:

```bash
# Bước 1: Clone kho mã nguồn từ GitHub
git clone https://github.com/NgTranNghi/Brewlite_assignment.git
cd Brewlite_assignment

# Bước 2: Thiết lập tệp cấu hình môi trường từ mẫu
cp .env.example .env
# Ghi chú: Nếu cổng 5432 bị chiếm bởi Postgres local khác, có thể đổi sang 5433 trong file .env

# Bước 3: Khởi động đồng bộ toàn bộ 3 dịch vụ bằng Docker Compose
docker compose up --build
```

**Các cổng dịch vụ sau khi khởi động thành công:**
- Giao diện khách hàng (Web Next.js): `http://localhost:3000`
- Màn hình quầy pha chế KDS (Staff): `http://localhost:3000/staff`
- Backend REST API (NestJS): `http://localhost:4000/api`
- Kiểm tra sức khỏe hệ thống: `http://localhost:4000/api/health`

**Thông tin tài khoản thử nghiệm có sẵn trong Seed Data (Mật khẩu chung: `Password123!`):**
- **Tài khoản Khách hàng:** `customer@brewlite.vn` (có sẵn 50 điểm loyalty, giỏ hàng mẫu).
- **Tài khoản Barista quầy:** `barista@brewlite.vn` (vai trò `STAFF`, quyền nhận và đổi trạng thái pha chế).
- **Mã voucher thử nghiệm:** `BREW10` (giảm 10% tối đa 30.000 VNĐ cho đơn từ 50k), `BREWNEW` (giảm thẳng 15.000 VNĐ).

---

### 5.3 Kịch bản Trình diễn Thực tế (End-to-End Demo Script)
1. **Bước 1 (Chọn món):** Khách hàng mở menu, tìm *"Cappuccino"*, chọn Size L (+12.000đ), chọn thêm Topping *"Kem Phô Mai"* (+10.000đ). Đơn giá cập nhật trực quan thành 67.000 VNĐ -> Bấm *"Thêm vào giỏ"*.
2. **Bước 2 (Giỏ hàng & Khuyến mãi):** Vào giỏ hàng, nhập mã voucher `BREW10`. Hệ thống gọi backend tính toán và giảm trừ 6.700 VNĐ, tổng tiền cần thanh toán là 60.300 VNĐ.
3. **Bước 3 (Đăng nhập tại chỗ):** Bấm *"Tiến hành Thanh toán"*, hệ thống bật popup đăng nhập (do khách chưa đăng nhập). Khách điền `customer@brewlite.vn` / `Password123!` -> Đăng nhập thành công, giỏ hàng và voucher vẫn được giữ nguyên.
4. **Bước 4 (Thử nghiệm thanh toán lỗi):** Tại trang thanh toán, tích chọn cờ mô phỏng lỗi giao dịch -> Bấm thanh toán -> Hệ thống thông báo lỗi, đơn chuyển `PAYMENT_FAILED`, giỏ hàng được giữ nguyên.
5. **Bước 5 (Thanh toán lại thành công):** Bỏ chọn mô phỏng lỗi, bấm thanh toán lại -> Đơn hàng cập nhật thành `PAID`, giỏ hàng được dọn sạch, hệ thống chuyển hướng đến trang `/orders/:id` hiển thị mã `#ORD-XXXXXX`.
6. **Bước 6 (Barista nhận đơn trên KDS):** Nhân viên mở trang `/staff` trên thiết bị quầy -> Đơn mới thanh toán xuất hiện -> Nhân viên bấm *"Nhận Đơn & Pha Chế"* (đơn chuyển `PREPARING`) -> Bấm *"Pha Xong"* (đơn chuyển `READY`).
7. **Bước 7 (Cập nhật thời gian thực):** Màn hình khách hàng tự động cập nhật tiến trình pha chế qua cơ chế polling mà không cần tải lại trang.

---

### 5.4 Biên bản Sprint Review và Sprint Retrospective

#### Bảng Sprint Review (Nghiệm thu Sản phẩm Tăng trưởng):
| Sprint | Thời điểm họp | Increment được demo | Minh chứng kỹ thuật |
|:---:|:---:|---|---|
| **Sprint 1** | 14/11/2026 | Kho mã nguồn Monorepo, Tài liệu Task 1-3 trong `docs/`, Pipeline CI; Giao diện Menu mobile-first đủ 3 trạng thái (loading/empty/error), Seed dữ liệu 8 đồ uống. | Ca kiểm thử API-T01, API-T02, FE-T01 đạt; Pipeline CI PR #6 xanh. |
| **Sprint 2** | 25/11/2026 | Luồng chọn tùy chọn món, giỏ hàng lưu localStorage, popup JWT, tạo đơn PENDING, thanh toán idempotent chống trừ tiền kép, theo dõi đơn, màn hình quầy KDS cho nhân viên, mã giảm giá, điểm thưởng loyalty, hủy đơn; Docker Compose và CD Production. | 42 unit tests (35 API + 7 Web), 24 integration tests, 2 kịch bản E2E Playwright đạt 100%; Pipeline CD PR #33 xanh; URL Production chạy trực tiếp. |

#### Bảng Sprint Retrospective (Đánh giá và Cải tiến Quy trình):
| Sprint | Điểm làm tốt | Điểm cần cải thiện | Hành động khắc phục |
|:---:|---|---|---|
| **Sprint 1** | Hoàn thành đặc tả yêu cầu và vẽ đầy đủ sơ đồ UML trước khi lập trình giúp phạm vi MVP rất rõ ràng; áp dụng TypeScript đồng bộ cho cả Frontend và Backend. | Cấu trúc ban đầu đặt tên `frontend/` và `backend/` chưa đúng quy định đề bài; cơ sở dữ liệu ban đầu lưu trên bộ nhớ tạm (In-memory), chưa có cơ chế migration chính thức; pipeline CI ban đầu thiếu bước kiểm tra Lint. | Tái cấu trúc chuẩn mực thành `apps/web` và `apps/api`; chuyển sang dùng PostgreSQL và thiết lập Prisma ORM migration; bổ sung bước Lint bắt buộc vào CI; rà soát tài liệu khớp mã nguồn trước khi merge. |
| **Sprint 2** | Xử lý thanh toán, trừ kho và cộng điểm toàn vẹn trong cùng 1 database transaction; kiểm thử tích hợp trực tiếp trên PostgreSQL thật; xây dựng pipeline CD tự động đóng gói image theo commit SHA, hỗ trợ smoke test và rollback an toàn. | Khi tự gửi request thử nghiệm lên API, nhóm phát hiện các lỗ hổng mà test cũ chưa bao phủ: đổi trạng thái đơn không cần đăng nhập, thanh toán 2 lần với 2 key khác nhau, giá giỏ hàng phía web bị lệch backend, xem được đơn của người khác. | Viết bổ sung các ca kiểm thử bảo mật (INT-T12 đến INT-T16, ADR-008); tạo endpoint kiểm tra voucher `GET /api/promotions/:code` tập trung tại backend; áp dụng nguyên tắc: Mọi endpoint ghi dữ liệu đều bắt buộc phải có test kiểm tra phân quyền 401/403/404. |

---

## 6. MA TRẬN TRUY VẾT YÊU CẦU BẮT BUỘC (MỤC 8 ĐỀ BÀI)

Tuân thủ nghiêm ngặt Bảng mẫu Mục 8.1 của đề bài, ma trận truy vết thể hiện sự liên kết hai chiều chặt chẽ từ Mã yêu cầu (SRS) -> Use-case / User Story -> Thiết kế / Sơ đồ -> Mã nguồn API / Frontend -> Ca kiểm thử kiểm chứng:

| Mã yêu cầu | Use-case / User Story | Thiết kế / Sơ đồ | Code / API tương ứng | Ca kiểm thử kiểm chứng | Trạng thái |
|:---:|---|---|---|---|:---:|
| **FR-01** | US-01 Xem menu (UC-02) | Activity-01, Class-Product | `GET /api/products` — `products.controller.ts` | API-T01, UT-T04, FE-T01, E2E-T01 | **DONE** |
| **FR-02** | US-02 Size, topping, giá động (UC-03) | Activity-01, Class-OrderItem | `GET /api/products/:id`, `order-pricing.ts` | API-T02, UT-T02, FE-T02, INT-T02 | **DONE** |
| **FR-03** | US-03 Giỏ hàng (UC-04) | Activity-01, ADR-005 | `CartContext.tsx`, `cartStore.ts`, `/cart` | FE-T02, E2E-T01 | **DONE** |
| **FR-04** | US-04 Đăng ký, đăng nhập JWT (UC-05) | Sequence-01, Class-User, ADR-008 | `POST /api/auth/*`, `jwt.strategy.ts` | API-T03, API-T04, INT-T01 | **DONE** |
| **FR-05** | US-05 Tạo đơn PENDING (UC-01) | Sequence-01, Class-Order | `POST /api/orders` — `orders.controller.ts` | UT-T05, INT-T02, INT-T03, INT-T04 | **DONE** |
| **FR-06** | US-06 Thanh toán idempotent (UC-01) | Sequence-01, ADR-003, ADR-004 | `POST /api/payments` — `payments.service.ts` | UT-T06, INT-T05..INT-T09, INT-T13, E2E-T01 | **DONE** |
| **FR-07** | US-07 Xác nhận, theo dõi đơn (UC-07) | Activity-01, Sequence-01 | `GET /api/orders/:id`, `/orders/[id]` | INT-T05, INT-T14, E2E-T01, E2E-T02 | **DONE** |
| **FR-08** | US-08 Màn hình quầy KDS (UC-10) | Activity-01, ADR-002, ADR-008 | `GET /api/orders`, `PATCH .../status`, `/staff` | UT-T01, INT-T10, INT-T12, INT-T17, E2E-T02 | **DONE** |
| **FR-09** | US-09 Mã giảm giá, điểm loyalty (UC-06) | Class-Promotion, Class-LoyaltyTransaction | `GET /api/promotions/:code`, `promotions.service.ts` | UT-T03, UT-T07, API-T06, INT-T02, INT-T05 | **DONE** |
| **FR-10** | US-10 Lịch sử đơn cá nhân (UC-08) | Class-Order | `GET /api/orders/me` — `orders.controller.ts` | INT-T11 | **DONE** |
| **FR-11** | US-11 Hủy đơn chưa thanh toán (UC-09) | UseCase-01, Activity-01 | `POST /api/orders/:id/cancel` | INT-T14, INT-T16 | **DONE** |
| **NFR-01** | Hiệu năng phản hồi < 500 ms | Architecture overview | Truy vấn Prisma có đánh index | API-T01 | **DONE** |
| **NFR-02** | Bảo mật băm mật khẩu, JWT, RBAC | Sequence-01, ADR-008 | `bcrypt`, `JwtAuthGuard`, `RolesGuard` | API-T04, INT-T01, INT-T03, INT-T12, INT-T14 | **DONE** |
| **NFR-03** | Khả dụng: Mobile-first responsive, PWA | Deployment-01 | `manifest.json`, Layout responsive từ 375px | FE-T01, E2E (Giả lập Pixel 7) | **DONE** |
| **NFR-04** | Toàn vẹn dữ liệu: Transaction & Optimistic Lock | Sequence-01, ADR-003, ADR-004 | `$transaction`, `updateMany` với cột `version` | UT-T04, UT-T06, INT-T08, INT-T09, INT-T13 | **DONE** |
| **NFR-05** | Khả năng triển khai: Docker, CI/CD, Health | Deployment-01, ADR-006, ADR-007 | `docker-compose.yml`, `ci.yml`, `cd.yml`, `/health` | API-T00, API-T05, CI/CD Actions, Smoke Test | **DONE** |

---

## 7. ĐỐI CHIẾU CHECKLIST NỘP BÀI (MỤC 9.1 ĐỀ BÀI)

| Mục kiểm tra theo Checklist đề bài | Trạng thái | Minh chứng cụ thể trong dự án |
|---|:---:|---|
| **Link repository và quyền truy cập cho giảng viên** | **ĐÃ CÓ** | Repository GitHub cấu hình Public: `https://github.com/NgTranNghi/Brewlite_assignment` |
| **SRS, đặc tả use-case và ma trận truy vết** | **ĐÃ CÓ** | Lưu trữ tại `docs/requirements/` và `docs/traceability-matrix.md` |
| **Activity, sequence, class và deployment diagram** | **ĐÃ CÓ** | Lưu trữ đầy đủ cả file nguồn `.puml` và ảnh xuất `.svg`/`.png` trong `docs/diagrams/` |
| **Source code frontend, backend và migration** | **ĐÃ CÓ** | `apps/web` (Next.js), `apps/api` (NestJS), 3 migrations đã commit trong `prisma/migrations` |
| **Unit, integration và end-to-end test** | **ĐÃ CÓ** | Đầy đủ 68 ca kiểm thử tự động (35 unit, 24 integration, 7 frontend, 2 E2E) đạt tỷ lệ 100% Pass |
| **Pipeline CI/CD chạy thành công** | **ĐÃ CÓ** | Pipeline CI trên mọi PR; Pipeline CD tự động đóng gói image lên GHCR và deploy Production |
| **URL production, API và health check** | **ĐÃ CÓ** | Web: `https://brew-lite-assignment2.vercel.app`, API & Health: `https://brewlite-api-n0j4.onrender.com/api/health` |
| **Release notes, README và hướng dẫn rollback** | **ĐÃ CÓ** | Bản phát hành GitHub Release `v1.0.0`, tệp `CHANGELOG.md`, `README.md` mục Deploy & Rollback |
| **Video/demo và Sprint Retrospective** | **ĐÃ CÓ** | Sẵn sàng trình diễn trực tiếp theo kịch bản; biên bản chi tiết trong `docs/sprint-retrospective.md` |
