
# VIMARU News Portal

## 1. Giới thiệu
Dự án xây dựng và triển khai website tin tức Trường Đại học Hàng hải Việt Nam trong khuôn khổ bài tập lớn môn DevOps.

## 2. Cấu trúc dự án

- frontend/: Giao diện người dùng và trang quản trị.
- backend/: REST API quản lý tin tức và thông tin nhà trường.
- auth-service/: Xác thực quản trị viên và cấp JWT.
- docs/: Tài liệu dự án.

## 3. Công nghệ sử dụng

- Frontend: React, Vite
- Backend: Node.js, Express
- Authentication: JWT
- Source management: Git, GitHub
- Containerization: Docker

## 4. Kiến trúc hệ thống

Hệ thống gồm ba service độc lập:
- Frontend giao tiếp với Backend và Auth Service qua HTTP.
- Backend quản lý dữ liệu tin tức và thông tin nhà trường.
- Auth Service xác thực quản trị viên và cấp token JWT.

## 5. Thành viên thực hiện

-Trần Xuân Trường

## 6. Mục tiêu DevOps

- Quản lý mã nguồn bằng GitHub.
- Đóng gói các service bằng Docker.
- Triển khai ứng dụng trên môi trường Windows.
