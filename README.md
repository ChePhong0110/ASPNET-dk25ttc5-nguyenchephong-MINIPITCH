# ĐỒ ÁN CHUYÊN ĐỀ ASP.NET: WEBSITE QUẢN LÝ SÂN BÓNG ĐÁ MINI
> **Repository:** `ASPNET-dk25ttc5-nguyenchephong-MINIPITCH`  
> **Trường:** Đại Học Trà Vinh – **Khoa:** Công Nghệ Thông Tin  
> **Giảng viên hướng dẫn:** TS. Nguyễn Nhứt Lam  
> **Sinh viên thực hiện:** Nguyễn Chế Phong – **MSSV:** 170125388 – **Lớp:** DK25TTC5  

## Hướng dẫn cài đặt và chạy
1. Khởi chạy SQL Server & Redis bằng Docker: `cd docker && docker compose up -d`
2. Chạy script tạo CSDL: `sqlcmd -S localhost,1433 -U sa -P "YourStrong@Password123" -i setup/seed_data_football.sql`
3. Chạy Web API: `cd scr/MiniPitch.WebApi && dotnet restore && dotnet run`
4. Mở Swagger UI tại: `https://localhost:7001/swagger`
