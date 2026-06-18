# Test Strategy

## Required test mindset
Every feature should include tests for:
- Happy path
- Validation failure
- Authorization/security failure where applicable
- Boundary cases
- Error handling

## Preferred layers
- Unit tests for business rules and pure functions.
- Integration tests for API/database boundaries.
- E2E tests for critical user workflows.

## Validation commands
Use repository-native commands, for example:
- .NET: `dotnet test`
- Node/TS/JS: `npm test`, `pnpm test`, `yarn test`, or project-specific script
- Frontend E2E: Playwright/Cypress command already configured in the repo
