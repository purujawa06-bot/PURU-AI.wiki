# Free Blog API (Simple Tasks)

> **Best for:** Simple chat / blog helper tasks, quick Q&A, lightweight function calling demos.
> **Not for:** Coding tasks, large code generation, complex reasoning, long-context work.

This page documents a free OpenAI-compatible chat completions endpoint you can use for simple tasks:

- **Endpoint:** `POST https://puruboy-api.vercel.app/api/chat/completions`
- **Auth:** No API key required
- **Model:** `"model": "auto"`
- **Streaming:** Supported via `"stream": true`
- **Function calling:** Supported via OpenAI-style `tools`

---

## 1. When to Use / When Not to Use

| Use it for | Avoid it for |
|------------|--------------|
| Simple questions and answers | Coding, debugging, large refactors |
| Blog drafting help, short summaries, casual chat | Long-context analysis |
| Function-calling experiments (e.g. weather, simple tools) | Production / high-accuracy workloads |
| Quick prototypes without an API key | Private / sensitive data |

> This free API is only meant for **simple tasks**. It is **not suitable for coding** and may be rate-limited, slower, or less accurate than a full LLM provider.

---

## 2. Basic Request (Streaming)

Minimal example:

```bash
curl -X POST "https://puruboy-api.vercel.app/api/chat/completions" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "auto",
    "messages": [
      {
        "role": "user",
        "content": "Hello!"
      }
    ],
    "stream": true
  }'
```

### Key fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `model` | string | Yes | Use `"auto"` for automatic model selection. |
| `messages` | array | Yes | OpenAI-style chat history (`system` / `user` / `assistant` / `tool`). |
| `stream` | boolean | No | `true` returns SSE chunks, `false` returns a single JSON object. Default behavior may vary. |
| `tools` | array | No | OpenAI-style function definitions for function calling. |

---

## 3. Full Example with Function Calling

This example asks about the weather in Jakarta and exposes a `getWeather` tool. The model can request a tool call instead of answering directly.

```bash
curl -X POST "https://puruboy-api.vercel.app/api/chat/completions" \
  -H "Content-Type: application/json" \
  -d '{
  "model": "auto",
  "messages": [
    {
      "role": "user",
      "content": "Bagaimana cuaca di Jakarta?"
    }
  ],
  "stream": true,
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "getWeather",
        "description": "Cuaca sebuah kota",
        "parameters": {
          "type": "object",
          "properties": {
            "city": {
              "type": "string"
            }
          },
          "required": [
            "city"
          ]
        }
      }
    }
  ]
}'
```

### How function calling works here

1. You send `messages` + `tools` as above.
2. If the model needs external data, it returns a `tool_calls` object (e.g. `getWeather` with `{"city": "Jakarta"}`) instead of plain text.
3. You execute the real function in your own app (call a weather API, database, etc.).
4. Send the tool result back as a `tool`-role message to get the final answer.

Example follow-up message after running `getWeather("Jakarta")`:

```json
{
  "model": "auto",
  "messages": [
    { "role": "user", "content": "Bagaimana cuaca di Jakarta?" },
    {
      "role": "assistant",
      "tool_calls": [
        {
          "id": "call_123",
          "type": "function",
          "function": {
            "name": "getWeather",
            "arguments": "{\"city\": \"Jakarta\"}"
          }
        }
      ]
    },
    {
      "role": "tool",
      "tool_call_id": "call_123",
      "content": "{\"city\": \"Jakarta\", \"weather\": \"Cerah, 31C\"}"
    }
  ],
  "stream": false
}
```

---

## 4. Non-Streaming Example

If you prefer a single JSON response, set `"stream": false`:

```bash
curl -X POST "https://puruboy-api.vercel.app/api/chat/completions" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "auto",
    "messages": [
      { "role": "system", "content": "You are a helpful assistant." },
      { "role": "user", "content": "Write a one-paragraph blog intro about morning coffee." }
    ],
    "stream": false
  }'
```

---

## 5. Notes & Limitations

- Free endpoint — do not send passwords, tokens, or personal data.
- Best effort availability; expect rate limits and occasional downtime.
- Output quality is fine for simple tasks but **not recommended for coding**.
- For coding, agents, or serious workloads, configure PURU-AI with a full OpenAI-compatible provider instead. See [[Configuration Reference (example.config.json)|Configuration-Reference]].
- If you get an empty response or a network error, retry after a few seconds.

---

## 6. Related

- [[Home]]
- [[Configuration Reference (example.config.json)|Configuration-Reference]]
- Repository: https://github.com/purujawa06-bot/PURU-AI
