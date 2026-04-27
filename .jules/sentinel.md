## 2025-02-28 - [Prevent SQL Injection using TypeORM string interpolation for IN clause]
**Vulnerability:** Found 3 files in `packages/server/src/services/*` (variables, tools, assistants) that manually concatenated string `ids` to form an `IN ()` clause for TypeORM `createQueryBuilder().where("id IN " + ids)`.
**Learning:** TypeORM's `where()` method supports parameterized array bindings using `(:...ids)`, but it crashes if the array is empty (`IN ()` is invalid SQL syntax).
**Prevention:** Always validate array inputs and use `where("id IN (:...ids)", { ids })` when checking arrays with TypeORM's query builder. Make sure to check `ids.length > 0` before querying.
