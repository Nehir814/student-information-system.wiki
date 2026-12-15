<html>
<body>
<!--StartFragment--><h2><span>Automated Testing</span></h2><p><span>The project includes 16 unit and integration test scenarios.</span></p><h2><span>Test Coverage</span></h2><ul><li><p><span>Input validation</span></p></li><li><p><span>Student creation and listing</span></p></li><li><p><span>Student updates and deletion</span></p></li><li><p><span>Duplicate ID and email constraints</span></p></li><li><p><span>Missing student handling</span></p></li><li><p><span>Transaction rollback</span></p></li></ul><h2><span>Manual Docker Validation</span></h2>
Test | Result
-- | --
Docker build | Passed
Repeated startup | Passed
CRUD operations | Passed
Database persistence | Passed
Stop and reset | Passed
Bash syntax | Passed
ShellCheck | Passed
Startup failure cleanup | Passed

<p><span>The intentional startup failure returned exit code 125. Temporary network and volume resources were removed, while the existing application and database remained operational.</span></p><!--EndFragment-->
</body>
</html>