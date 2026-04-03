# Expense Tracker DevOps Project

Đây là project web quản lý chi tiêu cá nhân đáp ứng yêu cầu bài tập gồm:
- Backend + Frontend + Database
- Có route `/about`
- Có endpoint `/health`
- Có `.env`
- Có Dockerfile cho Backend và Frontend
- Có `docker-compose.yml` .....

## 1. Chức năng chính
- Thêm khoản chi
- Sửa khoản chi
- Xóa khoản chi
- Xem danh sách khoản chi theo thời gian

## 2. Công nghệ sử dụng
- Frontend: HTML, CSS, JavaScript, Nginx
- Backend: Node.js, Express
- Database: MySQL
- DevOps: Docker, Docker Compose

## 3. Cách chạy project bằng Docker

### Bước 1: Mở terminal tại thư mục project
```bash
cd expense-tracker-devops
```

### Bước 2: Chạy Docker Compose
```bash
docker compose up --build
```

### Bước 3: Truy cập ứng dụng
- Frontend: http://localhost:8080
- About: http://localhost:8080/about
- Health check: http://localhost:8080/health
- API backend trực tiếp: http://localhost:3000/api/expenses

## 4. Cấu trúc thư mục
```bash
expense-tracker-devops/
├── backend/
│   ├── src/
│   │   ├── db.js
│   │   └── server.js
│   ├── Dockerfile
│   └── package.json
├── frontend/
│   ├── index.html
│   ├── about.html
│   ├── script.js
│   ├── styles.css
│   ├── nginx.conf
│   └── Dockerfile
├── db/
│   └── init.sql
├── .env
├── .gitignore
├── docker-compose.yml
└── README.md
```

## 5. Lưu ý trước khi nộp bài
- Sửa thông tin thật của anh trong file `frontend/about.html`
- Tạo Git repository riêng
- Commit ít nhất 5 lần
- Tạo 3 branch: `main`, `develop`, `feature`
- Build image và push lên Docker Hub
