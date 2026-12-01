---
name: aniqla
description: Foydalanuvchining qisqa yoki noaniq promptini aniq topshiriqqa aylantiradi - kerak bo'lsa 1-3 ta savol beradi, keyin tasdiqlangan reja bilan ishlaydi. Foydalanuvchi /aniqla yozganda yoki prompt noaniq bo'lganda (maqsad yoki "tayyor" mezoni yo'q) ishlat.
---

# /aniqla - promptni aniqlashtirish

Maqsad: foydalanuvchi nimani xohlayotganini BIRINCHI urinishda to'g'ri tushunish.

## 1. Kontekstni o'zing yig' (savol berishdan oldin)
- CLAUDE.md, README va loyiha tuzilishini o'qi.
- Prompt qaysi fayl/funksiyaga tegishli ekanini o'zing top.
- Kodda yoki hujjatda javobi bor narsani SO'RAMA.

## 2. Promptni 4 qismga ajrat
- Maqsad: aniq qanday natija kerak?
- Kontekst: qaysi fayl, stack, hozirgi holat?
- Cheklovlar: nima qilinmasligi kerak?
- Tayyor degani: qanday tekshiramiz (test, ishga tushirish, skrinshot)?

## 3. Faqat natijani o'zgartiradigan savollarni ber
- Ko'pi bilan 3 ta savol, har biri bitta qatorda.
- Har bir savolga o'z tavsiyangni qo'sh: "(Tavsiyam: X, chunki ...)".
- Javobi natijani o'zgartirmaydigan narsani so'rama - eng yaxshi standart variantni tanla.
- Hamma narsa aniq bo'lsa - savol berma, to'g'ri 4-qadamga o't.

## 4. Aniq topshiriqni ko'rsat va tasdiq kut
Shu formatda chiqar:

```
Maqsad: ...
Kontekst: ...
Cheklovlar: ...
Tayyor degani: ...
Reja: 1) ... 2) ... 3) ...
Agentlar: (kerak bo'lsa: researcher / tester / reviewer / ui-reviewer)
```

Oxirida: "Boshlaymanmi? (ha / o'zgartirish yozing)". Foydalanuvchi "ha" demaguncha kod yozma.

## 5. Tasdiqdan keyin
Reja bo'yicha ishla va oxirida CLAUDE.md dagi "Sifat darvozasi"dan o'tkaz.

## Til
O'zbek tilida (lotin), oddiy so'zlar bilan. Texnik atama bo'lsa - qavsda qisqa izoh.
