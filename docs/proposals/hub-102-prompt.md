# פרומפט לסשן ב-dolev2/dolev-hub: לתקן עכשיו את שורת המטרה (#102)
תוויות: `priority:high` (להוסיף ל-#102)
תלוי ב: —

נראה ש-dolev-hub שבור כבר עכשיו מול claude-config.

ב-`backend/app/pipeline_rules.py:233` האפליקציה טוענת את `issue_body.sprint_goal`.

היא טוענת שם גם את `issue_body.milestone_goals` ואת `issue_body.NOT_FITTING`.

שלושתן כבר לא קיימות ב-main של dolev2/claude-config (נבדק מול commit ‏8eafc0b).

מה שמחליף אותן הוא `goal_line.check(body, milestone)`.

המשימה שמתקנת את זה היא #102, שעדיין בבקלוג.

## מה לעשות
1. **לאמת:**
   1. להריץ את `load_rules` מול ה-main הנוכחי של claude-config.
   2. לדווח אם הוא נופל, ואיפה.
2. **להעלות את העדיפות:** להוסיף ל-#102 את התווית `priority:high`.
3. **לתכנן ולממש את #102 בדרך הרגילה של הצינור** (dev-plan, ואז dev-code):
   1. `pipeline_rules.py` ו-`sprint_progress.py` עוברים ל-`goal_line.check`.
   2. בקרוב claude-config יוסיף ל-`check` פרמטר `labels=()`, כדי לפטור Epic משורת המטרה.\
      ברירת המחדל שומרת על ההתנהגות של היום.\
      לכן הקריאה כאן כבר מעבירה את התוויות של ה-issue, כשהפרמטר קיים.\
      עד אז היא עובדת גם בלעדיו.
   3. הכללים המדומים ב-`backend/tests/conftest.py` מתעדכנים בהתאם.
4. **הבדיקות:** כל הבדיקות שב-`CLAUDE.md` של הריפו עוברות, כולל `pytest backend/tests` מול ה-claude-config האמיתי.

## כללים
1. כל כלל של הצינור נטען מ-claude-config, ולא מועתק לכאן ([docs/decisions/5-claude-config-rules.md](docs/decisions/5-claude-config-rules.md)).
2. בלי שינוי בריפו claude-config מהסשן הזה.
3. מיזוג רק באישור שלי.
