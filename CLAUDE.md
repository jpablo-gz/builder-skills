# Git commits

- Never commit or push unless the user calls the `commit-n-push` skill. Later changes need a new request.
- Title: `(<type>) <scope> : <description>`, or `(<type>) : <description>` without a scope.
- Lowercase type, imperative mood, under 50 characters, no trailing period.
- If a file should never be committed (secrets, generated files, local settings), check that `.gitignore` covers it, and add it if not.

## Types

- `feat`: new feature
- `fix`: bug fix
- `docs`: documentation only
- `style`: code style, no logic change
- `refactor`: better code structure, no fix or feature
- `test`: add or refactor tests
- `chore`: maintenance outside source and test files (dependencies, `.gitignore`)
- `perf`: performance improvement
- `build`: build system or external dependencies
- `ci`: CI configuration or scripts

# Code standards

- Follow the project's existing conventions and tools. Keep changes focused on the task.
- **Clean code:** clear names, small focused functions, no dead or duplicated code.
- **Architecture:** give each module one responsibility and a clear interface. Keep business logic separate from UI, data access, and external services.
- **Maintainability:** prefer simple solutions. Add abstractions or dependencies only for a current need.
- **Scalability:** avoid choices that block future growth, such as loading unlimited data. Optimize only with evidence.
- **Errors:** handle failures where they can be resolved or explained. Never hide them or expose sensitive data in messages.
- **Security:** validate external input, grant only the access needed, and keep secrets out of code, logs, and commits.
- **Testing:** test new or changed behavior and run the relevant checks before finishing. Report any that fail or cannot run.
- **Documentation:** update it when behavior, setup, or public interfaces change. Use short comments to explain why, not what, and only when necessary.
