# תבנית: פריט עבודה ו-dispatch (Work item and dispatch)

> `RECOMMENDATION`. התבנית ממפה Dispatch Standard (`POLICY`: למה, Definition of Done, בדיקה דטרמיניסטית) ל-ticket ולשיגור. היא אינה schema נאכף. ה-envelope המובנה: [task-handoff-envelope](task-handoff-envelope.md). נהלים: [daily-jira-workflow](../procedures/daily-jira-workflow.md), [motek-working-model](../procedures/motek-working-model.md).

## 1. Jira, מטרה, עדיפות
| שדה | ערך |
|---|---|
| Jira key | |
| מטרה (למה, לא רק מה) | |
| ערך עסקי / צרכן | |
| עדיפות | דדליין > ICE > ניתן-לביצוע > קל. ציון: I__ C__ E__ = __ (הציון הוא שיקול דעת מוצג לאדם) |
| בעלים אנושי | |

## 2. מוכן או דורש החלטה אנושית?
| סיווג (kind) | build / align / design / spike / ops |
|---|---|
| ציון מוכנות | _(prose; אינו נשמר במערכת המשימות)_ |
| החלטות פתוחות | רשימה. **ticket עם החלטה פתוחה אינו נשלח לביצוע** |
| החלטות שכבר התקבלו | "Decisions made, don't re-ask": (מי, מתי, איפה נרשם) |
| חלקים חסומים | |

## 3. קלט, היקף ואי-מטרות
- קלטים (מצביעים, לא עותקים): 
- היקף: 
- **לא בהיקף:** 
- schemas/מקורות מותרים ואסורים: 
- מה שדורש אישור בכל פעם ("Not granted"): CRM, DELETE, SQL כתפקיד עורך, grants, שליחות חיצוניות

## 4. תפקיד ומודל
| תפקיד / skill / script | |
|---|---|
| למה התפקיד הזה (ולא skill/script) | |
| מודל + נימוק | הזול שמסוגל; יקר יותר: נימוק _(דרישת עבודה, לא ניתוב נאכף)_ |

## 5. קריטריוני קבלה ובדיקות
- [ ] קריטריוני קבלה כתובים על ה-ticket (ניתנים לבדיקה בשאילתה, בדיקה או צילום מסך)
- [ ] **בדיקה דטרמיניסטית:** ___ (row count / schema / קובץ / סף ציון)
- [ ] בדיקת השאלה המקורית
- [ ] QA מלא של הניתוח פעם אחת לפני שיתוף _(תזכורת, לא gate)_

## 6. Blast radius ותיעוד
| מי צורך את זה (דשבורדים, מדדים, סוכנים, כללים)? | |
|---|---|
| אילו מקומות משוכפלים צריכים עדכון? | |
| תיעוד שמתעדכן | |
| _(נוהג ידני לכל מקרה, לא מנגנון)_ | |

## 7. Review, handoff וסטטוס
| שלב | מי | נרשם איפה |
|---|---|---|
| review של diff | אדם / סוכן שני / אין _(למלא בכנות)_ | |
| אישור פריסה | | הערה במשימה / PR (`RECOMMENDATION`) |
| סגירה | merged + deployed + verified | |
| handoff | [session-handoff](../procedures/session-handoff.md) | |

## 8. פורמט dispatch (להעתקה)
```
Task: <מה>
Why (goal): <למה>
Definition of Done: <תוצר שנחשב גמור>
Deterministic check: <בדיקה מכנית>
Context (pointers): <קבצים/שאילתות, מסומן verified vs hypothesis>
Constraints: <schemas, scope, מה לא לעשות, בלי nested agents>
Output: <verdict/תוצאה ראשונה, ראיות, מה לא נבדק, שאלות פתוחות>
Escalate to human when: <טריגרים>
```

---
## UNKNOWN
- האם הערות אישור יירשמו במשימה/PR ולא רק בהערות סוכן.
- אין DoD כלל-פרויקטי נאכף.
