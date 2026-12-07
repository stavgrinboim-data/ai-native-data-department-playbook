# 08/06 | פרטיות וזרימות מידע

> חלק מפרק [08](../08-governance.md). דיאגרמה **מושגית** בלבד. תבנית למילוי: [templates/data-flow-map.md](../../templates/data-flow-map.md).

## עמדה מקצועית

במערכת שמשתמשת במודל חיצוני יש מידע שעובר אליו לצורך עיבוד. צריך למפות איזה קונטקסט ותוצאות מועברים, לצמצם מידע רגיש ולבדוק את תנאי ההתקשרות. אין לתת ערבויות לגבי אימון, שימור, מיקום נתונים או תאימות שלא אומתו.

## פרשנות ואימות

### דיאגרמה מושגית
```
Source systems --(ETL)--> Data warehouse (raw -> transformed -> aggregated)
                                  |
        +-------------------------+--------------------------+
        | read-only, filtered     | governed SQL             | admin tooling
        v                         v                          v
 Warehouse-native AI       Internal assistant          Analyst workstation
 (semantic-model SQL)      (chat / web / API)          (AI coding assistant)
        |                    |        |                       |
        +----- SQL text -----+        | question + query      | query results
                                      | results (after        | enter a local
                                      | PII/finance gates)    | session
                                      v                       v
                              Hosted LLM provider      Hosted LLM provider

 answers -> threads, docs, reports | usage metadata -> warehouse | service logs -> cloud (retention: define)
```

### מה מותר לומר ומה אסור
| מותר (עם תווית) | אסור |
|---|---|
| שאלות, SQL שנוצר ותוצאות שאילתה נשלחים לספק המודל לצורך עיבוד | "הנתונים לא יוצאים מהארגון" |
| גישה מסוננת; שכבה מצטברת כברירת מחדל בנתיב העוזר; עמודות רגישות חסומות בנתיב העוזר (`CONFIG`) | "אין שימוש לאימון" / "zero-retention" / "residency באזור X" ללא אימות |
| ללוגים יש שימור (ערכו: להגדיר ולתעד) | "תואם GDPR/SOC2" ללא אימות |
| תנאי הספק קובעים מה קורה לנתונים; יש לאמת אותם | "Legal אישר" ללא מסמך |

### שני נתיבים, שני סיכונים
1. **סוכן העובדים**: הנתונים עוברים *אחרי* ה-gates של האפליקציה.
2. **סוכן הפיתוח (workstation)**: כל תוצאת שאילתה שהריצה נכנסת ל-session המקומי ולספק **ללא gate**, כולל נתונים רגישים אם נשלפו. לכן הכלל: *לא לשלוף נתונים רגישים אל session של סוכן פיתוח אלא בצורה מצומצמת או מוסתרת*. (`RECOMMENDATION`)
3. **מחברים** (Slack, Jira, Drive, Gmail ועוד) מרחיבים את מה שנראה ל-session.

### לוגים
לוג שימוש עלול לכלול טקסט שאלה; יש להגדיר מינימום ושימור ולהגן עליו כמו על הנתונים.

### הודעה לעובדים
`RECOMMENDATION`: להודיע לעובדים מה נשלח לספק ובאילו תנאים.

## UNKNOWN
- הסכם/DPA עם ספק המודל ותוכנו; האם נתונים משמשים לאימון: יש לברר ואין להשלים בהשערה.
- שימור הלוגים שהופעל בפועל.
- עמדת Legal.
- נוהל הודעה לעובדים.
