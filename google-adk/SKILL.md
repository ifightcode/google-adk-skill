---
name: google-adk
description: >
  Comprehensive guide for building AI agents with Google's Agent Development Kit (ADK) in Python.
  Use this skill whenever the user wants to create, modify, or debug Google ADK agents, add tools
  to agents, set up multi-agent systems, manage sessions/state, use structured outputs, configure
  callbacks, or work with ADK workflow patterns. Also trigger when you see imports like
  `google.adk`, `google.adk.agents`, `google.adk.tool`, `google.adk.orchestration`, or references
  to ADK concepts like Runner, SessionService, FunctionTool, LiteLLM, SequentialAgent,
  InMemorySessionService, or DatabaseSessionService.
---

# Google ADK (Agent Development Kit) — Skill Reference

## 1. Quick Start

### Install

```bash
pip install google-adk python-dotenv pydantic
```

For multi-model support:
```bash
pip install google-adk litellm python-dotenv pydantic
```

### Project Structure

ADK expects a **package-based** layout. Each agent lives in its own Python package with an `__init__.py` that exports the agent:

```
my_project/
├── .env                        # API keys
├── my_agent/
│   ├── __init__.py             # from .agent import my_agent
│   └── agent.py                # Agent definition
└── main.py                     # Runner / entry point (optional)
```

For `adk web` (the built-in dev UI), the agent package must be at the top level of your working directory. The `__init__.py` must export the agent variable.

### .env Setup

```env
GOOGLE_API_KEY=your_gemini_api_key

# For multi-model via OpenRouter:
OPENROUTER_API_KEY=your_openrouter_key

# Or direct provider keys:
OPENAI_API_KEY=your_openai_key
ANTHROPIC_API_KEY=your_anthropic_key
```

### Run with Dev UI

```bash
adk web
```

This launches a local web interface to interact with your agent. It auto-discovers agent packages in the current directory.

---

## 2. Agent Definition

### Basic Agent

```python
from google.adk import Agent

my_agent = Agent(
    name="my_agent",
    model="gemini-2.0-flash",
    description="A helpful assistant",
    instructions="""
    You are a helpful assistant.
    Be friendly and conversational.
    """
)
```

### Constructor Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | `str` | Yes | Unique identifier for the agent |
| `model` | `str` or `LiteLLM` | Yes | Model to use (Gemini string or LiteLLM wrapper) |
| `description` | `str` | Yes | What the agent does (used by parent agents for delegation) |
| `instructions` | `str` | Yes | System prompt. Supports `{state_key}` interpolation |
| `tools` | `list` | No | List of tools the agent can use |
| `output_schema` | `BaseModel` | No | Pydantic model for structured output |
| `output_key` | `str` | No | Key to store output in session state |
| `sub_agents` | `list` | No | Child agents for delegation |

### Model Strings for Gemini

- `"gemini-2.0-flash"` — Fast, capable (recommended default)
- `"gemini-2.5-pro"` — Most capable
- `"gemini-2.5-flash"` — Good balance

### __init__.py Pattern

Every agent package needs this:

```python
# my_agent/__init__.py
from .agent import my_agent
```

---

## 3. Tools

### FunctionTool — Custom Functions

Wrap any Python function as a tool. The **docstring becomes the tool description** the LLM sees:

```python
from google.adk import Agent
from google.adk.tool import FunctionTool

def get_weather(location: str) -> dict:
    """
    Get the current weather for a location.

    Args:
        location: City or location name

    Returns:
        Weather information including temperature and conditions
    """
    # Your implementation here
    return {
        "location": location,
        "temperature_celsius": 22,
        "conditions": "Sunny",
        "humidity": 65
    }

weather_agent = Agent(
    name="weather_agent",
    model="gemini-2.0-flash",
    description="Provides weather information",
    instructions="Use get_weather to answer weather questions.",
    tools=[FunctionTool(get_weather)]
)
```

**Key rules for tool functions:**
- Always return a `dict` (not strings, not None)
- Write detailed docstrings — the LLM uses them to decide when/how to call the tool
- Use type hints on all parameters
- Don't use default parameter values — the LLM must always provide explicit arguments
- Keep function names descriptive (`get_weather`, not `gw`)

### Accessing State from Tools via tool_context

Tools can read and write session state by accepting a `tool_context` parameter:

```python
def add_reminder(reminder_text: str, tool_context) -> dict:
    """Adds a new reminder to the user's reminder list."""
    state = tool_context.state
    reminders = state.get("reminders", [])
    reminders.append(reminder_text)
    state["reminders"] = reminders
    return {"message": f"Added reminder: '{reminder_text}'"}

def view_reminders(tool_context) -> dict:
    """Retrieves all current reminders."""
    reminders = tool_context.state.get("reminders", [])
    return {"reminders": reminders, "count": len(reminders)}
```

The `tool_context` parameter is automatically injected by ADK — don't include it in the docstring's Args section. The LLM never sees or provides it.

### Built-in Tools

```python
from google.adk.tool import SearchTool

search_agent = Agent(
    name="search_agent",
    model="gemini-2.0-flash",
    description="Can search the web",
    instructions="Use search to find current information.",
    tools=[SearchTool()]
)
```

**Built-in tool limitations:**
- `SearchTool` and `CodeExecutionTool` only work with Gemini models (not LiteLLM)
- You **cannot mix** built-in tools with custom `FunctionTool`s on the same agent
- If you need both search and custom tools, use a multi-agent setup: one agent with SearchTool, another with custom tools

---

## 4. Multi-Model Support (LiteLLM)

Use any model provider through LiteLLM + OpenRouter:

```python
import os
from google.adk import Agent
from google.adk.llm import LiteLLM

# Claude via OpenRouter
model = LiteLLM(
    model="openrouter/anthropic/claude-sonnet-4-20250514",
    api_key=os.environ.get("OPENROUTER_API_KEY")
)

claude_agent = Agent(
    name="claude_agent",
    model=model,
    description="An agent powered by Claude",
    instructions="You are a helpful assistant."
)
```

### Model String Format

For OpenRouter: `"openrouter/{provider}/{model_id}"`

Examples:
- `"openrouter/anthropic/claude-sonnet-4-20250514"` — Claude
- `"openrouter/openai/gpt-4o"` — GPT-4o
- `"openrouter/google/gemini-2.0-flash-001"` — Gemini via OpenRouter
- `"openrouter/meta-llama/llama-3-70b-instruct"` — Llama

### Direct Provider Access (without OpenRouter)

```python
# Direct OpenAI
model = LiteLLM(model="gpt-4o", api_key=os.environ.get("OPENAI_API_KEY"))

# Direct Anthropic
model = LiteLLM(model="claude-sonnet-4-20250514", api_key=os.environ.get("ANTHROPIC_API_KEY"))
```

### Model Selection Helper

```python
def resolve_model(model_name: str) -> str:
    """Normalize model names to openrouter/ prefix."""
    if not model_name.startswith("openrouter/"):
        return f"openrouter/{model_name}"
    return model_name
```

**Important:** When using LiteLLM models, built-in tools (SearchTool, CodeExecutionTool) will NOT work. Use custom FunctionTool instead.

---

## 5. Structured Outputs

Force agents to return data in a specific schema using Pydantic models:

### Basic Structured Output

```python
from google.adk import Agent
from pydantic import BaseModel, Field

class EmailContent(BaseModel):
    subject: str
    body: str

email_agent = Agent(
    name="email_agent",
    model="gemini-2.0-flash",
    description="Generates professional emails",
    instructions="""
    Write professional emails based on user requests.
    Return as JSON with "subject" and "body" fields.
    """,
    output_schema=EmailContent,
    output_key="email"
)
```

### Complex Schema with Enums

```python
from pydantic import BaseModel, Field
from typing import List, Optional
from enum import Enum

class Priority(str, Enum):
    LOW = "low"
    MEDIUM = "medium"
    HIGH = "high"
    CRITICAL = "critical"

class Category(str, Enum):
    TECHNICAL = "technical"
    BILLING = "billing"
    ACCOUNT = "account"
    GENERAL = "general"

class SupportTicket(BaseModel):
    title: str = Field(description="A concise summary of the issue")
    description: str = Field(description="Detailed description of the problem")
    priority: Priority = Field(description="The ticket priority level")
    category: Category = Field(description="The department this ticket belongs to")
    steps_to_reproduce: Optional[List[str]] = Field(
        description="Steps to reproduce (for technical issues)",
        default=None
    )

ticket_agent = Agent(
    name="ticket_agent",
    model="gemini-2.0-flash",
    description="Creates structured support tickets",
    instructions="""
    Create support tickets from user descriptions.
    Return as JSON matching the SupportTicket schema.
    """,
    output_schema=SupportTicket,
    output_key="ticket"
)
```

### How output_key Works

When `output_key` is set, the agent's structured output is stored in session state under that key. Downstream agents or pipeline stages can access it via `{output_key}` in their instructions.

```python
# Agent 1: output_key="summary_result"
# Agent 2 reads it in instructions: "The summary is: {summary_result.summary}"
```

**Always include a note in `instructions`** telling the LLM to return JSON matching the schema. The schema constrains the output, but the LLM needs the instruction to format correctly.

---

## 6. Session & State

### InMemorySessionService (Development)

```python
import uuid
from google.adk.orchestration import Runner
from google.adk.orchestration.session import InMemorySessionService
from google.generativeai.types import content_types
from google.generativeai.types.content_types import Part

session_service = InMemorySessionService()

initial_state = {
    "username": "Alex",
    "user_preferences": {
        "favorite_color": "Blue",
        "favorite_food": "Pizza"
    }
}

session_id = str(uuid.uuid4())
session = session_service.create_session(
    app_name="MyApp",
    user_id="user_123",
    session_id=session_id,
    state=initial_state
)

runner = Runner(
    root_agent=my_agent,
    session_service=session_service
)

# Send a message
message = content_types.Content(
    role="user",
    parts=[Part.from_text("Hello!")]
)

response = runner.run(
    user_id="user_123",
    session_id=session_id,
    content=message
)

# Extract agent response
for event in response.events:
    if event.type == "content" and event.content.role == "agent":
        print(event.content.parts[0].text)
```

### State Interpolation in Instructions

Reference state values in agent instructions using `{key}` syntax:

```python
instructions="""
The user's name is {username}.
Their favorite color is {user_preferences.favorite_color}.
Current reminders: {reminders}
"""
```

Nested access uses dot notation: `{user_preferences.favorite_color}`.

### Modifying State from Tools

```python
def update_username(new_name: str, tool_context) -> dict:
    """Updates the user's name."""
    state = tool_context.state
    old_name = state.get("username", "User")
    state["username"] = new_name
    return {"old_name": old_name, "new_name": new_name}
```

### Async Runner

```python
async def chat(runner, user_id, session_id, query):
    content = content_types.Content(
        role="user",
        parts=[Part.from_text(query)]
    )
    response = await runner.run_async(
        user_id=user_id,
        session_id=session_id,
        content=content
    )
    for event in response.events:
        if event.type == "content" and event.content.role == "agent":
            return event.content.parts[0].text
```

### Interactive Chat Loop

```python
import asyncio

async def main():
    session_service = InMemorySessionService()
    session_id = str(uuid.uuid4())
    session_service.create_session(
        app_name="ChatApp",
        user_id="user",
        session_id=session_id,
        state={"username": "User"}
    )
    runner = Runner(root_agent=my_agent, session_service=session_service)

    while True:
        user_input = input("You: ")
        if user_input.lower() in ["exit", "quit"]:
            break
        content = content_types.Content(
            role="user",
            parts=[Part.from_text(user_input)]
        )
        response = await runner.run_async(
            user_id="user",
            session_id=session_id,
            content=content
        )
        for event in response.events:
            if event.type == "content" and event.content.role == "agent":
                print(f"Agent: {event.content.parts[0].text}")

asyncio.run(main())
```

---

## 7. Multi-Agent Systems

### Root Agent with Sub-Agents

The root agent delegates to specialized sub-agents based on their `description`:

```python
from google.adk import Agent
from google.adk.tool import FunctionTool

# Specialist agent 1
weather_agent = Agent(
    name="weather_agent",
    model="gemini-2.0-flash",
    description="Provides weather information for locations",
    instructions="Use get_weather to answer weather questions.",
    tools=[FunctionTool(get_weather)]
)

# Specialist agent 2
travel_agent = Agent(
    name="travel_agent",
    model="gemini-2.0-flash",
    description="Provides transportation and accommodation options",
    instructions="Use tools to find travel options.",
    tools=[FunctionTool(get_transportation), FunctionTool(get_accommodation)]
)

# Root coordinator
vacation_planner = Agent(
    name="vacation_planner",
    model="gemini-2.0-flash",
    description="Plans vacations by coordinating weather and travel agents",
    instructions="""
    You coordinate vacation planning. Delegate to:
    - weather_agent: For weather at destinations
    - travel_agent: For transport and accommodation
    Synthesize their responses into a cohesive plan.
    """
)
```

### Runner with Multiple Agents

```python
runner = Runner(
    root_agent=vacation_planner,
    agents=[weather_agent, travel_agent],
    session_service=session_service
)
```

The `agents` parameter registers sub-agents so the root agent can delegate to them. The root agent's instructions should describe when to delegate.

### Agent Descriptions Matter

The `description` field is critical in multi-agent setups — the root agent uses it to decide which sub-agent to delegate to. Make descriptions specific and action-oriented:

- Good: `"Provides detailed weather forecasts for specific locations and dates"`
- Bad: `"Weather agent"`

---

## 8. Callbacks & Lifecycle

ADK supports 7 lifecycle callback stages for observability and control:

### Callback Stages

1. **on_run_start** — Before processing begins
2. **on_agent_selection** — When an agent is chosen for execution
3. **on_llm_call** — Before sending prompt to the LLM
4. **on_llm_response** — After receiving LLM response
5. **on_tool_call** — Before a tool is executed
6. **on_tool_response** — After tool returns result
7. **on_run_end** — After all processing completes

### Implementing Callbacks

```python
import time
import json
from datetime import datetime

class CallbackLogger:
    def __init__(self, log_file):
        self.log_file = log_file
        self.start_time = None

    async def on_run_start(self, runner, user_id, session_id, content, **kwargs):
        self.start_time = time.time()
        user_msg = next(
            (p.text for p in content.parts if hasattr(p, 'text')), None
        )
        print(f"[START] User: {user_msg}")

    async def on_tool_call(self, runner, user_id, session_id, agent_name,
                           tool_name, tool_params, **kwargs):
        print(f"[TOOL] {agent_name} -> {tool_name}({tool_params})")

    async def on_tool_response(self, runner, user_id, session_id, agent_name,
                               tool_name, tool_params, tool_response, **kwargs):
        print(f"[TOOL RESULT] {tool_name} returned")

    async def on_run_end(self, runner, user_id, session_id, content, **kwargs):
        elapsed = time.time() - self.start_time
        print(f"[END] Completed in {elapsed:.2f}s")
```

### Registering Callbacks

```python
logger = CallbackLogger("agent_logs.jsonl")

runner = Runner(
    root_agent=my_agent,
    session_service=session_service,
    callbacks=[
        logger.on_run_start,
        logger.on_agent_selection,
        logger.on_llm_call,
        logger.on_llm_response,
        logger.on_tool_call,
        logger.on_tool_response,
        logger.on_run_end
    ]
)
```

All callbacks are `async` functions. They receive `**kwargs` for forward compatibility.

---

## 9. Reference Pointers

For deeper coverage of specific topics, see these reference files:

| Topic | File | When to Read |
|-------|------|-------------|
| Sequential, Parallel, Looping workflows | `references/workflows.md` | Building multi-step pipelines, parallel analysis, iterative refinement |
| Deployment (FastAPI, Docker, Cloud Run, GKE) | `references/deployment.md` | Deploying agents as APIs or containerized services |
| Best practices & patterns | `references/best-practices.md` | Tool design, state management, error handling, database sessions |
