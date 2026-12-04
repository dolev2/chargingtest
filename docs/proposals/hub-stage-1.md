# Epic, קריטריונים וגודל במסך הספרינט (שלב 1)
תוויות: `status:backlog`, `task`, `area:both`
תלוי ב: dolev2/claude-config, הצעה 1 (המבנה של issue), הצעה 2 (הערכת מאמץ), הצעה 3 (Epic)

### בשורה אחת

המסך של הספרינט מראה את המשימות מקובצות לפי Epic, עם כמה קריטריונים סומנו ומה הגודל, כמו הכללים החדשים של הצינור.

### מה רוצים

1. **טבלת ההתקדמות (S-1.17, `SprintProgress.jsx`):**
   1. המשימות מקובצות לפי Epic.
   2. ה-Epic הוא כותרת של קבוצה ולא שורה.
   3. בכותרת: מצב התוכנית של ה-Epic, וכמה משימות שלו גמורות.
   4. שתי עמודות חדשות: "קריטריונים" (כמה סומנו מתוך כמה) ו"גודל".
   5. issue בלי אחד מהם מציג "לא צוין".
2. **הגרף (S-1.3, `SprintGraph.jsx`):**
   1. מסגרת לכל Epic.
   2. סטטוס חדש: "מחכה לתוכנית Epic".
   3. הגרף בא מ-`status_graph.py` של claude-config, ולכן השינוי שם קודם.
3. **שורת המונים (S-1.4, `CounterBar.jsx`):**
   1. Epic לא נספר כמשימה.
   2. מונה חדש: משימות שמחכות לתוכנית Epic.
   3. הסינון מהמונה החדש עובד כמו כל מונה (S-1.7).
4. **השאלות הפתוחות (S-1.6, `SprintQuestions.jsx`):**
   1. שאלות של Epic באות ראשונות.
   2. לידן: כמה משימות הן עוצרות.

*בדיקה:* על ספרינט עם שני Epics, משימה בלי Epic ו-issue ישן בלי קריטריונים: הקבוצות, העמודות, המסגרות, המונה והסדר של השאלות כמו בסעיפים למעלה. ה-issue הישן מציג "לא צוין".

### הקשר / קישורים

1. **כל כלל בא מ-claude-config:** הקוד כאן רק טוען פונקציות דרך `backend/app/pipeline_rules.py`, ולא מעתיק כלל ([docs/decisions/5-claude-config-rules.md](../decisions/5-claude-config-rules.md)).\
   הפונקציות שהצעות 1–3 מוסיפות שם:
   1. `issue_body.acceptance_criteria`.
   2. גודל ו-Epic, במודול `epics.py`.
   3. ב-`status_graph.layout()`: ‏`groups`, וגם `WAITING_EPIC_WORD`.
   4. ב-`goal_line.check`: ‏`labels`.
2. **הקבצים שמשתנים כאן** (נבדק בקוד):
   1. `pipeline_rules.py`: שדות חדשים ב-`GraphRules` (‏`is_epic`, ‏`epic_members`, ‏`waiting_epic_word`) וב-`ProgressRules` (‏`criteria`, ‏`size`, ‏`not_said`, ‏`epic_plan_state`).
   2. `sprint_progress.py`: הקיבוץ ושתי העמודות. Epic יוצא מ-`sprint_order`.
   3. `sprint_counters.py`: Epic לא נספר, והמונה החדש.
   4. `sprint_graph.py`: ‏`filter_shape` חייב לסנן גם את `groups`. אחרת Mermaid מצייר צמתים שסוננו.
   5. `sprint_questions.py`: Epic ראשון, וכמה משימות הוא עוצר (מ-`open_subs`).
   6. `main.py` (‏`progress_payload`), ‏`update_check.py` (נתוני הדוגמה), ו-`tests/conftest.py` (הכללים המדומים).
   7. בלקוח:
      1. `SprintProgress.jsx` ו-`progressText.js`.
      2. `statusTone.js` ו-`App.css`, בשביל המונה.
      3. `SprintGraph.jsx` ו-`graphHighlight.js`: ‏`idOfNode` מול מזהה של `subgraph`.
      4. `SprintQuestions.jsx` ו-`questionGroup.js`.
3. **אין בקשות חדשות ל-GitHub:** האפליקציה כבר קוראת `sub_issues`, וזה מספיק לקיבוץ.
4. **הבדיקות של התצוגה גרות כאן ולא ב-claude-config:** הסקיל `/status` מיועד למחיקה (dolev2/claude-config#556), ו-dolev-hub מחליף אותו.\
   ב-claude-config נבדקות רק הפונקציות עצמן.
5. **האפיון:** החלקים S-1.3, ‏S-1.4, ‏S-1.6, ‏S-1.7 ו-S-1.17 משתנים דרך dev-spec בריפו הזה.
6. **חוסמת את הפיילוט** על "ספרינט 1.5 - MVP" ב-dolev2/ChargingManagement.
7. **מתואם עם #102:** הפטור של Epic משורת המטרה מגיע דרך `goal_line.check`, בלי קוד משלו כאן.
