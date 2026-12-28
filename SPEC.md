# בנה מעבדת אבולוציה בעברית RTL. מאות יצורים צבעוניים שוחים במסך, כל אחד עם מוח קט

## Spec
{
 "name": "evolution-lab",
 "goal": "מעבדת אבולוציה אינטראקטיבית בעברית RTL בה מאות יצורים צבעוניים שוחים, אוכלים, נמלטים מטורפים, מתרבים ומתים, בעוד התכונות שלהם עוברות בתורשה עם מוטציות.",
 "core_feature": "סימולציה בזמן אמת של יצורים עם מוח קטן, תורשה ומוטציות, עם שליטה על סביבה וצפייה בגרף אוכלוסייה ופרטי יצור.",
 "screens": [
  "מסך סימולציה ראשי עם יצורים, אוכל וטורפים",
  "לוח בקרה לשליטה בכמות אוכל, טורפים וקצב מוטציות",
  "תצוגת גרף אוכלוסייה ודורות",
  "חלון פרטי יצור (מוח ותכונות) בעת לחיצה"
 ],
 "features": [
  "מאות יצורים צבעוניים בשחייה במסך",
  "מוח קטן, מהירות, גודל וראייה הנישאים בתורשה עם מוטציות",
  "חיפוש אוכל, בריחה מטורפים, רבייה ומוות",
  "שליטת משתמש בכמות אוכל, טורפים ומוטציות",
  "גרף אוכלוסייה ודורות בזמן אמת",
  "בדיקת פרטי יצור ומוח בלחיצה",
  "שמירה אוטומטית של מצב הסימולציה",
  "תמיכה מלאה בעברית RTL ואייפון (ריספונסיבי)"
 ],
 "data": "מצב סימולציה מקומי בדפדפן (localStorage): יצורים, אוכל, טורפים, הגדרות, היסטוריית אוכלוסייה ודורות.",
 "language": "he"
}

## Design
{
 "layout": "rtl-mobile-first",
 "colors": [
  "#0a0a0a",
  "#f5f5f5",
  "#e0e0e0",
  "#2196f3",
  "#ff5252",
  "#4caf50"
 ],
 "typography": "system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, 'Helvetica Neue', Arial, sans-serif",
 "notes": "Canvas-based simulation layer fixed behind a semi-transparent RTL control panel. Population graph rendered as SVG overlay. Creature detail modal slides up from bottom on mobile. All text direction RTL. localStorage persistence for simulation state and settings."
}

## Critique
* Matches spec: Strong alignment with Hebrew RTL layout, core screens, controls, graph, detail modal, and mobile-first viewport settings.
* Biggest weakness: CSS is truncated mid-declaration (`.brain-viz { margin-t`), leaving the head invalid and the detail modal/brain visualization incomplete.
* Advice: Close the style block properly, finish `.brain-viz` and any remaining UI rules, then add the `<canvas>`, UI containers, and script tag before `</body>`.
* Advice: Implement the simulation loop, genetics/mutation logic, localStorage persistence, and creature click-to-inspect behavior in JavaScript.
* Advice: Test touch interactions and RTL text overflow on iPhone, since `user-scalable=no` and `overflow: hidden` can trap content if panels exceed viewport height.
