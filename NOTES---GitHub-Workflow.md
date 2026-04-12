# 1️⃣Khởi tạo venv trên Terminal:
### Khởi tạo venv:
- Khởi tạo venv: `python -m venv venv`
- Kích hoạt venv: `venv\Scripts\activate`
- Khi activate venv bị lỗi: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`
### Install Selenium, Pytest:
- Install Selenium: `pip install selenium`
- Install Pytest: `pip install pytest`
- Install cả hai: `python -m pip install pytest selenium requests`
- Kiểm tra Selenium: `pip show selenium`
- Kiểm tra Pytest: `pip show pytest`
### Notes:
- Kiểm tra version Python: `python --version`

# 2️⃣GitHub Workflow:
### A. Configuration
- Name: `git config --global user.name "abc"`
- Email: `git config --global user.email email@example.com`<br>
👉 Ghi thông tin tác giả vào mỗi lần commit <br>
👉 Dùng chung cho tất cả các dự án<br>
👉 Thêm --global nghĩa là:<br>
· Thiết lập này áp dụng cho tất cả các repo Git trên máy tính.<br>
· Chỉ cần cấu hình một lần duy nhất sau khi cài Git.<br>
· Tránh lỗi khi commit<br>
### B. Tạo Git Repository
👉 Cách 1:
```
mkdir demo-git
cd demo-git
git init
```

Lệnh git init sẽ biến thư mục thành Git repo, tạo thư mục ẩn .git.<br>

👉 Cách 2:
`git clone https://github.com/user/automationdemo.git`

### C. Quy trình làm việc cơ bản với Git

