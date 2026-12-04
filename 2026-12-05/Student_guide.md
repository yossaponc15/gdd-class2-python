# 📘 Student Guide — 5 ธ.ค. 2026: ด่าน 6 (Level 26–30)

> ตัวอย่างในนี้เป็นเรื่อง **ห้องสมุด** 📚 คนละเรื่องกับโจทย์ ดูท่าแล้วเอาไปปรับเอง

| ท่า | ใช้ที่ |
|---|:-:|
| 🚪 ตรวจก่อน แล้วค่อยเปลี่ยนข้อมูล | 26 |
| 🪆 อ่าน dict ซ้อน + เลือกข้อความจาก True/False | 27 |
| 🔀 ตัวจ่ายงาน (dispatcher) | 28 |
| 🔁 วนจนกว่าจะสั่งหยุด | 29 |
| 🧱 ประกอบโปรแกรมจากชิ้นที่มี | 30 |

## 🚪 ตรวจก่อน → Level 26
```python
def lend_book(library):
    if library["copies"] == 0:
        print("ยืมไม่ได้")
        return False                 # หยุดตรงนี้ ไม่เปลี่ยนอะไร
    library["copies"] -= 1           # ผ่านแล้วค่อยเปลี่ยน
    for card in library["cards"]:
        card["note"] = "มีการยืม"     # เปลี่ยนทุกชิ้นใน list
    return True
```

## 🪆 dict ซ้อน + เลือกข้อความ → Level 27
```python
book = {"info": {"title": "Python"}, "out": True}
print(book["info"]["title"])                 # เปิดทีละชั้น
state = "ถูกยืม" if book["out"] else "อยู่บนชั้น"
```

## 🔀 ตัวจ่ายงาน → Level 28
```python
def handle_key(key):
    if key == "b":                  # input() ได้ข้อความ เทียบกับ "..."
        print("ยืม")
    elif key == "x":
        print("ออก")
        return False                # บอกว่า "พอแล้ว"
    else:
        print("ไม่รู้จักปุ่มนี้")
    return True                     # กรณีอื่น "ทำต่อ"
```

## 🔁 วนจนกว่าจะสั่งหยุด → Level 29
```python
open_now = True
while open_now:
    key = input("ปุ่ม: ")
    open_now = handle_key(key)      # คืน False เมื่อไหร่ loop หยุด
```

## 🧱 ประกอบโปรแกรม → Level 30
ใช้ฟังก์ชันสร้างข้อมูลที่มีอยู่แล้วต่อกันทีละชิ้น **อย่าสร้าง dict ใหญ่ด้วยมือ**

## 🆘 อาการที่เจอบ่อย
| อาการ | ดูตรงไหน |
|---|---|
| ไม่พร้อมแต่ข้อมูลยังเปลี่ยน | ลืม `return False` ก่อนส่วนที่เปลี่ยนข้อมูล |
| `KeyError` ตอนอ่าน dict ซ้อน | ชื่อ key ชั้นไหนผิด ลอง `print(mission)` ดู |
| กดเมนูแล้วได้ "ไม่มีเมนู" ทุกปุ่ม | เทียบกับตัวเลข `1` แทนข้อความ `"1"` |
| loop ไม่หยุด | ไม่ได้เอาค่าที่ตัวจ่ายงานคืนมาใส่ตัวแปรธง · กด ⏹ Interrupt |
| cell ค้าง `[*]` | กำลังรอ `input()` ให้พิมพ์แล้วกด Enter |
