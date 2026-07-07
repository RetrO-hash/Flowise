## 2024-05-18 - Node VM Sandbox Escape Vulnerability
**Vulnerability:** Native Node globals `fetch`, `global`, and `globalThis` were not explicitly set to `undefined` in the `@flowiseai/nodevm` execution environment (`packages/components/src/utils.ts`).
**Learning:** In the `@flowiseai/nodevm` sandbox, omitting native Node globals allows untrusted code to escape the sandbox or perform SSRF attacks, as the sandbox inherits these from the host environment unless explicitly overwritten.
**Prevention:** Always explicitly set `fetch`, `global`, and `globalThis` to `undefined` in the sandbox object and in the exclusion loop when constructing variable declarations for the Node VM sandbox.
