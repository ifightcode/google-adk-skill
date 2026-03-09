# ADK Best Practices

## Tool Design

### Docstrings Are Critical

The LLM sees your function's docstring to decide when and how to call it. Write clear, specific docstrings:

```python
# Good — clear description, typed args, return value documented
def get_order_status(order_id: str) -> dict:
    """
    Get the current status of a customer order.

    Args:
        order_id: The unique order identifier (e.g., "ORD-12345")

    Returns:
        Order status including tracking info and estimated delivery
    """
    ...

# Bad — vague, no args documentation
def get_status(id) -> dict:
    """Gets status."""
    ...
```

### Always Return Dicts

Tool functions must return `dict`. Never return strings, None, or other types:

```python
# Good
def search_products(query: str) -> dict:
    """Search the product catalog."""
    results = catalog.search(query)
    return {"results": results, "count": len(results)}

# Bad — returns string
def search_products(query: str) -> str:
    return f"Found {len(results)} products"
```

### No Default Parameter Values

Force the LLM to always provide explicit arguments:

```python
# Good — LLM must always specify both
def get_weather(location: str, unit: str) -> dict:
    ...

# Bad — LLM might skip the unit
def get_weather(location: str, unit: str = "celsius") -> dict:
    ...
```

### Error Handling in Tools

Return errors as data, don't raise exceptions:

```python
def delete_reminder(index: int, tool_context) -> dict:
    """Deletes a reminder at the specified index."""
    reminders = tool_context.state.get("reminders", [])
    if index < 0 or index >= len(reminders):
        return {
            "success": False,
            "message": f"Invalid index: {index}. Valid range: 0-{len(reminders)-1}"
        }
    deleted = reminders.pop(index)
    tool_context.state["reminders"] = reminders
    return {"success": True, "deleted": deleted}
```

---

## State Management

### Keep State Concise

Store only what agents need. Avoid dumping large objects:

```python
# Good — concise, relevant state
initial_state = {
    "username": "Alex",
    "preferences": {"theme": "dark", "language": "en"},
    "reminders": [],
}

# Bad — too much data, slows down state interpolation
initial_state = {
    "full_user_record": {... 50 fields ...},
    "entire_order_history": [... hundreds of orders ...],
}
```

### Use tool_context for State in Tools

Always use `tool_context.state` to read/write state from tools. Don't try to access session directly:

```python
def add_item(item_name: str, tool_context) -> dict:
    """Adds an item to the shopping list."""
    items = tool_context.state.get("shopping_list", [])
    items.append(item_name)
    tool_context.state["shopping_list"] = items
    return {"added": item_name, "total_items": len(items)}
```

### State Cleanup

For long-running sessions, periodically clean up state to prevent unbounded growth:

```python
def clear_old_history(tool_context) -> dict:
    """Clears chat history older than the last 10 entries."""
    history = tool_context.state.get("chat_history", [])
    if len(history) > 10:
        tool_context.state["chat_history"] = history[-10:]
    return {"entries_kept": min(len(history), 10)}
```

---

## Multi-Agent Design

### Clear Agent Boundaries

Each agent should have a single, well-defined responsibility:

```python
# Good — clear, focused responsibilities
weather_agent = Agent(
    description="Provides weather forecasts for specific locations and dates",
    ...
)
travel_agent = Agent(
    description="Finds transportation and accommodation options",
    ...
)

# Bad — overlapping responsibilities
general_agent = Agent(
    description="Handles weather, travel, and general questions",
    ...
)
```

### Descriptive Names and Descriptions

The root agent uses `description` to decide delegation. Make them specific:

```python
# Good — root agent knows exactly when to delegate
Agent(
    name="budget_calculator",
    description="Calculates trip budgets including flights, hotels, food, and activities for specific destinations and dates",
)

# Bad — too vague for delegation
Agent(
    name="helper",
    description="Helps with stuff",
)
```

### Explicit Delegation Instructions

Tell the root agent exactly when to delegate:

```python
root_agent = Agent(
    instructions="""
    You coordinate vacation planning. Delegate as follows:
    - Weather questions → weather_agent
    - Transport/hotels → travel_agent
    - Budget estimates → budget_calculator

    For general advice, respond directly without delegating.
    Synthesize results from multiple agents into cohesive responses.
    """
)
```

---

## Database Sessions (Persistent State)

### DatabaseSessionService

For production, use `DatabaseSessionService` to persist sessions across restarts:

```python
from google.adk.orchestration.session import DatabaseSessionService

session_service = DatabaseSessionService(
    database_path="agent_sessions.db"
)

# Create session (same API as InMemorySessionService)
session = session_service.create_session(
    app_name="MyApp",
    user_id="user_123",
    session_id=session_id,
    state=initial_state,
)

# Resume existing sessions
existing = session_service.list_sessions(
    app_name="MyApp",
    user_id="user_123",
)
if existing:
    session_id = existing[0].id
```

### Session Resumption Pattern

```python
async def get_or_create_session(session_service, app_name, user_id):
    """Resume existing session or create a new one."""
    existing = session_service.list_sessions(
        app_name=app_name,
        user_id=user_id,
    )
    if existing:
        return existing[0].id

    session_id = str(uuid.uuid4())
    session_service.create_session(
        app_name=app_name,
        user_id=user_id,
        session_id=session_id,
        state={"username": "User", "reminders": []},
    )
    return session_id
```

---

## Error Handling Patterns

### Retry with Validation

For agents that must produce valid structured output:

```python
async def run_with_retry(agent, session_service, user_id, message,
                         schema_class, max_retries=2):
    """Run agent with retry on validation failure."""
    session_id = str(uuid.uuid4())
    session_service.create_session(
        app_name="RetryApp", user_id=user_id, session_id=session_id
    )
    runner = Runner(root_agent=agent, session_service=session_service)

    for attempt in range(max_retries + 1):
        content = content_types.Content(
            role="user", parts=[Part.from_text(message)]
        )
        response = await runner.run_async(
            user_id=user_id, session_id=session_id, content=content
        )

        # Try to validate
        session = session_service.get_session(
            app_name="RetryApp", user_id=user_id, session_id=session_id
        )
        output = session.state.get(agent.output_key)
        if output:
            try:
                schema_class.model_validate(output)
                return output
            except Exception:
                if attempt < max_retries:
                    continue
                raise

    return None
```

### Graceful Fallbacks

When an agent or tool fails, provide useful fallback responses:

```python
def get_product_info(product_name: str) -> dict:
    """Look up product information."""
    try:
        product = catalog.find(product_name)
        if not product:
            return {
                "found": False,
                "message": f"No product found matching '{product_name}'",
                "suggestion": "Try searching with different keywords"
            }
        return {"found": True, "product": product}
    except Exception as e:
        return {
            "found": False,
            "error": "Unable to search catalog at this time",
            "message": "Please try again later"
        }
```
