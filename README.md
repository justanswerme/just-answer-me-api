# Just Answer Me API

OpenAI-compatible API for chat and coding clients.

Site: https://just-answer.me/

Just Answer Me serves uncensored AI models for online chat and for tools that speak the OpenAI API. Chat transcripts are not stored on this site. An API call is relayed for that request and is not kept as a chat log. No KYC. Add credits by card, or with cryptocurrency on major networks.

Sexual content involving anyone under 18 is forbidden. See the [disclaimer](https://just-answer.me/disclaimer).

## Base URL and key

| Setting | Value |
| --- | --- |
| Base URL | `https://just-answer.me/api/v1` |
| Full chat URL | `https://just-answer.me/api/v1/chat/completions` |
| API key | Create one at https://just-answer.me/account — it starts with `sk-` |
| Model name | The name shown on https://just-answer.me/model |

Use the Base URL when the app adds `/chat/completions` itself (Cursor, Cline, and most OpenAI SDKs). If an app asks for the full chat-completions URL, use the full chat URL above.

Paste the `sk-` key into the OpenAI or custom-provider API key field. Do not use your website login password.

Copy the model name from the Models page. `GET /api/v1/models` returns those same names. Do not type a provider's internal model id.

## Test with curl

```bash
curl https://just-answer.me/api/v1/chat/completions \
  -H "Authorization: Bearer sk-your-key" \
  -H "Content-Type: application/json" \
  -d '{"model":"MODEL_NAME_FROM_THE_SITE","messages":[{"role":"user","content":"Say hello in one sentence."}]}'
```

List models:

```bash
curl https://just-answer.me/api/v1/models \
  -H "Authorization: Bearer sk-your-key"
```

## Connect a client

If the client asks for a provider type, choose OpenAI or OpenAI-compatible.

### SillyTavern

Open API Connections. Choose Chat Completion and an OpenAI-compatible source. Set the API URL to `https://just-answer.me/api/v1`. SillyTavern adds `/chat/completions` itself. Paste the `sk-` key. Type the model name exactly as shown on the Models page. Raise context size to the length that model supports.

Guide: https://just-answer.me/integrations/sillytavern

### Cline

Open Cline settings, choose an OpenAI-compatible provider, set Base URL to `https://just-answer.me/api/v1`, paste the `sk-` key, and enter the site model name.

Guide: https://just-answer.me/integrations/cline

### Cursor

Open Cursor Settings → Models. Paste the `sk-` key into OpenAI API Key. Enable Override OpenAI Base URL and set `https://just-answer.me/api/v1`. Add a custom model with the site model name, then select it in Chat or Agent. Cursor Tab autocomplete does not use this endpoint.

Guide: https://just-answer.me/integrations/cursor

### Claude Code

Point Claude Code at Base URL `https://just-answer.me/api/v1` with the `sk-` key and the site model name. Use the OpenAI-compatible provider path when the product offers both Anthropic and OpenAI modes.

Guide: https://just-answer.me/integrations/claude-code

More clients: https://just-answer.me/integrations

## Privacy

This site does not keep chat transcripts. A connected app may store messages on its own. That depends on the app, not on Just Answer Me.
