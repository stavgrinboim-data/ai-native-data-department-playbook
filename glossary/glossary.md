# מילון מונחים

מסודר לפי סדר אלפביתי של המונח באנגלית. כל שורה: מונח, הסבר בעברית, ותווית ראיה לפרקטיקה. תווית על מונח מתארת את מצב הפרקטיקה כפי שנבדקה, ולא פריסה חיה. קוד ב-`main` הוא `CONFIG`.

| מונח | הסבר | תווית |
|---|---|---|
| Abstention | הימנעות ממענה כשאין ידע או ביטחון מספיק, במקום ניחוש: «עדיף לא לתת תשובה מטעה». כולל גם סירוב שגוי, שצריך למדוד | CONFIG (מנגנונים בקוד, לא מכוילים); העדפה: TESTIMONY |
| Agent / Skill / Script | Script ללוגיקה קבועה; Skill לתהליך חוזר עם שיקול דעת; Agent להתמחות ובחירת דרך פעולה לפי משימה | RECOMMENDATION |
| Agentic מול Autonomous | Agentic: הסוכן מתכנן ומבצע בגבולות שהוגדרו, ואדם מאשר דברים בעלי משמעות. Autonomous: הכול מקצה לקצה לבד | TESTIMONY (עיקרון) |
| Audit trail מול Explainability | יומן מראה מה בוצע; הוא לא מסביר למה המודל החליט. רציונל שנרשם אינו הוכחה לחשיבה בפועל. אין לטעון «audit trail מלא» | RECOMMENDATION (הבחנה) |
| Authentication מול Authorization | זיהוי מי המשתמש מול קביעה מה מותר לו. יש לבדוק כל אחד מהם בנפרד לכל ממשק | CONFIG |
| Blast Radius (רדיוס פגיעה) | כל הגדרה או יכולת חדשה מוסיפה צרכנים; שינוי חייב להיבדק מול כל מי שנשען עליו. ככל שהמערכת גדלה, קשה יותר לנתח אותו | TESTIMONY; הבדיקה בפועל ידנית לפי מקרה (OBSERVED) |
| Break-glass | יומן וסף מוגדר לעקיפת בקרה בחירום | RECOMMENDATION |
| Business Drift | שינוי בהגדרה העסקית (למשל «לקוח פעיל»). בדיקה טכנית לא מחליטה מה ההגדרה הנכונה; דורש בעלים והחלטה | TESTIMONY (הבחנה) |
| Confidence gate | שער ציון ביטחון: מודל שופט מעריך עצמית את הערך והתשובה נדחית מתחת לסף. הציון הוא הערכה עצמית של LLM, לא הסתברות ולא מכויל; יש להחליט במפורש על fail-open/closed בשגיאת השופט | CONFIG |
| Containment מול Remediation | Containment: צמצום חשיפה מיידי (למשל מניעת מענה בתחום בעייתי והפניה אליו). Remediation: תיקון שורש. «Containment לפני remediation» | CONVENTION |
| Corrections (קובץ תיקונים) | קובץ למידה שבו נרשמים מקרים בהם הסוכן טעה במטריקה, נטען כהקשר לסוכנים | CONVENTION |
| Cortex Analyst | שירות text-to-SQL של Snowflake הפועל מול מודל סמנטי. מסלול אחד לצד מסלול SQL ישיר | OBSERVED; יתרון עלות או ביצועים: UNKNOWN |
| Data House (בית הדאטה) | מסגרת פרשנית: Business Context, Ingestion, Storage, Governance, Processing, Modeling, Discovery, Semantic Layer, Experience. הסוכן הוא שכבת Experience מעל תשתית וידע | TESTIMONY (מסגרת פרשנית, לא תיאור יישום) |
| Definition of Done | רשימת תנאים לסגירת פריט. המומלץ: סיבת שורש, תיקון או Containment, בדיקת השאלה המקורית, רגרסיה, עדכון צרכנים, חזרה למשתמש, מעקב | RECOMMENDATION |
| Dispatch Standard | נוהל האצלה: בכל משימה לסוכן, «למה», definition of done ובדיקה דטרמיניסטית. טקסט חופשי שאינו נבדק סכימתית | POLICY (DOC) |
| Dormant / Frozen (רדום, מוקפא) | תפקיד סוכן שנשמר אך אינו פעיל. ספירות סוכנים אינן חלק מהמתודולוגיה ואין להציגן כנוכחיות; אין סף אוטומטי | OBSERVED; סף: UNKNOWN |
| Elsa (אלסה) | סוכן הדאטה (Slack, Web, MCP): מענה עצמאי לשאלות נתונים. קוד ב-main אינו הוכחת פריסה | OBSERVED; פרטי פריסה: UNKNOWN |
| Envelope | הודעה מובנית וחסומת גודל בין סוכנים דרך המנהל. קיימת בקיט הציבורי ובחומרי ההרצאה; **לא נמצאה במימוש הפנימי** | CONFIG (קיט ציבורי); פנימי: UNKNOWN |
| Eval / Eval gate | בדיקה מוגדרת של תוצאה צפויה. ה-gate הוא בעיקר reference SQL ואינו קורא לסוכן. הרצת eval אוטומטית קבועה אינה מובטחת | CONFIG |
| Evidence labels (תוויות ראיה) | TESTIMONY, OBSERVED, CONFIG, DEPLOYED, POLICY, CONVENTION, ENFORCED, RECOMMENDATION, EXPECTATION, UNKNOWN | POLICY |
| Fail-open / Fail-closed | Fail-open: בכשל של הבקרה המערכת ממשיכה (למשל שגיאת שופט הביטחון). Fail-closed: בכשל הבקרה חוסמת | CONFIG |
| Going live ≠ Production-ready | הבחנה: עלייה לאוויר אינה בגרות ייצור (בקרות, ניטור, בעלות, שחזור) | RECOMMENDATION |
| Gotchas Book / Trap Book | «ספר המלכודות»: מה קרה, למה, מה הכלל הנכון ולמי הוא חל. ידע לכל המחלקה, לא רק לסוכן; אינו למידה אוטומטית. Trap Book הוא הקונספט מ-The Human Moat; בקיט הציבורי הקובץ נקרא Gotchas Book | TESTIMONY (קונספט); קריאה אוטומטית בזמן ריצה: לא נמצאה |
| Ground truth | ערך ייחוס לבדיקה: דוחות קיימים, בדיקות בעזרת AI ובדיקות ידניות. אינו מאמת בלתי תלוי | CONVENTION |
| Handover | העברת המחלקה למחליף. ציפייה שהתיעוד יעזור; לא נבדק, ויש צורך בבעלים אנושי | EXPECTATION |
| Human Moat | היתרון האנושי: ההגדרות העסקיות, הידע המתועד והשיפוט, ולא כתיבת השאילתה. הקיט the-human-moat-kit | TESTIMONY |
| Human-in-the-loop | אדם במוקדי ההחלטה: הגדרה עסקית, בדיקה, אישור | CONVENTION |
| Instruction ≠ Security boundary | הוראה בפרומפט, בקובץ תפקיד או בזיכרון משפיעה על התנהגות סבירה, לא על מה שהמערכת מאפשרת. תשובת מודל על עצמו אינה ראיה. הפרדה בין שכבות היא כלל עבודה, לא הרשאה | CONVENTION; גבול נאכף: רק היכן שנבדק (DEPLOYED עם תאריך) |
| Self-review מול Independent review | סקירה עצמית של בעלת המחלקה אינה ביקורת עצמאית. במחלקה של אדם אחד אין reviewer עצמאי; אישור קבוע למיזוג הוא החלטה מוצהרת, לא אישור עצמאי | RECOMMENDATION (בקרה עצמאית) |
| Known issues | קובץ תקלות ידועות ללמידה ולהקשר סוכנים, מקבילה לספר המלכודות | CONVENTION; CONFIG חלקי |
| Least privilege | מתן הרשאה מינימלית לצורך. סוכן שעונה על שאלות אינו צריך כתיבה; גם SQL Guard אינו תחליף ל-role שמוגבל לקריאה | RECOMMENDATION |
| MCP | Model Context Protocol: ממשק חיבור כלים ונתונים | OBSERVED |
| Metric registry | רישום מטריקות שבו שאלה על מטריקה שאינה מוגדרת מחזירה NOT_HELD ולא ניחוש | CONFIG |
| Model Tiering | מדיניות בחירת מודל לפי מורכבות, איכות ועלות. כלל עבודה, לא ניתוב אוטומטי מאומת | POLICY |
| Motek (מותק) | המנהל הראשי (Tier 0). השם הוא תווית בלבד וללא משמעות טכנית. זהות ניהולית (working role) ופרוטוקול בפרוזה: לא קוד, ללא ניתוב נאכף; לא הוכח שכל משימה עוברת דרכו. בחירת מודל לפי עלות-איכות מוטלת עליו כדרישת עבודה, לא ניתוב אוטומטי מאומת | TESTIMONY; ניתוב: CONVENTION |
| Paying Customers (לקוחות משלמים) | המקרה המרכזי של «SQL נכון ≠ תשובה נכונה»: מנויים גולמיים אינם כוללים חריגים פיננסיים. הפתרון: view סמכותי; אימוץ אצל הצרכנים לא שלם | OBSERVED |
| Prompt caching | שמירת הקשר ארוך חוזר במטמון כדי לא לשלם עליו בכל קריאה | TESTIMONY |
| Prototype / Beta / Production | מסגרת מומלצת: Prototype: מידע מוגבל והרשאות מינימליות; Beta: משתמשים מוגדרים, QA, משוב; Production: בקרות נאכפות, ניטור, תקציב, בעלות, שחזור | RECOMMENDATION |
| Reference Architecture | הקיט virtual-data-team: חומר לימודי, לא העתק של המערכת החיה | CONFIG (ריפו ציבורי) |
| Reference-SQL eval מול Agent-level eval | הראשון מריץ SQL שמור מול טווח ולא קורא לסוכן; השני שואל את הסוכן ובודק שאילתה ותשובה מלאה. «Correct SQL ≠ Correct Answer» | CONFIG (הראשון); השני: ad hoc |
| Regression case | מקרה בדיקה שמקבע התנהגות אחרי טעות. מקרה reference SQL אינו בודק את הסוכן, ולכן אינו מבטיח שהטעות לא תחזור | OBSERVED |
| Report Failure | כלי דיווח כשל: הודעה פשוטה למשתמש ולצוות הדאטה סיבה וראיות. נבנה חודשים אחרי הבטא, בלי dedup, הודעה או ניטור; לא כל כשל בכל ממשק מדווח | CONFIG; כיסוי: UNKNOWN |
| Schema Drift | שינוי מבני במחסן (עמודה שנעלמה). אפשר לבדוק טכנית (סקריפט שמשווה מודל למחסן) | CONFIG חלקי |
| Self-service analytics | הנגשת נתונים לעובדים ללא מתווך אנושי; מטרת הסוכן | TESTIMONY |
| Semantic model (מודל סמנטי) | קובץ YAML ל-Cortex: טבלאות, קשרים, מונחים ו-Verified Queries. עוזר לסוכן להבין את השפה העסקית | CONFIG |
| Single Source of Truth | מקור אחד שמגדיר מאיפה לוקחים את המספר ואיך מחשבים אותו; לא מספיק להסביר לסוכן אם כל צרכן מחשב לבד | TESTIMONY; אימוץ: OBSERVED חלקי |
| SLG | Sales-Led Growth. מעבר מ-PLG: תפקיד אנליסט PLG הוחלף באנליסט צמיחה | OBSERVED (DOC) |
| sql_guard | בדיקות דטרמיניסטיות על SQL שנוצר: חסימת שדות לא נבדקים בטבלאות PII ופיננסיות, SELECT לקריאה בלבד בסכמות מאושרות. אינו תחליף ל-role מוגבל | CONFIG (חסימה בקוד; אינו `ENFORCED` ברמת המסד) |
| Synonym | מונח שמיפוי אל עמודה במודל הסמנטי. מיפוי שגוי של WAU לסכום מתגלגל נתן ערך גבוה «פי כמה» | OBSERVED |
| Tier 0 / Tier 1 / Tier 2 | Tier 0: המנהל (תיאום). Tier 1: ראשי צוותים. Tier 2: מומחים. הרמות מוגדרות בקבצי הסוכנים (CONTRACT) ואינן נאכפות | CONFIG |
| Verified Query | שאילתה מאומתת שמשמשת Cortex כדוגמה (few-shot, הנחיה) בזמן מענה. אף בדיקה אינה מריצה אותן. אינה Reference SQL: זה ה-SQL השמור במקרה eval ומשמש לבדיקה | CONFIG |
| WAU | Weekly Active Users: משתמשים ייחודיים בשבוע, לא סכום ספירות יומיות בחלון 7 ימים | TESTIMONY (הגדרה); מדידה: UNKNOWN |
| Zero-sum roster | כלל: לפני הוספת סוכן, אחד רדום מקודם או מוצא (לא נאכף בבדיקה) | POLICY (DOC) |
