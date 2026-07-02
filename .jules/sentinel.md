## 2026-07-02 - Prevent Sandbox Escape and SSRF
**Vulnerability:** Native Node globals (fetch, global, globalThis) were accessible in the @flowiseai/nodevm execution environment, potentially allowing sandbox escapes or SSRF.
**Learning:** NodeVM allows access to some native globals by default. Explicitly setting them to undefined in the sandbox object prevents this. In the E2B environment, these should be filtered out when constructing variable declarations to prevent syntax errors or unexpected behavior.
**Prevention:** Always explicitly set potentially dangerous globals to undefined in the sandbox object and filter them out during variable declaration generation.
