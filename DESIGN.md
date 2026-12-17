# sedof-jwe-summary design notes

These design notes explain why sedof-jwe-summary keeps its jwe summary report sorted, small and free of runtime dependencies.

Goal: jwe summary for JSON Web Tokens. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Alg none must be rejected, or anyone can forge a token, so this case is handled explicitly.
