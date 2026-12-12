# כפתור ופרח – "מה העלה מספר לנו?"

יחידת לימוד רספונסיבית בעברית למשתלת כפתור ופרח (קורס תכנות 3, קבוצה 15).

- `index.html` – העמוד
- `css/style.css` – כל ה-CSS של האתר
- `js/main.js` – ה-JavaScript של האתר
- `js/SCORM_API_wrapper.js` – חיבור ל-SCORM 1.2 (pipwerks)
- `images/` – תמונות, וגם `favicon.svg` (הסמל בלשונית הדפדפן)
- `videos/` – סרטונים (בטלפון מוצגים שני הסרטונים במקום התוכן של "גורמים לפגיעה בצמח"; במחשב רק "איך שומרים על צמח בריא"). בשני הסרטונים הכתוביות צרובות בתמונה, ומתחת לכל סרטון יש תמליל כטקסט חי שנפתח בלחיצה (Collapse של Bootstrap)
- `imsmanifest.xml` – מניפסט חבילת SCORM 1.2
- `ai-usage-log.md` – נספח תיעוד השימוש ב-AI
- `copyright.md` – דוח זכויות יוצרים וקרדיטים
- `TESTING.md` – מדריך בדיקות ידניות: מה לבדוק, מה אמור לקרות ומה עושים כשיש תקלה
- `qa/` – טבלת ה-QA (Word ו-PDF)
- `prompts/` – הפרומפטים ששימשו ליצירת הסרטונים בעזרת AI (מתועדים בנספח ה-AI)
- קובצי PDF של הנספחים (`ai-usage-log.pdf`, `copyright.pdf`) – גרסאות להגשה של קובצי ה-md

חבילת ה-ZIP ל-LMS כוללת רק את הקבצים שרשומים ב-`imsmanifest.xml`, ובנוסף את README.

פרסום: GitHub Pages, וגם חבילת SCORM 1.2 למערכת הלמידה (Moodle).

## שלב 3: התאמה לטלפון ולשימוש מחוץ למערכת הלמידה (גרסה 2.13.0)
- מחוץ למערכת הלמידה מופיעה שורת "מצב תרגול", והציון לא נשמר בה.
- מחוץ למערכת הלמידה התשובות נשמרות בדפדפן (localStorage) ונשארות אחרי רענון. "התחלה מחדש" מוחק אותן.
- בסוף היחידה: "הורדת סיכום התשובות", קובץ HTML עם התשובות ונכון/לא נכון לכל שאלה, בלי ציון.
- מצב "ניגודיות גבוהה" לקריאה בשמש: טקסט גדול יותר, רקע לבן, טקסט שחור.
- בטלפון: כל סקשן הוא אקורדיון, "מכירים את הסימנים" היא קרוסלה בהחלקה, ושורות התשובה גדולות ללחיצה מדויקת.

## גרסה 2.14: שימוש ב-Bootstrap
- קרוסלת "מכירים את הסימנים" בטלפון בנויה מרכיב Carousel של Bootstrap.
- האקורדיון של הסקשנים בטלפון בנוי מרכיב Collapse של Bootstrap.
- שורת מצב התרגול היא alert של Bootstrap.
- התפריט (navbar), טבלת ההשוואה בטלפון (accordion), הכפתורים והטפסים כולם רכיבים של Bootstrap. הריווח והפריסה נעשים במחלקות העזר של Bootstrap.
- קוד שכתבנו בעצמנו רק במקומות שדורשים עיצוב או לוגיקה מתקדמים: כרטיסיות מתהפכות, טפט וזכוכית, תפריט צד במחשב, משחק המיון (SortableJS), שמירת תשובות, הורדת סיכום והדיווח ל-SCORM.
- ב-CSS כל הצבעים מוגדרים כמשתנים ב-`:root`. גדלים של תוכן נכתבים ב-rem. התפריט והריווח הצדדי של המלבנים נשארים ב-px, כדי שמצב "ניגודיות גבוהה" לא ימתח את סרגל הניווט, וכדי שהלוגו יישאר מיושר עם קו הטקסט.

## הרצה מקומית
פותחים את `index.html` בדפדפן (ב-Rider: לחיצה ימנית › Open In › Browser). מדריך הבדיקה נמצא בקובץ `TESTING.md`.

## ספריות חיצוניות (CDN)
Bootstrap 5.3.3 (בגרסת RTL), SortableJS 1.15.2 (גרירה במשחק המיון), Google Fonts (Heebo ו-Rubik).

## Cache-busting
בכל שינוי ב-CSS או ב-JS מעלים את מספר הגרסה (למשל `?v=2.2.0`) בקישורים שב-`index.html`.

## מקורות מידע (גרסה 2.0.0)
- Clemson University HGIC – Indoor Plants: Watering: https://hgic.clemson.edu/factsheet/indoor-plants-watering/
- UConn Home & Garden – Houseplant Watering Recommendations: https://homegarden.cahnr.uconn.edu/factsheets/houseplant-watering-recommendations
- Iowa State University Extension – Diagnosing Houseplant Problems Related to Poor Culture: https://yardandgarden.extension.iastate.edu/how-to/diagnosing-houseplant-problems-related-poor-culture
- University of Georgia Extension – Use care when moving houseplants outside: https://fieldreport.caes.uga.edu/news/use-care-when-moving-houseplants-outside-for-the-spring-summer/
