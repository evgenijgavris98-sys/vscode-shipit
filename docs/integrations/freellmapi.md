# FreeLLMAPI integration

FreeLLMAPI can act as a local OpenAI-compatible model gateway for BIORICHEBRAIN. It is an optional inference endpoint, not a replacement for the BIORICHEBRAIN agent runtime, approval gate, MCP registry, or memory.

## 1. Run FreeLLMAPI locally

Follow the upstream [installation guide](https://github.com/tashfeenahmed/freellmapi/blob/main/docs/en/install/01-install.md). Prefer Docker Compose or the maintained desktop app. Keep the service bound to localhost; do not expose this single-user router to the public internet.

After creating the local dashboard account, add provider API keys in the Keys page and copy the unified FreeLLMAPI key. FreeLLMAPI's free quotas are provider-specific and are not guaranteed capacity or unlimited service.

## 2. Configure BIORICHEBRAIN

Set these variables in the extension host environment (never commit real keys):

```dotenv
BIORICHE_BRAIN_ENABLED=true
BIORICHE_BRAIN_OPENAI_BASE_URL=http://127.0.0.1:3001/v1
OPENAI_API_KEY=freellmapi-your-unified-key
```

The existing model tier variables remain in effect. Choose model IDs that are actually present in the FreeLLMAPI Models catalog. The SDK's OpenAI-compatible base URL is process-wide, so this setting routes all default OpenAI-backed BIORICHEBRAIN agents through the local gateway.

Restart VS Code after changing environment variables. Verify the dashboard is reachable at `http://127.0.0.1:3001`, then run a low-risk test task. Do not use the gateway for production customer workloads without validating provider terms, privacy, uptime, model capabilities, and data handling.

## Security and operational boundaries

- Use `127.0.0.1` / `localhost`; never publish the router directly to the internet.
- Keep the FreeLLMAPI unified key, provider keys, and `ENCRYPTION_KEY` out of Git and logs.
- Back up the FreeLLMAPI database and retain the same `ENCRYPTION_KEY`; losing it can make stored provider credentials unrecoverable.
- FreeLLMAPI is documented by its maintainer as a personal-experimentation tool, not a production service. Provider quotas and terms can change.
- BIORICHEBRAIN's deny-by-default approval gate and audit boundaries remain enabled; this integration changes only the OpenAI-compatible inference endpoint.
