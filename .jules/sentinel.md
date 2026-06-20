## 2025-02-23 - Prevent SSRF and Sandbox Escapes in NodeVM
**Vulnerability:** NodeVM sandbox in `@flowiseai/nodevm` execution environment (`packages/components/src/utils.ts`) lacked explicit nullification of native Node globals like `fetch`, `global`, and `globalThis`.
**Learning:** Even when `process` and `child_process` are disabled, leaking `globalThis` or `global` can sometimes allow sandbox escapes. Leaving `fetch` available could lead to Server-Side Request Forgery (SSRF) vulnerabilities where untrusted Javascript can make outbound requests directly from the server.
**Prevention:** Always explicitly set `fetch`, `global`, and `globalThis` to `undefined` in the sandbox object.
