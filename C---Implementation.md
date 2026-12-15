## Implementation

The application is implemented using C++17 and libpqxx.

## Source Files

- main.cpp: Command-line parsing and application entry point.
- database.cpp: Database connectivity, validation, and CRUD operations.
- logger.cpp: Application logging.

## Supported Commands

```bash
sis add --id 1 --name Demo --surname Student --dept CSE --email demo@example.com
sis list
sis update --id 1 --dept Engineering
sis delete --id 1
sis --help
```

## Error Handling

Invalid input, duplicate records, and database errors are handled with meaningful messages.

Database write operations use transactions. Failed operations do not commit incomplete changes.