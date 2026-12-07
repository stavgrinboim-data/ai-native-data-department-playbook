# 07 | אמינות, דיוק ו-Evals: אמון כדיסציפלינה

> גרסה v0.2. כל טענה מסומנת בתווית ראיה (`OBSERVED`, `CONFIG`, `TESTIMONY`, `RECOMMENDATION`, `UNKNOWN`). טענות `CONFIG` הן על קוד ב-repository, לא על מה שפרוס. הפרק מציג מתודולוגיה ודפוסים מועברים; אין בו מספרי דיוק, עלויות או פרטי אירועים.

## מפת הפרק

| קובץ | תוכן |
|---|---|
| [`07-quality/01-philosophy-and-voice.md`](07-quality/01-philosophy-and-voice.md) | הקשר אישי ופרשנות |
| [`07-quality/02-six-eval-layers.md`](07-quality/02-six-eval-layers.md) | שש שכבות ההערכה |
| [`07-quality/03-accuracy-confidence-trust.md`](07-quality/03-accuracy-confidence-trust.md) | שלושה מושגים נפרדים; למה אין מספר דיוק |
| [`07-quality/04-confidence-gate-and-abstention.md`](07-quality/04-confidence-gate-and-abstention.md) | ה-gate, סיכוני עיצוב, סירובים שגויים, abstention כיכולת הניתנת להערכה |
| [`07-quality/05-transparency.md`](07-quality/05-transparency.md) | מה המשתמש רואה, לפי ממשק |
| [`07-quality/06-regression-and-release-gates.md`](07-quality/06-regression-and-release-gates.md) | רשימת בדיקה לשערי שחרור |
| [`07-quality/07-qa-evolution-timeline.md`](07-quality/07-qa-evolution-timeline.md) | מפת בגרות של ה-QA |
| [`07-quality/08-ai-qa-vs-human-accountability.md`](07-quality/08-ai-qa-vs-human-accountability.md) | AI מסייע, אחריות אנושית |
| [`07-quality/09-lessons.md`](07-quality/09-lessons.md) | הלקחים המרכזיים |
| [`07-quality/10-starting-from-scratch.md`](07-quality/10-starting-from-scratch.md) | מתודולוגיה vendor-neutral להתחלה |
| `procedures/` | eval-suite-design, eval-run-and-calibration, release-gate-review, answer-transparency-review, production-sampling-review |
| `templates/` | eval-case, abstention-case, agent-benchmark-run, confidence-calibration-plan, regression-from-failure |
| `case-studies/quality-*.md` | מקרי בוחן ומחזור חיים בן 12 שלבים |
| `decisions/ADR-Q01..Q04` | החלטות איכות |

## מסרי הליבה

1. `RECOMMENDATION` אין להציג "דיוק" ללא מדידה בייצור. מי שמבקש "כמה מדויק הסוכן" צריך לקבל: "איננו טוענים למספר שלא נמדד".
2. בדיקות SQL ייחוס אינן Evals ברמת הסוכן: אם ה-CI אינו קורא לסוכן, הוא בודק נתונים ולא את הסוכן.
3. Verified Queries הן הנחיה (few-shot) למודל, לא בדיקות.
4. Benchmarks חד-פעמיים מחוץ ל-repository אינם תחליף ל-suite קבוע end-to-end.
5. ציון confidence של שופט LLM הוא הערכה, לא הסתברות מכוילת. סף קבוע ללא כיול הוא החלטה עיצובית, לא מדד.
6. ה-gate עלול לסרב לתשובות נכונות, ושגיאת שופט עלולה לשחרר תשובה (`fail-open`) אם לא תוכננה אחרת. שני אלה דורשים מדידה.
7. שקיפות מינימלית (מקור ותאריך) אינה שקיפות מלאה: בלי SQL ובלי confidence המשתמש אינו יכול לבדוק.
8. בדיקות deployment שאינן נאכפות באופן אחיד (required checks) אינן בקרה; gate שמכוונן רק לנתונים חוסם בטעות או משחרר בטעות.
9. אחריות אנושית אינה בדיקה ידנית של כל תשובה.
10. מעבר על שיחות אמיתיות הוא נוהג, ואינו מדידה שיטתית עד שהוא מתועד ומדורג.

---

## 1. פילוסופיה והנמקה

### עמדה מקצועית

**איך בודקים סוכן בהתחלה?**
מתחילים בשאלות בסיס שהתשובות להן ידועות. מרחיבים כיסוי בבטא סגורה ובעיקר עוברים בעצמם על השאלות והתשובות. הרבה מהבעיות הראשונות נוגעות לטרמינולוגיה שהסוכן לא מבין. לומדים תוך כדי עבודה, מתייעצים עם קולגות ועם קלוד, ומשפרים את מנגנוני ה-QA.

**מה זה Eval ומה צריך לבדוק?**
Eval הוא בדיקה מוגדרת של התנהגות או תוצאה צפויה. יש הבדל בין להריץ SQL ידוע ולוודא שהערך בטווח, לבין לתת לסוכן שאלה ולבדוק את השאילתה שהוא יצר, לבין לבדוק את התשובה המלאה למשתמש. מערכות רבות מחזיקות בדיקות ייחוס, בדיקות קוד והרצות נקודתיות של הסוכן, ואין להן כיסוי מלא של כל השכבות.

**איך בוחרים Ground Truth?**
בשילוב של דוחות קיימים, בדיקות בעזרת AI ובדיקות אנושיות. בסוף האישור באחריות אדם. במטריקות דינמיות צריך להיזהר מהשוואה לערך ישן, ולהגדיר מהו מקור האמת ומהו הזמן הרלוונטי לבדיקה.

**האם לסמוך על הסוכן?**
מי שמכיר היטב את המספרים של העסק מזהה מהר כשמשהו לא מסתדר. אבל גם אדם טועה, וגם AI טועה. אין לצפות מהמשתמשים לעשות QA לסוכן; זה חוטא למטרה.

**מה עדיף, תשובה לא ודאית או סירוב?**
עדיף סוכן שיודע להבחין מתי הוא לא בטוח. אם אפשר להבהיר את השאלה, מצוין. אם לא, עדיף לא לתת תשובה מטעה. גם סירוב שגוי הוא בעיה שצריך למדוד. ציון Confidence אינו מדד דיוק.

**כמה שקיפות צריך לתת למשתמש?**
שקיפות שעוזרת להבין את הלוגיקה והמקור של התשובה, אבל לא מעבירה את האחריות למשתמש. מקור ותאריך הם התחלה; SQL, ראיות וציון ביטחון הם שכבות נוספות.

**אילו בדיקות לבנות אם מתחילים היום?**
לשלב את מנגנוני ה-QA כבר בפרויקט הראשוני: סט קטן של שאלות אמיתיות עם תשובות מוסכמות, כולל מקרים שבהם הסוכן צריך להבהיר או לסרב. בהמשך רגרסיה על כל טעות משמעותית ובדיקות מדגמיות של תשובות אמיתיות.

**איך נראה סט בדיקות מינימלי?**
שאלה פשוטה עם מקור אמת; אותה שאלה בניסוח אחר; מונח עמום שמצריך הבהרה; מקרה עסקי עם חריגים; שאלה שאין לה תשובה מוסמכת. בכל בדיקה מגדירים מה אמור לקרות, לא רק איזה מספר אמור לצאת.

**איך מונעים מצב שהבדיקות עצמן שגויות?**
בודקים גם את הבדיקות. אם אותו AI כותב את השאילתה, את התשובה הצפויה ואת הבדיקה, הוא יכול לשכפל את אותה טעות. מצליבים עם מקור מוסמך ועם הגדרה עסקית שאושרה. לא מסתפקים ב-100% ירוק בלי להבין מה נבדק.

**האם כל שינוי צריך לעבור Eval?**
כן, לשינויים שמשפיעים על התשובות: מודל סמנטי, פרומפט, SQL והגדרות עסקיות. צריך להבחין בין בדיקות שקיימות בקוד לבין בדיקות שרצות ונאכפות בכל פריסה, ולא להציג שער כאילו אי אפשר לעקוף אותו כשאפשר.

### פרשנות

- `TESTIMONY`: בדיקה ראשונית ידנית ובטא עם בקשת 👍/👎 חושפות בעיות אופייניות: טבלה שגויה, נדידת סכמה, clarifier שמרבה לשאול.
- העמדה "המשתמש אינו עושה QA" דורשת גם יכולת בקרה: בלי SQL ובלי confidence המשתמש אינו יכול לוודא (ראו `05-transparency.md`). זו אינה העברת אחריות אלא היעדר יכולת בקרה.
- "אני מכירה את המספרים ולכן מזהה חריגות" הוא `TESTIMONY` חזק, אך זו ביקורת של מי שמכיר את התשובה. משתמשים רגילים אינם במצב הזה, ולכן הטענה אינה תומכת באמון בדיוק עבור משתמשים אחרים.
- Eval Gate שמוצג בפומבי כ"שער אוטומטי שחוסם deploy" צריך להיות מדויק: אם הוא SQL ייחוס שאינו קורא לסוכן, מדלג בנסיבות מסוימות ואינו required check, יש לומר זאת במפורש.

## 2. הבעיה העסקית

סוכן אנליטי שעונה למשתמשי הארגון ללא מתווך אנושי חייב להיות אמין, אבל "אמין" אינו מספר אחד. סיכונים אופייניים (`OBSERVED`, מנוטרלים):

- **SQL תקין, שאלה אחרת:** מונח (synonym) הוצמד לעמודה שמשמעותה שונה; התשובה גדולה פי כמה מהערך הנכון.
- **היקף שגוי:** סוג אוכלוסייה הוחרג בשקט.
- **מקור שגוי:** שאלת חיוב נענתה מטלמטריית מוצר.
- **מנגנון QA שגוי:** ה-gate דחה תשובות נכונות; טווחי eval כוילו ולא תפסו שגיאת מקור.
- **שקט:** מספר סביר-למראה שאיש לא בודק. בלי מדידה אין דרך לדעת את שיעור הטעויות הללו.

העלות העסקית: אם הארגון מפסיק לסמוך, הסוכן מאבד את תפקידו. אם הארגון סומך יתר על המידה, טעות שקטה הופכת להחלטה. לכן הפרק מטפל בשלושה דברים נפרדים: דיוק, ביטחון ואמון (`03-accuracy-confidence-trust.md`).

## 3. מתודולוגיה והתפתחותה

(פירוט ב-`07-qa-evolution-timeline.md`.) מסלול מומלץ (`RECOMMENDATION`):

1. בדיקה ידנית ובטא עם משוב 👍/👎.
2. מודל סמנטי עם Verified Queries.
3. מספר קטן של שאלות ייחוס שרצות מקומית.
4. suite ראשון ב-repository עם CI gate לפני deploy.
5. confidence gate מבוסס שופט LLM, עם בדיקה שהוא מופעל בכל נתיב.
6. כיול וטיפוח טווחים וספים, וריצה תקופתית עם התראה כשהיא נעצרת.
7. benchmark קבוע ברמת הסוכן.
8. מדידת סירובים שגויים, `sql_guard` דטרמיניסטי, שופט מעוגן ב-thread.
9. registry להסמכת מטריקות ונתיב not-answerable דטרמיניסטי.

הלקח המתודולוגי: המנגנונים נבנו בדיעבד, אחד אחרי כשל. ה-eval הראשון הגיע זמן ניכר אחרי הבטא (`TESTIMONY` + `OBSERVED`).

## 4. דפוסי מימוש

| מנגנון | מה בודק | סוג | חוסם? |
|---|---|---|---|
| Clarifier | עמימות לפני ריצה (מספר שאלות מוגבל) | LLM | משהה |
| Metric registry / not-answerable | מטריקות מוסמכות, מסלול "לא ניתן לענות" | דטרמיניסטי | כן |
| Synonyms / מודל סמנטי | זיהוי מונחים | הנחיה | לא |
| בחירת מקור | פרומפט + view סמכותי | הנחיה | לא (נאכף בפרומפט, לא בקוד) |
| `sql_guard` | SELECT בלבד; הסרת projections לא-בדוקות על טבלאות רגישות | דטרמיניסטי | כן |
| RBAC / PII gate | גישה לפי תפקיד | דטרמיניסטי | כן |
| Confidence gate | שופט LLM 0-1 מול SQL+תוצאה, חסימה מתחת לסף | LLM | כן (להחליט על התנהגות בשגיאה ועל תשובות ללא SQL) |
| Abstention | הודעת סירוב קבועה | טקסט | כן |
| Escalation | התראה/כרטיס | דטרמיניסטי | לא |
| Final answer validation | אין | לא | לא |
| Eval gate (deploy) | SQL ייחוס מול טווח | דטרמיניסטי | חלקית |

זרימה מומלצת: שאלה, clarifier, סוכן, `sql_guard` ו-RBAC, ריצה, שופט confidence, footer מקור+תאריך, תשובה או סירוב, התראה.

## 5. תהליכי עבודה (צעד אחר צעד)

כל תהליך מתועד ב-`procedures/`:

1. תכנון suite: `procedures/eval-suite-design.md`.
2. הרצה וכיול: `procedures/eval-run-and-calibration.md`.
3. סקירת שער שחרור: `procedures/release-gate-review.md`.
4. סקירת שקיפות תשובה: `procedures/answer-transparency-review.md`.
5. דגימת ייצור: `procedures/production-sampling-review.md`.
6. הפיכת כשל ל-regression: `templates/regression-from-failure.md`.

## 6. החלטות ופשרות

ראו `decisions/`: ADR-Q01 (עיצוב ה-confidence gate), ADR-Q02 (היקף ה-eval gate), ADR-Q03 (עיצוב טווחים), ADR-Q04 (הפרדת Verified Queries מבדיקות). הפשרות המרכזיות: כיסוי מול סירובים שגויים; טווח רחב (פחות flaky) מול טווח צר (רגיש לשגיאה); gate דטרמיניסטי וזול מול בדיקת סוכן אמיתית ויקרה ורועשת; gate שחוסם הכול מול gate שניתן לעקוף.

## 7. דוגמאות ומקרי בוחן

- `case-studies/quality-gate-false-refusals.md`: סירובים שגויים חוזרים.
- `case-studies/quality-eval-gate-stale-thresholds.md`: ספי eval שמתיישנים ובדיקות SQL ייחוס מול בדיקות סוכן.
- `case-studies/quality-source-bug-static-check.md`: באג מקור שנתפס בבדיקה סטטית.
- `case-studies/quality-reference-sql-vs-agent-gap.md`: הפער בין SQL ייחוס לסוכן.
- `case-studies/quality-circular-validation.md`: ולידציה מעגלית.
- `case-studies/quality-lifecycle-12-step.md`: מחזור חיים של 12 שלבים לכשל איכות.

### דוגמת eval case מנוטרלת (מבנה אמיתי)

```yaml
id: case-001        # Sanitized: structure real, values replaced
category: revenue
difficulty: easy
question: "How many paying customers do we have?"
verified_sql: SELECT COUNT(*) AS n FROM <GOLD>.<authoritative paying view>
expected_type: integer
expected_range: [<LOW>, <HIGH>]     # טווח רחב במכוון
regression_trigger: schema_change
```

הערכה: מריצים את ה-SQL, לוקחים את התא הראשון; PASS אם בטווח, FAIL אחרת, WARN אם NULL. אחוז הצלחה לכל domain על PASS+FAIL; domain נכשל מתחת לסף קבוע. **המגבלה שהמקרה מדגים:** באג מקור לא נתפס כי הטווח הרחב הכיל גם את הערך השגוי וגם את הנכון, בעוד case שכן שטווחו לא כלל את הערך הגולמי כן תפס. ה-gate בודק **סבירות**, לא **משמעות**.

## 8. טעויות ולקחים

(פירוט ב-`07-quality/09-lessons.md`.)

1. **לבדוק את הסוכן, לא רק את SQL הייחוס.** CI שמריץ SQL שמור אינו מגלה שהסוכן יצר SQL אחר או הבין את השאלה אחרת.
2. **SQL נכון אינו תשובה עסקית נכונה.** מונחים, היקף אוכלוסייה, מקור שגוי.
3. **לבנות סוכן, eval ומדידה יחד.** לא זמן ניכר אחרי.
4. **מנגנון בקוד אינו מוכיח שהוא עובד.** ודאו שה-gate רץ בכל נתיב, שה-cron פעיל, ושספים מתוחזקים.
5. **gate שכוונן לדאטה אינו מוכיח דבר על הסוכן.** אם כל שחרור נעשה בעריכת טווח או SQL, מתאימים את הבדיקה לדאטה.
6. **Abstention בלי מדידת הסירובים השגויים הוא חצי מנגנון.** נספרים רק הסירובים, לא נכונותם.
7. **Confidence אינו accuracy ואינו trust.**

## 9. מה עבד ומה לא

**מה שמומלץ להמשיך:** בדיקה סטטית של מקורות; gate של deploy לתפיסת drift נתונים; confidence gate שמסמן שאלה שנסחפה; סירוב עדיף על ניחוש בעיצוב.

**סיכונים לתכנן נגדם:** ספים שמתיישנים; סירובים שגויים; שופט שרואה ראיות חלקיות; ground truth ללא מאשר בלתי-תלוי; ריצה תקופתית שנעצרת בשקט; היעדר suite end-to-end קבוע; היעדר מדידת false-refusal.

## 10. מגבלות נפוצות (בדקו אצלכם)

- אין מדידת דיוק בייצור, דגימה מדורגת אנושית או סט מתויג משאלות אמיתיות.
- אין eval של clarification, abstention, multi-turn, open-ended או cross-interface.
- מקרי "confidence_gate" שהם ספירות SQL רגילות אינם קוראים לשופט.
- בדיקות יחידה (בעיקר mocks) שאינן רצות באף workflow אינן מגינות על דבר.
- בדיקות שאינן required checks אינן חוסמות merge, ושינוי expected ללא סקירה שנייה חושף ל-ולידציה מעגלית.
- בלי cache או seed לסוכן הראשי אין מנגנון שמבטיח עקביות בין תשובות.
- שינוי במודל סמנטי, בפרומפט, בלוגיקת סוכן או החלפת מודל אינם מפעילים regression אוטומטי אם לא חיברו אותם לכך.

## 11. שיפורים מומלצים (`RECOMMENDATION`)

לפי הסדר המומלץ (קודם מדידה):

1. harness ברמת הסוכן כ-suite קבוע (שכבה 5), לפחות להרצה ידנית מתועדת לפני שינוי פרומפט/מודל/מודל סמנטי.
2. דגימת ייצור שבועית מדורגת אנושית (`procedures/production-sampling-review.md`) ומדידת false-refusal ו-confident-wrong.
3. תוכנית כיול ל-confidence (`templates/confidence-calibration-plan.md`) לפני כל שינוי סף.
4. סט abstention/clarification נפרד (`templates/abstention-case.md`).
5. מאשר בלתי-תלוי ותאריך לכל expected value.
6. required status check לפחות עבור שינויי eval/prompt/semantic model; הפיכת fail-open ל-fail-visible (התראה).
7. הפרדת בדיקת שפיות (cardinality מינימלי) מטווח רחב כדי שלא יסתיר שבירה.
8. הצגת SQL/הגדרות/הנחות כברירת מחדל קלה (למשל "show SQL") כדי שהמשתמש יוכל לבדוק אם רוצה.
9. הוספת case אחרי כל כשל משמעותי (`templates/regression-from-failure.md`).

## 12. תבניות ורשימות בדיקה

`templates/eval-case.md`, `templates/abstention-case.md`, `templates/agent-benchmark-run.md`, `templates/confidence-calibration-plan.md`, `templates/regression-from-failure.md`. תבניות קשורות: `templates/failure-report.md`, `templates/deployment.md`.

### רשימת בדיקה לפני שמצהירים על איכות

- [ ] האם המספר שאני מצטט הוא REF, E2E, CORTEX או production? (לא לערבב.)
- [ ] האם הסוכן נקרא בבדיקה?
- [ ] האם יש מאשר ותאריך ל-expected?
- [ ] האם בדקתי גם סירוב/הבהרה, ולא רק תשובה?
- [ ] האם כתבתי "תוקן" ולא "פועל"?
- [ ] האם כל טענת קוד מסומנת `CONFIG` ולא `DEPLOYED`?

## UNKNOWN ושאלות פתוחות כלליות

- `UNKNOWN` האם אפשר לאסוף מדגם מדורג משאלות אמיתיות, ומה האוכלוסייה והמסגור.
- `UNKNOWN` האם אותה שאלה אי פעם נותנת שתי תשובות שונות (עקביות).
- `UNKNOWN` האם סירוב ללא סיבה הוא החלטה מכוונת או פער.
- `UNKNOWN` האם משוב 👎 נבדק באופן קבוע, ועל ידי מי.

## קישורים לחומרי המשך (פרק 07)
**החלטות:** [ADR-Q01 עיצוב ה-confidence gate](../decisions/ADR-Q01-confidence-gate-design.md) · [ADR-Q02 היקף ה-eval gate](../decisions/ADR-Q02-eval-gate-scope.md) · [ADR-Q03 עיצוב טווחים](../decisions/ADR-Q03-range-design.md) · [ADR-Q04 Verified Queries כהנחיה](../decisions/ADR-Q04-verified-queries-are-guidance.md)

**מקרי בוחן:** [תקפות מעגלית](../case-studies/quality-circular-validation.md) · [ספי eval שמתיישנים](../case-studies/quality-eval-gate-stale-thresholds.md) · [סירובי שווא של ה-gate](../case-studies/quality-gate-false-refusals.md) · [מחזור 12 השלבים](../case-studies/quality-lifecycle-12-step.md) · [פער reference SQL מול הסוכן](../case-studies/quality-reference-sql-vs-agent-gap.md) · [באג מקור שנתפס בבדיקה סטטית](../case-studies/quality-source-bug-static-check.md)

**נהלים (המלצה, אלא אם סומן אחרת בקובץ):** [בדיקת שקיפות תשובה](../procedures/answer-transparency-review.md) · [הרצת eval וכיול](../procedures/eval-run-and-calibration.md) · [תכנון סוויטת eval](../procedures/eval-suite-design.md) · [דגימת פרודקשן](../procedures/production-sampling-review.md) · [סקירת שער שחרור](../procedures/release-gate-review.md)

**תבניות:** [Abstention case](../templates/abstention-case.md) · [Agent benchmark run](../templates/agent-benchmark-run.md) · [Confidence calibration plan](../templates/confidence-calibration-plan.md) · [Regression from failure](../templates/regression-from-failure.md) · [Eval case](../templates/eval-case.md)
