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
| 1 | git remote add origin <url> | Kết nối GitHub |
| 2 | git clone <url> | Tải mã nguồn từ GitHub về máy |
| 3 | git pull origin <tên nhánh> | Pull code từ GitHub về máy |
| 4 | git status | Xem trạng thái file |
| 5 | git add <file> | Thêm file vào staging |
| 6 | git add . | Thêm tất cả các file (thao tác nhanh, không khuyến khích dùng) |
| 7 | git reset <file> | Bỏ file sau khi đã add vào staging |
| 8 | git commit -m "<Nội dung>" | Ghi lại thay đổi |
| 9 | git stash | Lưu lại tất cả các thay đổi chưa commit |
| 10 | git stash save <Ghi chú> | Lưu stash kèm ghi chú |
| 11 | git stash list | Xem danh sách các stash |
| 12 | git stash pop | Lấy lại stash mới nhất và xóa khỏi danh sách |
| 13 | git stash apply | Lấy lại stash mới nhất nhưng không xóa |
| 14 | git log | Xem lịch sử commit |
| 15 | git branch | Xem nhánh hiện tại |
| 16 | git checkout -b <new branch> | Tạo branch mới |
| 17 | git checkout <tên nhánh> | Chuyển nhánh |
| 18 | git push -u origin <tên nhánh> | Đẩy code lên GitHub |
| 19 | git clean fd | Xóa hết file trong folder (dùng khi pull không được do rủi ro ghi đè) |

-u 👉 Viết tắt của --set-upstream <br>
👉 Từ lần sau, khi push code chỉ cần dùng: git push <br>

🌟**Một số case cần chú ý:** <br>
🔎Repo trên GitHub đã có sẵn commit (thường là README.md, .gitignore, hoặc commit tạo repo), local repo của máy chưa có commit đó thì Git không cho push đè <br>
👉Cách xử lý: pull rồi push
```
git pull origin main --rebase
git push origin main
```
🔎Đã tạo folder mới, muốn pull code từ branch main trên GitHub về máy: <br>
🔹 Bước 1: Mở terminal trong folder mới <br>
🔹 Bước 2: Clone repo từ GitHub <br>
```
git clone https://github.com/huyentran-space/auto-repo-01.git
```
📌 Lệnh này sẽ:<br>
👉Tải toàn bộ code <br>
👉Bao gồm branch main <br>
👉Tạo 1 folder con tên auto-repo-01 <br>

💡Nếu muốn code nằm trực tiếp trong folder hiện tại:
```
git clone https://github.com/huyentran-space/auto-repo-01.git .
```
📌 Lưu ý: <br>
👉Folder phải trống hoàn toàn <br>
👉Có dấu . ở cuối <br>

🔎Đã tạo folder mới, muốn pull code từ một branch trên GitHub về máy: <br>
🔹 BƯỚC 1: Mở terminal trong folder mới <br>
🔹 BƯỚC 2: Clone repo và chỉ định branch master <br>
```
git clone -b <tên nhánh> https://github.com/huyentran-space/auto-repo-01.git
```
📌 Lệnh này: <br>
👉Clone repo từ GitHub <br>
👉Checkout branch chỉ định <br>
👉Tạo folder con auto-repo-01 <br>

💡Nếu muốn code nằm trực tiếp trong folder mới
```
git clone -b <tên nhánh> https://github.com/huyentran-space/auto-repo-01.git .
```








