## 2024-05-18 - [Fix SQL Injection in JSON Import Handlers]
**Vulnerability:** SQL Injection in `packages/server/src/services/(variables|tools|assistants)/index.ts`. The ID parsing code for imports used unparameterized string concatenation for `IN` clauses like `where(\`v.id IN \${ids}\`)`.
**Learning:** TypeORM's `createQueryBuilder` requires `.where('field IN (:...ids)', { ids: string[] })` for arrays. Empty arrays will crash TypeORM with `IN ()`, so an `if (ids.length === 0) return` check must be used before the query builder.
**Prevention:** Always use TypeORM parameterized structures when dealing with dynamic input values, even internal identifiers extracted from imported files, as imported JSON files can be manipulated.
