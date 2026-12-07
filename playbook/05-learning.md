# 05 | משוב ולמידה מתמשכת (Report Failure)

> הפרק מבחין בין דיווח כשל ללולאת למידה. Gotchas Book הוא מונח של הקיט הציבורי ולא למידה אוטומטית; הודעה למשתמש היא נוהג אישי; אין סגירה אכופה ואין regression אוטומטי ברמת הסוכן. הנחת "מאות כשלים בשבוע" **שגויה**.
> תת-פרקים: [01 מקורות והתפתחות](05-learning/01-origins-and-evolution.md) | [02 טקסונומיית כשלים](05-learning/02-failure-taxonomy.md) | [03 אנטומיה לפי ממשק](05-learning/03-anatomy-by-interface.md) | [04 נפח ומדידה](05-learning/04-volume-and-measurement.md) | [05 מעקב כשלים בכרטיסים](05-learning/05-jira-workflow.md) | [06 Containment מול remediation](05-learning/06-containment-vs-remediation.md) | [07 Gotchas Book](05-learning/07-gotchas-book.md) | [08 סגירת מעגל](05-learning/08-closing-the-loop.md) | [09 מי מנטר את המנטר](05-learning/09-monitor-the-monitor.md) | [10 שיפור מתמיד](05-learning/10-continuous-improvement.md)

## 1. פילוסופיה והנמקה

### עמדת המחברת
> "אני לא רוצה רק לסגור טיקט. אני רוצה להבין מה גרם לבעיה, לתקן את השורש, לבדוק שוב את השאלה המקורית ולוודא שהידע נשמר במקום הנכון. אני גם חוזרת למשתמש כחלק מהעבודה שלי. זה לא אומר שכל השלבים האלה נאכפים אוטומטית."

> "אני מעדיפה שהיא תבהיר את השאלה או תגיד שהיא לא יודעת מאשר שתיתן תשובה שעלולה להיות שגויה."

### פרשנות ואימות
העיקרון (`TESTIMONY`, נתמך מקצועית): **דיווח כשל אינו לולאת למידה.** לולאה סגורה דורשת שורש, תיקון או containment, בדיקה חוזרת של השאלה המקורית, regression, עדכון צרכני הידע, חזרה למשתמש ומעקב. בפועל, רוב השלבים הם נוהג אישי; מעטים ממומשים ונאכפים.

## 2. הבעיה העסקית
סוכן דאטה נכשל בדרכים שונות: חריגה טכנית, סירוב, תשובה שגויה, ידע חסר. בלי מנגנון, כשלים נתפסים רק ידנית ונופלים בשקט. המטרה המוצהרת של הפרויקט: "אף שאלה שנכשלה לא נזרקת בשקט".

## 3. מתודולוגיה והתפתחותה
המנגנון התפתח בהדרגה: הודעה פרטית לבעלת הדאטה, אחר כך יצירת כרטיס עבודה אוטומטי, אחר כך חיתוך טענות שווא ("העברתי לצוות") ורשימת נושאים שאינם ניתנים למענה. תוכננו ולא נבנו: דגל בטבלת eval, עבודה מתוזמנת, מנגנון סגירה; לא נוספו מעולם: dedup והודעה אחרי פתרון. פרטים: [01](05-learning/01-origins-and-evolution.md).

## 4. דפוסי מימוש (עם תוויות)
| רכיב | מצב | תווית |
|---|---|---|
| הודעה פרטית + כרטיס עבודה אוטומטי בכשל | Slack | CONFIG, נצפה בכרטיסים |
| Web/MCP | כרטיס רק ב-low-confidence; שאר הקטגוריות לא נרשמות | CONFIG |
| תשובה שגויה שדווחה על ידי משתמש | אין נתיב | CONFIG |
| Dedup | אין | CONFIG |
| הודעה למשתמש אחרי פתרון | אין מנגנון; נוהג אישי | CONVENTION |
| נתיב not-answerable דטרמיניסטי (מושגים מוצהרים) | Slack+Web, לא MCP | CONFIG + נצפה |
| Definition of Done, closure criteria | אין | — |
| ניטור recurrence | אין | — |
| Regression ברמת הסוכן | אין באף מקרה | — |

פירוט: [03](05-learning/03-anatomy-by-interface.md), [06](05-learning/06-containment-vs-remediation.md).

## 5. תהליכי עבודה
[procedures/failure-triage.md](../procedures/failure-triage.md) → [failure-closure-checklist.md](../procedures/failure-closure-checklist.md). תבניות: [failure-report](../templates/failure-report.md), [failure-review-monthly](../templates/failure-review-monthly.md). תיעדוף ושיקול דעת: נוהג אישי (`CONVENTION`).

## 6. החלטות ו-trade-offs
[ADR-L01 שיקוף כשל בלי מסלול אחד](../decisions/ADR-L01-report-failure-not-learning-loop.md) | [ADR-L02 Containment צר מול תיקון](../decisions/ADR-L02-containment-before-remediation.md) | [ADR-L03 שוויון ממשקים בדיווח](../decisions/ADR-L03-interface-parity-in-reporting.md) | [ADR-L07 סגירה = עדות](../decisions/ADR-L07-closure-requires-evidence.md) | [ADR-L08 ניטור מנגנון הדיווח](../decisions/ADR-L08-monitor-the-monitor.md).

## 7. דוגמאות ו-case studies
חמישה מחזורי חיים (מנוטרלים), מסומנים בשלבים חסרים: [סגור](../case-studies/learning-01-closed-loop.md) | [חוזר](../case-studies/learning-02-recurring-failure.md) | [סירוב לגיטימי](../case-studies/learning-03-legitimate-refusal.md) | [הדיווח נכשל](../case-studies/learning-04-reporting-itself-failed.md) | [נדחה במכוון](../case-studies/learning-05-deferred-known-issue.md).

## 8. טעויות ולקחים
1. הנחה שיש "מאות כשלים בשבוע": לא נמצא מקור. הנפח הנצפה הוא בודדים בשבוע בלוג חלקי.
2. סגירת כרטיס נתפסה כסגירת מעגל. כרטיסים נפתחו מחדש, נסגרו בטרם עת, ושגיאה חזרה.
3. מנגנון הדיווח נכשל בעצמו ונשאר לא מנוטר זמן ממושך.
4. תיעוד כלל בקובץ לא הפך אותו לכלל שהסוכן מקיים.
5. 👎 משתמש הוא מונה בגיליון בלי הסלמה, אך התשובה למשתמש מרמזת "אמשיך להשתפר".
6. "הייתי בונה את מנגנון המשוב מוקדם יותר": המנגנון נבנה חודשים אחרי הבטא.

## 9. מה עבד ומה לא
**עבד:** אי-שתיקה של הכשל ב-Slack; בדיקה חוזרת ידנית מלאה של שאלות מקור במקרה אחד (בשני ממשקים, עם בקרות שליליות); חיתוך טענות שווא ככלל דטרמיניסטי; eval שתפס תיקון שגרם לרגרסיה לפני שנשאר חי (בדיקת SQL ייחוס מול טווח, לא בדיקת הסוכן).
**לא עבד:** dedup, הודעה למשתמש, ניטור recurrence, ניטור המנגנון, כיסוי Web/MCP.

## 10. מגבלות
אין מדידת דיוק לפני/אחרי. אין שיעור כשל כולל. אין שיעור שגיאות אמיתי. אין ראיה לשינוי באמון. בדיקת הבריאות של המנגנון רצה פעם אחת בלבד בתהליך אחד. Containment ממומש בנתיב צר אחד.

## 11. שיפורים מומלצים (`RECOMMENDATION`)
סכמת דיווח אחת לכל הממשקים; dedup בסיסי; התראה על כישלון יצירת כרטיס; containment דטרמיניסטי לנושאים ידועים עם בעלים ותפוגה; Definition of Done כתוב; regression ברמת סוכן; חלון ניטור recurrence; הודעה למשתמש (אוטומטית כשאפשר); ספר Gotchas עם owner וסטטוס.

## 12. תבניות, צ'קליסטים והנחיה
[failure-report](../templates/failure-report.md) | [failure-review-monthly](../templates/failure-review-monthly.md) | [failure-triage](../procedures/failure-triage.md) | [failure-closure-checklist](../procedures/failure-closure-checklist.md) | [gotcha](../templates/gotcha.md)

## UNKNOWN / שאלות פתוחות
1. האם ה-Web הפרוס כולל `report_failure` והאם בדיקת הבריאות רצה גם בו. `UNKNOWN`.
2. תחילת תקלת הדיווח; האם התקופה בלי כרטיסים נבעה מהתקלה. `UNKNOWN`.
3. האם החזרה למשתמש מתבצעת בפועל בכל מקרה (אי-עדות אינה עדות).
4. האם עבודת הזיכרון הלילית לוכדת לקחים. `UNKNOWN`.
