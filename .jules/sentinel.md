## 2024-05-18 - NodeVM Sandbox Escape & SSRF Prevention
**Vulnerability:** The `@flowiseai/nodevm` sandbox initialization did not explicitly block access to native Node.js globals like `fetch`, `global`, and `globalThis`.
**Learning:** Even within an isolated VM context, exposing built-in globals allows potential attackers to perform Server-Side Request Forgery (SSRF) using `fetch` or escape the sandbox entirely by leveraging the `global` object.
**Prevention:** Always explicitly set sensitive environment globals to `undefined` when constructing the sandbox environment in `createCodeExecutionSandbox`.
