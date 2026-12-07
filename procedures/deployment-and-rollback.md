# Deployment and rollback

> `RECOMMENDATION`. נוהל כללי. תבנית: [deployment](../templates/deployment.md). מקושר ל-[08/10](../playbook/08-governance/10-deployment-change-management.md).

## עקרונות
1. מיזוג אינו פריסה; רק בדיקה חיה מוכיחה פריסה.
2. כל פריסה עם בעלים, גרסה, ותיעוד.
3. gate חוסם: מעקף רק מפורש ומתועד, לא הורדת סף.
4. rollback מתוכנן לפני הפריסה.

## לפני הפריסה
1. מלאו [templates/deployment.md](../templates/deployment.md).
2. זהו צרכנים ([blast-radius](../templates/blast-radius.md)).
3. בדיקות הרשאה (אין הרחבת הרשאות לא מכוונת).
4. הרצת reference tests ו-eval; תעדו כשל וסיבה. **reference tests (SQL ייחוס) אינם בדיקה של הסוכן**; בדיקה מקצה לקצה על הסוכן היא `RECOMMENDATION` .
5. אם נדרש מעקף: מלאו הצהרת waiver ([case-study](../case-studies/governance-eval-gate-waiver-made-explicit.md)): מה נכשל, למה לא קשור, מי מאשר, מתי יוסר.

## פריסה
1. פרסו בסביבת stage אם קיימת; smoke.
2. פרסו לייצור עם תג גרסה בלתי משתנה.
3. smoke test מול המערכת החיה (שאלה ידועה, בדיקת זהות, בדיקת חסימה).
4. עקבו אחרי ניטור חלון קצוב.

## Rollback
1. תנאי טריגר (שגיאות, כשל smoke, איכות).
2. פעולה: חזרה לגרסה קודמת מתויגת; מי מבצע; כמה זמן.
3. אימות: smoke אחרי rollback.
4. תיעוד: [incident-review](../templates/incident-review.md) אם הייתה השפעה.

## רכיבים שמחוץ ל-gate (רשמו כחריג ידוע)
קבצי מודל, תצורת סוכנים, ידע מקומי, ג'ובים. לכל אחד: איך משחזרים.

## אחרי
רשומת פריסה (גרסה, בדיקות, חריגים, בעלים) ופעולות המשך.

## UNKNOWN
- זמני rollback יעד: לא נקבעו.
