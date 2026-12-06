# SQL Data Job Analysis

I built this project to learn SQL by working with a real dataset. I followed [Luke Barousse’s SQL tutorial](https://youtu.be/7mz73uXD9DA) and used the course’s job postings dataset to explore how salaries and skill requirements vary across data and technology roles.

My goal was to get comfortable turning a question into a SQL query, joining the tables I needed, and interpreting the results.

## What I explored

| Query | What it looks at |
| --- | --- |
| [Top-paying jobs](project_sql/1_top_paying_jobs.sql) | The 10 highest-paying remote data analyst postings with a listed annual salary |
| [Skills for top-paying jobs](project_sql/2_top_paying_job_skills.sql) | The skills listed in those high-paying data analyst postings |
| [Most in-demand skills](project_sql/3_top_demanded_skills.sql) | The five most frequently listed skills in remote data analyst postings |
| [Skills by average salary](project_sql/4_top_paying_skills.sql) | The average listed salary associated with each skill in UK software engineering postings |
| [Demand and salary combined](project_sql/5_optimal_skills.sql) | Skills in remote data analyst postings ranked by salary and demand, with a minimum posting count |

## What I practised

- Joining job, company, and skill tables using `INNER JOIN` and `LEFT JOIN`.
- Using `WHERE` to filter by role, location, remote work, and salary availability.
- Using `GROUP BY`, `COUNT()`, and `AVG()` to compare skills across postings.
- Using `HAVING` to filter grouped results by posting count.
- Writing common table expressions (CTEs) to break longer queries into smaller steps.

## Running the queries

The scripts use PostgreSQL and the dataset from [Luke Barousse’s SQL course](https://lukebarousse.com/sql). Load the course dataset into PostgreSQL, then open and run the scripts individually from the [`project_sql`](project_sql/) folder.

Salary comparisons use listings that report an annual salary. Skill counts reflect the postings included by each query’s filters.

## Credits

This is a guided learning project based on [Luke Barousse’s SQL tutorial](https://youtu.be/7mz73uXD9DA). The tutorial provided the dataset and the original analysis exercises.
