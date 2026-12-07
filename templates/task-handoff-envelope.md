# תבנית: Task handoff envelope (בין סוכנים)

> **`RECOMMENDATION` בלבד.** envelopes מובנים וחסומי גודל אינם חובה; ה-Dispatch Standard יכול להיות טקסט חופשי. המושג קיים בקיט ציבורי `virtual-data-team` (בו יש `validate_result()` ובדיקות). שימוש בתבנית זו: רק כשעלות התיאום הופכת לבעיה. ראו [14-envelopes-public-kit](../playbook/06-team/14-envelopes-public-kit.md), [ADR-T08](../decisions/ADR-T08-dispatch-free-text-over-envelopes.md).

## עקרונות
1. **מצביעים, לא עותקים** (הקשר נשלף ממקור, לא מועתק).
2. **תקרת גודל** (המלצה): למשל עד כמה עשרות שורות; שדה שחורג מוחזר לשולח.
3. **סימון ידע:** כל טענה בהקשר מסומנת `verified` / `hypothesis` / `decision`.
4. **החזרת תוצאה בפורמט קבוע**, כולל מה לא נבדק.
5. **אדם מחליט** כשיש עמימות.
6. הלוג רושם את ה-envelope במלואו (היום הלוג חותך פרומפטים ל-500 תווים, ולכן אין היום ביקורת מקצה לקצה).

## Task envelope (בקשה)
```yaml
task_id:            # מזהה (למשל Jira key + חלק)
requester:          # תפקיד / אדם
goal:               # למה (לא רק מה)
definition_of_done: # תוצר נבדק
deterministic_check:# row count / schema / קובץ / סף
context_pointers:   # [נתיב/שאילתה/ticket] (לא עותקים)
prior_findings:
  - claim: ...
    status: verified | hypothesis | decision   # חובה
    source: ...        # איפה נבדק
constraints:
  schemas_allowed: []
  schemas_denied: []
  scope: ...
  non_goals: []
  no_nested_delegation: true
expected_output: verdict_first | findings | sql | doc
priority_deadline:
who_decides_if_ambiguous: human | lead
escalate_when: []
max_size: <תקרה>
```

## Result envelope (תשובה)
```yaml
task_id:
status: done | blocked | needs_human | failed
result:             # התוצאה (verdict ראשון)
evidence:           # שאילתות/מספרים/קבצים
not_checked:        # מה לא נבדק
open_questions: []
new_claims:
  - claim: ...
    status: verified | hypothesis      # סוכן לא מסמן "decision"
    source: ...
human_decisions_needed: []
```

## חוקי שימוש
- **סוכן לא מסמן `decision`:** החלטה עסקית שייכת לאדם.
- **לפני כתיבה לזיכרון משותף:** `hypothesis` לא נכתב כעובדה.
- **מי בודק `verified`:** המשגר (בדיקה דטרמיניסטית), לא מי שכתב.

## דוגמה (מנוטרלת)
```yaml
task_id: TICKET-123/part-2
goal: להבין אם הכפילויות בטבלה הן שורות כפולות או חלקי אותה רשומה
definition_of_done: הסבר + ספירה לפי יחידת-רשומה
deterministic_check: ספירת מפתחות ייחודיים = ספירה מדווחת
context_pointers: [plan file, table docs]
prior_findings:
  - {claim: "אחוז גבוה של שורות כפולות", status: hypothesis, source: "ticket text"}
constraints: {scope: read-only, no_nested_delegation: true}
who_decides_if_ambiguous: human
```
החזרה: `new_claims: [{claim: "הכפילויות הן chunks", status: verified, source: "query"}]`, `not_checked: ["מקור סטטוס הריצה"]`.

---
## UNKNOWN
- תקרת הגודל הנכונה: לא נבדקה.
- האם envelope מבנה מועיל מעבר לטקסט חופשי: לא נבדק.
