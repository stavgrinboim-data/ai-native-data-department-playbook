# 06.05 | חוזי תפקיד, גיוס והכשרה, zero-sum

### עמדת המחברת
**שאלה:** איך מגייסים ומכשירים סוכן חדש?

> כמו שהייתי מכשירה עובד: מגדירה תחום אחריות, נותנת את הקונטקסט, מסבירה את תהליכי העבודה והציפיות, עוברת על התוצרים ונותנת פידבק. גם פידבק חיובי חשוב כדי לשמר מה שעובד. ההבדל הוא שאני לא מניחה שבשלב מסוים הסוכן כבר לא צריך פיקוח אנושי.

### פרשנות ואימות

#### פורמט חוזה תפקיד בפועל (`CONFIG`)
| רכיב | מה קיים | תווית |
|---|---|---|
| קובץ לכל תפקיד | frontmatter (שם, תיאור עם דוגמה, מודל, `memory: project`) + בלוק CONTRACT (YAML בהערה) + גוף פרוזה | `CONFIG` |
| אחריות והחרגות | בגוף הקובץ (למשל "pure dispatcher, do not run queries"; הפרדה churn מול CS) | `POLICY` |
| Reading lists | שדה `knowledge_context` ברוב הקבצים. **טעינה אוטומטית לא אומתה** | `CONFIG`, לא `DEPLOYED` |
| Tools | הגבלת כלים נעשית בשדה `tools:` ב-frontmatter. טקסט בגוף הקובץ ("אל תריץ שאילתות") הוא הנחיה בלבד: **ההנחיה אינה גבול** | `POLICY` מול `CONFIG` |
| Output contract | חופשי + Post-Analysis Gates + Dispatch Standard | `POLICY` |
| Model | שדה `model` ב-frontmatter לפי מדיניות tiering | `CONFIG` |
| Registry | `registry.yaml` עם כללי ולידציה; **המאמת אינו קיים מקומית** | `CONFIG` + drift סביר |

#### דוגמת חוזה מנוטרלת (מבנה של data-quality engineer)
```
name: data-quality-engineer      model: cheapest tier that can do the job
CONTRACT: tier 2 (specialist) | inputs: metric/table | outputs: PASS/WARN/FAIL + anomaly list
          depends_on: [] | knowledge_context: [known_issues, corrections]   # לא נאכף
Responsibilities: freshness, row-count, null-rate, duplicate-key checks; verdict BEFORE analysis
Exclusions: no business interpretation; no DDL on source-of-truth schemas (hand-off to human)
Output: verdict first, evidence second, caveats last
Lifecycle: Core; quarterly review; zero-sum
```
כל טענה התנהגותית כאן היא הנחיה, לא אכיפה. אם נדרש גבול, הוא צריך להיות מוגדר ברמת הכלים וההרשאות ולא בטקסט.

#### גיוס והכשרה כפילוסופיה ניהולית
גיוס/onboarding הם **פילוסופיית ניהול**, לא תהליך מנוהל במערכת. הכשרת סוכן חדש מקבילה להכשרת עובד: תחום אחריות, הקשר, תהליכי עבודה וציפיות, בדיקת תוצרים ופידבק. ההבדל: **לא מניחים שהסוכן יפסיק להזדקק לפיקוח**. תבנית: [agent-onboarding-checklist](../../templates/agent-onboarding-checklist.md).

#### Zero-sum
- **מתועד:** כלל ביומן האיחוד: "לפני הוספת agent יש לקדם או לארכב dormant". `POLICY`.
- **אינו נאכף:** אין בדיקה שחוסמת הוספת קובץ. `אין ENFORCED`.
- **המלצה:** להפעיל את הכלל רק אם יש מנגנון שמוודא אותו (למשל בדיקת PR שמשווה מספר תפקידי active), אחרת לנסח אותו כשאלה בביקורת: "מה מוותרים עליו?" (`RECOMMENDATION`). ראו [ADR-T03](../../decisions/ADR-T03-zero-sum-roster.md).

#### מתי להוסיף, לאחד, לפרוש (`RECOMMENDATION`)
- **הוסיפו** כשלמשימה חוזרת אין בעלים וההחלפה ב-skill או בסקריפט אינה מספיקה.
- **אחדו** כשתפקידים חופפים ומחזירים תוצאות סותרות.
- **פרשו** כשאין צורך עסקי בטווח שנקבע והידע הועבר. ראו [agent-retirement-review](../../procedures/agent-retirement-review.md).

#### בעיית שיגור (מלכודת)
כמה קבצי תפקיד לא היו ניתנים לשיגור בגלל הערת HTML לפני ה-frontmatter. הבעיה נראית רק בשיגור, לא בקריאת הקובץ (`OBSERVED`). בדיקת שיגור היא שלב נדרש ב-[agent-creation-and-review](../../procedures/agent-creation-and-review.md).

---
## UNKNOWN / שאלות פתוחות
1. האם `knowledge_context` נטען אוטומטית לפני ריצה. `UNKNOWN` (לא אומת).
2. מי מאשר הוספת/פרישת תפקיד מלבד המחברת: עדות אישית (בהתייעצות עם Motek); לא נמצא רישום אישור, רק PR.
3. האם נעשה שימוש כלשהו ב-CONTRACT/registry. `UNKNOWN`.
