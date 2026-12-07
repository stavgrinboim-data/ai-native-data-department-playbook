# פרק 08 | אבטחה, הרשאות וממשל (Governance)

> גרסה v0.2. פרק זה מכיל **מתודולוגיה מועברת ודפוסים כלליים בלבד**. הוא אינו מתאר את מצב האבטחה, ההרשאות או התשתית של ארגון מסוים, ואין לקרוא בו הצהרה על מה שמיושם בפועל. כל טענה מסומנת בתווית ראיה.

> **כלל קריאה:** `RECOMMENDATION`, `EXPECTATION` ו-`POLICY` אינם טענה על מה שמיושם. קוד ב-repository הוא `CONFIG`, לא `DEPLOYED`.

## תוכן הפרק וקבצי המשנה
| # | קובץ | נושא |
|---|---|---|
| 01 | [01-two-threat-models.md](08-governance/01-two-threat-models.md) | שתי מערכות, שני מודלי איום |
| 02 | [02-instructions-not-boundaries.md](08-governance/02-instructions-not-boundaries.md) | הוראה אינה גבול אבטחה |
| 03 | [03-authn-authz-interfaces.md](08-governance/03-authn-authz-interfaces.md) | אימות אינו הרשאה; הבדלים בין ממשקים |
| 04 | [04-sql-guard-vs-readonly-role.md](08-governance/04-sql-guard-vs-readonly-role.md) | SQL guard אינו role לקריאה בלבד |
| 05 | [05-delegation-and-roles.md](08-governance/05-delegation-and-roles.md) | האצלת אחריות מול האצלת הרשאות; תפקידים מגדירים אחריות |
| 06 | [06-privacy-data-flows.md](08-governance/06-privacy-data-flows.md) | פרטיות וזרימות מידע |
| 07 | [07-prompt-injection-classification.md](08-governance/07-prompt-injection-classification.md) | סיווג הגנות; fail-open מול fail-closed |
| 08 | [08-human-approval-classes.md](08-governance/08-human-approval-classes.md) | סוגי אישור אנושי; self-approval |
| 09 | [09-one-person-governance.md](08-governance/09-one-person-governance.md) | ממשל משמעותי במחלקה של אדם אחד |
| 10 | [10-deployment-change-management.md](08-governance/10-deployment-change-management.md) | Deployment וניהול שינויים |
| 11 | [11-auditability-vs-explainability.md](08-governance/11-auditability-vs-explainability.md) | Auditability מול Explainability |
| 12 | [12-security-stages-framework.md](08-governance/12-security-stages-framework.md) | מסגרת שלושה שלבים (המלצה) |

---

## 1. פילוסופיה והנמקה

### עמדה מקצועית

**איך ניגשים לאבטחה כשהיא אינה תחום המומחיות?**
מתייעצים עם אנשי Security ו-DevOps כדי להבין איך נכון לבנות תשתיות ופונקציות ולהגדיר אותן. כבר מההתחלה צריך להיות ברור שלא כל עובד צריך לראות כל נתון, למשל מידע פיננסי. הדאגה מתחילה מוקדם; האכיפה בקוד מגיעה בדרך כלל בהמשך. מגדירים אבטחה גם כחלק מדרישות העבודה מול קלוד.

**מה ההבדל בין הרשאות סוכן לעובדים להרשאות הצוות הפנימי?**
סוכן לעובדים מיועד להנגשת מידע, והצוות הפנימי מיועד גם לפיתוח ותחזוקה. לכן יש להם פרופילי סיכון שונים. ההמלצה היא להפריד זהויות והרשאות לפי הצורך, ולא לתת לסוכן שעונה על שאלות יכולות כתיבה מיותרות. הפרדה שאינה נאכפת במלואה אינה הפרדה, ויש לומר זאת.

**האם פרומפט מספיק כדי להגן על דאטה?**
לא. הנחיה היא לא גבול אבטחה. צריך להפריד בין מה שאומרים לסוכן לעשות לבין מה שהאפליקציה, התשתית ומסד הנתונים מאפשרים לו. גם SQL Guard אינו תחליף ל-role שבאמת מוגבל לקריאה.

**האם מידע יוצא לספק המודל? מה לגבי PII ותנאי הספק?**
במערכת שמשתמשת במודל חיצוני יש מידע שעובר אליו לצורך עיבוד. צריך למפות איזה קונטקסט ותוצאות מועברים, לצמצם מידע רגיש ולבדוק את תנאי ההתקשרות. אין לתת ערבויות לגבי אימון, שימור, מיקום נתונים או תאימות שלא אומתו.

**האם התייעצות היא אישור אבטחה?**
לא. התייעצות עם אנשי Security ו-DevOps היא למידה ולא אישור אבטחה פורמלי, ואין לייחס ל-Legal עמדה שלא אומתה.

**איך מנהלים Audit ו-Governance כשאתם לבד?**
עובדים עם תיעוד, משימות, PRs ובדיקות. האחריות נשארת אצל אדם. יש הבדל בין סקירה עצמית לביקורת עצמאית, ובין לוגים לבין יכולת לשחזר תשובה מלאה. מגדירים בקרות בהתאם לרמת הסיכון ולא מסתמכים רק על נוהג עבודה.

**מה עושים בשבוע הראשון?**
חושבים מוקדם על QA, מדידה, אבטחה, עלויות ותחזוקה, אבל אי אפשר לתכנן הכול מראש; הרבה בעיות מתגלות רק בעבודה. בוחרים צורך אמיתי אחד, מגדירים את המידע וההרשאות הנדרשים, בונים אב טיפוס קטן עם מקור אמת ובדיקות בסיסיות. לפני שמרחיבים למשתמשים נוספים, בודקים גישה, פרטיות, תיעוד, איכות ועלויות. בהמשך מוסיפים ניטור, ניהול שינויים, בעלות ותהליכי התאוששות. לא מתחילים ממחלקה שלמה.

### פרשנות ואימות
- **`TESTIMONY`**: אבטחה אינה בהכרח מומחיות קודמת; התייעצות עם אנשי Security ו-DevOps; דאגה לגישה לנתונים פיננסיים מההתחלה.
- **לקח מועבר:** בקרה על נתונים פיננסיים שמתחילה כהוראת פרומפט צריכה לעבור לאכיפה בקוד ובהמשך בשכבת הנתונים, בכל הממשקים, לא רק באחד.
- **לקח מועבר:** "אבטחה כדרישה מפורשת בהוראות ל-Claude" היא `CONVENTION`/`POLICY` (כללי עבודה, כללי זיכרון). **הוראות אינן גבול אבטחה**; לא מציגים זאת כ-`ENFORCED`.
- התובנה המרכזית של הפרק: **ארבע שכבות בקרה, כל אחת משלימה ואינה מחליפה את האחרת**: Instructions, Application controls, Infrastructure controls, Data (database) permissions. מה שנכתב בשכבה העליונה אינו מבטיח כלום בשכבה התחתונה.

## 2. הבעיה העסקית
מחלקת דאטה מבוססת AI מכניסה שני דפוסי גישה חדשים: (א) סוכן שעובדים שואלים אותו שאלות בשפה חופשית, ושולח SQL ותוצאות למודל חיצוני; (ב) סוכני פיתוח פנימיים שפועלים בהרשאות של בעליהם, כותבים קוד, מריצים SQL, מפרסמים ומתקשרים עם מערכות חיצוניות. מי שמצהיר "זה בטוח" על סמך ניסוח הוראה, אבל לא על סמך הרשאה טכנית, לוקח סיכון שאינו מדיד. הבעיה: **איך לבנות ממשל אמיתי בלי צוות אבטחה ייעודי, ובמחלקה קטנה (אפילו של אדם אחד).**

## 3. מתודולוגיה והתפתחותה
1. **התחלה בהוראות**: כללי עבודה בטקסט, כללי זיכרון. מהירות גבוהה, אפס אכיפה. (`CONVENTION`)
2. **מעבר לבקרות באפליקציה**: בדיקות בקוד (פילטרים, allowlists, gates) כשהוראה נכשלה או הוטלה בה ספק. (`CONFIG`)
3. **מעבר לבקרות בתשתית ובמסד הנתונים**: זהות נפרדת, role מוגבל, masking. תהליך הדרגתי; **הגדרה של בקרה אינה צירוף שלה**, ולכן בודקים מצב מחובר ולא רק מצב מוגדר.
4. **גילוי מאוחר של פערים**: חלק מהבעיות מתגלות רק בשימוש. הגישה: לתכנן יסודות, לא לצפות לתכנן הכול מראש.

## 4. דפוסי מימוש (עם תוויות)
| דפוס | מה צריך להיות נכון | תווית |
|---|---|---|
| כללי עבודה כתובים לסוכנים (סכמות מותרות, סודות, שליחת הודעות) | הם הנחיה, לא בקרה | `POLICY` / `CONVENTION` |
| פילטר SQL באפליקציה (הצהרה אחת, קריאה, רשימת סכמות) | בקרת אפליקציה, תלויה בנתיב הקוד | `CONFIG` |
| gates לנתונים אישיים ופיננסיים באפליקציה | אינם masking במסד | `CONFIG` |
| role לקריאה בלבד במסד הנתונים לסוכן העובדים | נבדק בניסיון כתיבה, לא בהגדרה ([04](08-governance/04-sql-guard-vs-readonly-role.md)) | `DEPLOYED` רק עם ראיה |
| הפרדת זהות בין האדם לסוכן הפנימי | נבדקת בהרשאות בפועל | `DEPLOYED` רק עם ראיה |
| אישור אנושי נאכף למיזוג/פריסה | נאכף כשאי אפשר לעקוף אותו | `ENFORCED` רק אם נבדק |
| יומן שמאפשר שחזור תשובה מקצה לקצה | נבדק בשחזור דגימה | `DEPLOYED` רק עם ראיה |
| אישור אבטחה פורמלי | אינו נגזר מהתייעצות | נדרש מסמך |

## 5. תהליכי עבודה (צעד אחר צעד)
1. מפו את שתי המערכות ואת מודל האיום של כל אחת ([01](08-governance/01-two-threat-models.md)).
2. מלאו [templates/data-flow-map.md](../templates/data-flow-map.md): מה יוצא לספק, מה נשמר ואיפה.
3. סווגו כל בקרה לאחת משש קטגוריות ו-fail-open/closed ([07](08-governance/07-prompt-injection-classification.md)).
4. מלאו [templates/approval-matrix.md](../templates/approval-matrix.md): לכל פעולה, האם האישור `required` / `documented-not-enforced` / `practice` / `absent`.
5. הריצו [procedures/permission-review.md](../procedures/permission-review.md) ו-[procedures/security-hygiene-checklist.md](../procedures/security-hygiene-checklist.md) לפני כל הרחבת קהל.
6. פריסה לפי [procedures/deployment-and-rollback.md](../procedures/deployment-and-rollback.md); תקריות לפי [templates/incident-review.md](../templates/incident-review.md).

## 6. החלטות ופשרות
ADR: [ADR-G01](../decisions/ADR-G01-instructions-are-not-boundaries.md) · [ADR-G02](../decisions/ADR-G02-defense-in-layers.md) · [ADR-G03](../decisions/ADR-G03-separate-agent-identity.md) · [ADR-G04](../decisions/ADR-G04-explicit-eval-gate-waiver.md) · [ADR-G05](../decisions/ADR-G05-one-person-governance-controls.md) · [ADR-G06](../decisions/ADR-G06-data-flow-claims-policy.md).
הפשרה המרכזית: **מהירות מול אכיפה**. בקרה בטקסט מהירה; בקרה בתשתית נכונה יותר ואיטית יותר. בחירה מומלצת: להתחיל מהר, ולסמן במפורש מה לא נאכף.

## 7. דוגמאות ו-case studies
- [governance-prompt-rule-replaced-by-code](../case-studies/governance-prompt-rule-replaced-by-code.md)
- [governance-sync-script-isolation-and-audit-trail](../case-studies/governance-sync-script-isolation-and-audit-trail.md)
- [governance-eval-gate-waiver-made-explicit](../case-studies/governance-eval-gate-waiver-made-explicit.md)

## 8. טעויות ולקחים (כלליים)
- הוראה בפרומפט נתפסת כבקרה. יש להחליף אותה בקוד, ולבדוק את כל הממשקים, כי עותקים שונים של הקוד מקבלים את התיקון בזמנים שונים.
- מדיניות masking יכולה להיות מוגדרת אך לא מחוברת לעמודות. **הגדרה אינה צירוף; יש לבדוק מצב מחובר.**
- סגירת משימת אבטחה אינה ראיה לביצוע הפעולה; יש לדרוש תוצר מתועד.
- טענה של מודל על עצמו ("אני read-only") אינה ראיה ויש לבדוק אותה מול ההרשאות האמיתיות.

### תובנות מקצועיות
1. **הוראות אינן גבולות אבטחה** (עיקרון: טענת "read-only" שיצר המודל אינה מוכיחה דבר; הגבלת schemas בפרומפט בלבד אינה הגבלה).
2. **האצלת ביצוע, לא אחריות** (עיקרון; האחריות אינה נאכפת טכנית, זו עמדה).
המשך התובנות (עלות, תחזוקה, ניידות, Blast Radius (רדיוס פגיעה)): [09-operations](09-operations.md).

## 9. בקרות מומלצות ואתגרי מימוש (`RECOMMENDATION`)
- **בקרות מומלצות:** העברת הבקרות הרגישות ביותר מהוראה בפרומפט לקוד; בידוד ו-audit trail בסקריפטי סנכרון; מעקף מפורש וניתן לביקורת לשער הערכה, עם נימוק ובעלים.
- **אתגרי מימוש נפוצים:** הפרדת זהות בין סוכן לאדם; role קריאה בלבד אמיתי; אישור עצמאי כשהצוות קטן; שחזור מלא של תשובה; הוכחת תנאי ספק. אלה מקומות שכדאי לבדוק בכל ארגון, ולא תיאור של ארגון מסוים.

## 10. מגבלות נפוצות (בדקו אצלכם)
שני מודלי האיום לא תמיד מופרדים בהרשאות; חלק מהבקרות הן בקוד בלבד; אישור אנושי שלא נאכף טכנית; לוג חלקי; תנאי ספק שלא נבדקו. **התייעצות אינה סקירה או אישור אבטחה פורמליים.**

## 11. שיפורים מומלצים (`RECOMMENDATION`)
זהות ו-role נפרדים לסוכן (קריאה על שכבה מצטברת, כתיבה רק ב-scratch); query tag; בדיקות חובה כ-required checks; השהיה לפני merge בהחלטות בעלות השפעה; יומן break-glass לכל bypass; הוספת אדם שני לבקרה רק על החלטות הנחשפות החוצה; ביטול bypass בג'ובים אוטומטיים; הודעה לעובדים על מה נשלח לספק; סקירת הרשאות תקופתית. פירוט: [09](08-governance/09-one-person-governance.md), [12](08-governance/12-security-stages-framework.md).

## 12. תבניות, צ'קליסטים והנחיות
- [templates/approval-matrix.md](../templates/approval-matrix.md) · [templates/data-flow-map.md](../templates/data-flow-map.md) · [templates/incident-review.md](../templates/incident-review.md) · [templates/deployment.md](../templates/deployment.md)
- [procedures/security-hygiene-checklist.md](../procedures/security-hygiene-checklist.md) · [procedures/permission-review.md](../procedures/permission-review.md) · [procedures/approval-matrix-review.md](../procedures/approval-matrix-review.md) · [procedures/deployment-and-rollback.md](../procedures/deployment-and-rollback.md)

---
## UNKNOWN / שאלות פתוחות כלליות
- תנאי הספק (אימון, שימור, residency, תאימות): **UNKNOWN** עד שנבדקו. אין לטעון "אין אימון" או "zero-retention" ללא אימות.
- האם יש הודעה או הסכמה של עובדים על שליחת נתונים לספק: יש לוודא.
- שימור הלוגים בפועל: יש לוודא.
- האם תיקוני הרשאות שבקוד פרוסים בפועל: **UNKNOWN** (קוד = `CONFIG`).
