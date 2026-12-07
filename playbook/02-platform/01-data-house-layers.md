# 02.1 · בית הדאטה (Data House): השכבות

> תת-קובץ של [02-platform.md](../02-platform.md) · v0.2
> ![בית הדאטה](../../assets/data-house.png)

**עמדה:** מסתכלים על הפלטפורמה דרך בית הדאטה: Business Context, Ingestion, Storage, Governance, Processing, Modeling, Discovery, Semantic Layer ו-Experience. הסוכן הוא שכבת חוויה מעל תשתית וידע. לא צריך לסיים את כל הבית כדי להתחיל, אבל צריך בסיס אמין לתחום הראשון שבוחרים.

**מסר ההרצאה:** "הבית מוכן. הכול עובד. שמונה קומות, תשתית אחת. Business Context בבסיס, Governance לאורך כל הבית. הבית עובד, אבל מי שעונה לכל השאלות עדיין אדם אחד." לכל קומה יש חלוקה "אני / Claude". דוגמה, Modeling: האדם, יחד עם Finance, מגדיר מהו לקוח משלם ומאשר חריגים; Claude מממש את המודל ב-SQL ועוזר להשוות את התוצאה למספרי Finance.

### פרשנות ואימות
**הערה על ספירה:** 9 שכבות = Business Context (בסיס) + 8 קומות. המודל הוא "מפה לימודית, לא pipeline", מודל הסבר.

| שכבה | אחריות | חלוקת עבודה (TESTIMONY, הרצאה) | שאלת בקרה (RECOMMENDATION) |
|---|---|---|---|
| Business Context | הגדרות וצרכים | אדם מגדיר | מי מאשר את משמעות המטריקה? |
| Ingestion | קליטת מקורות | אדם בוחר מה מחברים; Claude מכין קוד והגדרות | האם הנתונים מגיעים במלואם ובזמן? |
| Storage | אחסון | אדם בוחר מבנה ומאשר | מה המקור ומדיניות השימור? |
| Governance | הרשאות ובקרה | אדם קובע כללי גישה; Claude מסייע בפערים | מי קורא ומי כותב? |
| Processing | עיבוד | אדם מגדיר טיפול בכפילויות | האם התהליך ניתן לשחזור? |
| Modeling | מודל עסקי | עם Finance | האם הגרנולריות וה-joins נכונים? |
| Discovery | קטלוג מדדים | מיישבים סתירות | האם אפשר למצוא ולהבין? |
| Semantic Layer | תרגום שפה עסקית | אדם מגדיר משמעות; Claude מתעד YAML | synonyms והחרגות נכונים? |
| Experience | צריכת מידע | בחירת שאלות וערוצים | התשובה מועילה ונגישה? |

**מיפוי לעוזר הארגוני (פרשנות על המפה, לא תיעוד):**
- אב-הטיפוס פעל על: Business Context (פרומפט כתוב ביד) + Storage (warehouse) + Experience (Slack). **בלי Semantic Layer.**
- Semantic Layer הגיע בהמשך (Cortex Analyst).
- שערי Governance (finance, PII, cost, SQL guard) הגיעו חודשים אחרי ההשקה.
- Discovery: קטלוג מדדים (skill וגיליון); כיוון הסנכרון בין הגיליון ל-YAML לא ברור, ולכן אין לטעון שהגיליון הוא מקור האמת.

**מבנה נתונים טיפוסי (מודל הסבר):** Raw ← Dimensional ← Gold (L0 base, L1 business logic, L2 executive, טבלאות מוחזקות בחלון רענון לילי), שכבת Authoritative (טבלת overrides + view מוסמך). צרכנים קוראים רק מסכמות מאושרות. הכלל נאכף ב-prompts, ב-QA וב-guards.

**ארכיטקטורה מושגית:** משתמש ← ממשק ← clarification ← orchestration ← semantic model / SQL generation ← SQL guard ← warehouse ← evidence/confidence ← תשובה. לא כל שלב נאכף בכל ממשק.

**Going live ≠ Production-ready:** הסוכן הוא Experience מעל תשתית וידע; ראו [02-platform §8](../02-platform.md).

### UNKNOWN
- חלוקת הקומות לפי "מי כתב מה" בפועל: הרצאה, לא ראיה.
- האם מקור הגיליון או ה-YAML הוא הסמכותי.
