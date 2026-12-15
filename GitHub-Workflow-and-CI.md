## Development Workflow

The project follows a feature branch development workflow.

Changes are developed in feature branches and integrated through pull requests.

## Branch Structure

- main: Final release branch
- develop: Integration branch
- feature branches: Individual development tasks

## Continuous Integration

GitHub Actions performs:

1. Dependency installation
2. CMake configuration
3. C++ compilation
4. PostgreSQL schema initialization
5. Unit testing
6. Integration testing

## Verified Results

Pull Requests #13, #15, #16, and #17 were merged into develop.

CI workflow #29 successfully completed after Pull Request #17 was merged.

Final main branch validation remains pending.