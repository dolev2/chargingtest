# chargingtest

ריפו בדיקה לשיטת העבודה CCPM (‏PRD ← Epic ← Issues ב-GitHub ← ביצוע).
המקור: https://github.com/automazeio/ccpm, הסקיל מותקן ב-`.claude/skills/ccpm/`.
הנושא לבדיקה: ניהול עומסים (DLM) לשרת CSMS ב-OCPP 1.6J, אותו תחום כמו ספרינט 2 בריפו ChargingManagement.

## שפה
- **כל ה-PRD, ה-Epics וה-Issues נכתבים בעברית:** הכותרות, הגוף, קריטריוני הקבלה, ותגובות ההתקדמות ב-GitHub.
- שמות הסעיפים של CCPM מתורגמים לעברית (למשל "## תקציר מנהלים" במקום "## Executive Summary").
- נשארים באנגלית: ה-frontmatter (שמות השדות והערכים), שמות קבצים ותיקיות, שמות ה-feature ב-kebab-case, תוויות, קוד, ומונחים טכניים (OCPP, ChargePointMaxProfile).

## איפה הדברים
- ה-PRD: `.claude/prds/<name>.md`.
- ה-Epic והמשימות: `.claude/epics/<name>/`.
- כל הכתיבה ל-GitHub הולכת רק לריפו הזה, `dolev2/chargingtest`.

## בסשן ענן
`gh issue` ו-`gh pr` לא רצים (GraphQL חסום). הסנכרון של CCPM נעשה ב-`gh api` (‏REST): `POST repos/dolev2/chargingtest/issues`, ותת-issue ב-`POST .../issues/<epic>/sub_issues` עם ה-`id` של המשימה.
