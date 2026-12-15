<html>
<body>
<!--StartFragment--><h2><span>Containerization</span></h2><p><span>The project uses a multi-stage Dockerfile for building and running the C++ application.</span></p><p><span>Docker Compose is not used.</span></p><h2><span>Lifecycle Scripts</span></h2>
Script | Responsibility
-- | --
start.sh | Initialize and start the system
stop.sh | Stop and remove containers and network
status.sh | Display Docker resource status
reset.sh | Remove resources and persistent database volume
push.sh | Build and publish Docker images

<h2><span>Reliability</span></h2><p><span>The scripts use strict Bash error handling.</span></p><p><span>The startup script attempts to clean up newly created resources when startup fails.</span></p><p><span>Repeated startup, database persistence, reset behavior, and intentional startup failure have been tested.</span></p><p><span>All five Bash scripts passed ShellCheck.</span></p><h2><span>Warning</span></h2><p><span>The reset script permanently removes the configured database volume.</span></p><!--EndFragment-->
</body>
</html>