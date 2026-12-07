# 08/10 | Deployment וניהול שינויים

> חלק מפרק [08](../08-governance.md). נוהל: [procedures/deployment-and-rollback.md](../../procedures/deployment-and-rollback.md); תבנית: [templates/deployment.md](../../templates/deployment.md).

## פרשנות ואימות
**עקרונות:**
1. **מיזוג אינו פריסה** (merge ≠ deploy): קוד ב-repository הוא `CONFIG`; רק בדיקה מול המערכת החיה הופכת לטענת `DEPLOYED`.
2. **Gate חוסם** (eval, בדיקות) הוא בקרה רק אם אי אפשר לעקוף אותו בשקט. אם יש מעקף, הוא **חייב להיות מפורש, מתועד ביומן הריצה ולא להנמיך סף גלובלי** ([case-study](../../case-studies/governance-eval-gate-waiver-made-explicit.md)).
3. **רכיב שנפרס ידנית מחוץ ל-gate** (למשל קובץ מודל סמנטי) נרשם כחריג ידוע.
4. **Rollback:** ידני אינו תכנית. נדרש image/גרסה עם תג בלתי משתנה, וגרסה שהמשתמש יכול לראות.
5. **סביבות:** stage שקיים רק בנוהג אינו מאומת ברמת תשתית; יש לאמת הפרדה.
6. **תצורת סוכנים וידע** (קבצים מקומיים) ללא git וללא rollback הם סיכון המשכיות, לא רק deployment.

### שני שיפורים מנוטרלים (`OBSERVED`)
- סקריפט סנכרון עם בידוד (ענף חדש לכל ריצה), PR, ובדיקת קוד יציאה: **בידוד ו-audit trail, לא reviewer שני**.
- מעקף שער ההערכה כקלט מפורש בתיעוד הריצה.

## מה כדאי לעשות (`RECOMMENDATION`)
Required checks; tag גרסה גלוי; circuit breaker או מנגנון rollback בלחיצה; הפרדת סביבות מאומתת; תצורת סוכנים תחת בקרת גרסאות עם גיבוי.

## UNKNOWN
- האם הפרדת stage/prod קיימת ברמת תשתית: יש לאמת.
- שיעור הפריסות שעקפו gate: כדאי למדוד.
