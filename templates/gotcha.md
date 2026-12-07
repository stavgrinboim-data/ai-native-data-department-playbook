# Gotcha entry (רשומת מלכודת)

> `RECOMMENDATION`. פורמט נפוץ ופשוט: known-issues log בפורמט **Symptom / Root cause / Rule**, ו-corrections log בפורמט Wrong / Correct / Why. לרוב אין בהם ID, בעלים, היקף, סטטוס או תפוגה. קיט ציבורי מציע חמישה שדות: Trap, Why, Agent rule, Applies to, Owner (reference implementation). "Gotchas Book" הוא מונח הקיט; "Trap Book" כינוי מההרצאה.
> קשור: [03 Gotchas](../playbook/03-knowledge/03-gotchas-corrections-duplication.md).

## מתי לפתוח רשומה
בכל פעם שמישהו אומר "רגע, משהו כאן לא נכון" והסיבה אינה באג חד-פעמי: הנתון נראה סביר אבל מטעה, לפי כלל שניתן לנסח. לא כל באג הוא gotcha; באג חד-פעמי הולך ל-Jira.

## שדות

| שדה | חובה | הנחיה |
|---|---|---|
| `id` | כן | יציב, לפי תחום (G-REV-001) |
| `title` | כן | שם קצר של המלכודת |
| `status` | כן | `active` / `superseded` / `retired` / `hypothesis` |
| `symptom` | כן | מה רואים: מספר/תשובה/רשימה שגויה, ומה הייתה הציפייה |
| `root_cause` | כן | הסיבה העסקית/טכנית (ה-Why) |
| `rule` | כן | משפט אחד בפעולה. אם צריך יותר משניים, ההגדרה שייכת לחוזה המטריקה |
| `applies_to` | כן | מטריקות, טבלאות, עמודות |
| `affected_consumers` | כן | מי צריך לדעת: סוכנים, prompts, מודל, בדיקות, דוחות, אנשים |
| `source_of_truth` | כן | היכן הכלל המלא |
| `detected_by` | מומלץ | בדיקה אוטומטית / אדם / stakeholder |
| `owner` | כן | מי אישר שזה אכן כך בעסק |
| `approved_on` / `review_by` | כן | תאריכים |
| `regression` | מומלץ | מה הבדיקה, ובאיזו שכבה (reference / generated / end-to-end) |
| `supersedes` / `superseded_by` | לפי צורך | קישור |
| `propagation_log` | מומלץ | אילו צרכנים עודכנו ומתי; מה פתוח |

## דוגמה ממולאת (מסוננת)

```markdown
## G-USR-003: עמודת "כניסה אחרונה" אינה משקפת כניסות

- status: active
- symptom: רשימת "לא חזרו" שנוצרה מהעמודה הכילה workspaces שמבדיקה חיצונית של צוות אחר
  כן חזרו. השגיאה קטנה יחסית, אך מהותית לצרכן.
- root_cause: ברמת workspace העמודה לעיתים משקפת את זמן היצירה ולא כניסה אמיתית;
  ברמת משתמש היא ריקה; לאדם יכולים להיות כמה workspaces.
- rule: לעיסוק בהתמדה/נטישה להשתמש בטבלת אירועי הכניסה ובתאריך הרשמה ברמת משתמש. אין להשתמש בעמודה הגולמית.
- applies_to: engagement, churn, "last seen/last active"
- affected_consumers: [agent prompt, semantic model, analysts' agent files, QA checklist]
- source_of_truth: <metric contract: user_activity>
- detected_by: stakeholder (בדיקה חיצונית שמצאה את הפער, לא בדיקה אוטומטית)
- owner: Product (תפקיד)
- approved_on: <date>   review_by: <date>
- regression: E2E-LOGIN-001 (end_to_end), לא reference בלבד
- propagation_log:
    - prompt: done (נתיב ה-web בלבד; parity בין נתיבים לא נבדק)
    - semantic model: open (העמודה עדיין חשופה עם synonyms)
```

## הנחיות
1. כתבו מהצד של הצרכן: מה ה-agent/האדם יעשה אחרת.
2. כל רשומה מקושרת ל-`consumers`. רשומה ללא צרכנים אינה מגיעה לאף אחד.
3. הרשומה לא מחליפה את התיקון. היא מתעדת למה התיקון נחוץ.
4. כשהכלל משתנה: סמנו `superseded` וקשרו; אל תמחקו.
5. עדכון gotcha הוא גם שלב ב-[blast-radius](blast-radius.md).

## אנטי-דפוסים
1. **רשומה ארוכה כמו מסמך** ללא Rule אחד ברור.
2. **ללא בעלים/תאריך**: לא ניתן לדעת אם עדיין נכונה.
3. **פרישה לפי גיל בלבד** שמוחקת ידע נכון או משאירה שגוי.
4. **רשומה שסותרת SSOT עדכני** ונשארת נטענת תמיד.
5. **תיעוד הלקח במקום אחד** בלבד (זיכרון אישי) כשצרכנים אחרים לא רואים אותו.
6. **הצגה שהסוכן "למד"** כשהרשומה רק כתובה. כתיבה אינה למידה (`TESTIMONY`).
7. **Rule לא בדיק**: "היזהרו מהעמודה". חייבים פעולה חלופית.
8. **ערבוב סוגים** (תחביר SQL, הרשאות, סמנטיקה, פייפליין) בלי שדה סוג.

## UNKNOWN
- האם יוחל מבנה זה רטרואקטיבית על רשומות קיימות, או רק מכאן.
- מי קורא ומתחזק את ה-propagation log.
