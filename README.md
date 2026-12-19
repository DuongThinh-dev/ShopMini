# ShopMini - E-commerce Microservices

Dự án môn học **Lập trình hướng dịch vụ (SOA / Microservices)**, xây dựng hệ thống thương mại điện tử mini bằng **.NET 9, Entity Framework Core 9, SQL Server và Docker**.

Hệ thống gồm 5 Microservices, API Gateway và Frontend, sử dụng kiến trúc Database-per-Service.

## 1. Công nghệ

- Backend: C# / ASP.NET Core Web API (.NET 9)
- ORM: Entity Framework Core 9
- Database: SQL Server
- Deployment: Docker, Docker Compose
- Frontend: HTML, CSS, JavaScript
- API Testing: Postman

## 2. Cài đặt

Cài đặt các công cụ cần thiết:

- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Git](https://git-scm.com/downloads)

## 3. Clone dự án

```powershell
git clone <GITHUB_REPOSITORY_URL>
cd ShopMini
```

## 4. Tạo file `.env`

Nếu dự án có `.env.example`, chạy:

```powershell
Copy-Item .env.example .env
notepad .env
```

Cập nhật mật khẩu SQL Server:

```env
MSSQL_SA_PASSWORD=YourNewStrongPassword@123
```

Lưu file và đóng Notepad.

## 5. Chạy ShopMini bằng Docker

Mở Docker Desktop, đợi Docker Engine khởi động hoàn tất.

Tại thư mục gốc dự án, chạy lần lượt:

```powershell
docker compose config
docker compose build
docker compose up -d
```

Kiểm tra trạng thái:

```powershell
docker compose ps -a
```

## 6. Truy cập hệ thống

- **Frontend:** http://localhost:8080
- **Gateway API:** http://localhost:5258

## 7. Tắt và khởi động lại

Tắt hệ thống:

```powershell
docker compose down
```

Khởi động lại:

```powershell
docker compose up -d
```

Xem log khi gặp lỗi:

```powershell
docker compose logs -f
```

**Lưu ý:** Không sử dụng `docker compose down -v` nếu muốn giữ lại dữ liệu SQL Server trong Docker volumes.

## 8. Tài liệu chi tiết

Xem file [PROJECT_OVERVIEW.md](./PROJECT_OVERVIEW.md) để biết kiến trúc hệ thống, cấu trúc source code, API Endpoints, database và cấu hình các services.
