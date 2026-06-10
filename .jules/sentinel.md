## 2024-05-24 - Sandbox escape via global objects
**Vulnerability:** NodeVM sandbox in `packages/components/src/utils.ts` allowed access to Node native globals (`global`, `globalThis`, and `fetch`) that were not explicitly undefined. This could lead to a sandbox escape or SSRF vulnerability.
**Learning:** In the `@flowiseai/nodevm` setup, explicitly restricting standard runtime globals is crucial as it isn't completely isolated by default.
**Prevention:** Always undefine `global`, `globalThis`, `fetch`, and similarly powerful globals when creating isolated code execution sandboxes within a Node.js process unless they are explicitly required and wrapped securely.
