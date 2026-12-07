# 06.14 | Envelopes והקיט הציבורי: מושג, לא מימוש פנימי

> **`Envelopes` מובנים וחסומי גודל אינם קיימים במימוש הפנימי.** המונח מופיע רק בחומרי ההרצאה ובקיט הציבורי `virtual-data-team`. המנגנון הפנימי הוא ה-Dispatch Standard בטקסט חופשי.

### עמדת המחברת
אין הצהרה אישית על envelopes בתשובות המאושרות. בחומרי ההרצאה מופיעה ההדגמה "לפתוח מעטפה אחת". אין לייחס לה טענה על מימוש.

### פרשנות ואימות

#### מה קיים בכל צד
| ממד | קיט ציבורי (reference, MIT) | פנימי |
|---|---|---|
| מצב | תבנית לימודית, דאטה סינתטי, רמות 1-3 ללא קוד | חי, מבוזר |
| Registry/חוזים | YAML + בלוק CONTRACT; סקריפטי `validate_registry` ו-`sync_contracts --check` | registry, **המאמת אינו קיים מקומית**, CONTRACT לא נקרא |
| ניתוב | **dispatcher ב-Python מאכוף** מול registry: חוסם רקורסיה, עומק, תקציב tokens; מאמת פלט (`CONFIG` בתוך הקיט בלבד) | פרוזה **ללא אכיפה** |
| Envelopes | Task/Result envelopes עם `validate_result()` ובדיקות. ברמה 3 העתק-הדבק ידני | **לא נמצא.** Dispatch Standard חופשי |
| Guardrails | request guard, SQL read-only, allow-lists. הקיט עצמו: "regex, **not a security boundary**" | hooks שמזריקים תזכורות |
| בדיקות | חבילת בדיקות מתועדת עוברת בקיט; CI לא רץ ב-GitHub; מצב LLM לא רץ חי. לא שוחזר באופן עצמאי | |
| תפקיד אנושי | "אדם מאשר כל מה שמשנה את העולם": הנחיה בלבד | |
| תפקידים | ארכיטקטורת reference: חלק מלאים, רובם stubs שמחזירים `not_implemented` | ראו [02-counts](02-counts-and-numbers.md) |

#### הקיט הוא Reference Architecture
התייחסו אליו כאל **תבנית והדגמה**, לא כ"מה שרץ אצלנו". מותר לצטט את המושגים (envelope, dispatcher, role contract) כרעיונות. אסור: "הניתוב נאכף" (נכון בקיט, לא בפנים), "ה-CI gate והספים רצים", "כל התפקידים פעילים".

#### Dispatch Standard הפנימי (`POLICY`)
כל משימה שמועברת לסוכן משנה חייבת לציין: **למה** (המטרה), **Definition of Done**, **בדיקה דטרמיניסטית** (row count, סף ציון, התאמת schema, קובץ קיים). הוא טקסט חופשי: ללא schema, ללא תקרת גודל, ללא לוג מובנה, והלוג חותך פרומפטים, ולכן אי אפשר לבקר handoff מקצה לקצה.

#### מה זה אומר למי שבונה (`RECOMMENDATION`)
עברו ל-envelope מובנה רק כשהתיאום הופך לבעיה: תבנית ב-[task-handoff-envelope](../../templates/task-handoff-envelope.md), כולל תקרת גודל, מצב "verified vs hypothesis" וולידציית תוצאה. עד אז Dispatch Standard מספיק כדרך עבודה פשוטה. [ADR-T08](../../decisions/ADR-T08-dispatch-free-text-over-envelopes.md).

---
## UNKNOWN / שאלות פתוחות
1. האם הקיט ירוץ מחדש בבדיקות (לא הורץ). `UNKNOWN`.
