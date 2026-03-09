# ADK Workflow Patterns

## Sequential Workflows

Pipeline pattern where agents execute in order, each reading the previous agent's output from session state via `output_key`.

### Architecture

```
User Input → Agent A (output_key="step_a") → Agent B (reads {step_a}) → Agent C (reads {step_b}) → Final Output
```

### Implementation

Define agents with `output_schema` and `output_key`. Each subsequent agent reads the previous output via state interpolation:

```python
from google.adk import Agent
from pydantic import BaseModel

class SummaryOutput(BaseModel):
    summary: str

class TranslationOutput(BaseModel):
    translated_text: str
    language: str

class FormattedOutput(BaseModel):
    formatted_text: str
    format_type: str
    word_count: int

# Stage 1: Summarize
summarizer_agent = Agent(
    name="summarizer_agent",
    model="gemini-2.0-flash",
    description="Creates concise summaries of text",
    instructions="""
    Summarize the provided text in 100-150 words.
    Return as JSON with a "summary" field.
    """,
    output_schema=SummaryOutput,
    output_key="summary_result"
)

# Stage 2: Translate (reads from stage 1)
translator_agent = Agent(
    name="translator_agent",
    model="gemini-2.0-flash",
    description="Translates text to different languages",
    instructions="""
    Translate the following text: {summary_result.summary}
    The target language is specified in the user message.
    Return as JSON with "translated_text" and "language" fields.
    """,
    output_schema=TranslationOutput,
    output_key="translation_result"
)

# Stage 3: Format (reads from stage 2)
formatter_agent = Agent(
    name="formatter_agent",
    model="gemini-2.0-flash",
    description="Applies formatting to text",
    instructions="""
    Format the following text: {translation_result.translated_text}
    Apply the formatting style from the user message.
    Return as JSON with "formatted_text", "format_type", and "word_count".
    """,
    output_schema=FormattedOutput,
    output_key="formatting_result"
)
```

### Running the Pipeline

```python
import uuid
from google.adk.orchestration import Runner
from google.adk.orchestration.session import InMemorySessionService
from google.generativeai.types import content_types
from google.generativeai.types.content_types import Part

class TextProcessingPipeline:
    def __init__(self):
        self.session_service = InMemorySessionService()
        self.agents = {
            "summarizer": summarizer_agent,
            "translator": translator_agent,
            "formatter": formatter_agent,
        }

    async def run(self, text: str, target_language: str, format_type: str):
        session_id = str(uuid.uuid4())
        user_id = "pipeline_user"

        self.session_service.create_session(
            app_name="Pipeline",
            user_id=user_id,
            session_id=session_id,
        )

        stages = [
            ("summarizer", text),
            ("translator", f"Translate to {target_language}"),
            ("formatter", f"Format as {format_type}"),
        ]

        for agent_name, message in stages:
            runner = Runner(
                root_agent=self.agents[agent_name],
                session_service=self.session_service,
            )
            content = content_types.Content(
                role="user",
                parts=[Part.from_text(message)]
            )
            await runner.run_async(
                user_id=user_id,
                session_id=session_id,
                content=content,
            )

        # Retrieve final result from state
        session = self.session_service.get_session(
            app_name="Pipeline",
            user_id=user_id,
            session_id=session_id,
        )
        return session.state.get("formatting_result")
```

### Key Points

- Each agent's `output_key` stores its result in session state
- Next agent reads it via `{output_key.field}` in instructions
- All agents share the same session, so state accumulates
- Create a new `Runner` per stage or use `agent_name` parameter to direct execution

---

## Parallel Workflows

Run multiple agents simultaneously on the same input, then synthesize results.

### Architecture

```
                  ┌→ Analyzer A (output_key="analysis_a") ─┐
User Input ───────┼→ Analyzer B (output_key="analysis_b") ─┼→ Synthesizer → Final
                  └→ Analyzer C (output_key="analysis_c") ─┘
```

### Implementation

```python
import asyncio
from pydantic import BaseModel
from typing import List

class ContentAnalysis(BaseModel):
    readability_score: float
    key_phrases: List[str]
    word_count: int

class SentimentAnalysis(BaseModel):
    overall_sentiment: str
    sentiment_score: float
    emotional_tones: List[str]

class TopicAnalysis(BaseModel):
    main_topics: List[str]
    keywords: List[str]
    topic_summary: str

class ComprehensiveAnalysis(BaseModel):
    executive_summary: str
    key_findings: List[str]
    recommendations: List[str]

# Parallel analyzers
content_analyzer = Agent(
    name="content_analyzer",
    model="gemini-2.0-flash",
    description="Analyzes text readability and structure",
    instructions="Analyze the text for readability, key phrases, and structure.",
    output_schema=ContentAnalysis,
    output_key="content_analysis"
)

sentiment_analyzer = Agent(
    name="sentiment_analyzer",
    model="gemini-2.0-flash",
    description="Analyzes sentiment and emotional tone",
    instructions="Analyze sentiment, emotional tones, and subjectivity.",
    output_schema=SentimentAnalysis,
    output_key="sentiment_analysis"
)

topic_identifier = Agent(
    name="topic_identifier",
    model="gemini-2.0-flash",
    description="Identifies topics and keywords",
    instructions="Identify main topics, keywords, and provide a summary.",
    output_schema=TopicAnalysis,
    output_key="topic_analysis"
)

# Synthesizer reads all parallel results
synthesizer = Agent(
    name="synthesizer",
    model="gemini-2.0-flash",
    description="Combines analysis results into comprehensive report",
    instructions="""
    Synthesize these analysis results into a comprehensive report:
    - Content: {content_analysis}
    - Sentiment: {sentiment_analysis}
    - Topics: {topic_analysis}
    Provide an executive summary, key findings, and recommendations.
    """,
    output_schema=ComprehensiveAnalysis,
    output_key="comprehensive_analysis"
)
```

### Running in Parallel

```python
class ParallelAnalysisSystem:
    def __init__(self):
        self.session_service = InMemorySessionService()

    async def _run_agent(self, agent, user_id, session_id, text):
        runner = Runner(
            root_agent=agent,
            session_service=self.session_service,
        )
        content = content_types.Content(
            role="user",
            parts=[Part.from_text(text)]
        )
        await runner.run_async(
            user_id=user_id,
            session_id=session_id,
            content=content,
        )

    async def analyze(self, text: str):
        session_id = str(uuid.uuid4())
        user_id = "parallel_user"
        self.session_service.create_session(
            app_name="ParallelAnalysis",
            user_id=user_id,
            session_id=session_id,
        )

        # Run analyzers in parallel
        await asyncio.gather(
            self._run_agent(content_analyzer, user_id, session_id, text),
            self._run_agent(sentiment_analyzer, user_id, session_id, text),
            self._run_agent(topic_identifier, user_id, session_id, text),
        )

        # Run synthesizer (reads all results from state)
        await self._run_agent(synthesizer, user_id, session_id,
                              "Synthesize the analysis results.")

        session = self.session_service.get_session(
            app_name="ParallelAnalysis",
            user_id=user_id,
            session_id=session_id,
        )
        return session.state.get("comprehensive_analysis")
```

### Key Points

- All parallel agents share the same session — their `output_key` results all land in the same state dict
- Use `asyncio.gather()` to run agents concurrently
- The synthesizer runs after all parallel agents complete, reading their outputs from state
- Each agent gets its own `Runner` instance

---

## Looping Workflows

Iterative Generate → Evaluate → Refine loop with quality-based convergence.

### Architecture

```
                    ┌──────────────────────────────────┐
                    │                                  │
User Input → Generator → Evaluator ──┬─ score >= threshold → Done
                              │      │
                              │      └─ score < threshold
                              │                │
                              └── Refiner ◄────┘
                                    │
                                    └──→ (back to Evaluator)
```

### Implementation

```python
from pydantic import BaseModel
from typing import List

class GeneratedContent(BaseModel):
    title: str
    content: str
    target_audience: str
    key_points: List[str]

class ContentEvaluation(BaseModel):
    overall_score: float
    clarity_score: float
    engagement_score: float
    relevance_score: float
    meets_requirements: bool
    strengths: List[str]
    areas_for_improvement: List[str]
    specific_feedback: str

class RefinedContent(BaseModel):
    title: str
    content: str
    target_audience: str
    key_points: List[str]
    improvements_made: List[str]

# Generator
content_generator = Agent(
    name="content_generator",
    model="gemini-2.0-flash",
    description="Generates initial content",
    instructions="""
    Generate high-quality content based on the user's topic.
    Return structured JSON with title, content, target_audience, key_points.
    """,
    output_schema=GeneratedContent,
    output_key="generated_content"
)

# Evaluator
content_evaluator = Agent(
    name="content_evaluator",
    model="gemini-2.0-flash",
    description="Evaluates content quality",
    instructions="""
    Evaluate this content: {generated_content}
    Score each dimension 1-10. Overall score must be >= 8 to pass.
    Be specific in feedback for improvement areas.
    """,
    output_schema=ContentEvaluation,
    output_key="content_evaluation"
)

# Refiner
content_refiner = Agent(
    name="content_refiner",
    model="gemini-2.0-flash",
    description="Refines content based on evaluation feedback",
    instructions="""
    Refine this content: {generated_content}
    Based on this evaluation: {content_evaluation}
    Address all areas_for_improvement and specific_feedback.
    List what improvements you made.
    """,
    output_schema=RefinedContent,
    output_key="generated_content"  # Overwrites original for next evaluation
)
```

### Running the Loop

```python
class IterativeRefinementSystem:
    def __init__(self, max_iterations=3, quality_threshold=8.0):
        self.max_iterations = max_iterations
        self.quality_threshold = quality_threshold
        self.session_service = InMemorySessionService()

    async def _run_agent(self, agent, user_id, session_id, message):
        runner = Runner(
            root_agent=agent,
            session_service=self.session_service,
        )
        content = content_types.Content(
            role="user",
            parts=[Part.from_text(message)]
        )
        await runner.run_async(
            user_id=user_id,
            session_id=session_id,
            content=content,
        )

    async def refine(self, topic: str):
        session_id = str(uuid.uuid4())
        user_id = "loop_user"
        self.session_service.create_session(
            app_name="Refinement",
            user_id=user_id,
            session_id=session_id,
        )

        # Generate initial content
        await self._run_agent(
            content_generator, user_id, session_id,
            f"Write about: {topic}"
        )

        for iteration in range(self.max_iterations):
            # Evaluate
            await self._run_agent(
                content_evaluator, user_id, session_id,
                "Evaluate the current content."
            )

            # Check quality
            session = self.session_service.get_session(
                app_name="Refinement",
                user_id=user_id,
                session_id=session_id,
            )
            evaluation = session.state.get("content_evaluation", {})
            score = evaluation.get("overall_score", 0)

            if score >= self.quality_threshold:
                print(f"Quality threshold met at iteration {iteration + 1}")
                break

            # Refine (output_key overwrites generated_content)
            await self._run_agent(
                content_refiner, user_id, session_id,
                "Refine based on the evaluation feedback."
            )

        return session.state.get("generated_content")
```

### Key Points

- The refiner's `output_key="generated_content"` overwrites the generator's output, so the evaluator always sees the latest version
- Set a `max_iterations` cap to prevent infinite loops
- Use `quality_threshold` for convergence detection
- Each iteration creates a new evaluation, providing fresh feedback for refinement
- Track iteration count in state if needed for debugging
