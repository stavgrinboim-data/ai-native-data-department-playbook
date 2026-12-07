# 02 · פלטפורמה: בית הדאטה ובניית Elsa

> v0.2 · `CONFIG` = מוגדר בקוד, לא הוכחת פריסה. מצב ענן חי לא נבדק כחלק מהמסמך.

**תתי-קבצים:** [02.1 שכבות בית הדאטה](02-platform/01-data-house-layers.md) · [02.2 מאב טיפוס לפרודקשן](02-platform/02-elsa-prototype-to-production.md) · [02.3 Slack/Web/MCP](02-platform/03-surfaces-slack-web-mcp.md) · [02.4 Build מול Buy ו-Cortex](02-platform/04-build-vs-buy-and-cortex.md) · [02.5 השבוע הראשון](02-platform/05-first-week-story.md) · [02.6 התפתחות התשתית](02-platform/06-infrastructure-evolution.md) · [02.7 השלמות](02-platform/07-supplementary-observations.md)
**החלטות ומקרי בוחן:** [ADR-001..015](../decisions/) · [prototype](../case-studies/platform-first-prototype-lessons.md), [fork drift](../case-studies/platform-fork-drift.md), [first week](../case-studies/platform-first-week-story.md), [ghost copy](../case-studies/platform-ghost-local-copy.md), [go-live ≠ production-ready](../case-studies/platform-go-live-vs-production-ready.md)

---

## 1. פילוסופיה ונימוק

**בית הדאטה.** מסתכלים על הפלטפורמה דרך תשע שכבות: Business Context, Ingestion, Storage, Governance, Processing, Modeling, Discovery, Semantic Layer ו-Experience. הסוכן הוא שכבת חוויה מעל תשתית וידע. לא צריך לסיים את כל הבית כדי להתחיל, אבל צריך בסיס אמין לתחום הראשון שבוחרים.

**איך עובד עוזר text-to-SQL.** המשתמש שואל בשפה טבעית, המערכת מנסה להבין את הכוונה, משתמשת בידע העסקי ובמודל הסמנטי, מייצרת SQL, בודקת אותו ומריצה. התוצאות משמשות לניסוח התשובה. בדוגמה זו Claude משמש לאורקסטרציה ו-Cortex Analyst יכול להציע SQL, עם מסלול SQL ישיר לצידו. הממשקים אינם זהים בכל שלב.

**מהמחשב האישי לשירות.** כשהמערכת מתחילה לשרת אנשים אחרים, היא כבר לא יכולה להיות תלויה במחשב של אדם אחד.

### פרשנות ואימות
1. **סוכן = שכבת Experience** מעל תשתית וידע; אפשר להתחיל בלי לסיים את הבית (TESTIMONY, RECOMMENDATION).
2. **Going live ≠ Production-ready** (תובנה נתמכת חזק): שעות עד הפעלה בענן, חודשים עד שבקרות בקוד.
3. **AI מוריד את מחסום המימוש, לא את מחסום הידע, וגם לא את מחסום התפעול** (עותקים כפולים, שערים, בדיקות).
4. **"כלל שחשוב גם כשהמודל טועה חייב להיות קוד, לא הוראה."** (OBSERVED: בקרות כספים, PII, עלות ו-SQL הוכנסו לקוד אחרי שהיו בתחילה prompt בלבד.)
5. **הליבה:** "one brain, still two bodies". **Cortex:** אין השוואה מדודה.

---

## 2. הבעיה העסקית
- שאלות נתונים חוזרות שהגיעו דרך אדם אחד; צוואר בקבוק אנושי.
- צורך בתשובה בזמן אמת במקום שבו אנשים עובדים (Slack).
- אמינות: SQL תקין שמחזיר מספר עסקי שגוי (לקוחות משלמים).
- מערכת שרצה על לפטופ אינה זמינה 24/7 ואינה בעלת אחריות.
- רגישות: הרשאות, PII, כספים.
- אילוצים: אין תקציב ייעודי; שימוש בתשתיות קיימות.

---

## 3. מתודולוגיה והתפתחותה

**ממדרגה לדרגה (OBSERVED + פרשנות):**
1. skills אישיים ובוט מקומי.
2. ערוץ ובטא סגורה, ואחריה השקה.
3. Cortex Analyst, ואירוח בענן.
4. ממשקי web ו-MCP; ייבוא נוהלי הנדסה.
5. בקרות בקוד, eval ו-gates.
6. איחוד, ביטול ה-fork, מחיקת העותק המקומי.

**אין סדר ליניארי**: הבוט הראשון כבר היה self-service; "production maturity" אינו שלב אחרון אלא מחזור.

**שער מעבר מומלץ (RECOMMENDATION):** לפני הרחבה: זהות שירות מצומצמת, בדיקות end-to-end, לוגים, בעלים, rollback, תקציב ונתיב דיווח.

---

## 4. דפוסי יישום

**ארכיטקטורה מושגית (CONFIG; מודל הסבר):**
```
Slack (Socket Mode) -> שירות בוט (container)       Web: SSO -> שירות web
MCP client (OAuth2/PKCE) -> שרת MCP (ללא LLM) -> API של ה-web
            \                      /
             חבילה משותפת:
   core (מודל, קטלוג כלים) · brain (classifier, brief, confidence judge, footer)
   clarifier (מודל קטן) · guards: sql / pii / finance / cost / org-context
                         |
   Claude Sonnet (tool loop, prompt cache, מספר קריאות מוגבל)
     |- ask_cortex_analyst -> Cortex Analyst (מודל סמנטי YAML; מציע SQL בלבד)
     |- execute_query -> שרשרת guards -> warehouse
     |- יצירת דוחות (Slack בלבד)
     `- read_past_analyses · org_context_lookup · report_failure
                         |
   שופט confidence (מודל קטן) -> סירוב + התראה | תשובה + provenance footer -> לוג שימוש
```
- **דגשים:** הדיאגרמה מושגית; לא כל ממשק מריץ כל שלב. הלולאה וה-prompt קיימים בשני עותקים.
- **שערים:** סדר guards קבוע לפני הרצה; SELECT-only על סכמות מאושרות; הרשאות כספים/עלות/PII לפי זהות **וגם** ערוץ.
- **מודלים:** מודל גדול ללולאה, מודל קטן ל-clarifier ולשופט; prompt cache ([ADR-014](../decisions/ADR-014-model-roles-and-prompt-caching.md)).
- **ידע:** system prompt, domain hints, מודל סמנטי (slim/full), brief route, org-context. ידע אישי מסביבת Claude Code (`known_issues`, `corrections`) **אינו נטען אוטומטית לעוזר הארגוני**.
- **כשלים:** `report_failure` ← הודעה למשתמש; הודעה לצוות ב-Slack; טיקט אוטומטי.
- **שירותים מנוהלים מול נבנו:** [02.4](02-platform/04-build-vs-buy-and-cortex.md). **תשתית:** [02.6](02-platform/06-infrastructure-evolution.md).

---

## 5. תהליכי עבודה

### 5.1 זרימת שאלה ב-Slack (CONFIG)
1. קליטת הודעה: dedup, בניית ה-thread מחדש, בדיקת clarifier (שאלה אחת לכל היותר).
2. "On it…", רמז domain, מסלול brief לפרופיל workspace.
3. הרצת הסוכן: הרשאות finance/cost/PII לפי זהות וערוץ.
4. כלי: Cortex או SQL גולמי; guards בסדר קבוע; תוצאה (preview מוגבל).
5. `report_failure` מסיים את התור אם אין מענה.
6. שופט confidence (רק אם הורץ SQL).
7. footer (מקור ותאריך), כפתורי המשך ופידבק; פרסום; לוג שימוש.

### 5.2 הקמת מערכת דומה מאפס (RECOMMENDATION)
1. צורך אחד ובעלים; ערוץ שבו שואלים.
2. קריאה בלבד, סכמה בפרומפט, כלל זמן והחרגת משתמשים פנימיים.
3. בטא קטנה, 👍/👎, mention-only אם מבקשים.
4. הוסיפו מדידה, eval ו-QA מהר.
5. לפני הרחבה: זהות, בקרות בקוד, לוג, בעלים.
6. רק אז Semantic Layer ומקור אמת; הכניסו אותו כשיש כשלי הגדרה.
7. העבירו לאירוח אמיתי, **וכללו decommission של העותק הישן**.

### 5.3 הוספת ממשק (RECOMMENDATION): [02.3](02-platform/03-surfaces-slack-web-mcp.md).
### 5.4 פריסה (RECOMMENDATION)
הפעלה ידנית מבוקרת; שער eval; build ו-push עם OIDC (בלי מפתחות ארוכי טווח); עדכון שירות; המתנה ליציבות; בדיקות smoke; rollback לפי גרסה. פורסים תמיד מ-main טרי. ראו [תבנית deployment](../templates/deployment.md).

---

## 6. החלטות ופשרות
| # | החלטה | סטטוס |
|---|---|---|
| [001](../decisions/ADR-001-slack-first-interface.md) | Slack קודם | מקובל |
| [002](../decisions/ADR-002-prototype-then-closed-beta-then-launch.md) | אב טיפוס, בטא סגורה, השקה | מקובל |
| [003](../decisions/ADR-003-direct-sql-first-no-semantic-layer.md) | Direct SQL בלי שכבה סמנטית | הוחלף חלקית ב-005 |
| [004](../decisions/ADR-004-laptop-to-ecs.md) | מלפטופ לאירוח בענן | מקובל |
| [005](../decisions/ADR-005-adopt-cortex-analyst.md) | Cortex Analyst | מקובל; ללא השוואה מדודה |
| [006](../decisions/ADR-006-slim-full-semantic-model-routing.md) | ניתוב slim/full | מקובל |
| [007](../decisions/ADR-007-add-web-and-mcp-surfaces.md) | ממשקי web ו-MCP | מקובל; fork הוחלף |
| [008](../decisions/ADR-008-shared-core-intent-and-unification.md) | ליבה משותפת | מיושם חלקית |
| [009](../decisions/ADR-009-retire-web-fork-and-local-copy.md) | ביטול fork ומחיקת עותק | מקובל |
| [010](../decisions/ADR-010-build-vs-buy-reuse-existing-platforms.md) | שימוש בפלטפורמות קיימות | מקובל |
| [011](../decisions/ADR-011-adopt-engineering-discipline-may.md) | ייבוא נוהלי הנדסה | מקובל |
| [012](../decisions/ADR-012-controls-in-code-not-prompts.md) | בקרות בקוד | מקובל |
| [014](../decisions/ADR-014-model-roles-and-prompt-caching.md) | תפקידי מודלים ו-cache | מקובל |
| [015](../decisions/ADR-015-deploy-gate-is-reference-sql-regression.md) | שער פריסה: regression של SQL ייחוס | מקובל, מוגבל |

**פשרות מרכזיות:** מהירות מול סמנטיקה (Cortex דורש מודל מראש); Slack מול הקשר (איבוד הקשר ב-threads); פשטות מול כפילות (web wrapper); שליטה מול ביקורת עצמאית כשיש מפתח יחיד; קנייה מול תחזוקה (YAML ו-stage).

---

## 7. דוגמאות ומקרי בוחן
[prototype lessons](../case-studies/platform-first-prototype-lessons.md) · [first week](../case-studies/platform-first-week-story.md) · [fork drift](../case-studies/platform-fork-drift.md) · [ghost copy](../case-studies/platform-ghost-local-copy.md) · [go-live vs production-ready](../case-studies/platform-go-live-vs-production-ready.md)

---

## 8. טעויות ולקחים
1. **כמה עותקים של העוזר התפצלו** (לפטופ, fork של web, MCP). לקח: כשמשהו מוזר, בדקו אם יש עותק נוסף; כלל ארכיטקטורה שכתוב בקובץ הוא תיעוד, והנאכף הוא מה שנכשל כשמפרים אותו.
2. **בקרה שנוספה אחרי שהמערכת פעלה.** לקח: כלל שחשוב גם כשהמודל טועה חייב להיות קוד.
3. **שער שקיים ולא נורה.** לקח: "בקרה חיובית" שמוכיחה שהשער נורה בתעבורה אמיתית.
4. **הבדיקה בדקה SQL, לא סוכן.** לקח: תנו שם למה שבדיקה מודדת; מעבר שער ≠ איכות הסוכן.
5. **שינויי פלטפורמה גררו עבודה חוזרת.** לקח: מלאי יחיד של מקומות שימוש.
6. **מחשב שנפל:** מערכת שתלויה במכונה אישית אינה זמינה.
7. **לקוחות משלמים:** SQL תקין, מספר שגוי ([03-knowledge](03-knowledge.md)).
8. **לקח כללי:** "AI פתר את מה שהתבקש, באופן מקומי נכון. מה שחסר הוא ידע שלא היה בבקשה."

---

## 9. מה עבד ומה לא
| עבד | לא עבד / חלקי |
|---|---|
| גרסה ראשונה בשעות, בטא קטנה | קוד האב-טיפוס לא נשמר בגרסה מנוהלת |
| Slack כערוץ | MCP לא תפס (בחירה); web/MCP חסרו parity |
| ליבה משותפת (brain, tools, guards) | לולאת הסוכן והפרומפט בשני עותקים |
| Cortex כמסלול מועדף | אין השוואה; תחזוקת YAML ידנית |
| OIDC, תשתית כקוד, תהליך PR | בדיקות לא ב-CI בתחילה |
| gates בקוד | gate שלא נורה עד שתוקן |
| eval corpus | SQL ייחוס; חסם deploys בשל כיול ישן |

---

## 10. רשימת בדיקה: מוכנות לפרודקשן (RECOMMENDATION)
מה שלמדנו שחסר לרוב בין "הופעל" ל-"בשל":
- **פריסה:** הגבלת ענף וסביבה עם approval; שער eval חובה שאינו מדלג בשקט; smoke tests; rollback; health check והתראה לשירות.
- **בדיקות:** חבילת הבדיקות רצה ב-CI כ-required check; סורק קוד סטטי כ-required.
- **ביקורת שינויים:** כשיש מפתח יחיד, מנגנוני בקרה (gates, tests, evals) מחליפים ביקורת עצמאית ככל האפשר.
- **ממשקים:** חבילה משותפת אחת ובדיקת חוזה בין ממשקים; escalation אנושי ו-feedback בכל ממשק; ניטור בריאות לכל surface.
- **מדידה:** לוג שימוש עם מזהה משתמש; observability לשיחות; מדידת דיוק בייצור; כיול confidence.
- **Cortex:** עותק יחיד של המודל הסמנטי (שלושה עותקים הובילו לדריסה).
- **תיעוד:** README עדכני, ובדיקה שמסמכי האדריכלות תואמים לקוד.

---

## 11. שיפורים מומלצים (RECOMMENDATION)
1. שאלו "איפה הקוד ייפרס ומי יפרוס" **לפני** שמבקשים wrapper.
2. חבילה משותפת + בדיקת חוזה בין ממשקים + גרסה מזוהה לכל surface.
3. CI שבודק התאמה; pytest ו-static analysis כ-required checks.
4. Deployment environment עם approval; smoke tests קצרים; rollback לפי SHA.
5. Health check ו-alarm לשירות; ניטור ל-web/MCP.
6. "בקרה חיובית" לכל gate: מדד שמוכיח שהוא נורה.
7. סט eval שמריץ את הסוכן האמיתי (לא רק SQL ייחוס); ציינו מה נמדד.
8. Decommission checklist: עותקים, consumers, סודות, כיבוי חיבורים, מלאי.
9. מדידה (שימוש חוזר, שאלות שנפתרו ללא התערבות, איכות) מהתכנון.
10. ADR לכל החלטה פלטפורמית.
11. שער מעבר "מופעל ← בשל" כרשימה מפורשת: זהות שירות מצומצמת, e2e, לוגים, בעלים, rollback, תקציב, נתיב דיווח.

---

## 12. תבניות, צ'קליסטים והנחיה
[deployment](../templates/deployment.md) · [agent-contract](../templates/agent-contract.md) · [blast-radius](../templates/blast-radius.md) · [metric-contract](../templates/metric-contract.md) · [eval-case](../templates/eval-case.md) · [failure-report](../templates/failure-report.md) · [cost-review](../templates/cost-review.md).

**צ'קליסט הוספת ממשק:** צורך מוכח · מקום פריסה ומפעיל · חבילה משותפת · guards זהים · feedback · escalation · log · בעלים.
**צ'קליסט decommission:** רשימת consumers · עצירת תהליכים ישנים · ביטול סודות ישנים · בדיקה שאין חיבור כפול · מחיקת עותקים · רישום ב-registry.

---

## שאלות פתוחות
1. DataBot מול העוזר הארגוני: אותו מוצר או נפרד.
2. מי המליץ על Cortex ומה הייתה ההשפעה.
3. מדוע הועתק קוד ה-web במקום להיות תלות (אין מסמך).
4. האם הדוגמאות לשאלות בבטא ותגובות לניסיונות הגבול התנהגו כראוי.
