# Notes > Selenium
## Selenium > Implicit
driver.implicitly_wait(time_in_seconds) là Implicit Wait trong Selenium.<br>
👉 Nó nói với Selenium rằng:<br>
“Mỗi khi tìm element, hãy chờ tối đa X giây cho element xuất hiện trước khi báo lỗi.”<br>
```
driver.implicitly_wait(10)
```
👉 Nghĩa là:<br>
Selenium sẽ chờ tối đa 10 giây<br>
Khi gọi find_element()<br>
Nếu element xuất hiện sớm → chạy tiếp ngay<br>
Nếu sau 10 giây vẫn không có → throw exception<br>
Cách hoạt động:
```
driver.implicitly_wait(10)
driver.find_element(By.ID, "loginBtn")
```
📌 Không đợi đủ 10 giây nếu element xuất hiện sớm