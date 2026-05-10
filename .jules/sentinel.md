## 2026-05-10 - [SQL Injection using IN clauses]
**Vulnerability:** Found multiple instances where TypeORM `.where` clauses string interpolated the array of strings for IN filters rather than using TypeORM's query parameter bindings (e.g., `.where(`v.id IN ${ids}`)`).
**Learning:** TypeORM's query builder supports passing arrays as parameters directly (e.g. `.where('v.id IN (:...ids)', { ids: arrayIds })`), which safely parameterizes each item, averting SQL injection vulnerabilities if ids are user-controlled.
**Prevention:** Never string interpolate values into `.where` or `.query` strings. Always use TypeORM parameter bindings.
