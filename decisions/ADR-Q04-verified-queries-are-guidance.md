# ADR-Q04: Verified Queries הן הנחיה, לא בדיקות

- **סטטוס:** Proposed (`POLICY` מוצע), מבוסס על מצב קיים (`CONFIG`); אינו מתעד החלטה רשמית קודמת.
- **הקשר:** `../playbook/07-quality/02-six-eval-layers.md` (שכבה 1), `../case-studies/quality-reference-sql-vs-agent-gap.md`.

## הקשר

Verified Queries במודל הסמנטי משמשות כדוגמאות few-shot למודל. הן עלולות להיתפס כ"בדיקות מאומתות".

## ההחלטה (מוצעת)

1. Verified Query היא **הנחיה**; היא אינה מבטיחה שהסוכן יבחר בה, וגם לא נבדקת.
2. אין לספור אותה כאיכות או כיסוי eval.
3. לכל Verified Query: מאשר, תאריך וסיבה (כיום אין שדה כזה).
4. Verified Query שנוספה בעקבות כשל חייבת לבוא עם case ברמת הסוכן (`../templates/regression-from-failure.md`).

## חלופות

להתייחס אליהן כבדיקות: נדחה, כי אינן מופעלות כבדיקה והסוכן אינו מחויב להן.

## השלכות

- חיוב: דיוק בתיאור; מניעת הצהרת-יתר.
- חיסרון: מחייב מנגנון נפרד.

## UNKNOWN / שאלות פתוחות

- `UNKNOWN` האם קיים מנגנון שמוודא ש-Verified Queries רצות.
