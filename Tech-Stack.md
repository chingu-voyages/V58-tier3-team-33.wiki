# Overview

This is the list of the technologies we decided on using, and is subject to change

## production stack

- Languages: fullstack typescript
- UI components (optional): shadcn
- CSS: Options include CSS modules, CSS libraries or CSS-in-JS libraries. We chose tailwind (CSS library)
- Frontend: react
- Backend: express
- Database: postgres
- Database abstraction: Options are ORMs or SQL builders. we chose kysely (SQL builder)

## code quality

- Linting & formatting: eslint/prettier
- Testing: vitest, playwright
- Client side quality automation: git hooks + lint-staged
- CI: github actions
- Containerization: docker + compose
- Task runner: make/makefiles
