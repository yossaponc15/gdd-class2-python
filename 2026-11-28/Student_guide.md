# 📘 Student Guide — 28 พ.ย. 2026: Level 20–25

> ตัวอย่างในนี้เป็นเรื่อง **ห้องสมุด** คนละเรื่องกับโจทย์ ดูท่าแล้วเอาไปปรับเอง

| ท่า | ใช้ที่ |
|---|:-:|
| 📋 รวบรวมปัญหา | 20 |
| 🧾 แสดงรายการ | 21 |
| 📦 แสดงผลจาก dict | 22 |
| ⌨️ รับข้อมูลแล้วส่งต่อ | 23 |
| ✅ ใช้ผลจากการเรียกครั้งเดียว | 24 |

## 📋 รวบรวมปัญหา → Level 20
```python
issues = []
if not lights_on:
    issues.append("ไฟดับ")
if seats == 0:              # if แยก ไม่ใช่ elif
    issues.append("ที่นั่งเต็ม")
```
ไม่มีปัญหาเลย ก็คือ `len(issues)` เท่ากับ 0

## 🧾 แสดงรายการ → Level 21
```python
if len(books) == 0:
    print("ชั้นว่าง")
    return                  # จบเลย
n = 1                       # นอก loop
for b in books:
    print(f"{n}: {b['title']}")
    n += 1
```

## 📦 แสดงผลจาก dict → Level 22
```python
info = library_info()       # เรียกครั้งเดียว
print(f"หนังสือ {info['total']} เล่ม")
for x in info["issues"]:
    print(x)
```

## ⌨️ รับข้อมูล → Level 23
`input()` ได้ข้อความเสมอ · `float("4")` → `4.0` · `int("4.5")` → error
```python
def ask_book():
    title = input("ชื่อหนังสือ: ")
    pages = int(input("จำนวนหน้า: "))
    return make_book(title, pages)      # ให้อีกฟังก์ชันสร้าง
```

## ✅ เรียกครั้งเดียว → Level 24
```python
ok = borrow(book)           # ทำงาน + เก็บผล
if ok:
    print("ยืมแล้ว")
```

## 🆘 อาการที่เจอบ่อย
| อาการ | ดูตรงไหน |
|---|---|
| ได้ปัญหาแค่ข้อเดียว | ใช้ `elif` |
| เลขลำดับเป็น 1 ทุกบรรทัด | ตัวนับอยู่ใน loop |
| `SyntaxError` ใน f-string | ข้างในใช้ `'...'` |
| มีคำว่า `None` โผล่ท้าย | `print()` ครอบฟังก์ชันที่แสดงผลอยู่แล้ว |
| `could not convert string to float` | พิมพ์ตัวเลขผิด |
| cell ค้างเป็น `[*]` | กำลังรอ `input()` ให้พิมพ์แล้วกด Enter |
