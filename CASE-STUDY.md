# ⭐Remove products from cart


## 🎯 1. Idea chính của bài toán

###  🧠 Problem

* Cart có **N sản phẩm** <br>
* Mỗi sản phẩm có 1 nút **Remove** <br>
* Sau mỗi lần click **Remove** → DOM thay đổi <br>

###  💡 Solution mindset

👉 Không được:

```python
for btn in buttons:
    btn.click()
```

👉 Vì: <br>

* DOM thay đổi → list cũ bị invalid → 💥 `StaleElementReferenceException`

---

### ✅ Cách đúng

```python
while True:
    buttons = find_elements()

    if not buttons:
        break

    buttons[0].click()
```

👉 Ý tưởng: <br>

> Mỗi lần chỉ xử lý **1 element → refresh DOM → xử lý tiếp**

---

## 🔁 2. Pattern quan trọng: Dynamic DOM Handling

###  🔥 Pattern bạn đã dùng

```python
while True:
    elements = driver.find_elements(...)

    if not elements:
        break

    elements[0].click()
```

👉 Đây là pattern cực kỳ quan trọng trong automation:

| Pattern               | Dùng khi              |
| --------------------- | --------------------- |
| while + find_elements | DOM thay đổi liên tục |
| xử lý từng phần tử    | tránh stale element   |

---

##  ⏳ 3. Synchronization (WebDriverWait)

###  ❌ Code chưa tối ưu

```python
buttons[0].click()
```

👉 có thể fail vì: <br>

* element chưa clickable <br>
* DOM chưa update

---

###  ✅ Version chuẩn

```python
wait.until(EC.element_to_be_clickable(buttons[0]))
buttons[0].click()
wait.until(EC.staleness_of(buttons[0]))
```

---

###  🧠 Ý nghĩa

| Step         | Mục đích           |
| ------------ | ------------------ |
| clickable    | đảm bảo click được |
| staleness_of | đợi DOM update     |

---

##  🧩 4. Locator Strategy

###  ✅ Locator tốt nhất

```python
//button[contains(@data-test,'remove')]
```

👉 vì: <br>

* `data-test` ổn định <br>
* không phụ thuộc UI

---

###  ❌ Tránh

```python
//button[text()='Remove']
```

👉 dễ gãy khi: <br>

* đổi ngôn ngữ <br>
* đổi text

---

##  🔄 5. Loop control logic

###  🧠 `while True`

```python
while True:
```

👉 loop vô hạn → cần `break`

---

###  🛑 Điều kiện dừng

```python
if not buttons:
    break
```

👉 nghĩa là: <br>

> Không còn sản phẩm → dừng

---

##  ⚠️ 6. Common Errors (rất quan trọng)

###  💥 1. StaleElementReferenceException

Nguyên nhân: <br>

* DOM thay đổi sau click <br>

Fix: <br>
✔ dùng `while + find_elements` <br>
✔ dùng `staleness_of`

---

###  💥 2. ElementNotInteractableException

Nguyên nhân:<br>

* element bị che / chưa sẵn sàng <br>

Fix: <br>
✔ `WebDriverWait` <br>
✔ `element_to_be_clickable`

---

###  💥 3. Click nhanh quá

Fix: <br>
✔ wait DOM update (`staleness_of`)

---

##  🧪 7. Assertion strategy

###  ✅ Check sau khi remove

```python
assert len(cart_page.find_remove_buttons()) == 0
```

👉 verify: <br>

* không còn sản phẩm

---

###  💡 Alternative

```python
assert not cart_page.find_remove_buttons()
```

👉 gọn hơn

---

##  🧱 8. POM Design

###  ✅ Trong CartPage

```python
self.remove_buttons = (By.XPATH, "//button[contains(@data-test,'remove')]")
```

---

### ✅ Method

```python
def remove_all_products(self):
    while True:
        buttons = self.driver.find_elements(*self.remove_buttons)

        if not buttons:
            break

        buttons[0].click()
```

---

###  🧠 Best practice

| Rule                      | Ý nghĩa     |
| ------------------------- | ----------- |
| Locator riêng             | dễ maintain |
| Method rõ ràng            | reusable    |
| Không hardcode logic test | clean POM   |

---

##  🧹 9. Test Design

###  ✅ Test của bạn

```python
inventory_page.add_products_to_cart(4)
cart_page.remove_all_products_from_cart()
assert len(cart_page.find_remove_buttons()) == 0
```

👉 Flow chuẩn: <br>

1. Setup data <br>
2. Action <br>
3. Verify <br>

---

##  🛑 10. Không dùng sleep()

###  ❌

```python
sleep(3)
```

###  ✅

```python
WebDriverWait(...)
```

---

##  🧠 11. Key Takeaways (QUAN TRỌNG NHẤT)

👉 Sau case này bạn cần nhớ:

---

###  🔥 1. DOM thay đổi → không reuse element

---

###  🔥 2. Luôn dùng:

```python
find_elements → loop → xử lý từng cái
```

---

###  🔥 3. Wait đúng cách:

* clickable
* staleness_of

---

###  🔥 4. Locator ưu tiên:

```
data-test > id > class > text
```

---

###  🔥 5. Không dùng:

* for loop với element list
* sleep()
