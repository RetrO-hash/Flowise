
## 2024-05-01 - TypeORM SQL Injection in IN clauses
**Vulnerability:** String interpolation was used to construct SQL `WHERE IN` clauses in `importTools`, `importVariables`, and `importAssistants` across the server package. The `id` arrays were manually constructed as strings like `('id1', 'id2')` and injected using `.where(\`table.id IN ${ids}\`)`.
**Learning:** Even though `TypeORM` parameterizes queries by default when using objects, string interpolation inside `.where()` bypasses this protection. The previous code manually built strings rather than leveraging TypeORM's query builder appropriately.
**Prevention:** Always use parameterized arrays for `WHERE IN` clauses with TypeORM's `createQueryBuilder` (e.g., `.where('table.id IN (:...ids)', { ids })`) instead of string interpolation to prevent SQL injection and properly handle array structures.
