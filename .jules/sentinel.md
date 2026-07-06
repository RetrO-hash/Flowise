## 2024-05-18 - Prevent NodeVM Sandbox Escape
**Vulnerability:** Remote Code Execution (RCE) / Sandbox Escape via NodeVM
**Learning:** `NodeVM` allows disabling certain modules, but fails to prevent escape if native Node globals like `fetch`, `global`, and `globalThis` are accessible within the sandbox. An attacker could use these objects to reach restricted components and execute arbitrary code.
**Prevention:** In sandbox environments, aggressively strip all native globals (`fetch`, `global`, `globalThis`) from the execution context unless strictly necessary.
