# ADR-T08: Dispatch Standard בטקסט חופשי במקום envelopes מובנים

> סטטוס: Accepted (מצב, `POLICY`); המעבר ל-envelopes: Proposed (`RECOMMENDATION` בלבד).
> פרק: [06-team](../playbook/06-team.md).

## הקשר
נוסף סטנדרט האצלה: למה, DoD, בדיקה דטרמיניסטית. envelopes מובנים קיימים בקיט הציבורי בלבד.

## ההחלטה
פנימית: טקסט חופשי עם שלושת המרכיבים. מעבר ל-envelope מובנה רק כשהתיאום הופך לבעיה.

## ראיות ותוויות
`OBSERVED`: אפס מופעי "envelope" בקבצים הפנימיים; הלוג חותך פרומפטים. `CONFIG` (קיט).

## חלופות
- envelope עם validate_result (קיים בקיט)
- ללא סטנדרט

## תוצאות ופשרות
- אי אפשר לבקר handoff מקצה לקצה
- הדרך הפשוטה עובדת בקנה מידה קטן

---
## UNKNOWN / שאלות פתוחות
- האם envelope משפר תוצאות
