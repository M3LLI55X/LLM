# Tool calling, MCP and Skills

## Function calling

[Source](https://xiaolinnote.com/ai/tools/1_function_calling.html)

- **Function calling**: the model outputs a structured request (name + arguments), and your code runs it.
- **Tool schema**: the tool's name, description and parameter types.
- **Parallel tool calls**: several requests in one model response.

```python
response = llm(messages, tools=schemas)
while response.tool_calls:
    messages.append(response)
    for call in response.tool_calls:                  # run all of them
        result = functions[call.name](**call.args)
        messages.append(tool_result(call.id, result))
    response = llm(messages, tools=schemas)
```

## How models learn tools

[Source](https://xiaolinnote.com/ai/tools/2_llm_tool_learning.html)

- **SFT**: imitation of example tool conversations teaches *how* to call.
- **RLHF**: preference feedback teaches *when* to call.

```python
model = sft(base_model, tool_conversations)
model = rlhf(model, preferences)      # e.g. prefer no tool for "2 + 2"
```

## Function-calling training

[Source](https://xiaolinnote.com/ai/tools/3_fc_training.html)

- **Training sample**: tools + question + call + result + final answer.
- **Negative sample**: a question where no tool should be called.
- **RLAIF**: an AI model, not a person, supplies the preference labels.

```python
sample = {
    "tools": [weather_schema],
    "messages": [user("Weather in Paris?"), call("weather", city="Paris"),
                 tool("18°C"), assistant("It is 18°C.")],
}
```

## MCP

[Source](https://xiaolinnote.com/ai/tools/4_what_is_mcp.html)

- **MCP (Model Context Protocol)**: an open protocol for connecting AI apps to tools and data.
- **Benefit**: M apps × N tools custom adapters become M clients + N servers.

```python
tools = client.request("tools/list")
result = client.request("tools/call", {"name": "search_code", "arguments": {"q": "login"}})
```

## MCP components

[Source](https://xiaolinnote.com/ai/tools/5_mcp_components.html)

- **Host**: the AI application.
- **Client**: the part of the host that connects to one server.
- **Server**: the program that exposes capabilities.
- **Tools / Resources / Prompts**: callable functions / context data / reusable templates.
- **JSON-RPC 2.0**: the message format.
- *Correction:* this article says tools always have side effects. They can also be read-only.

```python
@server.tool()
def search_code(query: str) -> list[str]: ...

@server.resource("repo://readme")
def readme() -> str: ...

@server.prompt()
def review_template(code: str) -> str: ...
```

## MCP vs. function calling

[Source](https://xiaolinnote.com/ai/tools/6_mcp_vs_fc.html)

- **Function calling**: how the *model* expresses a call.
- **MCP**: how the *application* discovers and reaches tools.

```python
schemas = mcp_client.list_tools()           # MCP
call = llm(messages, tools=schemas)         # function calling
result = mcp_client.call_tool(call.name, call.args)  # MCP
```

## When to use which

[Source](https://xiaolinnote.com/ai/tools/7_fc_vs_mcp_usage.html)

- **Direct function calling**: a few tools used by one app.
- **MCP**: tools shared across apps or teams, or already available as a server.

```python
approach = "MCP" if reused_outside_this_app or server_exists else "function calling"
```

## Reasoning models and tools

[Source](https://xiaolinnote.com/ai/tools/8_reasoning_no_mcp.html)

- **Reasoning model**: produces an extended thinking phase before answering.
- **Original issue**: early models were not trained or served to pause for tool results.
- **Interleaved thinking**: think → call a tool → think again.
- *Correction:* this was a limit of early models, not a permanent conflict. Many current reasoning models support tools.

```python
while True:
    out = reasoning_model(messages)       # thinking + (tool call or answer)
    if not out.tool_call:
        break
    messages += [out, run(out.tool_call)] # keep reasoning state if the API requires it
```

## Agent Skill

[Source](https://xiaolinnote.com/ai/tools/9_skill.html)

- **Skill**: a folder of instructions, scripts and references that an agent loads when needed.
- **SKILL.md**: its main file, with name, description and instructions.

```python
skill = {
    "SKILL.md": "name + description + steps",
    "scripts/": ["fill_form.py"],
    "references/": ["rules.md"],
}
```

## MCP vs. Skill

[Source](https://xiaolinnote.com/ai/tools/10_mcp_vs_skill.html)

- **MCP**: gives access to a capability.
- **Skill**: explains how to do a job with capabilities.

```python
def weekly_report_skill():                   # Skill: the procedure
    data = mcp.call("database.query", SQL)   # MCP: the access
    return format_with(template, data)
```

## Function calling, MCP, Skill

[Source](https://xiaolinnote.com/ai/tools/11_fc_skill_mcp.html)

- **Function calling**: the call format (language).
- **MCP**: the connection standard (toolbox).
- **Skill**: the working method (manual).

```python
layers = ["Skill: what steps?", "Function calling: which call?", "MCP: how to reach the tool?"]
```

## A2A

[Source](https://xiaolinnote.com/ai/tools/12_a2a_protocol.html)

- **A2A (Agent2Agent)**: a protocol for agents to delegate work to other agents.
- **Agent Card**: a description of an agent's skills and address.
- **Task**: a unit of delegated work with its own status.
- **MCP vs. A2A**: agent-to-tool vs. agent-to-agent.

```python
card = fetch_agent_card(agent_url)
if "translate" in card.skills:
    task = a2a.send(card.url, "Translate this report")
    while task.status not in ("completed", "failed"):
        task = a2a.wait_for_update(task.id)
```

## Tool routing

[Source](https://xiaolinnote.com/ai/tools/17_tool_routing.html)

- **Tool routing**: showing the model only a small, relevant set of tools.
- **Hard filter**: remove tools by permission and availability before searching.
- **Tool Recall@K**: how often the needed tool is in the K candidates.

```python
def route_tools(query, user, k=5):
    allowed = [t for t in registry if user.can(t) and t.healthy]
    domain = classify(query)
    return hybrid_search(query, [t for t in allowed if t.domain == domain])[:k]
```

## Tool reliability

[Source](https://xiaolinnote.com/ai/tools/18_tool_reliability.html)

- **Transient error**: temporary (429, some 5xx). It may be retried.
- **Exponential backoff with jitter**: wait longer each time, plus a random amount.
- **Unknown outcome**: a write timed out and may have happened. Check before retrying.
- **Circuit breaker**: temporarily stop calling a failing service.
- **Fallback**: use a simpler alternative.

```python
def call_tool(tool, args, key, max_tries=3):
    validate(args, tool.schema)
    check_permission(tool)
    for attempt in range(max_tries):
        try:
            return tool.run(args, idempotency_key=key)
        except Timeout:
            if tool.has_side_effects:
                return query_status(key)      # do not blindly retry
        except TransientError:
            pass
        sleep(2 ** attempt + random())
    return fallback(tool, args)
```

## CLI packaging

[Source](https://xiaolinnote.com/ai/tools/19_cli_packaging.html)

- **CLI tool**: a tool workflow run as a standalone command, reusable by agents, people and scripts.
- **Exit code**: whether the process succeeded. This is not proof of business success.
- **stdout / stderr**: structured result / diagnostic logs.

```python
def main():
    args = parse_args()
    result = export_report(args.month)
    print(json.dumps(result))              # stdout: data
    print("export finished", file=sys.stderr)
    sys.exit(0 if result["ok"] else 1)
```

## CLI vs. MCP

[Source](https://xiaolinnote.com/ai/tools/20_cli_vs_mcp.html)

- **CLI**: an execution entry point. Simple when you control the one host.
- **MCP**: a discovery and calling standard. Useful for many hosts.
- **Combined**: an MCP server can wrap a CLI.

```python
@server.tool()
def export_report(month: str) -> dict:
    out = subprocess.run(["report", "--month", month], capture_output=True, timeout=60)
    return json.loads(out.stdout)
```

## Execution sandbox

[Source](https://xiaolinnote.com/ai/tools/21_execution_sandbox.html)

- **Sandbox**: an isolated environment for untrusted code, with limited access and resources.
- **Container vs. VM**: containers share the host kernel; VMs give a stronger boundary.

```python
def run_untrusted(code):
    box = create_sandbox(user="nobody", network=False, secrets=None,
                         inputs="read-only", cpu=1, memory="512m",
                         max_processes=32, timeout=30)
    try:
        return collect_allowed_outputs(box.run(code))
    finally:
        box.destroy()
```

## Skill loading

[Source](https://xiaolinnote.com/ai/tools/22_skill_loading.html)

- **Progressive loading**: metadata first, instructions when selected, resources when needed.
- **Loading vs. execution**: loading adds text to the context. Scripts still need a tool call.

```python
catalog = [(s.name, s.description) for s in installed_skills]  # level 1
chosen = llm_select(task, catalog)
context.append(read(chosen / "SKILL.md"))                      # level 2
context.append(read(chosen / "references/rules.md"))           # level 3, if needed
```
