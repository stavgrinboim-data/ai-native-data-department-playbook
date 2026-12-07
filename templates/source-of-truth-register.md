# Source-of-Truth register (רישום מקורות אמת)

> `RECOMMENDATION`. תבנית חדשה. **לרוב אין רישום כזה**: מקורות אמת מוכרזים בכמה מקומות בנפרד (הנחיות, hooks, prompts, registry, עץ מטריקות) ובלי רשימה מרכזית של עותקים וצרכנים (`OBSERVED`). הרישום מוצע לסגור את הפער הזה.
> קשור: [01 SSOT](../playbook/03-knowledge/01-business-definitions-ssot.md), [03 כפילות](../playbook/03-knowledge/03-gotchas-corrections-duplication.md), [ADR-K01](../decisions/ADR-K01-ssot-view-adoption.md).

## מטרה
לענות על שלוש שאלות לכל מטריקה/ישות: (1) מהי הדלת האחת? (2) מי הבעלים? (3) מי עוד מחזיק עותק או קורא, ומתי נבדק לאחרונה?

## מבנה
שורה לכל מטריקה/ישות; טבלה שנייה לעותקים/צרכנים.

### טבלה A: מקורות
| שדה | הנחיה |
|---|---|
| `metric_or_entity` | שם |
| `authoritative_object` | view/טבלה/registry entry יחיד |
| `scope_of_door` | מה הדלת מכסה, ומה **לא** (למשל: ספירה וכסף כן; שדות ברמת workspace לא) |
| `allowed_alternate_reads` | קריאות מותרות מהגולמי, בהתניה |
| `business_owner` | תפקיד |
| `data_steward` | תפקיד |
| `decision_record` | היכן נרשמה ההחלטה (מקום אחד) |
| `approved_on` / `review_by` | תאריכים |
| `status` | `certified` / `provisional` / `disputed` |
| `contract_link` | קישור ל-[metric-contract](metric-contract.md) |

### טבלה B: עותקים וצרכנים
| שדה | הנחיה |
|---|---|
| `where` | קובץ/מערכת/prompt/בדיקה |
| `kind` | `reader` (קורא מהמקור) / `copy` (מחזיק טקסט הגדרה) / `hardcoded_sql` / `doc` |
| `last_checked` | תאריך אימות מול המקור |
| `drift` | `none` / `stale` / `contradicts` |
| `owner_of_copy` | מי אחראי לעדכן |
| `deploy_surface` | האם העותק שמשמש בפועל (לא רק קוד ב-repo) |

## דוגמה ממולאת (מסוננת)

**A**
| metric | authoritative_object | scope_of_door | alt reads | owner | steward | decision_record | review_by | status |
|---|---|---|---|---|---|---|---|---|
| paying_customers | <revenue view> | ספירה, MRR, ARR; חשבונות reseller נכללים | טבלת מנויים גולמית לשדות ברמת workspace בלבד | Finance | Head of Data | <ticket/thread ref> | <date> | certified |
| user_logins | <login events view> | כניסות, "last seen" | אין | Product | Head of Data | <ref> | <date> | certified |
| active (עמום) | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN | disputed |

**B** (לשורה paying_customers)
| where | kind | last_checked | drift | owner_of_copy | deploy_surface |
|---|---|---|---|---|---|
| prompt של סוכן הדאטה | copy | <date> | none | Head of Data | production (לא אומת) |
| eval question | hardcoded_sql | <date> | none (repointed) | Head of Data | CI |
| agent definition file (analyst) | copy | <date> | **stale** | Head of Data | local |
| handbook rule | doc | <date> | **contradicts** | Head of Data | repo mirror |
| QA script assertion | hardcoded_sql | <date> | none | Head of Data | local |

## הנחיות
1. הרישום מנוהל במקום אחד ונבדק כשמשנים מקור (שלב ב-[blast-radius](blast-radius.md)).
2. אם `drift` אינו `none`, פתחו משימה לעדכון או לפרישת העותק.
3. `disputed` הוא סטטוס חוקי ומכובד: הוא מונע התנהגות שבה סוכן בוחר הגדרה בשקט (למשל "active").
4. לא כל קובץ צריך רישום. רשמו מה שצרכן יכול לקרוא כמקור.
5. הרישום אינו מחליף את חוזה המטריקה; הוא אינדקס.

## אנטי-דפוסים
1. **רישום שנוצר ולא נבדק** (ארכיון).
2. **מקור "זמני"** שלא נרשמה לו תפוגה.
3. **עותק בלי `owner_of_copy`**.
4. **רישום שמכריז SSOT ללא אימות מה נקרא בפועל** (הצהרה מול קוד).
5. **רישום כמקור נוסף ל-SSOT** (עוד עותק של הגדרה). הוא מצביע, לא מכיל הגדרה.
6. **העלמת סתירות** כדי להיראות נקי.
7. **הכרזה "דלת אחת" כשהדלת מכסה חלק מהשדות** ללא `scope_of_door`.

## UNKNOWN
- היכן יאוחסן (קובץ בריפו, גיליון, registry).
- מי יאמת `last_checked` ובאיזה קצב.
