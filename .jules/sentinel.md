## 2024-05-24 - RCE Sandbox Escape via Missing Context Variables
**Vulnerability:** Found Remote Code Execution (RCE) / Sandbox escape due to `global`, `globalThis`, and `fetch` variables not being explicitly set to undefined in `createCodeExecutionSandbox` for NodeVM execution in `@flowiseai/nodevm`.
**Learning:** NodeVM requires aggressive nullification of standard Node globals within the context to prevent sandbox breakouts.
**Prevention:** Always explicitly set `fetch`, `global`, and `globalThis` to `undefined` in customized NodeVM or code execution environments unless strict network or object prototype access is required and securely validated.
