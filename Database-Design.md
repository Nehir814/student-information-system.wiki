<html>
<body>
<!--StartFragment--><h2><span>Students Table</span></h2>
Field | Purpose
-- | --
id | Unique positive student identifier
name | Student first name
surname | Student surname
department | Academic department
email | Unique email address
created_at | Creation timestamp
updated_at | Update timestamp

<h2><span>Data Integrity</span></h2><p><span>The database enforces primary key, unique email, positive ID, and non-empty text constraints.</span></p><p><span>Parameterized SQL queries are used for database operations. Write operations use transactions to maintain consistency.</span></p><h2><span>Performance</span></h2><p><span>An index on the department column supports department-based queries.</span></p><h2><span>Persistence</span></h2><p><span>Database records are stored in the student-db-data Docker volume.</span></p><!--EndFragment-->
</body>
</html>