# Code Guide: Halcyon Air Data Agent

## What this agent does

This programme answers questions about fictional airline tables. It can look up rows, calculate new values, and label passenger comments. It shows the plan, tools, and review steps it used so you can follow how it reached an answer.

## Every file in the repo

| File | Layer | What it does | Built in stage |
|---|---|---|---|
| `README.md` | Project guide | Introduces the project, setup, endpoints, and safety around secrets. | Starter |
| `HANDBOOK.md` | Workshop guide | Gives the lab instructions from setup through publishing and learning more. | Starter |
| `SETUP.md` | Workshop setup | Lists the laptop setup steps before the workshop. | Starter |
| `AGENTS.md` | Agent instructions | Sets repository rules, coding style, file limits, and teaching mode. | Starter |
| `pyproject.toml` | Project configuration | Lists Python requirements, dependencies, and pytest settings. | Starter |
| `uv.lock` | Dependency lock | Records exact dependency versions resolved by uv. | Starter |
| `.env.example` | Configuration template | Shows the environment variable names for OpenRouter and Hugging Face without containing real keys. | Starter |
| `.gitignore` | Safety | Keeps `.env`, virtual environments, caches, and editor files out of Git. | Starter |
| `.gitattributes` | Git configuration | Asks Git to detect text files and normalise line endings. | Starter |
| `.codex/hooks.json` | Codex configuration | Connects the repository guard script to Codex startup and tool-use events. | Starter |
| `.codex/hooks/guard.py` | Safety | Blocks shell commands that would read `.env`, commit or push, or install dependencies; also blocks edits to secrets and tests. | Starter |
| `.agents/skills/explain-code/SKILL.md` | Codex skill | Defines how to write this code guide. | Stage 6 instructions |
| `.agents/skills/preflight-check/SKILL.md` | Codex skill | Defines the read-only checks to run before publishing. | Publishing instructions |
| `.agents/skills/tutor/SKILL.md` | Codex skill | Defines how to explain code and errors without editing files. | Workshop support |
| `.agents/skills/workshop-stage/SKILL.md` | Codex skill | Defines how to build one workshop stage at a time. | Workshop support |
| `.agents/skills/workshop-stage/references/stage-1.md` | Stage specification | Specifies the catalogue and row-reading tools. | Stage 1 |
| `.agents/skills/workshop-stage/references/stage-2.md` | Stage specification | Specifies the ReAct tool-use loop. | Stage 2 |
| `.agents/skills/workshop-stage/references/stage-3.md` | Stage specification | Specifies structured planning and feature engineering. | Stage 3 |
| `.agents/skills/workshop-stage/references/stage-4.md` | Stage specification | Specifies sentiment prediction using Hugging Face or a fallback. | Stage 4 |
| `.agents/skills/workshop-stage/references/stage-5.md` | Stage specification | Specifies the LLM-as-a-judge review and one revision. | Stage 5 (stretch) |
| `.agents/skills/workshop-stage/references/stage-6.md` | Stage specification | Specifies this code guide. | Stage 6 |
| `app/__init__.py` | Python package | Marks `app` as a Python package. | Starter |
| `app/main.py` | API | Serves the chat page and exposes health and chat endpoints. | Starter |
| `app/graph.py` | Orchestration | Plans, runs the ReAct loop, reviews the answer, and finishes the graph. | Stages 2, 3, 5 |
| `app/llm.py` | Model connection | Creates the OpenRouter client and provides model response and structured-parse calls. | Starter; OpenRouter configuration aligned during setup |
| `app/tools.py` | Tools | Loads tables, filters rows, computes aggregates, scores feedback, and exposes tool schemas. | Stages 1, 3, 4 |
| `app/predict.py` | Prediction | Classifies feedback with Hugging Face when available and otherwise uses an offline word-list fallback. | Stage 4 |
| `app/schemas.py` | Data contracts | Defines the Pydantic models used for requests, tools, plans, verdicts, and agent state. | Starter |
| `app/static/index.html` | Interface | Displays the chat, suggested questions, model status, plan, tool calls, verdict, and trace. | Starter |
| `data/routes.csv` | Data | Contains one row per fictional Halcyon Air route. | Starter data |
| `data/flights.csv` | Data | Contains synthetic flight details for September 2026. | Starter data |
| `data/feedback.csv` | Data | Contains synthetic passenger comments linked to flights and routes. | Starter data |
| `tests/test_stages.py` | Checks | Uses fake model replies to check the workshop stages without calling OpenRouter. | Starter; do not edit |
| `submission-qr.png` | Workshop asset | Displays a QR code used in the handbook's submission instructions. | Starter |
| `CODE_GUIDE.md` | Documentation | Explains the project files and the main agent workflows. | Stage 6 |

## The journey of one question

Here is what happens when you ask **“What is the average load factor for each route?”**

1. The browser runs `ask()` in `app/static/index.html`. It sends your message as JSON to `POST /api/chat`.
2. The `chat()` endpoint in `app/main.py` passes the message to `run_graph()` in `app/graph.py`.
3. `plan_node()` asks `llm.parse()` in `app/llm.py` for a structured `Plan`. The plan tells the agent to use `compute` to calculate passengers divided by seats and group by route.
4. `act_node()` asks `llm.respond()` what to do next. The model returns a `compute` function call, and the app runs it through `run_tool()` in `app/tools.py`.
5. `compute()` loads the flights, creates a `load_factor` value for each flight, then averages those values for each route. The result goes back into the model conversation, and the ReAct loop repeats until the model writes a draft answer.
6. `judge_node()` sends the question, tool results, and draft to the model for a structured `Verdict`. If the verdict rejects the answer, the graph lets the agent act once more.
7. `answer_node()` saves the final answer. `chat()` returns it with the plan, tool calls, verdict, and trace; the browser displays them through `renderTrace()`.

## Key workflows with code

### Tools and their schemas

**`app/tools.py` — `TOOLS` registry:**

```python
TOOLS: dict[str, Tool] = {
    t.name: t
    for t in [
        Tool(name="list_tables", description="List every table in the Halcyon Air catalogue.", args_model=ListTablesArgs, fn=list_tables),
        Tool(name="describe_table", description="Get column names, types and example values for one table.", args_model=DescribeTableArgs, fn=describe_table),
        Tool(name="read_rows", description="Read rows from a table, with optional filters.", args_model=ReadRowsArgs, fn=read_rows),
        Tool(name="compute", description="Do arithmetic feature engineering on rows in memory, then aggregate (mean, sum, min, max, count), optionally grouped.", args_model=ComputeArgs, fn=compute),
        Tool(name="predict_sentiment", description="Predict POSITIVE or NEGATIVE sentiment for passenger feedback comments with a Hugging Face model, and count the labels.", args_model=PredictSentimentArgs, fn=predict_sentiment),
    ]
}
```

The registry connects each tool name to a Pydantic argument model and a Python function. This gives the model the allowed tool list and gives Python a function to run when a tool is requested.

**`app/tools.py` — `tool_schemas()` and `run_tool()`:**

```python
def tool_schemas() -> list[dict]:
    """The tool list in the format the OpenAI Responses API expects."""
    return [
        {
            "type": "function",
            "name": t.name,
            "description": t.description,
            "parameters": _inline_refs(t.args_model.model_json_schema()),
        }
        for t in TOOLS.values()
    ]


def run_tool(name: str, raw_arguments: str) -> dict:
    """Validate the LLM's arguments with Pydantic, run the tool, and never crash the agent."""
    if name not in TOOLS:
        return {"error": f"Unknown tool '{name}'"}
    tool = TOOLS[name]
    try:
        args = tool.args_model.model_validate(json.loads(raw_arguments or "{}"))
        return tool.fn(args)
```

`tool_schemas()` turns the registered tools into JSON schemas the model can understand. `run_tool()` checks the model's JSON arguments with Pydantic before calling the selected Python function; its error handling returns an error dictionary for invalid calls.

### The ReAct loop

**`app/graph.py` — `act_node()`:**

```python
async def act_node(state: AgentState) -> str:
    """ReAct: the model Reasons, picks a tool (Act), we run it, it reads the result (Observe). Repeat."""
    for round_number in range(1, MAX_TOOL_ROUNDS + 1):
        response = await llm.respond(AGENT_INSTRUCTIONS, state.messages, tool_schemas())
        state.messages.extend(response.output)
        calls = [item for item in response.output if item.type == "function_call"]

        if not calls:
            state.draft_answer = response.output_text
            state.log("act", f"answered after {round_number - 1} tool round(s)")
            return "judge"

        for call in calls:
            result = await asyncio.to_thread(run_tool, call.name, call.arguments)
            result_text = json.dumps(result, default=str)
```

The model either returns a normal answer or one or more function calls. For each call, the app runs the matching tool and adds its result to the conversation, so the model can observe it on the next round.

### Planning with structured output

**`app/graph.py` — `plan_node()`:**

```python
async def plan_node(state: AgentState) -> str:
    """Chain-of-thought made visible: write a structured plan before acting."""
    state.plan = await llm.parse(PLANNER_INSTRUCTIONS, state.question, Plan)
    state.log("plan", "; ".join(f"{step.step}. {step.tool}: {step.purpose}" for step in state.plan.steps))
    state.messages = [{
        "role": "user",
        "content": f"Question: {state.question}\n\nPlan:\n{state.plan.model_dump_json(indent=2)}",
    }]
    return "act"
```

**`app/llm.py` — `parse()`:**

```python
async def parse(instructions: str, user_text: str, schema: type[T]) -> T:
    """Ask for a reply that must match a Pydantic class (structured output)."""
    response = await get_client().responses.parse(
        instructions=instructions,
        input=[{"role": "user", "content": user_text}],
        text_format=schema,
        **_common_params(),
    )
    return response.output_parsed
```

**`app/schemas.py` — `Plan`:**

```python
class Plan(BaseModel):
    """The plan the agent writes before it touches any data."""

    goal: str
    steps: list[PlanStep]
```

`Plan` is a structured output: the model must return data matching the model's fields, not just free-form text. `plan_node()` puts that plan into the conversation so the acting model can use it.

### Feature engineering

**`app/tools.py` — `compute()`, deriving values:**

```python
    rows = [dict(row) for row in apply_filters(load_table(args.table), args.filters)]
    for derive in args.derive:
        for row in rows:
            left = _operand(row, derive.left)
            right = _operand(row, derive.right)
            if derive.op == "add":
                row[derive.name] = left + right
            elif derive.op == "subtract":
                row[derive.name] = left - right
            elif derive.op == "multiply":
                row[derive.name] = left * right
            elif derive.op == "divide":
                row[derive.name] = left / right if right != 0 else 0.0
```

**`app/tools.py` — `compute()`, aggregation and result:**

```python
    if args.group_by is None:
        values = [1.0 for _ in rows] if args.aggregate == "count" else [float(row[args.column]) for row in rows]
        result = _aggregate(values, args.aggregate)
    else:
        groups: dict[str, list[float]] = {}
        for row in rows:
            group = str(row[args.group_by])
            if group not in groups:
                groups[group] = []
            value = 1.0 if args.aggregate == "count" else float(row[args.column])
            groups[group].append(value)
        result = {group: _aggregate(values, args.aggregate) for group, values in sorted(groups.items())}

    return {
        "rows_used": len(rows),
        "derived_columns": [derive.name for derive in args.derive],
        "aggregate": f"{args.aggregate}({args.column})",
        "group_by": args.group_by,
        "result": result,
    }
```

Feature engineering means calculating useful new columns from existing data; here, for example, passengers divided by seats becomes `load_factor`. The function copies rows before changing them, then aggregates the selected values either together or by group.

### The predictive model

**`app/tools.py` — `predict_sentiment()`:**

```python
def predict_sentiment(args: PredictSentimentArgs) -> dict:
    """Run the sentiment model over feedback comments and summarise the labels."""
    rows = apply_filters(load_table("feedback"), args.filters)[: args.limit]
    predictions, source = classify_comments([row["comment"] for row in rows])
    per_row = []
    counts = {}
    for row, prediction in zip(rows, predictions):
        label = prediction["label"]
        per_row.append({
            "feedback_id": row["feedback_id"],
            "route": row["route"],
            "label": label,
            "score": prediction["score"],
        })
        counts[label] = counts.get(label, 0) + 1
```

**`app/predict.py` — `classify_comments()`:**

```python
def classify_comments(comments: list[str]) -> tuple[list[dict], str]:
    """Return one {label, score} per comment, plus which model produced them."""
    token = os.getenv("HF_TOKEN", "").strip()
    if token:
        try:
            from huggingface_hub import InferenceClient

            client = InferenceClient(token=token, timeout=20)
            results = []
            for text in comments:
                top = client.text_classification(text, model=HF_MODEL)[0]
                results.append({"label": top.label.upper(), "score": round(float(top.score), 3)})
            return results, f"huggingface:{HF_MODEL}"
```

The tool returns one label and score for each matching passenger comment and counts how many comments received each label. If the optional Hugging Face call is unavailable or fails, `classify_comments()` uses a small local word-list fallback and labels the source as `fallback`.

### LLM-as-a-judge

**`app/graph.py` — `judge_node()`:**

```python
async def judge_node(state: AgentState) -> str:
    """LLM-as-a-judge: a second model call checks the draft against the evidence."""
    evidence = "\n".join(
        f"- {call.tool}({call.arguments}) -> {call.result_preview}"
        for call in state.tool_calls
    ) or "- (no tools called)"
    prompt = (
        f"Question: {state.question}\n\nTool results:\n{evidence}"
        f"\n\nDraft answer:\n{state.draft_answer}"
    )
    state.verdict = await llm.parse(JUDGE_INSTRUCTIONS, prompt, Verdict)
    state.log(
        "judge",
        f"grounded={state.verdict.grounded} score={state.verdict.score}: {state.verdict.feedback}",
    )
```

**`app/schemas.py` — `Verdict`:**

```python
class Verdict(BaseModel):
    """LLM-as-a-judge result: is the draft answer supported by the tool results?"""

    grounded: bool
    score: int = Field(ge=1, le=5)
    feedback: str
```

The judge compares the draft with the tool evidence and returns a checked `Verdict`. If it says the answer is not grounded, `judge_node()` sends the feedback back to the agent for one retry, limited by `MAX_REVISIONS`.

### Graph orchestration and state

**`app/graph.py` — `NODES` and `run_graph()`:**

```python
NODES: dict[str, Callable[[AgentState], Awaitable[str]]] = {
    "plan": plan_node,
    "act": act_node,
    "judge": judge_node,
    "answer": answer_node,
}


async def run_graph(question: str, start: str = "plan") -> AgentState:
    state = AgentState(question=question)
    node, steps = start, 0
    while node != "END":
        steps += 1
        if steps > MAX_GRAPH_STEPS:
            state.final_answer = state.draft_answer or "Stopped: the graph took too many steps."
            state.log("graph", "stopped: step limit reached")
            break
        node = await NODES[node](state)
    return state
```

**`app/schemas.py` — `AgentState`:**

```python
class AgentState(BaseModel):
    """Everything the agent knows during one question.

    Each node in graph.py reads this object, updates a few fields, and
    returns the name of the next node. Nothing is hidden in global variables.
    """

    question: str
    plan: Plan | None = None
    messages: list[Any] = Field(default_factory=list)  # conversation sent to the LLM
    tool_calls: list[ToolCallRecord] = Field(default_factory=list)
    draft_answer: str | None = None
    verdict: Verdict | None = None
    revisions: int = 0
    trace: list[TraceStep] = Field(default_factory=list)
    final_answer: str | None = None
```

The graph is a set of named nodes connected by the strings they return, such as `"act"` or `"judge"`. `AgentState` is the shared record that carries the question, plan, tool calls, draft, verdict, and final answer between those nodes.

### Async Python

**`app/graph.py` — `act_node()` and `asyncio.to_thread()`:**

```python
async def act_node(state: AgentState) -> str:
    """ReAct: the model Reasons, picks a tool (Act), we run it, it reads the result (Observe). Repeat."""
    for round_number in range(1, MAX_TOOL_ROUNDS + 1):
        response = await llm.respond(AGENT_INSTRUCTIONS, state.messages, tool_schemas())
        state.messages.extend(response.output)
        calls = [item for item in response.output if item.type == "function_call"]

        if not calls:
            state.draft_answer = response.output_text
            state.log("act", f"answered after {round_number - 1} tool round(s)")
            return "judge"

        for call in calls:
            result = await asyncio.to_thread(run_tool, call.name, call.arguments)
```

`async def` marks a function that can pause while waiting for a response, and `await` pauses it without blocking the whole server. `asyncio.to_thread()` runs the ordinary synchronous tool function on a worker thread, so a slow tool does not hold up the event loop.

### Safety

**`.gitignore` — secret and local-file exclusions:**

```gitignore
# Secrets: never commit these
.env
.env.*
!.env.example

# Python and uv
.venv/
__pycache__/
*.pyc
.pytest_cache/
```

**`.codex/hooks/guard.py` — blocked shell actions:**

```python
SHELL_RULES = [
    (r"\.env(?!\.example)\b", "Blocked: .env holds secret keys. Reading it would copy them into the model's context. Use .env.example instead."),
    (r"\bgit\s+(commit|push)\b", "Blocked: the student commits and pushes themselves (see HANDBOOK.md section 5)."),
    (r"\b(pip|uv)\s+(install|add)\b", "Blocked: this workshop uses only the dependencies in pyproject.toml."),
]
```

**`app/graph.py` — loop limits:**

```python
MAX_TOOL_ROUNDS = 6   # ReAct loop limit inside the act node
MAX_REVISIONS = 1     # how many times the judge may send the agent back
MAX_GRAPH_STEPS = 8   # safety net for the whole graph
```

`.gitignore` keeps secrets out of normal Git changes, while the Codex hook blocks commands that could expose them. The graph limits keep tool use, judge revisions, and total node steps from repeating forever.

## Glossary

- **Agent:** a model used by a programme that can give it tools and follow-up steps.
- **API:** a defined way for two programmes to send requests and responses to each other.
- **Async:** a way for Python to wait for slow work without stopping the whole server.
- **CSV:** a plain-text table format where commas separate columns.
- **Feature engineering:** creating useful new data columns from existing ones.
- **Function call:** a model request for the programme to run a named tool with arguments.
- **LLM:** a large language model that generates text from the input it receives.
- **Pydantic:** a Python library that checks whether data has the expected shape and types.
- **ReAct:** a loop in which the model reasons, acts with a tool, and observes the result.
- **Schema:** a description of the fields and types a piece of data must contain.
- **State:** the shared record that carries information between graph steps.
- **Structured output:** a model reply required to match a schema, such as `Plan` or `Verdict`.
- **Tool:** a regular Python function the model can ask the programme to run.
- **Trace:** a record of the graph steps and tool calls used for an answer.

## Three things to try next

1. Add another suggested question to `PROMPTS` in `app/static/index.html`, then refresh the chat page.
2. Ask Codex to explain how `apply_filters()` works, then add a filter question you can try in the chat.
3. Add one new test case to your own notes for a tool result, then ask Codex how you could check that behaviour without editing the workshop answer-key tests.
