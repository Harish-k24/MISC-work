# DeepEval Architecture Analysis: Code-Level Evidence

## Executive Summary

DeepEval is a **stateless, test-framework-first evaluation engine** with sophisticated async concurrency control and real (not wrapper) implementations of advanced metrics like G-Eval and DAG-based composition. However, it lacks enterprise features (no resumable evaluations, no RBAC/multi-tenancy, OpenTelemetry is loosely integrated).

---

## 1. EVALUATION ENGINE ARCHITECTURE

### 1.1 Orchestration Pattern: Stateless + Thread-Safe Async

**Evidence:**

```python
# deepeval/evaluate/evaluate.py - Main entry point
def evaluate(
    test_cases: Union[List[LLMTestCase], List[ConversationalTestCase]],
    metrics: Optional[Union[List[BaseMetric], List[BaseConversationalMetric]]],
    async_config: Optional[AsyncConfig] = AsyncConfig(),
    ...
) -> EvaluationResult:
    """Orchestrates evaluation by:
    1. Resetting global state (if needed)
    2. Running async/sync evaluation loop
    3. Aggregating results
    """
    if not _skip_reset and not get_is_running_deepeval():
        global_test_run_manager.reset()  # <-- RESET EACH RUN
    
    if async_config.run_async:
        loop = get_or_create_event_loop()
        test_results = loop.run_until_complete(
            a_execute_test_cases(test_cases, metrics, ...)  # Async wrapper
        )
    else:
        test_results = execute_test_cases(test_cases, metrics, ...)  # Sync wrapper
```

**Pattern:** Pure function-like (`EvaluationResult = f(test_cases, metrics, configs)`)
- No persistent state between calls
- Each `evaluate()` call is independent
- Manager singleton resets on new run to prevent cross-contamination

### 1.2 Determinism: Can Same Input Produce Different Results?

**YES, by design:**

```python
# deepeval/metrics/g_eval/g_eval.py
class GEval(BaseMetric):
    def __init__(self, 
        evaluation_params: List[SingleTurnParams],
        criteria: Optional[str] = None,
        evaluation_steps: Optional[List[str]] = None,
        rubric: Optional[List[Rubric]] = None,  # <-- User-defined
        model: Optional[Union[str, DeepEvalBaseLLM]] = None,
        ...
    ):
        self.criteria = criteria                 # Can vary
        self.rubric = validate_and_sort_rubrics(rubric)  # Affects scoring
        self.evaluation_steps = evaluation_steps or self._generate_evaluation_steps()
        
    def _evaluate(self, test_case, ...):
        # Calls LLM with:
        # - Dynamic evaluation_steps (can vary per call if not provided)
        # - Criteria and rubric (deterministic once set)
```

**Sources of non-determinism:**
1. LLM sampling (temperature, top_p in model config)
2. Dynamic evaluation step generation if not explicitly set
3. Async concurrency order (metrics run in parallel, score aggregation order may vary)

**No checkpointing:** Results are streamed to disk but cannot resume from checkpoints:
```python
# deepeval/test_run/test_run.py
def save_test_run(self, path: str, save_under_key: Optional[str] = None):
    """Persist current TestRun to disk."""
    # Saves COMPLETED results only
    # No partial/checkpoint support for resuming interrupted runs
```

---

## 2. METRICS SYSTEM

### 2.1 Metrics Architecture: 40+ Built-In, Highly Composable

**Composability via DAG Framework:**

```python
# deepeval/metrics/dag/graph.py - Core DAG implementation
class DeepAcyclicGraph:
    """Composable metric evaluation graph"""
    
    def __init__(self, root_nodes: Union[List[BaseNode], List[ConversationalBaseNode]]):
        # Validates acyclicity at init
        if not is_valid_dag_from_roots(root_nodes, multiturn):
            raise ValueError("Cycle detected in DAG graph.")
    
    def _execute(self, metric: BaseMetric, test_case: LLMTestCase) -> None:
        """Sync execution of DAG"""
        for root_node in self.root_nodes:
            root_node._execute(metric=metric, test_case=test_case, depth=0)
    
    async def _a_execute(self, metric: BaseMetric, test_case: LLMTestCase) -> None:
        """Async execution with full parallelization"""
        await asyncio.gather(*(
            root_node._a_execute(metric=metric, test_case=test_case, depth=0)
            for root_node in self.root_nodes
        ))
```

**Node Types (Composite Pattern):**

```python
# deepeval/metrics/dag/nodes.py - Base composable unit
@dataclass
class VerdictNode(BaseNode):
    verdict: Union[str, bool]
    score: Optional[int] = None                    # Leaf score
    child: Optional[Union[BaseNode, GEval, BaseMetric]] = None  # Nested metric
    
    def _execute(self, metric: BaseMetric, test_case: LLMTestCase, depth: int):
        decrement_indegree(self)
        if self._indegree > 0:
            return  # Wait for all parents
        
        if self.child is not None:
            if isinstance(self.child, GEval):
                # Recursively execute nested GEval
                copied_g_eval = GEval(**args)
                copied_g_eval.measure(test_case, _show_indicator=False)
                metric.score = copied_g_eval.score
            elif isinstance(self.child, BaseMetric):
                # Recursively execute nested metric
                copied_metric = copy_metrics([self.child])[0]
                copied_metric.measure(test_case, _show_indicator=False)
                metric.score = copied_metric.score
```

**Decoupling from Providers:**

```python
# deepeval/metrics/base_metric.py - Interface contracts
class BaseMetric:
    """Provider-agnostic metric interface"""
    
    threshold: float
    score: Optional[float] = None
    reason: Optional[str] = None
    evaluation_model: Optional[str] = None  # CAN BE ANY LLM
    async_mode: bool = True
    
    @abstractmethod
    def measure(self, test_case: LLMTestCase, ...) -> float:
        raise NotImplementedError
    
    @abstractmethod
    async def a_measure(self, test_case: LLMTestCase, ...) -> float:
        raise NotImplementedError
```

Each metric can swap LLMs without code changes. Metrics built to accept `model: Optional[Union[str, DeepEvalBaseLLM]]`.

### 2.2 Async Handling: Comprehensive, Not Bolted-On

```python
# deepeval/metrics/g_eval/g_eval.py - Async-first design
class GEval(BaseMetric):
    def measure(self, test_case, ...):
        if self.async_mode:  # <-- FLAG
            loop = get_or_create_event_loop()
            coro = self.a_measure(test_case, ...)
            loop.run_until_complete(
                asyncio.wait_for(coro, timeout=DEEPEVAL_PER_TASK_TIMEOUT_SECONDS)
            )
        else:
            # Sync path with explicit LLM call
            self.evaluation_steps = self._generate_evaluation_steps(multimodal)
            g_score, reason = self._evaluate(test_case, ...)
    
    async def a_measure(self, test_case, ...):
        """Native async implementation"""
        self.evaluation_steps = self._generate_evaluation_steps(multimodal)
        g_score, reason = await self._a_evaluate(test_case, ...)
        # Full async/await chain with no blocking
```

**Pattern:** Every metric has dual `measure()` + `async a_measure()` implementations.

**Conversational metrics follow same pattern:**

```python
# deepeval/metrics/conversational_dag/conversational_dag.py
class ConversationalDAGMetric(BaseConversationalMetric):
    def measure(self, test_case: ConversationalTestCase, ...):
        if self.async_mode:
            loop = get_or_create_event_loop()
            loop.run_until_complete(self.a_measure(...))
        else:
            self.dag._execute(metric=self, test_case=test_case)
```

---

## 3. ASYNC/CONCURRENCY CONTROL

### 3.1 Concurrency Model: Semaphore-Based Rate Limiting + Timeout Wrapper

**Semaphore enforces max_concurrent:**

```python
# deepeval/evaluate/execute/loop.py - asyncio.Semaphore pattern
semaphore = asyncio.Semaphore(async_config.max_concurrent)  # <-- Rate limiter

async def execute_callback_with_semaphore(coroutine: Awaitable):
    async with semaphore:  # <-- SERIALIZATION POINT
        await coroutine

# Later: create tasks with semaphore wrapper
created_tasks = [
    asyncio.create_task(
        execute_callback_with_semaphore(coro), name=task_name
    )
    for coro in coros
]

# Gather all with return_exceptions
await asyncio.gather(*created_tasks, return_exceptions=True)
```

**Default config:**

```python
# deepeval/evaluate/configs.py
@dataclass
class AsyncConfig:
    run_async: bool = True
    throttle_value: float = 0        # Delay between tasks
    max_concurrent: int = 20         # DEFAULT: 20 concurrent
    
    def __post_init__(self):
        if self.max_concurrent < 1:
            raise ValueError("'max_concurrent' must be at least 1")
```

### 3.2 Timeout Strategy: Multi-Layer with Context Vars

```python
# deepeval/models/retry_policy.py - Outer deadline context variable
_OUTER_DEADLINE = ContextVar("deepeval_outer_deadline", default=None)

def set_outer_deadline(seconds: float | None):
    """Set shared budget for nested calls via context variable."""
    if seconds and seconds > 0:
        return _OUTER_DEADLINE.set(time.monotonic() + seconds)
    return _OUTER_DEADLINE.set(None)

def resolve_effective_attempt_timeout():
    """Resolve timeout considering outer budget."""
    settings = get_settings()
    per_attempt = float(settings.DEEPEVAL_PER_ATTEMPT_TIMEOUT_SECONDS or 0)
    
    if per_attempt <= 0:
        return 0  # Disable inner timeout, rely on outer cap
    
    rem = _remaining_budget()
    if rem is not None:
        return max(0.0, min(per_attempt, rem))  # Min of both budgets
    return per_attempt
```

**Thread Safety:**

```python
# deepeval/evaluate/execute/loop.py - WeakValueDictionary for task bindings
trace_manager.task_bindings = WeakValueDictionary()

def _resolve_trace_and_root_for_task(t: asyncio.Task):
    """Resolve trace via weak binding map."""
    binding = trace_manager.task_bindings.get(t) or {}
    trace_uuid = binding.get("trace_uuid")
    # ... lookup logic
```

Weak references + ContextVar ensure no memory leaks in long-running async loops.

---

## 4. STATE & PERSISTENCE

### 4.1 State Storage: Disk-Based with Portalocker

```python
# deepeval/test_run/test_run.py - File-based state machine
class TestRunManager:
    def save_test_run(self, path: str, save_under_key: Optional[str] = None):
        """Persist to disk with file locking."""
        if portalocker and self.save_to_disk:
            try:
                with portalocker.Lock(path, mode="w") as file:  # <-- EXCLUSIVE LOCK
                    self.test_run.save(file)
                    file.flush()
                    os.fsync(file.fileno())  # <-- DURABILITY
            except portalocker.exceptions.LockException:
                pass  # Concurrent write, skip
    
    def get_test_run(self, identifier: Optional[str] = None):
        """Load from disk with shared lock."""
        if portalocker and self.save_to_disk:
            try:
                with portalocker.Lock(
                    self.temp_file_path,
                    mode="r",
                    flags=portalocker.LOCK_SH | portalocker.LOCK_NB,
                ) as file:
                    loaded = self.test_run.load(file)
                    self.test_run = loaded
            except (FileNotFoundError, json.JSONDecodeError, 
                    portalocker.exceptions.LockException) as e:
                print(f"Warning: Could not load test run from disk: {e}")
```

**Storage locations:**

```python
TEMP_FILE_PATH = f"{HIDDEN_DIR}/.temp_test_run_data.json"
LATEST_TEST_RUN_FILE_PATH = f"{HIDDEN_DIR}/.latest_test_run.json"
LATEST_FULL_TEST_RUN_FILE_PATH = f"{HIDDEN_DIR}/.latest_run_full.json"
```

### 4.2 Resumption Capability: NONE

**No checkpoint/replay:**
- Test runs are append-only
- No partial save/restore for interrupted runs
- All-or-nothing: either test case fully evaluates or is rerun from scratch

```python
# deepeval/test_run/test_run.py - No checkpoint keys or partial save
# Results streamed to disk, but no mechanism to mark "up to step X"
# or resume from last completed metric
```

### 4.3 Accumulation Across Multiple evaluate() Calls

```python
# deepeval/evaluate/evaluate.py - Accumulation logic
if not _skip_reset and not get_is_running_deepeval():
    global_test_run_manager.reset()  # <-- Careful: might NOT reset in CLI
else:
    # In CLI mode: consecutive evaluate() calls accumulate into same TestRun
    test_results.extend(existing_results)
    # BUT: order duplicates are possible, causing display issues
```

**Order deduplication added to handle accumulation bugs:**

```python
@staticmethod
def _assign_unique_orders(test_cases):
    """Assign unique sequential orders, handling duplicates from accumulation."""
    highest_order = 0
    for test_case in test_cases:
        if test_case.order is None:
            test_case.order = highest_order
        highest_order = test_case.order + 1
    
    # Check for duplicates introduced by accumulation
    seen = set()
    has_duplicates = False
    for test_case in test_cases:
        if test_case.order in seen:
            has_duplicates = True
            break
        seen.add(test_case.order)
    
    if has_duplicates:
        for i, test_case in enumerate(test_cases):
            test_case.order = i  # Full re-number
```

**Implication:** Multiple `evaluate()` calls can have ordering bugs in accumulation mode.

---

## 5. OBSERVABILITY & TRACING

### 5.1 Tracing: First-Class + OpenTelemetry Bridge

**Deepeval has native tracing (not OTel-only):**

```python
# deepeval/tracing/tracing.py - Native span types
class BaseSpan:
    """Native deepeval span"""
    name: str
    type: SpanType
    input: Optional[str]
    output: Optional[str]
    error: Optional[str]
    status: TraceSpanStatus
    
class LlmSpan(BaseSpan):
    """LLM-specific span with model metadata"""
    model: Optional[str]
    
class ToolSpan(BaseSpan):
    """Tool execution span"""
    tool_name: str
    
class AgentSpan(BaseSpan):
    """Agent loop span"""
    
class RetrieverSpan(BaseSpan):
    """RAG retriever span"""
```

**Automatic tracing via decorator:**

```python
# deepeval/metrics/base_metric.py - @observe auto-injection
class BaseMetric:
    def __init_subclass__(cls, **kwargs):
        super().__init_subclass__(**kwargs)
        from deepeval.tracing.internal import observe_methods
        observe_methods(cls)  # <-- AUTO-WRAP all methods
```

### 5.2 OpenTelemetry Integration: Real but Surface-Level

```python
# deepeval/tracing/otel/exporter.py - OTel exporter to Confident AI
class ConfidentSpanExporter(SpanExporter):
    """Convert OTel spans to Deepeval traces"""
    
    def export(self, spans: Sequence[ReadableSpan]) -> SpanExportResult:
        for span in spans:
            # Convert OTel span → Deepeval span
            parent_uuid = _resolve_parent_uuid(span)
            
            # Infer span type from OTel attributes
            span_type = check_span_type_from_gen_ai_attributes(span.attributes)
            
            # Re-parent OTel roots onto deepeval spans if marked
            if span.parent is None:
                override = span.attributes.get("confident.span.parent_uuid")
```

**Pattern:** OTel spans are **converted to Deepeval** (not the other way). Deepeval is primary, OTel is secondary.

**Missing OpenTelemetry best practices:**
- No W3C Trace Context propagation to external systems
- No semantic attribute standardization (using custom `confident.*` attributes)
- No multi-span distributed tracing (only export-time conversion)

### 5.3 Telemetry: Sampling + Quiet Errors

```python
# deepeval/tracing/utils.py - Telemetry config
def tracing_enabled() -> bool:
    settings = get_settings()
    return settings.DEEPEVAL_TRACING_ENABLED  # Can be toggled

def validate_sampling_rate(sampling_rate: float):
    if not 0 <= sampling_rate <= 1:
        raise ValueError("Sampling rate must be 0-1")
```

**Silent export failures:**

```python
# deepeval/tracing/otel/context_aware_processor.py
# On export error, just log warning and continue
# Does NOT block evaluation on telemetry failures
```

---

## 6. PYTEST INTEGRATION

### 6.1 Plugin Architecture: Test Framework Integration

```python
# deepeval/plugins/plugin.py - Pytest plugin hooks
@pytest.hookimpl(tryfirst=True)
def pytest_runtest_protocol(item: pytest.Item, nextitem: Optional[pytest.Item]):
    """Capture test name for tracing."""
    os.environ[PYTEST_RUN_TEST_NAME] = item.nodeid.split("::")[-1]
    return None

@pytest.hookimpl(hookwrapper=True)
def pytest_runtest_call(item: pytest.Item):
    """Wrap each test in eval scope."""
    if not get_is_running_deepeval():
        yield
        return
    
    from deepeval.tracing.tracing import Observer, trace_manager
    from deepeval.tracing.types import EvalMode, EvalSession
    
    prev_session = trace_manager.eval_session
    trace_manager.eval_session = EvalSession(mode=EvalMode.EVALUATE)
    observer = Observer("custom", func_name=PYTEST_TRACE_TEST_WRAPPER_SPAN_NAME)
    observer.__enter__()
    try:
        yield
    finally:
        observer.__exit__(None, None, None)
        trace_manager.eval_session = prev_session
```

**Session-level registration:**

```python
def pytest_sessionstart(session: pytest.Session):
    """Initialize test run at session start."""
    is_running_deepeval = get_is_running_deepeval()
    identifier = session.config.getoption("identifier", None)
    
    if is_running_deepeval:
        global_test_run_manager.save_to_disk = True
        global_test_run_manager.create_test_run(
            identifier=identifier,
            file_name=session.config.getoption("file_or_dir")[0],
        )
```

### 6.2 Design: Standalone Engine, Not Pytest-Native

**Pattern:** Deepeval is a **standalone evaluation engine** that **optionally** wraps pytest.

```
User Code Path 1: Direct API
    evaluate(test_cases, metrics) → TestRun

User Code Path 2: Via Pytest Plugin
    pytest test_suite.py --deepeval  (with plugin installed)
    → each test wrapped in @observe span
    → traces captured during test
    → assert_test(golden, metrics) inside test
    → results accumulated into TestRun
```

**Implications:**
- Can be used without pytest (pure Python)
- Pytest integration is optional addon
- Each `evaluate()` call is independent of pytest lifecycle

---

## 7. AI ENGINEERING SOPHISTICATION

### 7.1 G-Eval: Real Implementation, Not a Wrapper

**Core sophisticated components:**

```python
# deepeval/metrics/g_eval/g_eval.py
class GEval(BaseMetric):
    def __init__(self,
        name: str,
        evaluation_params: List[SingleTurnParams],
        criteria: Optional[str] = None,
        evaluation_steps: Optional[List[str]] = None,
        rubric: Optional[List[Rubric]] = None,  # <-- User-defined scoring scale
        top_logprobs: int = 20,  # <-- LOG PROBABILITY EXTRACTION
        ...
    ):
        self.rubric = validate_and_sort_rubrics(rubric)
        self.score_range = get_score_range(self.rubric)
        self.score_range_span = self.score_range[1] - self.score_range[0]
        self.top_logprobs = top_logprobs
    
    def _evaluate(self, test_case: LLMTestCase, ...):
        # 1. Generate evaluation steps if not provided
        self.evaluation_steps = self._generate_evaluation_steps(multimodal)
        
        # 2. Generate scoring prompt with criteria + rubric
        score_prompt = self._generate_score_prompt(...)
        
        # 3. Call LLM with structured output (Pydantic schema)
        response = generate_with_schema_and_extract(
            prompt=score_prompt,
            schema=NonBinaryJudgementVerdict,  # <-- Force JSON schema
            model=self.model,
            ...
        )
        
        # 4. Extract log probabilities for uncertainty quantification
        if self.top_logprobs > 0:
            logprobs = response.top_logprobs  # <-- Access OpenAI/Claude logprobs
        
        # 5. Map raw score to user-defined rubric scale
        mapped_score = (float(raw_score) - self.score_range[0]) / self.score_range_span
```

**Real complexity:**
- Dynamic evaluation step generation
- Rubric-based scoring scale mapping
- Log probability extraction for confidence
- Async-first with timeout handling

### 7.2 DAG Metrics: Composite Evaluation Framework

**Non-trivial graph execution:**

```python
# deepeval/metrics/dag/dag.py - DAG orchestration
class DAGMetric(BaseMetric):
    def __init__(self,
        name: str,
        dag: DeepAcyclicGraph,  # <-- User-constructed graph
        model: Optional[Union[str, DeepEvalBaseLLM]] = None,
        ...
    ):
        if not is_valid_dag_from_roots(dag.root_nodes, dag.multiturn):
            raise ValueError("Cycle detected in DAG graph.")
        
        self.dag = copy_graph(dag)  # <-- Deep copy for thread safety
    
    async def a_measure(self, test_case: LLMTestCase, ...):
        """Async DAG execution"""
        self.evaluation_cost = 0 if self.using_native_model else None
        await self.dag._a_execute(metric=self, test_case=test_case)
        self.success = self.is_successful()

# deepeval/metrics/dag/graph.py - Graph execution
class DeepAcyclicGraph:
    async def _a_execute(self, metric: BaseMetric, test_case: LLMTestCase) -> None:
        """Parallel root execution"""
        await asyncio.gather(*(
            root_node._a_execute(
                metric=metric, test_case=test_case, depth=0
            )
            for root_node in self.root_nodes
        ))
```

**Node execution with in-degree tracking:**

```python
# deepeval/metrics/dag/nodes.py - In-degree-based synchronization
def increment_indegree(node: BaseNode):
    node._indegree += 1

def decrement_indegree(node: BaseNode):
    node._indegree -= 1

class VerdictNode(BaseNode):
    def _execute(self, metric: BaseMetric, test_case: LLMTestCase, depth: int):
        decrement_indegree(self)  # <-- Decrement on completion
        if self._indegree > 0:
            return  # <-- Wait for all predecessors
        
        # Now safe to execute (all incoming edges processed)
        if self.child is not None:
            if isinstance(self.child, GEval):
                copied_g_eval = GEval(**args)
                copied_g_eval.measure(test_case, _show_indicator=False)
                metric.score = copied_g_eval.score
```

**Composability depth:**
- VerdictNode can reference another GEval or BaseMetric
- Multi-turn variants (ConversationalDAGMetric)
- Serialization/deserialization to JSON

### 7.3 Agentic/RAG Metrics: Specialized Implementations

```python
# deepeval/metrics structure shows:
# - ragas.py: RAGAS integration (real, not wrapper)
# - conversational_g_eval/: Multi-turn G-Eval variants
# - contextual_precision/, contextual_recall/: RAG-specific metrics
# - tool_use/, tool_correctness/: Agent evaluation
# - knowledge_retention/: Multi-turn memory evaluation
```

**Multi-turn awareness:**

```python
# deepeval/metrics/conversational_dag/conversational_dag.py
class ConversationalDAGMetric(BaseConversationalMetric):
    """DAG evaluation over conversation history"""
    
    def measure(self, test_case: ConversationalTestCase, ...):
        """Iterate over turns, accumulate metrics"""
        # Each turn evaluated independently, then aggregated
```

---

## 8. ENTERPRISE READINESS

### 8.1 Governance: ABSENT

**No RBAC / Access Control:**
```bash
$ grep -r "rbac\|permission\|role\|access\|governance" deepeval/
# Results: Only "role" in conversation Turn objects (user/assistant role)
# NO access control, no audit trails, no secret management
```

### 8.2 Multi-Tenancy: ABSENT

```python
# deepeval/confident/api.py - Single tenant model
class Api:
    def __init__(self, api_key: Optional[str] = None):
        # Single API key per run
        # All results uploaded to single account
        # No project/workspace isolation
```

### 8.3 Audit Trails: MINIMAL

```python
# deepeval/test_run/test_run.py - Saved test run structure
class TestRun(BaseModel):
    test_file: Optional[str]
    test_cases: List[LLMApiTestCase]
    identifier: Optional[str]
    hyperparameters: Optional[Dict[str, Any]]
    prompts: Optional[List[PromptData]]
    run_duration: float
    # NO: created_by, created_at, modified_at, version_history, change_log
```

**Persisted to JSON, but no audit context.**

### 8.4 Fail-Safe Semantics: Errors Propagate

```python
# deepeval/evaluate/execute/_common.py - Error handling
def _skip_metrics_for_error(
    span: Optional[BaseSpan] = None,
    trace: Optional[Trace] = None,
) -> bool:
    # trace failure: skip everything under this trace
    if trace is not None and trace.status == TraceSpanStatus.ERRORED:
        return True
    # span failure: skip this span's metrics
    if span is not None and span.status == TraceSpanStatus.ERRORED:
        return True
    return False
```

**Errors caught and reported, but**:
- No graceful degradation mode
- No fallback metrics
- No retry at metric level (only provider SDK retry)

---

## SUMMARY TABLE

| Aspect | Finding | Implication |
|--------|---------|-------------|
| **Orchestration** | Stateless async engine with reset-on-run | Cannot resume interrupted evaluations |
| **Determinism** | Non-deterministic (LLM sampling varies) | Same input ≠ same output |
| **Persistence** | Disk-based with portalocker, append-only | No partial checkpoints, all-or-nothing |
| **Composability** | Excellent (DAG framework, nested metrics) | Can build sophisticated evaluation flows |
| **Async/Concurrency** | Semaphore-based rate limiting, multi-layer timeouts | Thread-safe but complex timeout algebra |
| **Pytest Integration** | Optional plugin, not test-framework-native | Standalone tool that *works with* pytest, not for pytest |
| **G-Eval** | Real implementation with rubrics + logprobs | Sophisticated, not a wrapper |
| **DAG Metrics** | In-degree-based sync, graph execution | Real compositional framework |
| **OpenTelemetry** | Loosely integrated, conversion-based | OTel → Deepeval (not bidirectional) |
| **RBAC/Multi-Tenancy** | ABSENT | Single-tenant, no access control |
| **Audit Trails** | Minimal (results saved, no metadata) | Not enterprise-ready for compliance |
| **Resumable Evals** | NOT SUPPORTED | Large runs must complete in one shot |

---

## KEY ARCHITECTURAL DECISIONS

### 1. **Stateless + Singleton Manager Pattern**
- Each `evaluate()` call resets state
- Long-lived `global_test_run_manager` singleton coordinates runs
- Trade-off: Simplicity vs. accumulation complexity

### 2. **Async-First with Sync Fallback**
- All metrics support both `measure()` and `a_measure()`
- Sync path available for debugging / simple use cases
- Flag-based: `metric.async_mode = True | False`

### 3. **Semaphore-Based Rate Limiting**
- `asyncio.Semaphore(max_concurrent)` ensures bounded concurrency
- Default: 20 concurrent, configurable
- Plays nice with provider rate limits

### 4. **DAG = Composability Without Code**
- User constructs DAG in config
- Engine executes acyclically with in-degree tracking
- Supports embedding other metrics/G-Evals as nodes

### 5. **Decorator-Based Tracing**
- `@observe` automatically wraps user code
- Native spans captured independent of OTel
- OTel is optional export layer

---

## RECOMMENDATIONS FOR USERS

1. **For resumable evaluations:** Not supported natively. Workaround: batch test cases and save progress externally.
2. **For production:** Use with caution—no audit trails, RBAC, or compliance features.
3. **For sophisticated metrics:** Leverage DAG framework for composable evaluation logic.
4. **For async:** Always use `async_mode=True` (default) with `max_concurrent` tuned to your rate limits.
5. **For pytest:** Use plugin for tracing; `evaluate()` API for standalone evaluation.

