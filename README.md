# Fresh Bakery – Bản đầy đủ (React + Node/Express + MySQL + Admin)

Mở rộng từ bản React tĩnh: thêm backend, cơ sở dữ liệu MySQL, trang quản trị và danh mục sản phẩm
bám theo cấu trúc menu của freshgarden.vn (Bánh kem 8/6/4 inch, Bánh tươi ngọt/mặn, Bánh mì gối/kẹp,
Bánh ngọt & tráng miệng, Bánh khô & kẹo, Bánh đông lạnh, Đồ uống, Dịch vụ, Bánh Noel) – khoảng 55 sản phẩm mẫu.

> Tên, giá và mô tả sản phẩm chỉ là **dữ liệu demo** lấy cảm hứng từ cấu trúc cửa hàng; ảnh dùng Unsplash.
> Hãy thay bằng dữ liệu/ảnh thật của bạn trong trang Admin.

## Yêu cầu
- Node.js 18+ · MySQL 8 (hoặc MariaDB 10.5+)

## Chạy dự án
```bash
# 1. Cài thư viện
npm run install:all

# 2. Cấu hình backend
cp server/.env.example server/.env      # sửa DB_USER / DB_PASSWORD / JWT_SECRET
cp client/.env.example client/.env

# 3. Tạo database + dữ liệu mẫu + tài khoản admin
npm run seed

# 4. Chạy (2 terminal)
npm run server     # API  http://localhost:4000
npm run client     # Web  http://localhost:5173
```
- Cửa hàng: http://localhost:5173
- Quản trị: http://localhost:5173/#/admin → `admin@freshbakery.vn` / `admin123` (đổi trong `server/.env` trước khi seed)

> `npm run seed` **xóa và tạo lại** toàn bộ bảng – chỉ chạy lần đầu hoặc khi muốn reset.

## Tính năng
**Khách hàng:** trang chủ động, menu danh mục 2 cấp, lọc/tìm kiếm/sắp xếp/phân trang, chi tiết sản phẩm,
giỏ hàng (lưu localStorage), thanh toán COD/chuyển khoản, tra cứu đơn bằng mã + SĐT, tin tức, đăng ký nhận tin.

**Admin:** thống kê (đơn, doanh thu, doanh thu 7 ngày, top bán chạy), CRUD sản phẩm (upload ảnh),
CRUD danh mục, quản lý đơn hàng (đổi trạng thái, tự hoàn kho khi hủy), CRUD tin tức, danh sách email đăng ký.

## Cấu trúc
```
database/schema.sql        Bảng MySQL
server/src/index.js        Express app
server/src/routes/         auth, catalog (public), orders, admin
server/src/seed.js         Tạo DB + dữ liệu mẫu (seedData.js)
client/src/pages/          Trang cửa hàng
client/src/admin/          Trang quản trị
```

## Bảo mật & lưu ý khi triển khai thật
- Giá đơn hàng luôn tính lại từ DB; đặt hàng dùng transaction + khóa dòng để trừ kho an toàn.
- Mật khẩu băm bcrypt, admin dùng JWT 7 ngày (lưu localStorage). Đổi `JWT_SECRET` và mật khẩu admin mặc định.
- Nên thêm: HTTPS, rate-limit (`express-rate-limit`), `helmet`, kiểm tra ảnh upload sâu hơn, cổng thanh toán thật.
- Khi deploy: `npm run build` rồi phục vụ `client/dist`; đặt `VITE_API_URL` và `CLIENT_ORIGIN` đúng domain.
- Router dùng hash (`#/...`) nên không cần cấu hình rewrite ở server tĩnh.
