# NOTES > Utils and Testsetting.json
1️⃣ Concept lớn: utils & testsetting.json sinh ra để làm gì?
❓ Vì sao KHÔNG hard-code?
driver.get("https://opensource-demo.orangehrmlive.com")
login_page.do_login("Admin", "admin123")
👉 Nhược điểm:
Đổi môi trường → sửa code
Đổi account → sửa code
Không chạy được nhiều env (dev / staging / prod)
✅ Giải pháp chuẩn: Configuration Management
👉 Tách cấu hình ra khỏi code:
Thành phần | Vai trò
-- | --
testsetting.json | Chứa dữ liệu cấu hình
ConfigReader | Đọc & cung cấp cấu hình
Test / Page | Chỉ gọi giá trị, không biết nó nằm ở đâu
📌 Đây là framework-level concept
