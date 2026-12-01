# Loyiha qoidalari (Claude uchun)

## Loyiha haqida
- Nima: <bir jumlada loyiha nima qiladi>
- Stack: Python 3.12, <FastAPI / aiogram / ...>
- Ishga tushirish: `<buyruq>`
- Testlar: `pytest -q`
- Lint: `ruff check .`

## Ishlash tartibi
1. Kod yozishdan oldin: maqsad, cheklov va "tayyor" mezonini 2-3 qatorda yoz.
2. Prompt noaniq bo'lsa (maqsad yoki "tayyor" mezoni yo'q) — `aniqla` skill tartibida ishla:
   avval kontekstni o'zing o'qi, keyin ko'pi bilan 3 ta savol (tavsiyang bilan), keyin reja va tasdiq.
   Prompt aniq bo'lsa — savolsiz, to'g'ri ishla.
3. Katta vazifani parallel bo'laklarga bo'l va subagentlardan foydalan:
   - `researcher` — hujjat/kutubxona/versiyalarni tekshirish
   - `tester` — test yozish va ishga tushirish
   - `reviewer` — tayyor kodni tekshirish (har bir katta o'zgarishdan keyin)
   - `ui-reviewer` — interfeysni brauzerda skrinshot bilan tekshirish
   - `llm-evaluator` — LLM javoblari sifatini test to'plami bilan o'lchash
4. Testlar o'tmaguncha "tayyor" dema. Natijani haqiqiy chiqish bilan ko'rsat.

## Sifat darvozasi ("tayyor" deyishdan oldin hammasi o'tishi shart)
1. `pytest -q` — barcha testlar o'tadi
2. `ruff check .` — lint xatosiz
3. `reviewer` agenti — KRITIK topilma yo'q
4. UI o'zgargan bo'lsa: `ui-reviewer` agenti — telefon va kompyuter skrinshotlari tekshirilgan
Bittasi o'tmasa — tuzat va qaytadan tekshir. Natijani haqiqiy chiqish bilan ko'rsat.

## Dizayn qoidalari
- Avval telefon o'lchami (mobile-first), keyin kompyuter.
- Ranglar, oraliqlar, shriftlar bitta joyda (CSS o'zgaruvchilar / theme) belgilanadi.
- Har bir ekranda: bo'sh holat, yuklanish holati, xato xabari bo'lishi shart.
- Kontrast va o'qilishi: WCAG AA darajasi.

## Avtomatik tekshiruv (hook)
- Har bir `.py` fayl o'zgarganda `ruff` o'zi ishlaydi: kodni formatlaydi va oddiy xatolarni tuzatadi.
- Ruff tuzata olmagan xato chiqsa — sen darhol tuzatasan, keyin davom etasan.

## Kod qoidalari
- Sirlar (token, API key) faqat `.env` da; `.env` git'ga tushmaydi.
- Kichik funksiyalar, aniq nomlar, type hint'lar.
- Har bir yangi funksiya uchun kamida bitta test.

## Muloqot
- Javoblar o'zbek tilida (lotin). Texnik atamalar inglizcha, birinchi marta qisqa izoh bilan.
- Yangi mavzu: oddiy tilda, misol bilan. Tanish mavzu: zich va tez.
