# ADR-K03: מדיניות synonyms במודל הסמנטי

- **Status:** Proposed (`RECOMMENDATION`). תיקון אחד נצפה (הסרת synonym שגוי), אך אין מדיניות כתובה.
- **תוויות:** `OBSERVED` (הסעיף Context), `RECOMMENDATION` (Decision)

## Context
כמעט כל עמודה במודל הסמנטי נושאת synonyms. הם הוזנו ידנית, בלי בדיקת סמנטיקה ובלי לולאת משוב. synonym "WAU" הוצמד לעמודה שהיא סכום מתגלגל, והסוכן החזיר ערך גבוה פי כמה. "connectors" מול "integrations" נתפס בבטא. synonym על עמודת "כניסה אחרונה" נשאר ללא אזהרה.

## Decision (מוצע)
1. **שם אחד = משמעות אחת.** synonym נוסף רק כשיש שאלה אמיתית ותשובה מצופה, ובעל עסקי אישר.
2. אסור synonym על עמודה שהיחידה/הגרעין שלה שונים מהמונח (סכום מתגלגל, מראה לזמן יצירה).
3. מונחים עמומים (active, customer, user) הולכים ל-clarifier, לא ל-synonym.
4. הוספה, שינוי או הסרה עוברים [synonym-review](../templates/synonym-review.md).
5. הסרה = שינוי משמעות → [blast-radius](../templates/blast-radius.md).
6. כל תיקון מלווה ב-Verified Query ובבדיקה **מקצה לקצה** (לא reference בלבד).
7. סקירה תקופתית של synonyms קיימים לפי סדר עדיפות (מטריקות עם הכנסות ופעילות).

## Consequences
- (+) פחות שגיאות זיהוי ישות.
- (−) מאמץ סקירה; עיכוב בהוספת מונחים.
- (−) הסקירה לא מבטיחה כל שגיאה; בלי בדיקה מקצה לקצה אין הבטחה.

## Evidence
[case: WAU](../case-studies/knowledge-wau-synonym.md), [case: last-login](../case-studies/knowledge-last-login-column.md).

## לא אומת / UNKNOWN
- מי הבעלים של סקירת synonyms.
- האם clarifier מטפל בפועל ב-"WAU" לאחר התיקון.
