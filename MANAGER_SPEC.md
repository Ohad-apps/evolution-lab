# בנה מעבדת אבולוציה בעברית RTL. מאות יצורים צבעוניים שוחים במסך, כל אחד עם מוח קט

## Spec
{
 "name": "evolution-lab",
 "goal": "מעבדת אבולוציה אינטראקטיבית בעברית RTL בה מאות יצורים צבעוניים שוחים, אוכלים, נמלטים מטורפים, מתרבים ומתים, בעוד המשתמש שולט בפרמטרים הסביבתיים וצופה באבולוציה בזמן אמת.",
 "core_feature": "סימולציה של אבולוציה עם תורשה ומוטציות של תכונות (מהירות, גודל, ראייה) באמצעות מוח קטן לכל יצור, לצד לוח בקרה בעברית וגרף אוכלוסייה.",
 "screens": [
  "מסך סימולציה ראשי עם יצורים ואוכל",
  "לוח בקרה לשליטה באוכל, טורפים ומוטציות",
  "תצוגת גרף אוכלוסייה ודורות",
  "חלון פרטי יצור (מוח ותכונות)"
 ],
 "features": [
  "מאות יצורים צבעוניים עם מוח קטן",
  "תורשה ומוטציות בתכונות",
  "חיפוש אוכל ובריחה מטורפים",
  "רבייה ומוות טבעי",
  "שליטה בכמות אוכל, טורפים ומוטציות",
  "גרף אוכלוסייה ודורות בזמן אמת",
  "לחיצה על יצור לצפייה במוח ותכונות",
  "שמירה אוטומטית של מצב הסימולציה",
  "תמיכה מלאה בעברית RTL",
  "אופטימיזציה לאייפון (iOS responsive)"
 ],
 "data": "מצב הסימולציה נשמר אוטומטית ב-LocalStorage של הדפדפן, כולל פרטי היצורים, הגדרות המשתמש ונתוני הדורות.",
 "language": "he"
}

## Design
{
 "layout": "rtl mobile-first single-page: top RTL Hebrew control bar, central canvas simulation, bottom real-time population chart, creature detail drawer slides up from bottom on tap",
 "colors": [
  "#0f172a",
  "#1e293b",
  "#334155",
  "#64748b",
  "#94a3b8",
  "#f8fafc"
 ],
 "typography": "system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif; direction: rtl; font-size: 14px; line-height: 1.5",
 "notes": "ריסטרט מינימלי ללא גרדיאנטים או זוהרים. יצורים כעיגולים צבעוניים קבועים, אוכל כנקודות קטנות, טורפים כריבועים כהים. לוח בקרה בעברית RTL עם סליידרים וכפתורים. גרף קווי דק בתחתית. חלון פרטי יצור נפתח מלמטה עם רשימת תכונות ומבנה מוח פשוט. אופטימיזציה למגע על iOS עם requestAnimationFrame ו-requestIdleCallback לשמירה על 60fps עם מאות יצורים. LocalStorage לשמירת מצב הסימולציה, הגדרות ונתוני דורות."
}

## Critique
* Matches spec? Yes — Hebrew RTL structure, simulation canvas, control panel, graph container, and detail modal are all present.
* Biggest weakness? The CSS is truncated mid-rule (`.brain-viz {`), leaving the brain visualization and likely closing tags incomplete.
* Advice: Complete the `.brain-viz` styles and close all open tags; add `pointer-events: auto` to canvas or implement click-through logic so creature selection works.
* Advice: Consider `max-height` and scroll handling for the controls panel on small iOS screens to prevent overlapping the canvas.
* Advice: Add `preventDefault` on touch move for the canvas area to avoid iOS pull-to-refresh during simulation.
