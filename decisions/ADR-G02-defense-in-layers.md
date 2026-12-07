# ADR-G02 | הגנה בשכבות והפרדת SQL guard מ-role קריאה בלבד

- **סטטוס:** Proposed
- **תווית:** `RECOMMENDATION`
- **פרק:** [08/03](../playbook/08-governance/03-authn-authz-interfaces.md), [08/04](../playbook/08-governance/04-sql-guard-vs-readonly-role.md), [08/07](../playbook/08-governance/07-prompt-injection-classification.md)

## הקשר
פילטר SQL באפליקציה הוא בקרה שחיה בנתיב קוד אחד. role במסד הנתונים חל על כל לקוח.

## החלטה
מודל בקרה מומלץ: Instructions → Application → Infrastructure → Database. כל שכבה משלימה. **SQL guard אינו תחליף ל-role קריאה בלבד אמיתי**; authentication אינו authorization. בקרות על נתון רגיש חייבות להיות fail-closed.

## השלכות
לסוכן שעונה על שאלות נדרש role קריאה בלבד שנבדק (ניסיון כתיבה נחסם) ואין roles משניים רחבים. מומלץ masking במסד לעמודות רגישות, ואימות שה-policy אכן מחובר לעמודות (בדיקת צירוף, לא רק הגדרה).

## חלופות שנשקלו
guard בלבד: נדחה לנתונים רגישים.
