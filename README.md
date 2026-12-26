# Courses Database
 
A small MySQL database that models students, instructors, courses and enrollments, with sample data, reporting views and an audit trigger for course changes.
 
## Files
 
| File | Purpose |
|---|---|
| `create_db_courses.sql` | Creates the `courses` database, its tables and sample data |
| `courses_views.sql` | Creates three views |
| `CoursesAudit.sql` | Creates the `course_audit` table and update trigger |
 
## Setup
 
### Prerequisites
 
- A running MySQL server
- The `mysql` command-line client or MySQL Workbench
- A MySQL account allowed to create and drop the `courses` database and to create views and triggers
 
> **Warning:** `create_db_courses.sql` begins by dropping any existing database named `courses`. All data in it is lost.
 
### Installation
 
Run the scripts in this order. From the project folder, start the client with your own username:
 
```bash
mysql -u your_username -p
```
 
Then, at the `mysql>` prompt:
 
```sql
SOURCE create_db_courses.sql;
SOURCE courses_views.sql;
SOURCE CoursesAudit.sql;
```
 
In MySQL Workbench, open and execute each file in the same order.
 
`courses_views.sql` also prints the list of unenrolled students when it runs.
 
## Schema
 
| Table | Columns | Keys |
|---|---|---|
| `students` | `student_id`, `first_name`, `last_name` | Primary key `student_id` |
| `instructors` | `instructor_id`, `first_name`, `last_name` | Primary key `instructor_id` |
| `courses` | `course_number`, `course_name`, `course_description`, `instructor_id` | Primary key `course_number`; references `instructors` |
| `enrollments` | `student_id`, `course_number`, `grade` | References `students` and `courses` |
| `course_audit` | Course columns, `IsOld`, `edit_time` | None |
 
The sample data contains 4 students, 4 instructors, 9 courses and 4 enrollments.
 
## Views
 
| View | Returns | Result with sample data |
|---|---|---|
| `seeUntaught` | Courses with no instructor | 1120, 1130 |
| `seeUnenrolled` | Students with no enrollments | Cindy, Daniel |
| `seeSTEM` | Courses numbered below 2000 | 6 courses |
 
```sql
SELECT * FROM seeUntaught;
```
 
## Audit trigger
 
After each update to a row in `courses`, the `courses_update_audit` trigger writes two rows to `course_audit`: the previous values (`OLD`) and the new values (`UPDATED`).
 
```sql
UPDATE courses
SET course_description = 'Chemical engineering'
WHERE course_number = 1120;
 
SELECT * FROM course_audit;
```
 
## Limitations
 
- Only updates are audited, not inserts or deletes.
- The audit does not record which user made a change.
- Running `CoursesAudit.sql` again deletes the existing audit history.
- `enrollments` has no primary key, so duplicate enrollments are possible.
- `seeSTEM` identifies STEM courses by course number alone.
 
