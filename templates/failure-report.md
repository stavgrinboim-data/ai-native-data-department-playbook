# Failure report (תבנית דיווח כשל)

> תבנית מוצעת (`RECOMMENDATION`). דיווח אוטומטי מכסה לעיתים רק חלק מהשדות (שאלה, קטגוריה, סיבה). שדות שנוטים להיחסר: משתמש, קישור לשרשור, SQL, גרסה, duplicate_of, user_notified. השדות המסומנים * נוטים להיחסר. אל תכניסו PII, סודות או נתוני לקוח.

## 1. זיהוי
| שדה | ערך |
|---|---|
| report_id | |
| timestamp (UTC) | |
| interface | Slack / Web / MCP / Other |
| user_ref* | מזהה מוסתר (hash), לא שם |
| thread_link* | |
| agent_version* | |
| source | auto / user-reported / manual review |

## 2. מה קרה
| שדה | ערך |
|---|---|
| question (מילולית) | |
| context: שאלות קודמות בשרשור* | |
| response שהמשתמש ראה | |
| category | tech_error / low_confidence / not_answerable / missing_knowledge / missing_data / wrong_answer / feedback_down / outside_elsa / reporting_failure |
| sql* (אם נוצר, מוסתר) | |
| result_summary* | |
| confidence / reason (כפי שדווח) | |
| refusal justified? | yes / no / unknown |
| risk if repeated | low / med / high (נושא רגיש? מספר ראשי?) |

## 3. כפילות
duplicate_of*: ____ | related: ____ | root-cause family: ____

## 4. Containment ובעלות
| שדה | ערך |
|---|---|
| containment needed? | yes/no; מנגנון: registry / הנחיה / אחר |
| containment owner + review_by | |
| owner | |
| priority + יעד | |

## 5. אבחון ותיקון
root cause (מאומת, לא השערה): ____
תיקון: סוג (קוד / פרומפט / מודל סמנטי / נתונים / מדיניות / none), קישור: ____
הסבר שהמודל נתן (לשם עיון בלבד, לא אבחנה): ____

## 6. Retest
| בדיקה | ממשק | תאריך | תוצאה |
|---|---|---|---|
| שאלת המקור על הסוכן האמיתי | | | |
| בקרות שליליות | | | |
| regression case (agent-level) | id | | |

## 7. הפצה ועדכון
צרכנים שנבדקו/עודכנו: פרומפט / מודל סמנטי / registry / eval / ספר gotchas / פורטל / Canvas / Slack / Web / MCP.
gotcha_id: ____

## 8. הודעה ומעקב
user_notified* (y/n/N-A, תאריך, ערוץ): ____
monitor_until: ____ | recurrence found? ____

## 9. סגירה
סטטוס: Done / Closed with gaps / Won't do (סיבה) / Deferred (כרטיס: ____)
אחראי הסגירה: ____ | [failure-closure-checklist](../procedures/failure-closure-checklist.md) הושלם? ____

## UNKNOWN / פתוח
שדות עם `UNKNOWN` יסומנו במפורש ולא יושארו ריקים.
