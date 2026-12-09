# 7-laboratoriya ishi

## Loyiha haqida

Ushbu laboratoriya ishida 5-laboratoriyada tanlagan loyihamni davom ettirdim. Bu safar tizimning qanday ishlashi va foydalanuvchilar o‘rtasidagi jarayonlarni UML diagrammalari orqali ko‘rsatdim.

## 1. Use Case diagrammasi

Ushbu diagrammada tizimdan foydalanuvchilar va ular bajarishi mumkin bo‘lgan asosiy vazifalar ko‘rsatilgan.

## 2. Use Case tavsifi

**Use Case nomi:** Qabulga yozilish

**Actors:** Bemor (asosiy actor), Telegram xizmati (tashqi actor).

**Precondition:** Bemor tizimdan foydalanish imkoniyatiga ega bo‘lishi va qabulga yozilish uchun kerakli ma’lumotlarni kiritishi kerak.

**Main flow:**
1. Bemor tizimga kiradi.
2. Bemor o‘ziga kerakli shifokorni tanlaydi.
3. Tizim tanlangan shifokorning bo‘sh vaqtlarini ko‘rsatadi.
4. Bemor o‘ziga mos vaqtni tanlaydi.
5. Tizim tanlangan vaqtni tekshiradi va qabulni saqlaydi.

**Alternative flow:**

4a. Agar tanlangan vaqt boshqa bemor tomonidan band qilingan bo‘lsa, tizim bu haqda xabar beradi va bemordan boshqa vaqtni tanlashni so‘raydi.

**Postcondition:** Qabul ma’lumotlari tizimda saqlanadi. Bemorning qabul vaqti belgilangan bo‘ladi.

## 3. Sequence diagrammasi

Ushbu diagrammada bemor qabulga yozilayotganda tizimdagi obyektlar qanday ketma-ketlikda ishlashi ko‘rsatilgan.

## 4. Message → Class.method

Bu bo‘limda sequence diagrammasidagi xabarlar va ularni qabul qiluvchi klasslarning metodlari ko‘rsatiladi.

| Xabar | Class.method |
|---|---|
| O‘z loyihamdagi xabar | Tegishli klass.metod |

## 5. State Machine diagrammasi

Bu diagrammada qabulning yaratilishidan boshlab yakunlanishigacha bo‘lgan holatlari ko‘rsatiladi.

## 6. Ruxsat etilmagan o'tishlar

| State | Event |
|---|---|
| O‘z diagrammamdagi holat | Ruxsat etilmagan hodisa |
| O‘z diagrammamdagi holat | Ruxsat etilmagan hodisa |

## 7. State Machine natijalari

Bu bo‘limda `state_machine.py` dasturini ishga tushirish natijalari yoziladi.

- To‘g‘ri o'tish natijasi: o‘z dasturim natijasi.
- Noto‘g‘ri o'tish natijasi: o‘z dasturim qaytargan ValueError.

## 8. Xulosa

Laboratoriya ishini bajarish davomida UML diagrammalari bilan ishladim. Use Case, Sequence va State Machine diagrammalarini bir-biriga bog‘lashni mashq qildim. Shuningdek, obyekt holatlarini Python orqali tekshirishni o‘rgandim.