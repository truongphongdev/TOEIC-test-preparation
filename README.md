<div align="center">

# 🎓 TOEIC Test Preparation — AI Personalized

**Nền tảng luyện thi TOEIC thông minh, cá nhân hóa theo trình độ từng học viên nhờ sức mạnh của AI.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

</div>

---

## 📋 Mục lục

- [Giới thiệu chung](#-giới-thiệu-chung)
- [Cấu trúc thư mục](#-cấu-trúc-thư-mục)
- [🌿 Hướng dẫn sử dụng Git (Quy trình làm việc)](#-hướng-dẫn-sử-dụng-git-quy-trình-làm-việc)
  - [Quy tắc đặt tên nhánh](#quy-tắc-đặt-tên-nhánh)
  - [Quy trình làm việc chuẩn](#quy-trình-làm-việc-chuẩn)
  - [Quy ước viết Commit Message](#quy-ước-viết-commit-message)
  - [Các lệnh Git thường dùng](#các-lệnh-git-thường-dùng)
  - [Mô hình Git Flow](#mô-hình-git-flow)

---

## 🚀 Giới thiệu chung

**TOEIC Test Preparation** là dự án xây dựng ứng dụng luyện thi TOEIC tích hợp trí tuệ nhân tạo (AI) nhằm cá nhân hóa lộ trình học tập, tự động phát hiện lỗ hổng kiến thức và đề xuất bài tập phù hợp để tối ưu hóa thời gian và nâng cao điểm số của học viên.

Dự án hiện đang ở giai đoạn khởi tạo cấu trúc cơ bản.

---

## 📁 Cấu trúc thư mục

```
ToeicTestPreparation/
├── 📂 frontend/               # Giao diện người dùng (React / Next.js)
├── 📂 backend/                # Logic nghiệp vụ & API (Node.js / Python)
├── 📂 ai/                     # Module AI, xử lý ngôn ngữ & mô hình thích nghi
├── 📄 README.md               # Tài liệu hướng dẫn dự án
└── 📄 .gitignore              # Cấu hình bỏ qua các file không cần thiết khi commit
```

---

## 🌿 Hướng dẫn sử dụng Git (Quy trình làm việc)

> Dự án sử dụng mô hình **Git Flow** đơn giản hóa để quản lý code song song hiệu quả, an toàn và dễ theo dõi lịch sử.

### Quy tắc đặt tên nhánh

Mọi thành viên phát triển tính năng hoặc sửa lỗi cần tạo nhánh mới từ nhánh phát triển chính (`main` hoặc `develop`) và đặt tên theo quy tắc sau:

| Loại nhánh | Định dạng | Ví dụ |
|---|---|---|
| Tính năng mới | `feature/<tên-tính-năng>` | `feature/adaptive-learning` |
| Sửa lỗi | `fix/<mô-tả-lỗi>` | `fix/auth-token-expiry` |
| Cải tiến hệ thống | `chore/<mô-tả>` | `chore/update-dependencies` |
| Tài liệu | `docs/<nội-dung>` | `docs/update-readme` |

### Quy trình làm việc chuẩn

Khi bắt đầu làm việc với một tính năng hoặc sửa lỗi mới, hãy tuân theo quy trình 6 bước sau:

```bash
# Bước 1: Chuyển về nhánh chính và cập nhật code mới nhất từ server
git checkout main
git pull origin main

# Bước 2: Tạo và chuyển sang nhánh làm việc mới của bạn
git checkout -b feature/ten-tinh-nang

# Bước 3: Thực hiện code, kiểm tra thay đổi
git status

# Bước 4: Stage các file cần commit
git add .
# Hoặc stage một file cụ thể: git add frontend/src/App.tsx

# Bước 5: Commit thay đổi kèm thông điệp chuẩn (xem phần dưới)
git commit -m "feat: add basic folder structure for frontend and backend"

# Bước 6: Push nhánh lên kho lưu trữ từ xa (GitHub/GitLab)
git push origin feature/ten-tinh-nang
```
*Sau khi push, truy cập kho lưu trữ từ xa để tạo **Pull Request (PR)** gửi yêu cầu merge vào nhánh chính.*

---

### Quy ước viết Commit Message

Thông điệp commit cần tuân theo chuẩn [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<phạm vi - tùy chọn>): <mô tả ngắn gọn bằng tiếng Anh/Việt>
```

Các loại `type` phổ biến cần dùng:

- **`feat`**: Thêm tính năng mới (Ví dụ: `feat: add AI scoring algorithm`)
- **`fix`**: Sửa một lỗi (Ví dụ: `fix: fix grammar answer logic crash`)
- **`docs`**: Thay đổi tài liệu, README (Ví dụ: `docs: update git instruction in readme`)
- **`style`**: Định dạng code, sửa CSS, thêm khoảng trắng (không thay đổi logic code)
- **`refactor`**: Tái cấu trúc mã nguồn (không thêm tính năng cũng không sửa lỗi)
- **`test`**: Thêm mới hoặc sửa đổi các bộ unit test
- **`chore`**: Cấu hình công cụ, cập nhật thư viện package (Ví dụ: `chore: install tailwindcss`)

---

### Các lệnh Git thường dùng

| Lệnh | Mô tả |
|---|---|
| `git status` | Xem các tệp đã chỉnh sửa, chưa stage hoặc chưa track |
| `git diff` | Xem chi tiết các dòng code đã thay đổi so với commit gần nhất |
| `git log --oneline --graph` | Xem lịch sử commit dưới dạng nhánh đồ họa thu gọn |
| `git checkout <nhánh>` | Chuyển sang một nhánh đã tồn tại |
| `git branch -a` | Liệt kê tất cả các nhánh (ở cả máy cá nhân và máy chủ) |
| `git restore <tên_file>` | Hủy bỏ tất cả các thay đổi chưa commit của một file |
| `git stash` | Tạm thời lưu trữ code đang viết dở để chuyển sang nhánh khác sửa lỗi gấp |
| `git stash pop` | Lấy lại code đã lưu trữ tạm thời trước đó để tiếp tục code |

---

### Mô hình Git Flow cơ bản

```
main (Production)     ●───────────────────────────────────────────────● (v1.0.0 Release)
                      │                                               ▲
                      │                                               │ (Merge PR)
feature-branch        └──────●───────────●───────────●────────────────┘
                          (Tạo nhánh) (Commit 1) (Commit 2) (Push & Review)
```

- Nhánh **`main`** luôn chứa code chạy ổn định nhất.
- Không trực tiếp code hay commit thẳng lên nhánh `main`. Mọi sự thay đổi phải thông qua việc tạo nhánh phụ (`feature/*`, `fix/*`) rồi tạo Pull Request để review trước khi merge vào `main`.

---
<div align="center">

Made with ❤️ by [truongphongdev](https://github.com/truongphongdev)

</div>
