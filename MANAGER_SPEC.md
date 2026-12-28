# בנה מעבדת אבולוציה בעברית RTL. מאות יצורים צבעוניים שוחים במסך, כל אחד עם מוח קט

## Spec
{
 "name": "evolution-lab",
 "goal": "מעבדת אבולוציה אינטראקטיבית בעברית RTL בה מאות יצורים צבעוניים שוחים, אוכלים, נמלטים מטורפים, מתרבים ומתים, עם תורשה ומוטציות של מוח, מהירות, גודל וראייה, גרף אוכלוסייה ודורות, שליטה בכמות האוכל, הטורפים והמוטציות, בדיקת מוח ותכונות של יצור בלחיצה, ושמירה אוטומטית, מותאם לאייפון ואתר אינטרנט.",
 "core_feature": "סימולציית אבולוציה בזמן אמת עם מאות יצורים, מוחות קטנים עם תורשה ומוטציות, גרף אוכלוסייה ודורות, שליטה בפרמטרים בסרגל כלים בעברית RTL, ובדיקת פרטי יצור בלחיצה.",
 "screens": [
  "מסך ראשי עם קנווס סימולציה, סרגל כלים בעברית RTL, גרף אוכלוסייה ודורות, וחלון מידע ליצור שנבחר"
 ],
 "features": [
  "ממשק עברית RTL מלא ומובייל-פרסט",
  "מאות יצורים צבעוניים אנימטיביים",
  "מוח קטן לכל יצור עם תורשה ומוטציות (מהירות, גודל, ראייה)",
  "חיפוש אוכל, בריחה מטורפים, רבייה ומוות",
  "שליטה בכמות אוכל, טורפים וקצב מוטציות",
  "גרף אוכלוסייה ודורות בזמן אמת",
  "לחיצה על יצור להצגת מוח ותכונות",
  "שמירה אוטומטית של הגדרות",
  "מותאם לאייפון עם פקודות מגע גדולות",
  "ללא טקסט חתוך או חפיפה"
 ],
 "data": "הגדרות משתמש (כמות אוכל, טורפים, מוטציות) נשמרות ב-localStorage; מצב הסימולציה (יצורים, מזון, דורות) רץ בזיכרון בזמן אמת ואינו נשמר בין טעינות.",
 "language": "he"
}

## Design
{
 "layout": "single-page mobile-first RTL Hebrew interface with a full-screen simulation canvas, bottom toolbar for controls, top header for stats, real-time population graph overlay, and a bottom info panel for selected creature details.",
 "colors": [
  "#0f172a",
  "#1e293b",
  "#334155",
  "#f8fafc",
  "#94a3b8",
  "#22d3ee",
  "#f472b6",
  "#a78bfa",
  "#34d399",
  "#fbbf24"
 ],
 "typography": "'Segoe UI', 'Arial', 'Tahoma', sans-serif",
 "notes": "Rebuild from scratch. All JS getElementById calls must match existing HTML element IDs. Canvas and info elements must be defined in HTML. Mobile-first with large touch controls. Hebrew RTL layout. No clipped or overlapping text. Restrained colors, no gradients or glow."
}

## Critique
* Matches spec: Strong RTL Hebrew foundation with mobile-first layout, canvas simulation layer, controls panel, population graph, and creature detail modal all present.
* Biggest weakness: CSS is truncated mid-file (modal-header closes abruptly), leaving the UI incomplete and missing critical mobile touch targets, graph rendering structure, and overflow safeguards.
* Advice: Complete the CSS, ensure all buttons are ≥44px for iPhone touch, add `word-break: normal` / RTL-aware text truncation to prevent clipped Hebrew, and implement the graph canvas plus localStorage settings logic.
* Advice: Add simulation pause/resume and reset controls to the toolbar, and verify `pointer-events: none` on `#ui-layer` doesn’t block canvas creature selection.
* Advice: Test on iPhone Safari with `maximum-scale=1.0` and `user-scalable=no` to confirm zoom is disabled and touch targets remain accessible.
