# Security Policy

## Reporting a Vulnerability

Please report security issues privately to the repository maintainers rather than opening a public issue.

## Security Architecture Notes

- **Bounded LLM Control Plane**: LLMs emit structured JSON proposals only; deterministic policy code validates every step before execution.
- **Sandboxed Execution**: Workloads run inside isolated worker nodes (`offdock-sandbox-node/`).
- **Secrets Management**: Keep API keys and Redis credentials in `.env` (see `.env.example`) and never commit secrets.
