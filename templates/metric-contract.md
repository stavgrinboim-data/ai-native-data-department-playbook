# Metric contract (חוזה מטריקה)

> `RECOMMENDATION`. תבנית מוצעת לשימוש חוזר, לא טענה על אכיפה קיימת. מה שנהוג בפועל: שדות certified/draft, מאשר ותאריך ב-registry של הסוכן; עץ מטריקות עם מקור קנוני ורמזי SQL; בקיט ציבורי יש קובץ YAML לדוגמה (reference implementation). לרוב אין אכיפה של שדות החוזה כולו.
> קשור: [פרק 3](../playbook/03-knowledge.md), [02 Registry](../playbook/03-knowledge/02-metric-registry-synonyms-verified-queries.md).

## מתי להשתמש
כל מטריקה שמופיעה בדוח, בתשובת סוכן או בהחלטה. התחילו ממטריקות הדוח הקבוע (שבועי). לא לכתוב חוזה לכל עמודה.

## השדות

| # | שדה | חובה | הנחיה |
|---|---|---|---|
| 1 | `metric_id` | כן | מזהה יציב באנגלית (`paying_customers`). לא משנים אחרי פרסום |
| 2 | `name` / `display_name` | כן | שם עסקי כפי שהארגון אומר |
| 3 | `business_question` | כן | איזו החלטה המספר משרת |
| 4 | `definition` | כן | משפט-שניים בשפה עסקית: מה נספר ומה לא |
| 5 | `grain` | כן | workspace, customer-parent, user, event |
| 6 | `time_window` / `time_zone` | כן | יומי/שבועי/נקודתי; אזור זמן; האם סגור או מתגלגל |
| 7 | `population` | כן | מי נכלל (למשל חשבונות reseller כן/לא), ומי מוחרג (פנימי, test) |
| 8 | `exclusions_and_exceptions` | כן | חריגים ידועים והיכן הם מתועדים (טבלת חריגים) |
| 9 | `authoritative_source` | כן | אובייקט אחד (view/טבלה) + SQL ייחוס. "דלת אחת" |
| 10 | `do_not_use` | מומלץ | מקורות שאסור לקרוא לספירה/כסף, ו"מותר בלבד ל..." |
| 11 | `synonyms_and_ambiguous_terms` | כן | מונחים שמשתמשים אומרים; מונחים שנשללו; מה דורש clarifier |
| 12 | `owner_business` | כן | תפקיד (לא שם) שמחליט על המשמעות |
| 13 | `steward_data` | כן | מי מתחזק את המימוש |
| 14 | `approved_by` / `approved_on` / `effective_from` | כן | נרשם **בתוך** החוזה, לא רק בשיחה |
| 15 | `version` + `changelog` | כן | כל שינוי משמעות מעלה גרסה ונרשם למה |
| 16 | `consumers` | כן | כל מי שקורא: דוחות, dashboards, evals, QA, prompts, מודל סמנטי, קובצי סוכן, מסמכים |
| 17 | `gotchas` | מומלץ | הפניות לרשומות [gotcha](gotcha.md) |
| 18 | `regression_ids` | מומלץ | שאלות/בדיקות שמוכיחות את המטריקה, ומה כל אחת בודקת (reference SQL / generated SQL / end-to-end) |
| 19 | `status` | כן | `draft` / `certified` / `deprecated` |
| 20 | `review_by` | כן | מועד סקירה עסקית |

## דוגמה ממולאת (מסוננת, כללית)

```yaml
metric_id: paying_customers
display_name: "Paying customers"
business_question: "כמה לקוחות משלמים כרגע, להחלטות צוות הכנסות ולדוח הניהול?"
definition: >
  לקוח (workspace) שמשלם בפועל, בכל אמצעי תשלום (כרטיס או חשבונית).
  דורש הכנסה חיובית. כולל חשבונות reseller. אינו כולל חשבונות פנימיים ובדיקה.
grain: workspace
time_window: "נקודתי, היום; היסטורי דרך view היסטורי נפרד"
time_zone: UTC
population:
  include: ["resellers", "לקוחות חשבונית"]
  exclude: ["internal", "test", "free-plan עם סטטוס פעיל ללא הכנסה"]
exclusions_and_exceptions:
  source: "override table (שורה לחריג: include/exclude, סיבה, מאשר, תאריך)"
authoritative_source:
  object: "<authoritative revenue view>"
  reference_sql: "<link to verified query>"
do_not_use:
  - object: "<raw subscription table>"
    allowed_for: "שדות ברמת workspace שאינם ב-view בלבד; לא לספירה/MRR/ARR"
synonyms_and_ambiguous_terms:
  accepted: ["paying workspaces", "לקוחות משלמים"]
  rejected: ["active customers"]   # מונח אחר
  clarify: ["customers"]           # לקוח-אב או workspace?
owner_business: "Finance (תפקיד)"
steward_data: "Head of Data"
approved_by: "<role>, <date>"
effective_from: "<date>"
version: 1.2.0
changelog:
  - "1.2.0: דרישת הכנסה חיובית"
  - "1.1.0: חריגי חשבונית כנתונים"
consumers: [weekly report, daily pulse, portal page, AI agent prompt, semantic model, eval question, QA script, agent definition files]
gotchas: [G-REV-001, G-REV-002]
regression_ids:
  - id: Q-PAY-001
    layer: reference_sql   # לא בודק את הסוכן
  - id: E2E-PAY-001
    layer: end_to_end
status: certified
review_by: "<date>"
```

## הנחיות כתיבה
- התחילו מ-`definition`, `population`, `owner`. אם אין בעלים עסקי: המטריקה `draft`.
- `authoritative_source` הוא אובייקט אחד. אם צריך שניים, תארו מי משרת איזה שימוש.
- `consumers` הוא ה-blast radius שלכם. עדכנו בכל פעם שמוסיפים צרכן.
- `regression_ids` חייב לציין **מה** הבדיקה בודקת. reference SQL אינו בדיקה של סוכן.
- שינוי ב-`definition`, `population` או `authoritative_source` = שינוי משמעות: [blast-radius](blast-radius.md) + גרסה חדשה.

## אנטי-דפוסים
1. **חוזה ללא בעלים עסקי** ("אני אחראית על הכול"). הגדרה בלי מי שמחליט היא ניחוש מתועד.
2. **"אושר" בלי תאריך ומאשר** או טקסט חופשי שלא ניתן לבדוק.
3. **אותו כלל מועתק** לכמה מקומות בלי `consumers` ובלי `copy_of`.
4. **טווח בדיקה שנלקח מהנתונים החיים** ללא ייחוס בלתי תלוי.
5. **מקור "גולמי" שנשאר מותר** לספירה "רק לזמן מה".
6. **גרסה שלא משתנה** למרות שינוי חריג; או שינוי שקט בלי changelog.
7. **חוזה שאינו נקרא**: אם אף אחד לא מחויב לטעון אותו (סוכן, אדם), הוא ארכיון, לא אכיפה.
8. **סינונים נוספים שנדחפים לכל שאילתה** (למשל סינון חשבונות reseller) שסותרים את הגדרת המקור.

## UNKNOWN
- שדות שיהיו חובה טכנית (schema validation) וההכרעה מי מריץ.
- היכן תישמר רשימת הצרכנים (קובץ, registry, כלי lineage).
