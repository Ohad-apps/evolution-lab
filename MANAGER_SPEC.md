# בנה מעבדת אבולוציה בעברית RTL. מאות יצורים צבעוניים שוחים במסך, כל אחד עם מוח קט

## Spec
{
 "name": "מעבדת אבולוציה",
 "goal": "סימולציה אינטראקטיבית של אבולוציה עם מאות יצורים, אוכל וטורפים, כולל גרף אוכלוסייה ובקרת פרמטרים בעברית RTL.",
 "core_feature": "יצורים צבעוניים עם מוח קטן, תכונות תורשתיות ומוטציות המחפשים אוכל, נמלטים מטורפים ומתרבים בסביבה דינמית.",
 "screens": [
  "מסך ראשי עם סימולציה",
  "לוח בקרה עם מחוונים",
  "גרף אוכלוסייה ודורות",
  "פאנל פרטי יצור (מוח ותכונות)"
 ],
 "features": [
  "ממשק RTL בעברית",
  "אופטימיזציה לאייפון ומגע",
  "שמירה אוטומטית",
  "שליטה בכמות אוכל, טורפים ומוטציות",
  "השהיה ואיפוס",
  "קליק על יצור להצגת פרטים"
 ],
 "data": "מצב הסימולציה מאוחסן ב-localStorage של הדפדפן.",
 "language": "he"
}

## Design
{
 "layout": "rtl mobile-first single-page application: top fixed Hebrew header with pause/reset/save controls; center full-screen canvas simulation with distinct creatures, food, and predators; bottom persistent RTL control panel with labeled sliders and live values; right-side overlay drawer for creature details (brain/traits); bottom-right floating population/generation graph; RTL Hebrew typography throughout with no clipped or overlapping text.",
 "colors": [
  "#0B1021",
  "#E5E7EB",
  "#10B981",
  "#EF4444",
  "#3B82F6",
  "#F59E0B"
 ],
 "typography": "system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, 'Noto Sans Hebrew', sans-serif; RTL direction, large legible sizes for stats and labels.",
 "notes": "Hebrew RTL interface optimized for iPhone touch. Canvas creatures are clearly visible and smoothly animated; food and predators are visually distinct. Tap a creature to open a clear panel showing its brain and traits. Sliders display live values. Pause, reset, and save controls are obvious. All JS getElementById calls match existing element IDs exactly to prevent runtime bugs."
}

## Critique
* Matches spec? Yes—RTL Hebrew layout, all four screens, controls, graph, and detail modal are present.
* Biggest weakness? The head ends mid-declaration (`#detail-modal.open {`), leaving the modal animation incomplete and the `<head>` unclosed.
* Advice? Finish the CSS rule, close `</style>` and `</head>`, then add `<body>` with canvas/UI elements and the simulation logic.
* Advice? Add `preventDefault` to touch handlers to avoid iOS scroll/zoom interference despite `touch-action: none`.
* Advice? Implement localStorage save/load now so state persistence matches the spec before building the brain/genetics system.
