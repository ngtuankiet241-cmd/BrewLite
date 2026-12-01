# BrewLite

BrewLite là ứng dụng đặt đồ uống không dùng tiền mặt, được xây dựng cho đồ án
môn Công nghệ Phần mềm. Sản phẩm tối thiểu (MVP) được phát triển qua các phần
tăng dần: xem đồ uống, chọn tùy chọn, quản lý giỏ hàng, đặt đơn, thanh toán mô
phỏng và xem xác nhận.

## Cấu trúc dự án

- `frontend/` - Ứng dụng web Next.js và TypeScript
- `backend/` - REST API NestJS và TypeScript
- `docs/api-contracts.md` - Các chi tiết API đã thống nhất và những quyết định còn cần làm rõ
- `BrewLite-Tien-do.xlsx` - Product Backlog và bảng theo dõi tiến độ nhóm

## Yêu cầu

- Node.js LTS và npm
- PostgreSQL, với database được cấu hình trong `backend/.env`
- Git
- Người dùng Windows PowerShell có thể cần dùng `npm.cmd` thay cho `npm`

Cài đặt dependencies một lần từ thư mục gốc của repository:

```powershell
npm.cmd --prefix backend ci
npm.cmd --prefix frontend ci
```

Cấu hình `DATABASE_URL` trong `backend/.env`, sau đó áp dụng migration và tạo
Prisma Client từ thư mục backend:

```powershell
cd backend
npx.cmd prisma migrate deploy
npx.cmd prisma generate
npx.cmd prisma db seed
cd ..
```

## Chạy local

Chạy backend và frontend trong hai cửa sổ PowerShell riêng, từ thư mục gốc của
repository.

Terminal 1 - backend:

```powershell
npm.cmd --prefix backend run start:dev
```

API lắng nghe tại `http://localhost:3001`.

Terminal 2 - frontend:

Khi phát triển local, sao chép `frontend/.env.example` thành `frontend/.env.local`
một lần để trình duyệt sử dụng backend local. Khởi động lại hoặc build lại
Next.js sau khi thay đổi `NEXT_PUBLIC_API_URL`.

```powershell
npm.cmd --prefix frontend run dev
```

Mở `http://localhost:3000` trong trình duyệt. Menu lấy sản phẩm từ
`GET http://localhost:3001/products`; giữ backend chạy trong khi sử dụng frontend.

### Chạy bằng Docker Compose

Cần cài Docker Desktop. Từ thư mục gốc của repository, sao chép `.env.example`
thành `.env` và đặt `SEPAY_MERCHANT_ID`, `SEPAY_SECRET_KEY` và
`SEPAY_IPN_SECRET_KEY` theo cấu hình SePay Sandbox của bạn. Backend cần các cấu
hình này để khởi động; giá trị ví dụ chỉ là giá trị mẫu và không thể hoàn tất
thanh toán. Hãy dùng một `JWT_SECRET` riêng. Xem
[hướng dẫn thiết lập SePay](docs/sepay-sandbox.md) để cấu hình thông tin xác
thực và callback.

Khởi động PostgreSQL, backend và frontend từ thư mục gốc của repository:

```powershell
Copy-Item .env.example .env
# Chỉnh sửa .env trước khi khởi động.
docker compose up --build
```

Mở `http://localhost:3000` sau khi các dịch vụ khởi động. Compose áp dụng
migration và nạp dữ liệu mẫu khi backend khởi động. Backend có thể truy cập
database qua mạng Compose, nhưng database không mở cổng ra máy chủ, nên không
xung đột với PostgreSQL cài local trên cổng 5432.

`NEXT_PUBLIC_API_URL` là URL backend **mà trình duyệt truy cập được**, không
phải tên dịch vụ Docker. Giá trị mặc định là `http://localhost:3001` và được
nhúng vào image frontend khi build. Nếu thay đổi, hãy build lại bằng
`docker compose up --build`. Với chuyển hướng SePay, đặt `FRONTEND_URL` thành
URL mà trình duyệt truy cập được. Vẫn cần URL IPN công khai và cấu hình Sandbox
để SePay xác nhận thanh toán.

Dừng các dịch vụ bằng `Ctrl+C`, hoặc chạy `docker compose down` trong terminal
khác. Volume database vẫn được giữ lại.

## API hiện tại

`GET /products` trả về sản phẩm từ database. Mỗi sản phẩm gồm `id`, `name`,
`price` (số nguyên, đơn vị VND), `imageUrl`, `category`, `stock` (số lượng tối
đa có thể phục vụ giữa các size) và `stockBySize` (số đồ uống ước tính có thể
pha theo từng size). Tồn kho được theo dõi theo nguyên liệu và đơn vị cơ sở
(`g`, `ml` hoặc `unit`), sau đó quy đổi thành số đồ uống có thể pha theo công
thức size và topping. Tồn kho và công thức trong dữ liệu seed chỉ mang tính
minh họa; cần thay bằng công thức và tồn đầu kỳ đã được nhóm thống nhất trước
khi sử dụng làm số liệu thực tế. `GET /products/options` trả về size, topping
và danh mục từ PostgreSQL; API chưa trả về mô tả sản phẩm. Xem
[hợp đồng API và các quyết định còn cần làm rõ](docs/api-contracts.md).

Backend bật CORS cho các yêu cầu từ frontend local. `POST /orders` yêu cầu đăng
nhập và tạo đơn đã được kiểm tra dữ liệu trong PostgreSQL, bao gồm bản chụp
thông tin món và giá. Đơn hàng, chi tiết đơn, phần nguyên liệu bị trừ và lượt
sử dụng khuyến mãi được lưu trong cùng một transaction; đơn hàng vẫn tồn tại
sau khi backend khởi động lại. Đơn bị từ chối nếu thiếu nguyên liệu; sau khi
đặt đơn thành công, menu tải lại số lượng còn khả dụng. Giỏ hàng frontend giữ
nguyên nội dung nếu tạo đơn thất bại. Cả tạo đơn và khởi tạo thanh toán SePay
đều hỗ trợ `Idempotency-Key`; khi thử lại, kết quả ban đầu được sử dụng lại.
Xem [quy tắc và kiểm thử idempotency](docs/idempotency.md). Các đơn đồng thời
kiểm tra phiên bản tồn kho của từng nguyên liệu và thử lại transaction khi có
xung đột. Xem [tồn kho đồng thời và kiểm thử](docs/concurrent-inventory.md).
Thanh toán trong dự án là mô phỏng và không được dùng thông tin xác thực thanh
toán thật.

## Kiểm tra

Chạy từ thư mục gốc của repository:

```powershell
npm.cmd --prefix backend run build
npm.cmd --prefix backend run lint
npm.cmd --prefix backend test
npm.cmd --prefix backend run test:e2e
npm.cmd --prefix frontend run lint
npm.cmd --prefix frontend run build
```

Bộ kiểm thử E2E của backend yêu cầu một **database PostgreSQL kiểm thử riêng,
mới**, đã áp dụng migration và nạp dữ liệu menu. Các kiểm tra trong bộ test
được viết theo giá danh mục mặc định từ migration. Không trỏ bộ test tới
database dùng chung hoặc production: test tạo, cập nhật và xóa các bản ghi, bao
gồm cả tồn kho. Các file E2E chạy tuần tự vì dữ liệu kiểm thử dùng chung công
thức topping; các test đơn hàng đồng thời vẫn gửi yêu cầu cùng lúc.
Bộ test kiểm tra danh sách sản phẩm, tạo đơn, lưu đơn sau khi đóng ứng dụng,
trừ nguyên liệu, thiếu nguyên liệu, rollback transaction, hai yêu cầu liên
tiếp với cùng idempotency key, callback thanh toán trùng lặp, tồn kho đồng
thời với optimistic locking và đặt đơn dùng khuyến mãi đồng thời. Các test
kiểm tra lưu trữ tạo dữ liệu riêng và xóa sau khi chạy. Xem
[hợp đồng API](docs/api-contracts.md) để biết payload đặt đơn và quy tắc kiểm
tra dữ liệu.

## Biến môi trường

Đặt `DATABASE_URL` trong `backend/.env` cho PostgreSQL và `JWT_SECRET` cho đăng
nhập. `.env.example` chứa các giá trị cấu hình mẫu. Không bao giờ commit file
`.env`, mật khẩu, JWT secret hoặc thông tin xác thực thanh toán.

Để cấu hình SePay Sandbox và xử lý lỗi thanh toán, xem
[hướng dẫn thiết lập SePay](docs/sepay-sandbox.md).

Nhân viên có thể hủy đơn trước khi pha chế tại `/staff`. Việc hủy mô phỏng
hoàn tiền, khôi phục tồn nguyên liệu và lượt sử dụng khuyến mãi, trả lại điểm
đã dùng và thu hồi điểm đã nhận. Xem [cấu hình, quyền nhân viên và quy tắc hủy đơn](docs/order-cancellation.md).

Khách hàng nhận 1 điểm cho mỗi 1.000 VND đã thanh toán và có thể dùng mỗi điểm
để giảm 10 VND trong giỏ hàng. Xem [quy tắc và API điểm thưởng](docs/loyalty-points.md).

## Quy trình làm việc nhóm

1. Thống nhất công việc và tiêu chí chấp nhận.
2. Phối hợp các trường request/response của API theo [hợp đồng API](docs/api-contracts.md).
3. Tạo branch cho công việc; không commit trực tiếp vào `main`.
4. Thực hiện và kiểm thử thay đổi tập trung, sau đó mở pull request để review.
5. Cập nhật bảng tiến độ sau khi công việc đã được kiểm chứng.
