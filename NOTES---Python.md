# **Notes > Python:**
## ‼️Module csv > Class csv.DictReader()
csv.DictReader() là class trong module csv của Python, dùng để: Đọc file CSV<br>
Mỗi dòng dữ liệu được trả về dưới dạng dictionary<br>
👉 Key = tên cột (header)<br>
👉 Value = giá trị của dòng đó<br>

Ví dụ:<br>
data.csv<br>
```
keyword,expected
Python,Python (programming language)
Selenium,Selenium (software)
OpenAI,OpenAI
```

Cách DictReader đọc file csv:
```
import csv

with open("data.csv", mode="r") as file:
    reader = csv.DictReader(file)
    for row in reader:
        print(row)
```
👉 Output<br>
```
{'keyword': 'Python', 'expected': 'Python (programming language)'}
{'keyword': 'Selenium', 'expected': 'Selenium (software)'}
{'keyword': 'OpenAI', 'expected': 'OpenAI'}
```
📌 Mỗi dòng = 1 dict<br>
🔹 Phân tích từng phần<br>
1️⃣ csv.DictReader(file)<br>
Tự động:<br>
Lấy dòng đầu tiên làm header<br>
Dùng header làm key<br>
2️⃣ row<br>
Là một dictionary<br>
Truy cập dữ liệu bằng tên cột<br>
```
row["keyword"]
row["expected"]
```
🔹 So sánh với csv.reader()<br>
❌ csv.reader()<br>
```
reader = csv.reader(file)
for row in reader:
    print(row)
```
👉 Output:<br>
```
['Python', 'Python (programming language)']
```
Phải nhớ index:<br>
```
row[0], row[1]
```
✅ So sánh:<br>
| csv.reader() | csv.DictReader() | 
|-----|-------|
| Trả về list |Trả về dict | 
| Dùng index | Dùng tên cột | 
| Khó đọc| Rất rõ nghĩa |
| Dễ sai | Ít bug hơn |

🔹 Ví dụ trong Selenium test<br>
```
for row in csv_reader:
    username = row["username"]
    password = row["password"]
    expected = row["expected"]

    login(username, password)
    assert get_message() == expected
```

## ‼️Giải thích về hàm __init__


## ‼️Giải thích về self.

## ‼️Giải thích về instance variable






