This is all about database. 

To provide automation for the process of making tests, grading, and storing of a high school, the databases are designed as follows:

- a student table with: id, name, ID, dob, class, 

- a grade table with: id, studentID, oral grade, 15min grade, 45min grade, term grade, final grade

- a question table with: id, content, type, a, b, c, d, answer, level


With above considerations, the db would be written in `sqlite`  