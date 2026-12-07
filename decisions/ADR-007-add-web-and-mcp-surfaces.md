# ADR-007 · הוספת ממשקי web ו-MCP

- **סטטוס:** Accepted (הממשקים קיימים); צורת המימוש הראשונה (fork) הוחלפה ב-[ADR-009](ADR-009-retire-web-fork-and-local-copy.md).

## הקשר
הסוכן רץ כקונטיינר ללא פורט HTTP. נדרש widget בפורטל, ובהמשך גישה מ-Claude.

## אפשרויות
לא תועדו. בדיעבד: לחשוף HTTP מהשירות הקיים; wrapper נפרד; MCP בלבד.

## החלטה
Flask wrapper על שרת קיים שמגיש את הפורטל; שרת MCP (FastMCP) שמעביר ל-API של ה-web.

## נימוק
**מתועד (commit ראשון):** "the agent runs as a container with no HTTP port. This deploys a standalone Flask wrapper onto the same server that serves the portal." נימוק רגעי, לא החלטה ארכיטקטונית. MCP: הצעת עמית מוצר.
**TESTIMONY:** "היכולת להציע ממשק נוסף לא אומרת שיש בו צורך"

## השלכות
(+) נגישות. (-) כפילות קוד ופריסה; ל-web פחות כלים מאשר ל-Slack; חסרו שערים; MCP כמעט לא בשימוש. ראו [fork drift](../case-studies/platform-fork-drift.md).
