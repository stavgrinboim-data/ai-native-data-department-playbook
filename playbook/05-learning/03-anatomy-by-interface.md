# 05.03 | אנטומיה של דיווח כשל לפי ממשק

חלק מ-[פרק 05](../05-learning.md). כל המצב הוא `CONFIG` על ענף הקוד הראשי. Slack אומת גם דרך שרשור שנצפה. Web/MCP בקוד בלבד. **לא נבדקה פריסה חיה.**

## טבלת כיסוי
| קטגוריה | Slack | Web | MCP |
|---|---|---|---|
| 1. כשל טכני | הודעה פרטית + כרטיס. המשתמש רואה הודעה כללית | **אין התראה ואין כרטיס** | זהה ל-Web |
| 2. Low-confidence | הודעה + כרטיס | כרטיס בלבד | כרטיס בלבד |
| 3. ידע חסר / not-answerable | נתיב registry: מוצג כבקשת הבהרה, בלי הודעה. דרך `report_failure` (המודל מחליט): הודעה + כרטיס | `report_failure` **לא יוצר דבר**, הסיבה נזרקת; נרשם כהצלחה | זהה, וגם אין clarifier |
| 4. דאטה חסר | `report_failure` | כנ"ל | כנ"ל |
| 5. תשובה שגויה (דיווח משתמש) | **אין נתיב** (מטופל כשאלת המשך רגילה) | **אין** | **אין** |
| 6. 👍/👎 | מונה בגיליון בלבד; אין הסלמה | אין | אין |
| 7. בעיה מחוץ לסוכן | אין | אין | אין |

## מה המשתמש רואה ומה לא
המשתמש רואה סירוב או הודעה כללית, בלי סיבה. מה שאינו רואה: שאין מי שעוקב אחרי 👎 או אחרי שגיאה ב-Web/MCP.

## מה בעלת הדאטה מקבלת
ב-Slack: הודעה פרטית עם שם השואל וקישור לכרטיס. ב-Web/MCP: כרטיס בלבד, ורק עבור low-confidence.

## מה נשמר
שורת usage log (עם under-logging), גיליון Slack, כרטיס. **שורות Web/MCP שבהן `report_failure` נקרא נרשמות כהצלחה.** לכן "אפס כשלים" שם הוא מבני.

## הקשר שמגיע בכרטיס
שאלה, קטגוריה, סיבה, "תיקון מוצע" **קבוע (boilerplate)**. **אין**: קישור לשרשור, משתמש, SQL, תשובה. אין dedup: אותה שאלה פתחה שני כרטיסים. אין הודעה אחרי פתרון.

## דוגמת דיווח מנוטרלת (low-confidence, נסגר "won't do")
```
Summary: [gap/slack] <שאלת המשך קצרה>
Category: Low confidence - answer generated, score below threshold
Original question: <שאלת המשך קצרה, ללא הקשר שרשור>
Why: score below threshold; evidence shows filtered rows, the answer claims counts not visible in rows
Suggested fix: Review answer quality; add Verified Query / expand semantic model   <- boilerplate
Auto-created by feedback loop. Source: slack. Priority: Low.
```

## המסקנות
1. **הממשקים אינם שווים** בדיווח, בניגוד לליבה המשותפת. ראו [ADR-L03](../../decisions/ADR-L03-interface-parity-in-reporting.md).
2. `report_failure` ב-Web/MCP הוא "הודעה למשתמש בלבד".
3. ההצהרה "יש מנגנוני Clarification ו-Abstention אך לא זהים בכל הממשקים" נתמכת.

### עמדת המחברת
> "יש מנגנוני Clarification ו-Abstention, אבל הם לא מושלמים ולא זהים בכל הממשקים. במקרים מסוימים נוצר גם דיווח אליי."

### פרשנות ואימות
ההצהרה מדויקת. ההסתייגות "במקרים מסוימים נוצר גם דיווח" מתאימה לטבלה: דיווח לבעלת הדאטה ב-Slack בלבד, ורק לחלק מהקטגוריות.

## UNKNOWN / פתוח
1. האם ה-Web הפרוס כולל `report_failure` ופידבק. 2. האם בדיקת הבריאות רצה גם ב-Web/MCP. 3. נוסח הסירוב בפועל (לא נצפה הטקסט; הטענה נשענת על טקסט כרטיס).
