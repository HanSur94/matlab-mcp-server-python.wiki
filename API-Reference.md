# API Reference

## Module Organization

```mermaid
classDiagram
    class MatlabMCPServer {
        +pool: EnginePoolManager
        +tracker: JobTracker
        +executor: JobExecutor
        +sessions: SessionManager
        +security: SecurityValidator
        +collector: MetricsCollector
        +store: MetricsStore
        +config: AppConfig
    }
    
    class EnginePoolManager {
        +acquire_engine()
        +release_engine()
        +get_status()
        +health_check()
    }
    
    class MatlabEngineWrapper {
        +engine_id: str
        +state: EngineState
        +is_alive: bool
        +idle_seconds: float
        +start()
        +stop()
        +execute()
        +health_check()
    }
    
    class JobExecutor {
        +execute()
        -_inject_job_context()
        -_safe_serialize()
        -_wait_for_completion()
    }
    
    class JobTracker {
        +create()
        +get()
        +list()
        +prune()
    }
    
    class Job {
        +job_id: str
        +session_id: str
        +status: JobStatus
        +mark_running()
        +mark_completed()
        +mark_failed()
    }
    
    class SessionManager {
        +create_session()
        +get_session()
        +destroy_session()
        +get_or_create_default()
    }
    
    class SecurityValidator {
        +check_code()
        +sanitize_filename()
    }
    
    class ResultFormatter {
        +format_result()
        +format_error()
    }
    
    class MetricsCollector {
        +record_event()
        +snapshot()
    }
    
    class MetricsStore {
        +initialize()
        +insert_metrics()
        +insert_event()
        +get_latest()
    }
    
    MatlabMCPServer --> EnginePoolManager
    MatlabMCPServer --> JobExecutor
    MatlabMCPServer --> JobTracker
    MatlabMCPServer --> SessionManager
    MatlabMCPServer --> SecurityValidator
    MatlabMCPServer --> MetricsCollector
    MatlabMCPServer --> MetricsStore
    
    EnginePoolManager --> MatlabEngineWrapper
    JobExecutor --> EnginePoolManager
    JobExecutor --> JobTracker
    JobTracker --> Job
```

---

## JavaScript

### Dashboard Client (`monitoring/static/dashboard.js`)

Provides real-time monitoring UI with auto-refreshing charts and event logs.

#### `setRange(event, hours)`

Set the time range for historical data display.

**Parameters:**
- `event` (Event): Click event from time range button
- `hours` (number): Hours of historical data to display (1, 6, 24, 168)

**Example:**
```javascript
setRange(event, 24);  // Show 24-hour historical view
```

#### `filterEvents(eventType)`

Filter the execution event log by event type.

**Parameters:**
- `eventType` (string): Event type to filter on (`"job_completed"`, `"job_failed"`, `"blocked_function"`, etc.) or empty string for all events

**Example:**
```javascript
filterEvents("job_failed");  // Show only failed jobs
```

---

## Python

### Server Entry Point (`server.py`)

#### `MatlabMCPServer`

Main server class that orchestrates all MATLAB MCP subsystems.

**Attributes:**
- `pool: EnginePoolManager` — Engine pool with elastic scaling
- `tracker: JobTracker` — In-memory job registry
- `executor: JobExecutor` — Code execution orchestrator
- `sessions: SessionManager` — User session isolation
- `security: SecurityValidator` — Code validation
- `collector: MetricsCollector | None` — Metrics collection (optional)
- `store: MetricsStore | None` — Metrics persistence (optional)
- `config: AppConfig` — Configuration object

**Methods:**

```python
def __init__(self, config: AppConfig) -> None
```
Initialize the server with all sub-components. Monitoring setup is deferred to async context.

**Parameters:**
- `config` (AppConfig): Server configuration with all sections

**Example:**
```python
config = AppConfig.from_yaml("config.yaml")
server = MatlabMCPServer(config)
```

#### `create_server(config: AppConfig) -> FastMCP`

Factory function that creates and configures a FastMCP server instance.

**Parameters:**
- `config` (AppConfig): Full server configuration

**Returns:**
- `FastMCP`: Configured FastMCP instance with all 20+ tools registered

**Example:**
```python
config = AppConfig.from_yaml("config.yaml")
mcp_server = create_server(config)
# Server is now ready to handle MCP protocol requests
```

#### `main(args: list[str] | None = None) -> None`

CLI entry point for the matlab-mcp command.

**Parameters:**
- `args` (list[str] | None): Command-line arguments; if None, uses `sys.argv[1:]`

**Example:**
```bash
matlab-mcp --config config.yaml --transport stdio
```

---

### Pool Management (`pool/manager.py`)

#### `EnginePoolManager`

Manages an elastic pool of MATLAB engine instances.

**Methods:**

```python
async def acquire_engine(timeout: float = 30.0) -> MatlabEngineWrapper
```
Acquire an available engine from the pool or wait for one to become free.

**Parameters:**
- `timeout` (float): Maximum seconds to wait for an available engine

**Returns:**
- `MatlabEngineWrapper`: A ready-to-use engine

**Raises:**
- `asyncio.TimeoutError`: If no engine available within timeout

**Example:**
```python
engine = await pool.acquire_engine()
try:
    engine.execute("x = 1:10; y = sum(x);")
finally:
    pool.release_engine(engine)
```

```python
def release_engine(engine: MatlabEngineWrapper) -> None
```
Return an engine to the pool for reuse.

**Parameters:**
- `engine` (MatlabEngineWrapper): Engine to return

**Example:**
```python
pool.release_engine(engine)
```

```python
def get_status() -> dict[str, int]
```
Get current pool status snapshot.

**Returns:**
- Dictionary with keys:
  - `"total_engines"` (int): Current engine count
  - `"available"` (int): Idle engines ready for use
  - `"busy"` (int): Engines with active jobs
  - `"max_engines"` (int): Maximum pool capacity

**Example:**
```python
status = pool.get_status()
print(f"Utilization: {status['busy']}/{status['total_engines']}")
```

#### `MatlabEngineWrapper`

Wraps a single MATLAB engine instance with lifecycle and state tracking.

**Attributes:**
- `engine_id: str` — Unique engine identifier
- `state: EngineState` — Current state (STOPPED, STARTING, IDLE, BUSY)
- `is_alive: bool` — True if engine is running and responsive
- `idle_seconds: float` — Seconds since last activity

**Methods:**

```python
def start() -> None
```
Start the MATLAB engine and apply configuration (paths, startup commands).

**Raises:**
- `RuntimeError`: If engine startup fails

**Example:**
```python
engine.start()
```

```python
def stop() -> None
```
Gracefully shut down the engine.

**Example:**
```python
engine.stop()
```

```python
def execute(code: str, nargout: int = 0, background: bool = False) -> Any
```
Execute MATLAB code.

**Parameters:**
- `code` (str): MATLAB code to run
- `nargout` (int): Number of return values expected
- `background` (bool): If True, return a Future; execute in background

**Returns:**
- Result (sync) or `concurrent.futures.Future` (async)

**Raises:**
- `RuntimeError`: If engine not started
- `matlab.engine.MatlabExecutionError`: If MATLAB code raises an error

**Example:**
```python
# Synchronous
engine.execute("x = magic(5);")

# Asynchronous
future = engine.execute("pause(10);", background=True)
result = future.result(timeout=15)
```

```python
def health_check() -> bool
```
Check if the engine is responsive (runs a trivial eval).

**Returns:**
- `bool`: True if responsive, False otherwise

**Example:**
```python
if not engine.health_check():
    pool.replace_engine(engine)
```

---

### Job Execution (`jobs/executor.py`)

#### `JobExecutor`

Orchestrates the full MATLAB code execution lifecycle with sync/async hybrid model.

**Methods:**

```python
async def execute(
    session_id: str,
    code: str,
    sync_timeout: float = 30.0,
) -> dict[str, Any]
```
Execute MATLAB code with automatic async promotion on timeout.

**Parameters:**
- `session_id` (str): Session ID for workspace isolation
- `code` (str): MATLAB code to execute
- `sync_timeout` (float): Seconds to wait before promoting to async

**Returns:**
- Dictionary with fields:
  - `"status"` (str): `"completed"`, `"running"`, or `"failed"`
  - `"job_id"` (str): Unique job identifier
  - `"output"` (str): Execution output (sync only)
  - `"execution_time"` (float): Seconds spent (sync only)
  - `"variables"` (dict): Workspace variables (sync only)

**Raises:**
- `BlockedFunctionError`: If code contains blocked functions
- `RuntimeError`: If pool exhausted or other system errors

**Example:**
```python
# Code completes quickly (sync)
result = await executor.execute("s1", "x = 1:100; y = sum(x);")
print(f"Result: {result['output']}")  # ans = 5050

# Code takes too long (async)
result = await executor.execute("s1", "pause(60);")
print(f"Job ID: {result['job_id']}")
# Later: get result with get_job_result_impl(job_id, executor)
```

---

### Job Tracking (`jobs/tracker.py`)

#### `JobTracker`

Thread-safe registry for all MATLAB execution jobs.

**Methods:**

```python
def create(
    session_id: str,
    code: str,
    engine: MatlabEngineWrapper | None = None,
) -> Job
```
Create and register a new job.

**Parameters:**
- `session_id` (str): Session owning the job
- `code` (str): MATLAB code being executed
- `engine` (MatlabEngineWrapper | None): Engine assigned to job (optional)

**Returns:**
- `Job`: Newly created job with unique ID and PENDING status

**Example:**
```python
job = tracker.create("s1", "x = 1:10;")
print(job.job_id)  # "abc123-def456-..."
```

```python
def get(job_id: str) -> Job | None
```
Retrieve a job by ID.

**Parameters:**
- `job_id` (str): Job ID to look up

**Returns:**
- `Job` if found, `None` otherwise

**Example:**
```python
job = tracker.get("abc123-def456")
if job:
    print(f"Status: {job.status}")
```

```python
def list(session_id: str | None = None) -> list[Job]
```
List all jobs, optionally filtered by session.

**Parameters:**
- `session_id` (str | None): Filter by session; None returns all jobs

**Returns:**
- List of jobs

**Example:**
```python
all_jobs = tracker.list()
session_jobs = tracker.list("s1")
```

```python
def prune(before: datetime | None = None) -> int
```
Remove jobs older than the retention period.

**Parameters:**
- `before` (datetime | None): Remove jobs completed before this time; if None, uses config retention period

**Returns:**
- Number of jobs pruned

**Example:**
```python
pruned = tracker.prune()
print(f"Cleaned up {pruned} old jobs")
```

#### `Job`

Dataclass tracking the lifecycle of a single MATLAB execution.

**Attributes:**
- `job_id: str` — Unique identifier
- `session_id: str` — Owning session
- `code: str` — MATLAB code being executed
- `status: JobStatus` — Current state (PENDING, RUNNING, COMPLETED, FAILED, CANCELLED)
- `engine: MatlabEngineWrapper | None` — Assigned engine
- `created_at: float` — Timestamp when job was created
- `started_at: float | None` — Timestamp when execution began
- `completed_at: float | None` — Timestamp when execution ended
- `result: Any` — Execution result (dict with output, variables, figures, etc.)
- `error: str | None` — Error message if failed

**Methods:**

```python
def mark_running() -> None
```
Transition job to RUNNING state and set `started_at`.

**Example:**
```python
job.mark_running()
```

```python
def mark_completed(result: Any) -> None
```
Transition job to COMPLETED state with result.

**Parameters:**
- `result` (Any): Execution result (typically a dict)

**Example:**
```python
job.mark_completed({
    "output": "ans = 5050",
    "variables": {"x": "...", "y": "..."}
})
```

```python
def mark_failed(error: str) -> None
```
Transition job to FAILED state with error message.

**Parameters:**
- `error` (str): Error description

**Example:**
```python
job.mark_failed("Undefined function 'foo'")
```

```python
def mark_cancelled() -> None
```
Transition job to CANCELLED state.

**Example:**
```python
job.mark_cancelled()
```

```python
@property
def elapsed_time() -> float
```
Get total execution time in seconds. Freezes after completion.

**Returns:**
- float: Elapsed seconds

**Example:**
```python
print(f"Took {job.elapsed_time:.2f}s")
```

#### `JobStatus`

Enumeration of job lifecycle states.

**Values:**
- `PENDING` — Waiting for engine assignment or execution
- `RUNNING` — Actively executing in MATLAB engine
- `COMPLETED` — Execution finished successfully
- `FAILED` — Execution failed with error
- `CANCELLED` — Execution was cancelled

---

### Session Management (`session/manager.py`)

#### `SessionManager`

Manages user sessions with isolated workspaces and temporary directories.

**Methods:**

```python
def create_session() -> Session
```
Create a new user session with dedicated temp directory.

**Returns:**
- `Session`: New session object with unique ID

**Raises:**
- `RuntimeError`: If max_sessions limit reached

**Example:**
```python
session = manager.create_session()
print(f"Session ID: {session.session_id}")
print(f"Temp dir: {session.temp_dir}")
```

```python
def get_session(session_id: str) -> Session | None
```
Retrieve an existing session.

**Parameters:**
- `session_id` (str): Session ID to look up

**Returns:**
- `Session` if found, `None` otherwise

**Example:**
```python
session = manager.get_session("s-abc123")
if session:
    session.touch()  # Update last activity
```

```python
def get_or_create_default() -> Session
```
Get or create a singleton "default" session (for stdio transport).

**Returns:**
- `Session`: Default session (same instance across calls)

**Example:**
```python
default = manager.get_or_create_default()
# Multiple calls return the same session
```

```python
def destroy_session(session_id: str) -> None
```
Terminate a session and clean up its temporary directory.

**Parameters:**
- `session_id` (str): Session ID to destroy

**Example:**
```python
manager.destroy_session("s-abc123")
```

```python
@property
def session_count() -> int
```
Get count of active sessions.

**Returns:**
- int: Number of sessions

**Example:**
```python
print(f"Active sessions: {manager.session_count}")
```

#### `Session`

Dataclass representing a user session.

**Attributes:**
- `session_id: str` — Unique session identifier
- `temp_dir: str` — Path to temporary directory for this session
- `created_at: float` — Creation timestamp
- `last_active: float` — Last activity timestamp

**Methods:**

```python
def touch() -> None
```
Update the `last_active` timestamp to now.

**Example:**
```python
session.touch()
```

```python
@property
def idle_seconds() -> float
```
Get seconds since last activity.

**Returns:**
- float: Idle duration in seconds

**Example:**
```python
if session.idle_seconds > 3600:
    manager.destroy_session(session.session_id)
```

---

### Security (`security/validator.py`)

#### `SecurityValidator`

Validates MATLAB code against a security policy before execution.

**Methods:**

```python
def check_code(code: str) -> None
```
Scan code for blocked functions and patterns.

**Parameters:**
- `code` (str): MATLAB code to validate

**Raises:**
- `BlockedFunctionError`: If blocked function detected (function call pattern + name match)

**Example:**
```python
validator = SecurityValidator(SecurityConfig())
try:
    validator.check_code("system('rm -rf /')")
except BlockedFunctionError as e:
    print(f"Blocked: {e}")
```

```python
def sanitize_filename(filename: str) -> str
```
Validate and sanitize a filename to prevent path traversal attacks.

**Parameters:**
- `filename` (str): Filename to check

**Returns:**
- str: Sanitized filename

**Raises:**
- `ValueError`: If filename contains disallowed characters or path traversal attempts

**Example:**
```python
safe = validator.sanitize_filename("data.csv")  # OK
try:
    validator.sanitize_filename("../../../etc/passwd")  # Raises ValueError
except ValueError:
    print("Path traversal attempt blocked")
```

#### `BlockedFunctionError`

Exception raised when blocked function is detected.

**Attributes:**
- `message: str` — Description of which function was blocked

**Example:**
```python
try:
    validator.check_code("eval('x = 1')")
except BlockedFunctionError as e:
    print(f"Error: {e}")  # "MATLAB function 'eval' is blocked"
```

---

### Output Formatting (`output/formatter.py`)

#### `ResultFormatter`

Structures MATLAB execution results for MCP protocol responses.

**Methods:**

```python
def format_result(
    job_id: str,
    execution_time: float,
    text_output: str = "",
    variables: dict[str, Any] | None = None,
    figures: list[dict] | None = None,
) -> dict[str, Any]
```
Build a successful execution response.

**Parameters:**
- `job_id` (str): Job ID
- `execution_time` (float): Execution duration in seconds
- `text_output` (str): Captured stdout (truncated if over max)
- `variables` (dict | None): Workspace variables dict
- `figures` (list[dict] | None): List of figure dicts (converted to Plotly)

**Returns:**
- Dictionary suitable for MCP response with fields:
  - `"status"` (str): `"completed"`
  - `"job_id"` (str): Job ID
  - `"output"` (str): Text output (truncated with file save notice if needed)
  - `"execution_time"` (float): Seconds
  - `"variables"` (dict): Variable summaries with type/shape
  - `"figures"` (list): Plotly JSON figures

**Example:**
```python
result = formatter.format_result(
    "j-1",
    0.45,
    text_output="ans = 55",
    variables={"x": [1, 2, 3], "sum_val": 6},
    figures=[]
)
```

```python
def format_error(
    job_id: str,
    error_message: str,
    error_type: str = "MatlabExecutionError",
) -> dict[str, Any]
```
Build an error response.

**Parameters:**
- `job_id` (str): Job ID
- `error_message` (str): Error description
- `error_type` (str): Type of error

**Returns:**
- Dictionary with fields:
  - `"status"` (str): `"failed"`
  - `"job_id"` (str): Job ID
  - `"error"` (str): Error message
  - `"error_type"` (str): Error class name

**Example:**
```python
error = formatter.format_error(
    "j-2",
    "Undefined function 'foo'",
    "MatlabExecutionError"
)
```

---

### Plotly Conversion (`output/plotly_convert.py`, `output/plotly_style_mapper.py`)

#### `load_plotly_json(json_file: str) -> dict[str, Any]`

Load and validate MATLAB figure JSON produced by `mcp_extract_props.m`.

**Parameters:**
- `json_file` (str): Path to JSON file

**Returns:**
- Parsed dictionary with MATLAB figure properties

**Raises:**
- `FileNotFoundError`: If file doesn't exist
- `json.JSONDecodeError`: If JSON is malformed

**Example:**
```python
figure = load_plotly_json("/tmp/session-1/figure.json")
```

#### `convert_figure(matlab_figure: dict) -> dict[str, Any]`

Convert MATLAB figure properties to Plotly-compatible JSON.

**Parameters:**
- `matlab_figure` (dict): Output from `load_plotly_json()`

**Returns:**
- Plotly figure dict with fields:
  - `"data"` (list): Trace objects
  - `"layout"` (dict): Layout configuration

**Example:**
```python
matlab_props = load_plotly_json("fig.json")
plotly_fig = convert_figure(matlab_props)
# Use plotly_fig["data"] and plotly_fig["layout"] directly
```

---

### Image Handling (`output/thumbnail.py`)

#### `generate_thumbnail(image_path: str, max_width: int = 300) -> str`

Generate a base64-encoded PNG thumbnail from an image file.

**Parameters:**
- `image_path` (str): Path to image file
- `max_width` (int): Maximum width in pixels; aspect ratio preserved

**Returns:**
- Base64-encoded PNG string suitable for embedding in MCP responses

**Raises:**
- `FileNotFoundError`: If image file doesn't exist
- `ImportError`: If Pillow is not installed

**Example:**
```python
b64 = generate_thumbnail("plot.png", max_width=400)
# Returns "iVBORw0KGgoAAAANSUhEUgAAA..."
```

---

### Monitoring (`monitoring/collector.py`, `monitoring/store.py`)

#### `MetricsCollector`

Aggregates server metrics and telemetry in-memory.

**Methods:**

```python
def record_event(
    event_type: str,
    details: dict[str, Any],
) -> None
```
Record a structured event (job completion, error, etc.).

**Parameters:**
- `event_type` (str): Type of event (`"job_completed"`, `"job_failed"`, `"blocked_function"`, `"health_check_fail"`, `"engine_scale_up"`, `"engine_scale_down"`)
- `details` (dict): Event-specific data

**Example:**
```python
collector.record_event("job_completed", {
    "job_id": "j-1",
    "execution_time": 2.5,
    "session_id": "s-1"
})
```

```python
def snapshot() -> dict[str, Any]
```
Get current metrics snapshot.

**Returns:**
- Dictionary with fields:
  - `"pool"` (dict): Pool status (total, available, busy, utilization_pct)
  - `"jobs"` (dict): Job counts and stats
  - `"sessions"` (dict): Session counts
  - `"errors"` (dict): Error counts
  - `"execution_time_ms"` (dict): Average and p95 execution times
  - `"uptime_seconds"` (float): Server uptime
  - `"timestamp"` (str): Snapshot timestamp (ISO format)

**Example:**
```python
metrics = collector.snapshot()
print(f"Pool utilization: {metrics['pool']['utilization_pct']}%")
```

#### `MetricsStore`

Async SQLite database for time-series metrics and events.

**Methods:**

```python
async def initialize() -> None
```
Open database and create schema.

**Example:**
```python
store = MetricsStore("/var/lib/matlab-mcp/metrics.db")
await store.initialize()
```

```python
async def close() -> None
```
Close database connection.

**Example:**
```python
await store.close()
```

```python
async def insert_metrics(timestamp: str, metrics_dict: dict[str, Any]) -> None
```
Insert a metrics snapshot.

**Parameters:**
- `timestamp` (str): ISO format timestamp
- `metrics_dict` (dict): Key-value metrics (keys like `"pool.utilization_pct"`)

**Example:**
```python
await store.insert_metrics(
    datetime.now(timezone.utc).isoformat(),
    {
        "pool.total": 2,
        "pool.available": 1,
        "jobs.active": 3,
    }
)
```

```python
async def insert_event(event_type: str, details_dict: dict[str, Any]) -> None
```
Insert a structured event with current UTC timestamp.

**Parameters:**
- `event_type` (str): Event type
- `details_dict` (dict): Event details

**Example:**
```python
await store.insert_event("job_completed", {
    "job_id": "j-1",
    "execution_time": 2.5
})
```

```python
async def get_latest() -> dict[str, Any]
```
Retrieve the most recent metrics sample.

**Returns:**
- Dictionary of latest metric values

**Example:**
```python
latest = await store.get_latest()
```

---

### Configuration (`config.py`)

#### `AppConfig`

Top-level configuration object aggregating all server settings.

**Attributes:**
- `server: ServerConfig` — Transport, logging, etc.
- `pool: PoolConfig` — Engine pool elastic scaling
- `execution: ExecutionConfig` — Job timeouts, workspace reset
- `workspace: WorkspaceConfig` — MATLAB paths and startup commands
- `toolboxes: ToolboxesConfig` — Toolbox allow/block lists
- `security: SecurityConfig` — Function blocklist, upload limits
- `sessions: SessionsConfig` — Session timeouts, retention
- `monitoring: MonitoringConfig` — Metrics collection settings
- `output: OutputConfig` — Plotly conversion, truncation limits

**Methods:**

```python
@classmethod
def from_yaml(config_path: str) -> AppConfig
```
Load configuration from a YAML file with environment variable overrides.

**Parameters:**
- `config_path` (str): Path to `config.yaml` file

**Returns:**
- Fully validated `AppConfig`

**Environment Variables:**
- `MATLAB_MCP_*` prefix overrides YAML values (e.g., `MATLAB_MCP_POOL_MIN_ENGINES=4`)

**Example:**
```python
config = AppConfig.from_yaml("config.yaml")
# Environment variables like MATLAB_MCP_POOL_MAX_ENGINES=16 take precedence
```

---

## MATLAB Helper Functions

### `mcp_checkcode(code)`

MATLAB helper that lints code using the built-in `checkcode()`.

**Parameters:**
- `code` (string): MATLAB code to lint

**Returns:**
```matlab
struct with fields:
  'issues' (cell array of structs):
    - 'line' (int)
    - 'column' (int)
    - 'message' (string)
    - 'severity' (string): 'error' or 'warning'
  'summary' (string): e.g., "1 warning(s), 0 error(s)"
```

**Example:**
```matlab
result = mcp_checkcode('x = 1; y = 2;');  % y unused
% result.issues(1).message: "Variable 'y' might be unused"
```

### `mcp_extract_props()`

MATLAB helper that extracts figure properties for Plotly conversion.

**Returns:**
JSON file written to `$MCP_TEMP_DIR/figure.json` containing:
- Layout (axes, labels, limits, grid, legend)
- Traces (lines, surfaces, patches, images, etc.)
- Styling (colors, fonts, line styles)

**Example:**
```matlab
figure;
plot(1:10, sin(1:10));
title('Sine Wave');
mcp_extract_props();
% Writes figure.json to temp directory for server to convert
```

### `mcp_progress(job_id, percentage, message)`

MATLAB helper for async job progress reporting.

**Parameters:**
- `job_id` (string): Job ID from `__mcp_job_id__` workspace variable
- `percentage` (float): Progress 0–100
- `message` (string): Progress message

**Example:**
```matlab
for i = 1:1000
    % ... do work ...
    if mod(i, 100) == 0
        mcp_progress(__mcp_job_id__, i/1000*100, sprintf('Trial %d/1000', i));
    end
end
```

---

## Data Flow Diagrams

```mermaid
flowchart TD
    Agent["AI Agent<br/>calls execute_code"]
    Security["Security Validator<br/>check_code"]
    Tracker["Job Tracker<br/>create job"]
    Executor["Job Executor<br/>sync phase"]
    Pool["Engine Pool<br/>acquire engine"]
    Engine["MATLAB Engine<br/>eval code"]
    Format["Result Formatter<br/>structure output"]
    Return["Return Result<br/>COMPLETED + output"]
    
    TimeoutYes["Execution > sync_timeout"]
    AsyncReturn["Return Result<br/>RUNNING + job_id"]
    Background["Background Thread<br/>wait for completion"]
    
    Agent -->|code| Security
    Security -->|pass| Tracker
    Tracker -->|job created| Executor
    Executor -->|acquire| Pool
    Pool -->|engine ready| Engine
    Engine -->|eval| Executor
    Executor -->|check timeout| TimeoutYes
    TimeoutYes -->|no| Format
    Format --> Return
    TimeoutYes -->|yes| Background
    Background --> AsyncReturn
    
    style Return fill:#90EE90
    style AsyncReturn fill:#FFD700
```

```mermaid
flowchart TD
    ExecuteAsync["execute_code called<br/>with long timeout"]
    SecurityCheck["check_code() validates"]
    CreateJob["Job tracker creates<br/>PENDING job"]
    InjectContext["Inject job context<br/>__mcp_job_id__, __mcp_temp_dir__"]
    A
