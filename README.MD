# 🎓 Student Management Web Application

## Giới thiệu
Student Management là một **Web Application căn bản** được xây dựng bằng **Java Spring Boot**, đóng vai trò là **dịch vụ lõi quản lý hồ sơ sinh viên** cho một hệ thống quản lý trường học giả định.

Dự án được thực hiện trong khuôn khổ **buổi thực hành Scrum Agile**, nhằm giúp sinh viên:
- Làm quen với kiến trúc Backend hiện đại
- Xây dựng REST API theo mô hình phân tầng
- Kết nối Database và triển khai ứng dụng thực tế
- Thực hành quy trình phát triển phần mềm từ Local → Production

---

## Thông Tin Nhóm
| Họ tên | MSSV | Vai trò |
|------|------|--------|
| **Nguyễn Chí Thiện** | 2313237 | Backend / Frontend / DevOps |

> 🔹 Nhóm gồm **01 sinh viên**

---

## 🚀 Chức Năng Chính
- Quản lý hồ sơ sinh viên
  - Thêm sinh viên
  - Xem danh sách sinh viên
  - Cập nhật thông tin sinh viên
  - Xóa sinh viên
- Cung cấp **REST API** cho Frontend/Web/Mobile
- Giao diện Web sử dụng **Server-Side Rendering (Thymeleaf)**
- Lưu trữ dữ liệu bền vững với **PostgreSQL**

---

## 🧱 Thực Thể Chính (Entity)

### Student
| Thuộc tính | Kiểu dữ liệu | Mô tả |
|----------|------------|------|
| id | String | Mã số sinh viên (Unique, nhập tay) |
| name | String | Họ tên sinh viên |
| email | String | Địa chỉ email |
| age | Integer | Tuổi |

---

## 🏗️ Kiến Trúc Hệ Thống
Ứng dụng được xây dựng theo mô hình **Layered Architecture**:
Controller → Service → Repository → Database

- **Controller**: Xử lý HTTP Request/Response
- **Service**: Chứa business logic
- **Repository**: Giao tiếp với Database (Spring Data JPA)
- **Database**: PostgreSQL

**Mô hình luồng dữ liệu:**
```mermaid
graph LR
    User[Client/Postman] -- HTTP Request --> Controller
    subgraph "Spring Boot Application"
        Controller -- DTO --> Service
        Service -- Entity --> Repository
        Repository -- SQL --> Database[(PostgreSQL Database)]
    end
```
---

## 🧪 Lộ Trình Thực Hành

### 🔹 Lab 1: Khởi Tạo & Kiến Trúc
- Khởi tạo project Spring Boot
- Cấu hình Maven & JDK 17
- Kết nối SQL Lite
- Tạo Entity `Student`

### 🔹 Lab 2: Xây Dựng Backend REST API
- Repository (`JpaRepository`)
- Service layer
- REST Controller
- CRUD API cho Student

### 🔹 Lab 3: Xây Dựng Frontend (SSR)
- Sử dụng **Thymeleaf**
- Hiển thị danh sách sinh viên
- Form thêm / sửa sinh viên

### 🔹 Lab 4: Hoàn Thiện Sản Phẩm
- Web UI CRUD hoàn chỉnh
- Validate dữ liệu
- Tích hợp PostgreSQL
- Chụp screenshot các module

### 🔹 Lab 5: Docker & Deployment
- Dockerize ứng dụng
- Deploy Backend lên **Render**
- Deploy Database lên **Neon**

---

## 🌐 Public URL (Lab 5)
- **Web Service**:  
https://student-management-83gh.onrender.com/students  

---

## ⚙️ Công Nghệ Sử Dụng
- **Java 17**
- **Spring Boot 3.x**
- **Spring Data JPA**
- **Thymeleaf**
- **PostgreSQL**
- **Docker**
- **Render**
- **Neon Database**

---

## ▶️ Hướng Dẫn Chạy Dự Án (Local)

### 1️⃣ Clone Repository
```bash
git clone https://github.com/ThienNguyen666/student-management.git
cd student-management
```

### 2️⃣ Cấu Hình Database
Cập nhật file application.properties:
```
spring.application.name=student-management

# Cấu hình database PostgreSQL
spring.datasource.url=jdbc:postgresql://localhost:5432/student_db
spring.datasource.username=postgres
spring.datasource.password=your_password
spring.datasource.driver-class-name=org.postgresql.Driver

# Cấu hình JPA / Hibernate cho PostgreSQL
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect

```

### 3️⃣ Chạy Ứng Dụng
```bash
# Windows
mvnw dependency:resolve
mvnw spring-boot:run

# Linux/ Mac OS
./mvnw dependency:resolve
./mvnw spring-boot:run
```

### 4️⃣ Truy Cập Ứng Dụng
Web UI: http://localhost:8080/students
REST API: http://localhost:8080/api/students

🐳 Chạy Với Docker
```bash
docker build -t student-management .
docker run -p 8080:8080 student-management
```

## Screenshot

Trang danh sách sinh viên
![Danh sách sinh viên](screenshots/danhsachsinhvien.jpg)

Trang chi tiết sinh viên
![Chi tiết sinh viên](screenshots/chitietsinhvien.jpg)

Trang thêm sinh viên
![Thêm sinh viên](screenshots/themsinhvien.jpg)

Trang chỉnh sửa sinh viên
![Chỉnh sửa sinh viên](screenshots/chinhsuasinhvien.jpg)

## Câu Hỏi Lý Thuyết (Tổng Hợp)
1. Ràng buộc Khóa Chính (Primary Key)

Hiện tượng: Cố tình insert sinh viên có id trùng với sinh viên đã tồn tại thì Database báo lỗi: UNIQUE constraint failed.

Giải thích: Cột id được khai báo là Primary Key mà Primary Key bắt buộc phải không được trùng và Không được NULL. Database sử dụng ràng buộc này để đảm bảo mỗi sinh viên được định danh duy nhất. Nếu không có ràng buộc này thì hai sinh viên có thể trùng ID dẫn đến sai lệch dữ liệu, không xác định được bản ghi cần cập nhật hoặc xóa. Vì thế Database chặn thao tác là để bảo vệ tính toàn vẹn dữ liệu

2. Toàn vẹn dữ liệu (Constraints – NULL value)

Hiện tượng: Insert sinh viên nhưng để trống cột name (NULL)

Kết quả: Nếu cột name không khai báo NOT NULL thì Database không báo lỗi. Dữ liệu vẫn được lưu nhưng sẽ bị thiếu thông tin quan trọng

Ảnh hưởng khi code Java đọc dữ liệu: Giá trị name = NULL dễ gây NullPointerException, có thể làm cho giao diện hiển thị sai và logic nghiệp vụ bị lỗi (ví dụ: tìm kiếm, validate,...)

3. Cấu hình Hibernate – Vì sao dữ liệu bị mất khi restart?

Nguyên nhân: spring.jpa.hibernate.ddl-auto=create

Giải thích: create -> Hibernate xóa toàn bộ bảng cũ sau đó tạo lại bảng mới mỗi lần ứng dụng khởi động vì thế dữ liệu cũ vì thế bị mất hoàn toàn

Giải pháp:
Khi phát triển: spring.jpa.hibernate.ddl-auto=update

Khi làm production: spring.jpa.hibernate.ddl-auto=validate

Hibernate chỉ nên tự động tạo bảng trong giai đoạn học tập, không nên dùng create khi cần giữ dữ liệu lâu dài.

Cảm ơn thầy/cô đã theo dõi bài làm!
