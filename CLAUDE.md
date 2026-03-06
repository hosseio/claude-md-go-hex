# Go + CQRS + Hexagonal Architecture

## Code Style
- NEVER add comments unless explicitly requested
- Use `any` over `interface{}`
- Constants over magic strings
- All files must end with a newline

## Naming
- Packages: lowercase singular by aggregate (order, customer)
- Command handlers: action + "er" suffix (creator, canceller)
- Commands: `{Action}{Entity}Command`, Handlers: `{Action}{Entity}CommandHandler`
- Files: `{action}_{entity}_command.go`, `{entity}_server.go`

## Behavioral Rules
- **NEVER commit, push, or create/update PRs unless explicitly requested**
