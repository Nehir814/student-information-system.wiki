<html>
<body>
<!--StartFragment--><h2><span>Architecture Overview</span></h2><p><span>The application uses a containerized client-server architecture.</span></p><pre><code><span>flowchart TD
    A[User] --&gt; B[C++ CLI Application]
    B --&gt; C[libpqxx]
    C --&gt; D[PostgreSQL Database]
    D --&gt; E[Persistent Docker Volume]</span></code></pre><h2><span>Main Components</span></h2>
Component | Responsibility
-- | --
sis-app | C++ command-line application
student-db | PostgreSQL database
student-network | Private Docker bridge network
student-db-data | Persistent database storage

<h2><span>Repository Organization</span></h2><ul><li><p><span>src/: C++ implementation</span></p></li><li><p><span>include/: Header files</span></p></li><li><p><span>sql/: Database initialization</span></p></li><li><p><span>scripts/: Docker lifecycle automation</span></p></li><li><p><span>tests/: Automated tests</span></p></li><li><p><span>.github/workflows/: Continuous integration</span></p></li></ul><!--EndFragment-->
</body>
</html>