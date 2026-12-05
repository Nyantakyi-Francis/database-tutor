# Database Tutor user guide

Database Tutor introduces database concepts and lets you practise basic SQL with fictional school data. For a useful learning path, work through **Lessons**, try the matching **SQL Practice** exercises, take the **Quizzes**, then review **Progress**.

## Open the app

If you are running the project locally, use Node.js 24 LTS:

```sh
npm ci
npm run dev
```

Open the local address printed by Vite. Use the main navigation to move between Home, Lessons, SQL Practice, Quizzes, and Progress.

## Learn with lessons

1. Open **Lessons** and choose a topic from the lesson list.
2. Read the explanation and the fictional school example.
3. Try the check question before opening **Show answer**. These checks are for practice and are not scored.
4. Mark the lesson complete when you are ready. Use **Previous lesson** and **Next lesson**, or choose another topic from the list.

You can change a completion later in Lessons or on the Progress page.

## Practise SQL

1. Open **SQL Practice** and choose one of the six guided exercises.
2. Read the instructions, then edit the starter query in the SQL query box.
3. Select **Show hint** if you need help. A hint does not change your query.
4. Select **Run query** and compare the results with **Expected results**.
5. To see the available fields, open **Tables available**.

The exercises cover `SELECT`, `WHERE`, and `ORDER BY`. Queries run against an in-browser database containing fictional Students, Subjects, and Scores tables. SQL Practice shows query results; it does not automatically grade arbitrary SQL.

If a query returns no rows, review its conditions. If it contains a SQL error, read the message and edit the query before running it again. If the school database cannot load, check your connection and reload SQL Practice; an edited query is not retained after reloading.

Select **Reset school database** to restore the original school records and the selected exercise's starter query. This does not reset saved lesson completions or quiz scores.

## Take quizzes

1. Open **Quizzes** and choose a quiz.
2. Select one answer for each question, then submit.
3. Review your score, the correct answers, and the explanations shown under the questions.
4. Select **Retake quiz** to try again.

If you submit with unanswered questions, the app identifies them. You can answer them or choose **Submit anyway**; unanswered questions count as incorrect. Only the latest result for each quiz is saved.

## Review and reset progress

The Home and Progress pages show completed lessons and the latest results for each quiz. On Progress, you can also mark lessons complete or incomplete.

Progress is saved in this browser for this site. It is not linked to an account and does not sync to another browser or device. If browser or site data is cleared, saved progress may be lost. If the app cannot save progress, it displays a warning; changes that were not saved may be lost when you leave or reload the site.

To clear saved lesson completions and quiz results, choose **Reset progress** on the Progress page and confirm. This cannot be undone. It does not change the SQL practice database. To restore the sample school records instead, use **Reset school database** in SQL Practice; that does not change progress.

## What the app does not include

- Accounts or cross-device progress synchronization
- Automatic grading of arbitrary SQL queries
- Progress export or import
- A guided `INNER JOIN` exercise

