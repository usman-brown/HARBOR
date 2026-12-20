# Harbor

**A safer home for intelligent systems.**

Harbor is a self-hosted AI infrastructure and security control platform. It gives
operators one place to deploy models, supervise agents, run isolated sandboxes,
and review security events, instead of juggling separate CLI tools and dashboards.

Its web interface, **Harbor Control**, talks only to a FastAPI backend. The browser
never touches the Docker socket, tunnel credentials, or model-runtime secrets.
Every privileged action is authenticated, authorized, validated, executed through
a scoped adapter, and written to an audit log.

## Features

- **Overview**: KPIs, system topology, request and latency telemetry, activity feed
- **Infrastructure**: server health, Cloudflare Tunnel status and tests
- **Model Management**: deploy, start, stop and inspect models (Ollama / vLLM adapters)
- **Agent Management**: sessions, per-agent tool permissions, execution traces
- **Sandboxes**: Docker isolation with resource limits, logs, emergency lock
- **Security Center**: policy events, incident timeline, containment actions
- **Analytics**: request, latency and resource history
- **Audit Logs**: searchable, filterable, exportable (CSV/JSON)
- **API & Access**: roles, permission matrix, API key lifecycle
- **Settings**: validated platform configuration

## Architecture

Browser (React + TypeScript) → Cloudflare Tunnel (optional) → FastAPI control plane
(`/api/v1`) → adapters for PostgreSQL, Docker Engine, model runtimes, and Prometheus.

## Tech stack

React, TypeScript, Base UI, FastAPI, Python, PostgreSQL, Docker, Cloudflare Tunnel,
Ollama / vLLM, Prometheus

## Project status

Final Year Project, BS Computer Science, University of South Asia.
Work in progress. Parts of the UI currently run on deterministic mock data and are
labelled DEMO DATA. Features are only listed as complete once backed by a live
adapter and tests.

## Security notes

Harbor uses NIST Zero Trust and OWASP guidance as design references. It does not
claim formal compliance. Docker isolation does not equal VM-level isolation, and
Cloudflare Tunnel does not replace application-level authorization.

## License

TBD
