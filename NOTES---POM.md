# NOTES > POM (Page Object Model)
POM là design pattern trong automation test, trong đó:<br>
Mỗi trang (page) của ứng dụng = 1 class<br>
Class đó:<br>
- Chứa locator (element)<br>
- Chứa action (method)<br>
Test case KHÔNG trực tiếp thao tác element<br>
👉 Nói ngắn gọn:<br>
Tách test logic khỏi UI locator & hành động<br>

🔹 Cấu trúc POM cơ bản (Python + Selenium)<br>
```
project/
│
├── pages/
│   ├── login_page.py
│   └── home_page.py
│
├── tests/
│   └── test_login.py
│
└── conftest.py
```

🔹 Ví dụ POM đơn giản<br>
📄 login_page.py<br>
```
from selenium.webdriver.common.by import By

class LoginPage:
    def __init__(self, driver):
        self.driver = driver

    username_input = (By.ID, "username")
    password_input = (By.ID, "password")
    login_button = (By.ID, "loginBtn")

    def login(self, username, password):
        self.driver.find_element(*self.username_input).send_keys(username)
        self.driver.find_element(*self.password_input).send_keys(password)
        self.driver.find_element(*self.login_button).click()
```

📄 test_login.py<br>
```
from pages.login_page import LoginPage

def test_login_success(driver):
    login_page = LoginPage(driver)
    login_page.login("admin", "123456")

    assert "Dashboard" in driver.title
```

🔹 Phân tích điểm QUAN TRỌNG trong POM<br>
1️⃣ Locator được gom lại
```
username_input = (By.ID, "username")
```
2️⃣ Method đại diện cho hành động
```
login()
```
3️⃣ Driver được truyền vào page
```
LoginPage(driver)
```

🔹 POM + Data-Driven (combo chuẩn)
```
@pytest.mark.parametrize("username,password", data)
def test_login(driver, username, password):
    login_page = LoginPage(driver)
    login_page.login(username, password)
```
🔥Tóm tắt cực ngắn (nhớ chỗ này):<br>
pages/ → chứa Page Object<br>
class LoginPage → đại diện 1 trang<br>
LoginPage(driver) → gắn browser vào page<br>
do_login() → hành động user<br>
assert → thuộc về test
