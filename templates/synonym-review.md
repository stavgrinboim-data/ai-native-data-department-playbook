# Synonym review (סקירת synonym)

> `RECOMMENDATION`. תבנית חדשה. לרוב synonyms במודל הסמנטי מוזנים ידנית, **בלי בדיקת סמנטיקה ובלי לולאת משוב** (`OBSERVED`), ואין תהליך סקירה כתוב.
> קשור: [02 Synonyms](../playbook/03-knowledge/02-metric-registry-synonyms-verified-queries.md), [WAU case](../case-studies/knowledge-wau-synonym.md), [ADR-K03](../decisions/ADR-K03-synonym-policy.md).

## מתי
בכל הוספה, שינוי או הסרה של synonym בעמודה, ישות או מטריקה. וכן כשמשתמש משתמש במונח והתשובה לא תואמת למה שהתכוון.

## שדות

| שדה | הנחיה |
|---|---|
| `term` | המונח כפי שנאמר (גם בעברית) |
| `proposed_target` | עמודה/מטריקה/ישות |
| `change` | `add` / `modify` / `remove` |
| `evidence_of_use` | שאלה אמיתית אחת לפחות שבה נאמר המונח |
| `intended_meaning` | מה המשתמש התכוון (בעברית עסקית) |
| `target_meaning` | מה היעד באמת מחזיק (שם, יחידה, גרעין, האם סכום מתגלגל/מצטבר) |
| `match` | `exact` / `partial` / `conflict` |
| `ambiguity_check` | האם המונח משמש גם למשהו אחר בארגון? אם כן: clarifier, לא synonym |
| `collisions` | מונחים/synonyms אחרים באותה ישות |
| `business_owner_ack` | מי מהצד העסקי אישר שאותו שם = אותה משמעות |
| `required_artifacts` | verified query, בדיקת end-to-end, עדכון תיאור |
| `tests` | שלושה ניסוחים לשאלה; מה התשובה המצופה ומקורה |
| `blast_radius` | הפניה ל-[blast-radius](blast-radius.md) אם remove/modify |
| `decision` | approve / reject / clarifier |
| `reviewer` / `date` | |

## כללי הכרעה
1. **match = conflict** (למשל סכום מתגלגל תחת שם "שבועי") → דחייה או שינוי יעד.
2. **ambiguity_check חיובי** → רשומת clarifier עם הבהרה למשתמש, לא synonym.
3. אין synonym ללא שאלה אמיתית ותשובה מצופה.
4. הסרה = שינוי משמעות: בדקו verified queries, evals, prompts.
5. בדיקה: ריצה מקצה לקצה (לא reference בלבד), כי reference אינו בודק את הסוכן.

## דוגמה ממולאת (מסוננת)

```markdown
term: "WAU"
change: remove (מהעמודה "daily active users, rolling 7-day sum")
evidence_of_use: משתמש שאל "כמה weekly active users היו בשבוע האחרון"
intended_meaning: מספר משתמשים (או workspaces) ייחודיים בשבוע
target_meaning (של העמודה שנבחרה): סכום מתגלגל של ספירות יומיות על חלון של שבעה ימים
match: conflict   # הסוכן סכם את הסכום המתגלגל שוב; הערך יצא גבוה פי כמה
ambiguity_check: "active" משמש לכניסה ולפעילות אמיתית: clarifier
collisions: ["DAU" על אותה עמודה]
business_owner_ack: Product (תפקיד) <date>
required_artifacts:
  - verified query מבוסס כניסות (מקור כניסות מוסמך)
  - עדכון תיאור העמודה ("אינה WAU")
  - שאלה בסוויטת הבדיקות (reference) + בדיקה end-to-end
tests:
  - "weekly active users"  -> ערך בטווח סביר מול מקור כניסות
  - "WAU השבוע"             -> אותו ערך
  - "כמה משתמשים פעילים בשבוע" -> clarifier או אותו ערך
blast_radius: verified query קיים, eval, תיאור עמודה
decision: approved (remove + add verified query)
note: בדיקת ה-reference מקבעת ערך; אינה מבטיחה שה-synonym לא יחזור
```

## הנחיות
- שם אחד = משמעות אחת. אם צריך לתת שם נוסף, צרו מטריקה נפרדת.
- ציינו יחידה וגרעין בתיאור, לא רק שם.
- כשמוסיפים עמודה חדשה, סקרו אילו synonyms קיימים כבר על דומות.
- שמרו קובץ `rejected_terms` (מונחים שנדחו), כדי שלא יוצעו שוב.

## אנטי-דפוסים
1. **synonym כ"שיפור recall"** ללא בדיקת משמעות.
2. **סקירה בעיניים של AI בלבד** שמוסיף את ה-synonym והבדיקה (עיגול).
3. **הסרת synonym בלי verified query חלופי** → הסוכן מנחש.
4. **אותו synonym על שתי ישויות.**
5. **מונח עמום כ-synonym** (active, customer, user).
6. **שימוש בבדיקת reference כהוכחה שהסוכן תוקן.**
7. **סקירה בלי בעל עסקי** (שני אנשים משתמשים באותו מונח ומתכוונים לדברים שונים).

## UNKNOWN
- מי יריץ את הסקירה בפועל ובאיזה שלב (PR לקובץ המודל?).
- האם יש סקירה של synonyms שכבר קיימים (בדיקה בדיעבד), ובאיזה סדר.
