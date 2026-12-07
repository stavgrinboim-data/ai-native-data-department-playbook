# Maintenance calendar

> `RECOMMENDATION`. לוח תחזוקה לדוגמה למחלקה AI-native קטנה. אין בו נתוני זמן; אין מדידת שעות. תדירויות הן הצעות, לא נוהג מוכח. מקושר ל-[09/05](../playbook/09-operations/05-maintenance-burden.md).

| תדירות | משימה | מקור/נוהל | בעלים |
|---|---|---|---|
| יומי | בדיקת ג'ובים שנכשלו/התראות; בדיקת פרשת ניטור | ניטור | בעלים |
| שבועי | סקירת כשלי evals ושאלות שנענו שגוי; מיון ידע חדש (gotchas) | [eval-case](../templates/eval-case.md), [gotcha](../templates/gotcha.md) | בעלים |
| שבועי | בדיקת הודעות/תקריות פתוחות | [incident-review](../templates/incident-review.md) | בעלים |
| חודשי | [monthly-cost-review](monthly-cost-review.md) | | בעלים |
| חודשי | ניקוי ידע/זיכרון: הסרת ידע מיושן, איחוד כפילויות | | בעלים |
| חודשי | בדיקת תלויות ועדכוני אבטחה | | בעלים |
| רבעוני | [permission-review](permission-review.md) | | בעלים (בעל אישור נוסף: `RECOMMENDATION`) |
| רבעוני | [approval-matrix-review](approval-matrix-review.md) | | בעלים |
| רבעוני | מפת blast-radius וידע משוכפל | [blast-radius](../templates/blast-radius.md) | בעלים |
| רבעוני | סבב סודות ובדיקת גישות | [security-hygiene-checklist](security-hygiene-checklist.md) | בעלים |
| חצי שנתי | [handover drill](handover-and-recovery.md); בדיקת גיבוי ושחזור | | בעלים + בעלים חלופי (`EXPECTATION` עד שנבדק) |
| חצי שנתי | בדיקת נידות ספק (eval על מודל חלופי) | [vendor-portability-map](../templates/vendor-portability-map.md) | בעלים |
| בכל שינוי | [deployment](deployment-and-rollback.md), blast-radius, eval | | בעלים |

## הערות
- החשיבות: **גם המערכת שמנטרת צריכה ניטור**; ג'וב שנכשל חייב התראה.
- תיעוד כל ביקורת הופך אותה מ-נוהג לראיה.

## UNKNOWN
- הזמן הנדרש לכל משימה: לא נמדד.
