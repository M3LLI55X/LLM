# Transport protocols and gateways

## MCP transports

[Source](https://xiaolinnote.com/ai/tools/13_mcp_transport.html)

- **stdio**: the client starts a local server process and uses stdin/stdout.
- **Streamable HTTP**: the server is a network service with one endpoint.
- **HTTP + SSE**: the older two-endpoint transport, now deprecated.

```python
transport = Stdio("python server.py") if local else StreamableHTTP("https://host/mcp")
transport.send({"jsonrpc": "2.0", "id": 1, "method": "tools/list"})
```

## SSE vs. WebSocket

[Source](https://xiaolinnote.com/ai/tools/14_sse_vs_websocket.html)

- **SSE (Server-Sent Events)**: one-way server → client stream over HTTP.
- **WebSocket**: a two-way, long-lived connection.

```python
def sse(prompt):                    # server only sends
    for token in llm.stream(prompt):
        yield f"data: {token}\n\n"

async def websocket(ws):            # both sides send at any time
    async for message in ws:
        if message == "stop":
            generation.cancel()
```

## WebRTC

[Source](https://xiaolinnote.com/ai/tools/15_webrtc_vs_ws.html)

- **WebRTC**: real-time audio/video communication, usually over UDP.
- **TCP vs. UDP**: TCP resends lost data in order; UDP does not wait.
- **Signalling (SDP)**: exchanging connection details before the call.
- **ICE / STUN / TURN**: find a route / discover the public address / relay traffic.

```python
def choose_transport(app):
    if app.realtime_voice:   return "WebRTC"
    if app.two_way_messages: return "WebSocket"
    return "SSE"
```

## LLM gateway

[Source](https://xiaolinnote.com/ai/tools/16_llm_gateway.html)

- **LLM gateway**: a layer between apps and model providers for one API, keys, quotas, cost tracking and failover.
- **Semantic cache**: reuses an answer when a new question means nearly the same.

```python
def gateway(request, team):
    check_quota(team)
    if hit := semantic_cache.get(request, min_similarity=0.95):
        return hit
    for provider in route(request.model):
        try:
            response = provider.call(request)
            log_cost(team, response.usage)
            return response
        except ProviderDown:
            continue
```
