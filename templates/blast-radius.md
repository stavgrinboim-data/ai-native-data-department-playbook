# Blast radius review (סקירת רדיוס פגיעה)

> `RECOMMENDATION`. **Blast Radius הוא לרוב נוהג ידני לפי מקרה, לא מנגנון קבוע מאומת.** כלי lineage שמיועד לתקריות מועיל רק אם המפה שלו מעודכנת ומשמש לפני שינויים. כדאי להוסיף שדה חובה ב-PR template או במשימה.
> קשור: [04 Blast Radius & Drift](../playbook/03-knowledge/04-blast-radius-and-drift.md), [ADR-K05](../decisions/ADR-K05-blast-radius-as-review-step.md).

## מתי
לפני כל שינוי ב: הגדרה עסקית, מקור מוסמך, עמודה/שם ב-view מרכזי, synonym, verified query, prompt, מדיניות חריגים. שינוי משמעות מחייב סקירה מלאה; שינוי סכמה פנימי קטן יכול להסתפק בגרסה מקוצרת.

## שדות

### 1. השינוי
| שדה | הנחיה |
|---|---|
| `change` | מה משתנה |
| `reason` | למה (כשל? החלטה עסקית? סכמה?) |
| `type` | `meaning` (Business Drift) / `schema` / `both` |
| `owner` / `approver_business` | תפקידים |
| `effective_date` | מועד תחולה |

### 2. מיפוי צרכנים (לפי קטגוריות)
| קטגוריה | דוגמאות | נבדק? |
|---|---|---|
| Upstream | מקורות, pipelines, מקור הכנסות | |
| Data | views, downstream views, jobs | |
| BI | dashboards, pages, דוחות שנשלחו | |
| AI: semantic model | synonyms, תיאורי טבלה, verified queries | |
| AI: prompts/clarifier/registry | כללי מקור, מטריקות מוסמכות | |
| AI: agent definitions/memory | קובצי הגדרת סוכן, זיכרון, knowledge files | |
| Quality | evals, QA scripts, assertions קשיחים | |
| Docs/humans | handbook, runbooks, stakeholders שקיבלו מספרים | |

### 3. סריקת טקסט
ביצעתם חיפוש לכל מופע של האובייקט/הכלל הישן בכל המקומות שבקטגוריות (כולל קבצים מקומיים ומראות)? רשמו כמה מופעים נמצאו ומה נעשה.

### 4. סיכון, מעבר ו-rollback
| שדה | הנחיה |
|---|---|
| `risk` | מה יכול להישבר ומי יראה מספר שגוי |
| `migration_plan` | סדר ההעברה, מי מעביר מה |
| `rollback` | מה מחזירים (כולל ידע ובדיקות) |
| `communication` | למי להודיע (צרכנים אנושיים) |

### 5. אימות וחתימה
| שדה | הנחיה |
|---|---|
| `tests_run` | reference / generated / end-to-end (לציין מה כל אחד בודק) |
| `no_old_source_check` | אישור שאף צרכן לא קורא מהישן |
| `signoff` | מי חתם שהרשימה שלמה, ומתי |
| `open_items` | צרכנים שעדיין לא עודכנו |

## דוגמה ממולאת (מסוננת)

```markdown
# Blast radius: שינוי היקף "אינטגרציות פעילות" לכלול חשבונות reseller

change: שאילתת ייחוס ותיאור טבלה עוברים להיקף שכולל חשבונות reseller
reason: תשובת הסוכן הייתה נמוכה בכשליש מהייחוס; ההחלטה העסקית: חשבונות reseller נכללים
type: meaning
owner: Head of Data; approver_business: Product (תפקיד)
effective_date: <date>

consumers:
  upstream: none
  data: [integration facts view]  -> checked, no change
  bi: [one usage dashboard]       -> updated
  ai_semantic_model: [verified query, table description] -> updated
  ai_prompts: [clarifier vocabulary]  -> updated
  agent_definitions: [analyst agent file with old scope sentence] -> OPEN
  quality: [eval question with old scope] -> updated; [QA assertion] -> checked
  docs_humans: [metric catalog text] -> updated; [report sent last week] -> note sent

text_scan: 9 occurrences of old phrase; 8 handled, 1 open (agent file)
risk: משתמשים שקיבלו מספר ישן; סוכן שמסנן חשבונות reseller באופן עצמאי
migration: מסמך ידע -> מודל -> eval -> prompt; הודעה לשואלים
rollback: revert PR; להחזיר verified query וטווח
tests_run: reference SQL (data drift); end-to-end ידני על שלוש ניסוחים
no_old_source_check: כן, חוץ מפריט פתוח
signoff: <role>, <date>
open_items: agent definition file
```

## הנחיות
- הרשימה חשובה יותר מהתבנית. אם אינכם מוצאים צרכנים, זה סימן שאין להם רישום (`consumers` בחוזה המטריקה).
- שינוי משמעות מחייב גם צרכנים אנושיים שכבר פעלו לפי המספר הישן.
- סקירה ראשונה תמיד חלקית; חזרו אליה אחרי שבוע ובדקו צרכן חדש שהתגלה.

## אנטי-דפוסים
1. **רשימה מהזיכרון** בלבד.
2. **שינוי view ללא חיפוש טקסט** בקבצי הסוכנים והמדריכים.
3. **התייחסות לטבלאות בלבד** ולא ל-prompts, זיכרון ובדיקות.
4. **"בדקתי ידנית" כרגרסיה.** בדיקה ידנית אינה regression ברמת סוכן.
5. **סקירה שאין לה חתימה** או אין לה פריטים פתוחים (פירושו שלא נמצאו, לא שלא קיימים).
6. **סגירת ticket לפני עדכון הצרכנים**; ticket ש"Done" והידע לא.
7. **מפה סטטית ש"מתעדכנת" פעם בחצי שנה** ומשמשת כאמת.
8. **סקירה רק בתקריות** במקום לפני שינוי.

## UNKNOWN
- האם נוסיף שדה חובה ל-PR/במשימה.
- האם כלי ה-lineage יתעדכן ויהפוך לשלב קבוע.
