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

### C. Quy trình làm việc cơ bản với Git và một số lệnh git phổ biến:

| No | Command | Desc |
|-----|-------|------|
| 2 | git remote add origin <url> | Kết nối GitHub |
| 1 | git clone <url> | Tải mã nguồn từ GitHub về máy |
| 3 | git pull origin <tên nhánh> | Pull code từ GitHub về máy |
| 2 | git checkout -b <tên nhánh> | tạo ra một nhánh từ main branch |
| 3 | git status | Xem trạng thái file |
| 4 | git add <file> | Thêm file vào staging |
| 5 | git add . | Thêm tất cả các file (thao tác nhanh, không khuyến khích dùng) |
| 6 | git reset <file> | Bỏ file sau khi đã add vào staging |
| 6 | git commit -m "<Nội dung>" | Ghi lại thay đổi |
| 7 | git stash | Lưu lại tất cả các thay đổi chưa commit |
| 8 | git stash save <Ghi chú> | Lưu stash kèm ghi chú |
| 9 | git stash list | Xem danh sách các stash |
| 10 | git stash pop | Lấy lại stash mới nhất và xóa khỏi danh sách |
| 11 | git stash apply | Lấy lại stash mới nhất nhưng không xóa |
| 7 | git log | Xem lịch sử commit |
| 9 | git branch | Xem nhánh hiện tại |
| 10 | git checkout -b <new branch> | Tạo branch mới |
| 11 | git checkout <tên nhánh> | Chuyển nhánh |
| 8 | git push -u origin <tên nhánh> | Đẩy code lên GitHub |
| 3 | git clean fd | Xóa hết file trong folder (dùng khi pull không được do rủi ro ghi đè) |

-u 👉 Viết tắt của --set-upstream <br>
👉 Từ lần sau, khi push code chỉ cần dùng: git push




