# מבצע חנוכה — תמונות מההורים

כתובת להורים: https://nihul-mosad.github.io/hanuka/ · דף המנהל: https://nihul-mosad.github.io/hanuka/admin.html
מאגר: `nihul-mosad/hanuka` · תיקייה: `C:\nihul-sites\hanuka`

- `index.html` — ההורים כותבים שם ילד (וכיתה, לא חובה), בוחרים תמונה אחת או כמה, ושולחים. אפשר שוב ושוב.
- `admin.html` — כניסה עם המשתמש של תקציב המוסד. רק מנהל ראשי (`role: owner`) רואה, מוריד ומוחק.
- בלי localStorage ובלי Service Worker.

## נתונים
בפרויקט Firebase של התקציב (`nihul-budget`), באוספים נפרדים:
- `hanuka/{id}` — שם, כיתה, תמונה קטנה (`th`), זמן (`t`).
- `hanukaImg/{id}` — התמונה המלאה, מוקטנת בדפדפן ל-1400 פיקסלים (עד ~900KB).
חוקי האבטחה נמצאים ב-`C:\nihul-sites\budget\firestore.rules` (בלוק "מבצע חנוכה"): הורים יכולים רק להוסיף, לא לקרוא.
