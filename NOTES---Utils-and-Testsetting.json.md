# NOTES > Utils and Testsetting.json
## 1️⃣ Concept lớn: utils & testsetting.json sinh ra để làm gì?<br>
❓ Vì sao KHÔNG hard-code?<br>
```
driver.get("https://opensource-demo.orangehrmlive.com")
login_page.do_login("Admin", "admin123")
```
<br>
👉 Nhược điểm:<br>
- Đổi môi trường → sửa code<br>
- Đổi account → sửa code<br>
- Không chạy được nhiều env (dev / staging / prod)<br>
<br>
✅ Giải pháp chuẩn: Configuration Management<br>
👉 Tách cấu hình ra khỏi code:<br>

Thành phần | Vai trò
-- | --
testsetting.json | Chứa dữ liệu cấu hình
ConfigReader | Đọc & cung cấp cấu hình
Test / Page | Chỉ gọi giá trị, không biết nó nằm ở đâu

<br>
📌 Đây là framework-level concept
<br>

## 2️⃣ Phân tích testsetting.json (trước)
🔹 Giải thích từng phần
```
"base_url"
```
👉 URL của hệ thống test
```
"credentials"
```
👉 Thông tin login<br>
📌 Gom chung → dễ đổi account
```
"timeouts"
```
👉 Thời gian chờ chuẩn cho toàn framework<br>
<br>
📌 Tránh magic number trong code<br>
<br>
## 3️⃣ Concept ConfigReader là gì?
👉 ConfigReader = Singleton Configuration Loader<br>
Nghĩa là:<br>
- Load config 1 lần duy nhất
- Dùng lại ở mọi nơi
- Không đọc file nhiều lần → nhanh & ổn định
<br>

## 4️⃣ Giải thích code config_reader.py (từng dòng)
🔹 Import<br>
```
import json
import os
```
- json → đọc file .json<br>
- os → xử lý đường dẫn (cross-platform)<br>
<br>
🔹 Class<br>

```
class ConfigReader:
    _config = None
```

👉 _config là biến class<br>
- Dùng chung cho tất cả<br>
- Lưu config sau khi load<br>
<br>
📌 Đây là Singleton pattern (phiên bản đơn giản)<br>
<br>
🔹 load_config() – trái tim của class<br>

```
@staticmethod
def load_config():
```

❓ Vì sao dùng @staticmethod?<br>
👉 Vì:<br>
- Không cần tạo object ConfigReader()<br>
- Gọi trực tiếp: ConfigReader.load_config()<br>
❓ Điều kiện này để làm gì?<br>

```
if ConfigReader._config is None:
```

👉 Đảm bảo:<br>
- File JSON chỉ đọc 1 lần<br>
- Lần sau lấy từ memory<br>
📌 Performance + ổn định<br>
<br>
❓ Dòng này hơi khó – giải thích kỹ

```
config_path = os.path.join(
    os.path.dirname(
        os.path.dirname(
            os.path.abspath(__file__)
        )
    ),
    'testsetting.json'
)
```

👉 Ý nghĩa:<br>
- __file__ → file hiện tại (config_reader.py)
- abspath(__file__) → đường dẫn tuyệt đối
- dirname() × 2 → đi lên 2 cấp thư mục
- join(..., 'testsetting.json') → nối file config
<br>
📌 Kết quả:<br>
Dù bạn chạy test ở đâu, framework luôn tìm đúng config<br>
<br>

❓ Đọc file

```
with open(config_path, 'r') as config_file:
    ConfigReader._config = json.load(config_file)
```

👉 Load JSON → Python dict<br>
<br>
🔹 Các method getter

```
def get_base_url():
    return ConfigReader.load_config()['base_url']
```

👉 Trả về:

```
"https://opensource-demo.orangehrmlive.com"
```

```
def get_username():
    return ConfigReader.load_config()['credentials']['username']
def get_password():
    return ConfigReader.load_config()['credentials']['password']
```

👉 Truy cập nested dict<br>
<br>

## 5️⃣ Flow chạy test THỰC TẾ

```
pytest test_login.py
   ↓
driver fixture
   ↓
ConfigReader.load_config()
   ↓
testsetting.json
   ↓
base_url / username / password
   ↓
LoginPage.do_login()
   ↓
assert
```

## 6️⃣ Ví dụ dùng trong test (chuẩn)

```
from utils.config_reader import ConfigReader

driver.get(ConfigReader.get_base_url())

login_page.do_login(
    ConfigReader.get_username(),
    ConfigReader.get_password()
)
```

📌 Test không hard-code gì hết<br>
<br>

## 7️⃣ Vì sao cách này được dùng trong công ty?<br>
✅ Dễ maintain<br>
✅ Đổi env không sửa code<br>
✅ CI/CD friendly<br>
✅ Scale tốt<br>
<br>

## 8️⃣ Tóm tắt ngắn gọn (ghi nhớ)<br>

- testsetting.json → dữ liệu

- ConfigReader → đọc & quản lý

- _config → cache

- @staticmethod → dùng global

- Không hard-code

## 9️⃣ Giải thích os.path

### Mục tiêu của đoạn code này là gì?

👉 Tìm đường dẫn tới file testsetting.json<br>
👉 KHÔNG phụ thuộc vào:<br>
- đang chạy test ở thư mục nào<br>
- Windows / Mac / Linux<br>
<br>
📌 Nói đơn giản:<br>
“Dù chạy pytest ở đâu, vẫn tìm đúng file config”<br>

### Giả sử cấu trúc thư mục của bạn (ví dụ)

```
Automation 02/
│
├── testsetting.json
│
├── utils/
│   └── config_reader.py   👈 (__file__)
│
├── pages/
│   └── login_page.py
│
└── tests/
    └── test_login.py
```

📌 File đang chạy đoạn code này là:<br>

```
utils/config_reader.py
```

### Bóc từng hàm (từ trong ra ngoài)
🔹 __file__

```
__file__
```
👉 Trả về:

```
utils/config_reader.py
```

🔹 os.path.abspath(__file__)

```
os.path.abspath(__file__)
```

👉 Trả về đường dẫn tuyệt đối:

```
D:\Automation\Automation 02\utils\config_reader.py
```
📌 Không còn phụ thuộc vị trí chạy<br>
<br>
🔹 os.path.dirname(...) (lần 1)

```
os.path.dirname(
    "D:\Automation\Automation 02\utils\config_reader.py"
)
```
👉 Bóc tên file, giữ lại thư mục:

```
D:\Automation\Automation 02\utils
```

🔹 os.path.dirname(...) (lần 2)

```
os.path.dirname(
    "D:\Automation\Automation 02\utils"
)
```
👉 Đi lên 1 cấp nữa:

```
D:\Automation\Automation 02
```
📌 Đây chính là root project<br>

### Ghép với testsetting.json


```
os.path.join(
    "D:\Automation\Automation 02",
    "testsetting.json"
)
```

👉 Kết quả cuối cùng:

```
D:\Automation\Automation 02\testsetting.json
```

🎯 ĐÚNG file config cần đọc

### Viết lại gọn hơn (cho dễ hiểu)


```
current_file = os.path.abspath(__file__)
utils_dir = os.path.dirname(current_file)
project_root = os.path.dirname(utils_dir)

config_path = os.path.join(project_root, "testsetting.json")
```
👉 Logic y hệt, dễ debug hơn


### Tóm tắt cực ngắn (ghi nhớ)

Hàm | Ý nghĩa
-- | --
__file__ | File hiện tại
abspath() | Đường dẫn tuyệt đối
dirname() | Lấy thư mục cha
dirname() x2 | Đi lên 2 cấp
join() | Ghép path an toàn

## 🔟 Giải thích ConfigReader._config = json.load(config_file)

### 🍄Dòng code đó làm gì

```
ConfigReader._config = json.load(config_file)
```
👉 Đọc nội dung file testsetting.json và lưu vào biến _config dưới dạng Python dictionary

### 🍄Bóc tách từng phần

🔹 config_file

```
with open(config_path, 'r') as config_file:
```

👉 config_file là:<br>
- File object
- Trỏ tới file testsetting.json
- Đang ở read mode
<br>
🔹 json.load(config_file)<br>
👉 Hàm này:<br>
- Đọc toàn bộ nội dung file JSON
- Parse (chuyển đổi) JSON → Python object <br>
📌 Với file của bạn:

```
{
  "base_url": "https://opensource-demo.orangehrmlive.com",
  "credentials": {
    "username": "Admin",
    "password": "admin123"
  },
  "timeouts": {
    "implicit": 10,
    "page_load": 30
  }
}
```

➡️ Sau json.load() bạn sẽ có:

```
{
  "base_url": "https://opensource-demo.orangehrmlive.com",
  "credentials": {
    "username": "Admin",
    "password": "admin123"
  },
  "timeouts": {
    "implicit": 10,
    "page_load": 30
  }
}
```
📌 Kiểu dữ liệu: dict<br>
<br>
🔹 ConfigReader._config = ...<br>
👉 Gán dictionary này cho biến:

```
ConfigReader._config
```
📌 Đây là class variable, không phải instance variable

### 🍄Vì sao dùng _config là class variable?


❓ Nếu không dùng class variable thì sao?<br>
❌ Cách kém:<br>

```
config = json.load(config_file)
```

👉 Mỗi lần gọi lại:<br>
- Phải đọc file lại
- Tốn I/O
- Không nhất quán

✅ Dùng class variable<br>

```
ConfigReader._config
```

👉 Nghĩa là:
- Chỉ đọc file 1 lần
- Mọi nơi dùng chung
- Nhẹ, nhanh, ổn định
📌 Đây là Singleton cache

### 🍄Luồng chạy thực tế (rất quan trọng)

```
Lần 1 gọi get_base_url()
   ↓
load_config()
   ↓
_config == None → TRUE
   ↓
json.load() → đọc file
   ↓
_config = { ... }
   ↓
return _config
```

```
Lần 2 gọi get_username()
   ↓
load_config()
   ↓
_config != None → SKIP đọc file
   ↓
return _config
```

📌 File chỉ đọc 1 lần duy nhất

### 🍄So sánh dễ hiểu (ví dụ đời thường)

- testsetting.json = cuốn sổ tay
- json.load() = đọc sổ
- _config = ghi nhớ trong đầu
- Lần sau khỏi đọc lại sổ 😄


### 🍄Câu phỏng vấn hay gặp

❓ json.load() khác gì json.loads()? <br>
👉 Trả lời chuẩn:<br>
- json.load(file) → đọc từ file
- json.loads(string) → đọc từ chuỗi

### 🍄Tóm tắt cực ngắn (bạn chỉ cần nhớ dòng này)

- json.load(config_file) → JSON ➜ Python dict
- _config → cache dùng chung cho toàn framework





