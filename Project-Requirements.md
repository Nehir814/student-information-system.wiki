## Project Objective

Develop a containerized Student Information System using C++ and PostgreSQL for the System Programming course.

## Functional Requirements

- Create, list, update, and delete student records.
- Validate user input.
- Enforce database constraints.
- Support database transactions and rollback.
- Provide meaningful error messages and logging.

## Technical Requirements

- C++17 and libpqxx
- PostgreSQL (postgres:latest)
- CMake build system
- Docker containers, private network, and persistent volume
- Bash automation without Docker Compose
- Unit and integration testing
- GitHub Actions CI

## Deliverables

Source code, documentation, Docker Hub image, versioned release, presentation, and final submission archive.

## PostgreSQL Latest Compatibility

The PostgreSQL latest image requirement has been implemented and verified.

The final application was successfully tested with PostgreSQL 19.0, including database initialization, CRUD operations, persistent storage, and reset operations.

The default PostgreSQL image is configured as `postgres:latest` in the environment configuration, startup script, and GitHub Actions CI workflow.

## Final Release Status

The final application was successfully released on December 15, 2026.

- [[GitHub Release v1.0](https://github.com/Nehir814/student-information-system/releases/tag/v1.0)](https://github.com/Nehir814/student-information-system/releases/tag/v1.0)
- [[Docker Hub Repository](https://hub.docker.com/r/nehirokutur/sis-project-app)](https://hub.docker.com/r/nehirokutur/sis-project-app)

Both v1.0 and latest Docker image tags have been successfully published.