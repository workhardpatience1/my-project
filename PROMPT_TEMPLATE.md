# Kuchli prompt shabloni

```
Maqsad: <nima qilinishi kerak — bitta aniq natija>
Kontekst: <qaysi fayl/papka, stack, hozir nima bor>
Cheklovlar: <nima qilmaslik kerak, qaysi kutubxona ishlatilsin>
Tayyor degani: <qanday tekshiramiz: test o'tadi / bot javob beradi / sahifa ochiladi>
Agentlar: <ixtiyoriy: "researcher bilan avval tekshir, keyin tester va reviewer ishlat">
```

## Misol — yomon
> telegram bot qil

## Misol — yaxshi
```
Maqsad: aiogram 3 da /start va /help buyruqlariga javob beradigan echo bot.
Kontekst: bo'sh repo, Python 3.12.
Cheklovlar: token faqat .env dan o'qilsin; polling ishlatilsin (webhook emas).
Tayyor degani: pytest testlari o'tadi, `python bot.py` xatosiz ishga tushadi.
Agentlar: researcher aiogram'ning joriy versiyasini tekshirsin; oxirida tester va reviewer ishlat.
```
