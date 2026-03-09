# ADK Deployment Guide

## FastAPI Server

### Project Structure

```
my_project/
├── app/
│   ├── __init__.py
│   ├── agent.py          # Agent definition with tools
│   ├── api.py            # FastAPI router with endpoints
│   └── main.py           # FastAPI app entry point
├── .env
├── Dockerfile
├── docker-compose.yml
└── requirements.txt
```

### Agent Definition (app/agent.py)

```python
from google.adk import Agent
from google.adk.tool import FunctionTool

def get_product_info(product_name: str) -> dict:
    """Look up product information by name."""
    # Your product catalog logic
    return {"product": product_name, "price": 29.99, "in_stock": True}

def create_support_ticket(subject: str, description: str, priority: str) -> dict:
    """Create a new support ticket."""
    import uuid
    ticket_id = str(uuid.uuid4())[:8]
    return {"ticket_id": ticket_id, "subject": subject, "status": "open"}

customer_support_agent = Agent(
    name="customer_support_agent",
    model="gemini-2.0-flash",
    description="Customer support assistant",
    instructions="""
    You are a customer support agent. Help users with:
    - Product information (use get_product_info)
    - Creating support tickets (use create_support_ticket)
    Be professional and helpful.
    """,
    tools=[
        FunctionTool(get_product_info),
        FunctionTool(create_support_ticket),
    ]
)
```

### API Router (app/api.py)

```python
import uuid
from fastapi import APIRouter, HTTPException
from pydantic import BaseModel
from typing import Optional

from google.adk.orchestration import Runner
from google.adk.orchestration.session import InMemorySessionService
from google.generativeai.types import content_types
from google.generativeai.types.content_types import Part

from .agent import customer_support_agent

router = APIRouter(prefix="/api")

session_service = InMemorySessionService()
runner = Runner(
    root_agent=customer_support_agent,
    session_service=session_service,
)

# Track active sessions
active_sessions: dict[str, dict] = {}


class ChatRequest(BaseModel):
    message: str
    session_id: Optional[str] = None

class ChatResponse(BaseModel):
    response: str
    session_id: str


@router.post("/chat", response_model=ChatResponse)
async def chat(request: ChatRequest):
    user_id = "api_user"

    # Reuse or create session
    if request.session_id and request.session_id in active_sessions:
        session_id = request.session_id
    else:
        session_id = str(uuid.uuid4())
        session_service.create_session(
            app_name="CustomerSupport",
            user_id=user_id,
            session_id=session_id,
        )
        active_sessions[session_id] = {"user_id": user_id}

    content = content_types.Content(
        role="user",
        parts=[Part.from_text(request.message)]
    )

    response = await runner.run_async(
        user_id=user_id,
        session_id=session_id,
        content=content,
    )

    agent_response = None
    for event in response.events:
        if event.type == "content" and event.content.role == "agent":
            agent_response = event.content.parts[0].text

    if not agent_response:
        raise HTTPException(status_code=500, detail="No response from agent")

    return ChatResponse(response=agent_response, session_id=session_id)


@router.get("/sessions")
async def list_sessions():
    return {"sessions": list(active_sessions.keys())}


@router.delete("/sessions/{session_id}")
async def delete_session(session_id: str):
    if session_id in active_sessions:
        del active_sessions[session_id]
        return {"message": f"Session {session_id} deleted"}
    raise HTTPException(status_code=404, detail="Session not found")
```

### App Entry Point (app/main.py)

```python
import os
import uvicorn
from dotenv import load_dotenv
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from .api import router

load_dotenv()

app = FastAPI(title="ADK Customer Support API")

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

app.include_router(router)


@app.get("/")
async def root():
    return {"service": "ADK Customer Support", "status": "running"}


@app.get("/health")
async def health():
    return {"status": "healthy"}


if __name__ == "__main__":
    uvicorn.run("app.main:app", host="0.0.0.0", port=8000, reload=True)
```

### Requirements (requirements.txt)

```
google-adk>=1.0.0
google-generativeai>=0.3.0
python-dotenv>=1.0.0
fastapi>=0.95.0
uvicorn>=0.22.0
pydantic>=2.0.0
```

### Run Locally

```bash
python -m app.main
# or
uvicorn app.main:app --reload --port 8000
```

---

## Docker

### Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app/ app/
COPY .env .

ENV PYTHONUNBUFFERED=1

EXPOSE 8000

CMD ["python", "-m", "app.main"]
```

### docker-compose.yml

```yaml
version: '3'
services:
  agent-api:
    build:
      context: .
      dockerfile: Dockerfile
    ports:
      - "8000:8000"
    environment:
      - GOOGLE_API_KEY=${GOOGLE_API_KEY}
    volumes:
      - ./app:/app/app    # Hot reload in dev
    restart: unless-stopped
```

### Build and Run

```bash
docker compose up --build
```

---

## Cloud Run

### Deploy from Container

```bash
# Build and push
gcloud builds submit --tag gcr.io/PROJECT_ID/adk-agent

# Deploy
gcloud run deploy adk-agent \
  --image gcr.io/PROJECT_ID/adk-agent \
  --platform managed \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars GOOGLE_API_KEY=your_key \
  --memory 512Mi \
  --cpu 1 \
  --min-instances 0 \
  --max-instances 10 \
  --timeout 300
```

### Cloud Run Considerations

- Set `--timeout 300` for longer agent conversations
- Use `--min-instances 1` to avoid cold starts in production
- Store API keys in Secret Manager, not env vars:
  ```bash
  gcloud run deploy adk-agent \
    --set-secrets GOOGLE_API_KEY=google-api-key:latest
  ```

---

## GKE (Google Kubernetes Engine)

### Kubernetes Deployment

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: adk-agent
spec:
  replicas: 3
  selector:
    matchLabels:
      app: adk-agent
  template:
    metadata:
      labels:
        app: adk-agent
    spec:
      containers:
        - name: adk-agent
          image: gcr.io/PROJECT_ID/adk-agent:latest
          ports:
            - containerPort: 8000
          env:
            - name: GOOGLE_API_KEY
              valueFrom:
                secretKeyRef:
                  name: adk-secrets
                  key: google-api-key
          resources:
            requests:
              memory: "256Mi"
              cpu: "250m"
            limits:
              memory: "512Mi"
              cpu: "500m"
          readinessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 10
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /health
              port: 8000
            initialDelaySeconds: 15
            periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: adk-agent-service
spec:
  type: LoadBalancer
  selector:
    app: adk-agent
  ports:
    - port: 80
      targetPort: 8000
```

### Deploy to GKE

```bash
# Create secret
kubectl create secret generic adk-secrets \
  --from-literal=google-api-key=YOUR_KEY

# Apply deployment
kubectl apply -f deployment.yaml

# Check status
kubectl get pods -l app=adk-agent
kubectl get service adk-agent-service
```

---

## CI/CD with GitHub Actions

```yaml
# .github/workflows/deploy.yml
name: Deploy ADK Agent

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: pip install -r requirements.txt

      - name: Run tests
        run: python -m pytest tests/ -v

      - name: Auth to Google Cloud
        uses: google-github-actions/auth@v2
        with:
          credentials_json: ${{ secrets.GCP_SA_KEY }}

      - name: Build and push container
        run: |
          gcloud builds submit --tag gcr.io/${{ secrets.GCP_PROJECT }}/adk-agent

      - name: Deploy to Cloud Run
        run: |
          gcloud run deploy adk-agent \
            --image gcr.io/${{ secrets.GCP_PROJECT }}/adk-agent \
            --platform managed \
            --region us-central1 \
            --set-secrets GOOGLE_API_KEY=google-api-key:latest
```

---

## Production Checklist

### Security
- Store API keys in secret managers (never in code or .env in production)
- Enable CORS only for your frontend domains (not `"*"`)
- Add authentication to API endpoints (API keys, OAuth, JWT)
- Rate limit API endpoints to prevent abuse
- Validate and sanitize all user inputs before passing to agents

### Performance
- Use `InMemorySessionService` only for dev; use `DatabaseSessionService` for production
- Set appropriate Cloud Run / GKE resource limits
- Implement request timeouts for agent calls
- Consider caching for repeated tool calls (e.g., product lookups)

### Reliability
- Add health check endpoints (`/health`)
- Set up readiness and liveness probes in Kubernetes
- Implement graceful shutdown handling
- Use structured logging (JSON format) for observability
- Set `restart: unless-stopped` in Docker Compose

### Monitoring
- Log all agent interactions using callbacks (see Callbacks section in SKILL.md)
- Track token usage and costs per request
- Monitor response latency and error rates
- Set up alerts for high error rates or slow responses
