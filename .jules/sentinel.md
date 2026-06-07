## 2026-06-07 - [Fix Critical SQL Injection using TypeORM In()]
**Vulnerability:** Found critical SQL injection vulnerabilities in `packages/server/src/services/variables/index.ts`, `packages/server/src/services/tools/index.ts`, and `packages/server/src/services/assistants/index.ts` during bulk imports where `v.id` values were directly concatenated to a SQL IN clause string without using TypeORM parameters (`where v.id IN ${ids}`).
**Learning:** This codebase uses TypeORM's query builders and repositories interchangeably. Using string concatenation for SQL filters allows for SQL injection if the values are untrusted.
**Prevention:** Always use TypeORM's `In()` operator from `typeorm` for `IN` clauses, which safely parameterizes inputs instead of manually generating a query string.
