# 02.2 · Elsa: מאב טיפוס לפרודקשן

> תת-קובץ של [02-platform.md](../02-platform.md) · v0.2
> התאריכים הוסרו בכוונה; מוצגים סדר ושלבים. "היה קיים עד" = תאריך יצירת קובץ, לא תאריך יצירה.

## שלב 0: הכנה אישית
- OBSERVED: skills אישיים, ובוט מקומי עם Slack Socket Mode ו-Claude מעל ה-warehouse.
- TESTIMONY: "התחלתי עם סוכן אישי שכבר הכיר את העבודה שלי".
- UNKNOWN: האם הבוט המקומי הוא שם קודם של אפליקציית Slack או בוט נפרד. הקוד הראשון לא נשמר (התיקייה נמחקה, בלי git remote במשך כעשרה שבועות).
- חשוב: סקריפט הבוט שנמצא בתיקיית ה-skill הוא **צילום מאוחר**, לא הקוד המקורי.

## שלב 1: ערוץ, בוט, בטא
- OBSERVED (Slack): תוך דקות ספורות מיצירת הערוץ הבוט הצטרף, ותשובה ראשונה (שגויה בתאריך) הגיעה בתוך כחצי שעה. יוצרת הערוץ היא המשתמשת הראשונה: "Be your agent's first user".
- למחרת: קבוצה קטנה של עובדים הצטרפה, הודעת בטא ("guinea pigs", בקשה ל-👍/👎 ולדיווח שגיאות), ו-mention-only בבקשת משתמש בטא.
- גרסה חיה כללה כבר: clarifier, ייצוא ל-Google Sheets, דיווח כשל; ללא Cortex.

## שלב 2: מה הגרסה הראשונה הייתה
CONFIG (צילום מאוחר): כלי אחד (הרצת שאילתה), Claude כותב SQL, מספר קריאות מוגבל, system prompt סטטי של כ-120 שורות (סכימה בכתב יד לכ-20 אובייקטים, כללי זמן, הגדרת משתמשים פנימיים, הגדרת activation), בלי context files ובלי clarifier. **הידע לא "הונגש": הועתק ידנית** מ-skill; לא נמצא מנגנון סנכרון.
**תיקון:** "הנגשתי את כל הידע המתועד" ← "העתקתי ידנית לפרומפט סטטי".

## שלב 3: השקה
- אחרי חודשיים-שלושה מהבוט הראשון, השקה לקבוצה רחבה יותר. אחרי ההשקה: בעיקר חיפוש חשבון לפי שם, מעט משתמשים חוזרים, וניסיונות גבול תוך שבוע.
- הודעה כשהמארח המקומי לא זמין ("she's local, answers will come once I'm back") המחישה את מחיר התלות במחשב אישי.

## שלב 4: Cortex Analyst ואירוח בענן
- ראו [04-build-vs-buy-and-cortex](04-build-vs-buy-and-cortex.md) ו-[06-infrastructure-evolution](06-infrastructure-evolution.md).
- תשובה מהבוט בענן, ואחריה הכרזה: "Elsa is now running on AWS instead of my Mac, 24/7".

## שלב 5: ריבוי ממשקים ויבוא הנדסה
- web API על EC2 ו-brain משותף ("shared intelligence module"); בהמשך תשתית כקוד, ייבוא monorepo, OIDC, רשימת מורשים לנתוני הכנסות. ראו [03-surfaces](03-surfaces-slack-web-mcp.md).

## שלב 6: בקרות אחרי שהמערכת כבר פעלה
מנגנונים שנוספו (רמת מנגנון): eval corpus ו-gate, provenance footer, confidence gate, `core` משותף, טיקט אוטומטי לכשלים, finance gate, PII gate, DM-only לנתונים רגישים, SQL guard משותף, SELECT-only, CODEOWNERS. **"הופעל" ≠ "בשל": שעות עד הענן, חודשים עד שבקרות בקוד.** ראו [case-study](../../case-studies/platform-go-live-vs-production-ready.md).

## שלב 7: איחוד וצמצום
- unification, ביטול ה-fork של ה-web, מחיקת העותק המקומי, שדרוג מודל, registry מדדים. ראו [fork-drift](../../case-studies/platform-fork-drift.md).

## מה לא היה בהתחלה (OBSERVED)
Cortex, HTML reports, prompt cache, footer, confidence gate, `core` משותף, שערי finance/PII/cost, SQL guard, eval, org-context, web ו-MCP.

## קבוצות Foundations (פרשנות)
- **לאב-טיפוס:** ערוץ שאלות; מודל עם כלי SQL; קריאה במחסן; פרומפט עם סכמה וכללים; בטא קטנה; דרך לראות כשלונות.
- **למוצר אמין:** הגדרות עסקיות מנוהלות; בקרות בקוד על כל נתיב; בדיקות שמודדות את הסוכן + בקרה חיובית; ליבה אחת; אירוח מחוץ ללפטופ; ניטור והתראות; זהות והרשאות; לוג שימוש; ניתוב כשלונות לבעלים.
- **ספציפי לסביבה:** Cortex Analyst/Snowflake, ספק זהות, פיצול Fargate/EC2, Google Sheets כלוג.

## UNKNOWN
- מתי בדיוק התקבלה ההחלטה למעבר לענן ומה הפעיל מחדש את המארח המקומי.
