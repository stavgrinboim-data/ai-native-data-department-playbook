# 05.05 | מעקב כשלים בכרטיסים (Jira)

חלק מ-[פרק 05](../05-learning.md).

## מה קיים (טבלה)
| פריט | מצב | תווית |
|---|---|---|
| כניסה אוטומטית | בקוד: Slack (דרך ההודעה), low-confidence ב-Web/MCP | CONFIG (בקוד; לא אומת שפרוס. אין כאן ENFORCED) |
| שדות | Task, עדיפות נמוכה, label ייעודי; בלי components; בלי asker | CONFIG |
| Routing / assignee | לא נמצא | — |
| תיעדוף | נוהג אישי | CONVENTION |
| Dedup | אין | — |
| תהליך חקירה, DoD, ולידציה, קריטריוני סגירה, הודעה אחרי סגירה | **אין בקוד או בכללי המעקב.** נוהג, בעזרת סוויפ מבוסס-סוכן וסנכרון תקופתי | CONVENTION |

## הערות
- סגירה אוטומטית על ידי עבודה תקופתית נעשתה בראיה חלקית במקרים מתועדים. הלקח: סגירה דורשת עדות. ראו [ADR-L07](../../decisions/ADR-L07-closure-requires-evidence.md).
- "Won't do" הוא סגירה לגיטימית לסירוב מוצדק, אך לא מתועד איפה נשמרת ההחלטה (ידע).
- סוויפ מרוכז סוגר כרטיסים ביחד ועלול להסתיר אי-סגירה אמיתית.

## זרימה מוצעת (`RECOMMENDATION`)
Triage → Contain (אם סיכון) → Diagnose → Fix → Retest → Propagate → Notify → Monitor. פירוט: [procedures/failure-triage.md](../../procedures/failure-triage.md).
שדות מוצעים: category, interface, asker (מזוהה-מוסתר), thread link, version, sql, duplicate_of, owner, resolution_ref, user_notified, monitor_until.

## UNKNOWN / פתוח
1. האם להוסיף assignee/component בכלל, או שהתיעדוף נשאר אצל בעלת הדאטה.
2. מדיניות "won't do": מי מאשר ואיפה נשמרת ההחלטה.
