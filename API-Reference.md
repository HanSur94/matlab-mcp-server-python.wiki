# MATLAB MCP Server API Reference

## Architecture Overview

```mermaid
classDiagram
    class MatlabMCPServer {
        -EnginePoolManager pool
        -JobTracker tracker
        -JobExecutor executor
        -SessionManager sessions
        -SecurityValidator security
        -MetricsCollector collector
        -MetricsStore store
        +execute_code_impl()
        +check_code_impl()
        +get_workspace_impl()
        +get_job_status_impl()
        +get_job_result_impl()
        +cancel_job_impl()
        +list_jobs_impl()
    }
    
    class EnginePoolManager {
        -engines: List~MatlabEngineWrapper~
        -queue: Queue
        +acquire()
        +release()
        +get_status()
        +scale_up()
        +scale_down()
        +health_check()
    }
    
    class MatlabEngineWrapper {
        -engine: MatlabEngine
        -state: EngineState
        +start()
        +stop()
        +execute()
        +health_check()
        +mark_busy()
        +mark_idle()
    }
    
    class JobExecutor {
        -pool: EnginePoolManager
        -tracker: JobTracker
        -config: AppConfig
        +execute()
        -_inject_job_context()
        -_safe_serialize()
        -_build_result()
        -_wait_for_completion()
    }
    
    class JobTracker {
        -jobs: Dict~str, Job~
        +create_job()
        +get_job()
        +list_jobs()
        +cleanup_old_jobs()
    }
    
    class Job {
        +job_id: str
        +session_id: str
        +code: str
        +status: JobStatus
        +result: Any
        +mark_running()
        +mark_completed()
        +mark_failed()
    }
    
    class SessionManager {
        -sessions: Dict~str, Session~
        +create_session()
        +get_session()
        +get_or_create_default()
        +destroy_session()
        +cleanup_expired()
    }
    
    class SecurityValidator {
        -config: SecurityConfig
        +check_code()
        +sanitize_filename()
    }
    
    class MetricsCollector {
        -pool: EnginePoolManager
        -tracker: JobTracker
        -sessions: SessionManager
        +record_job_completion()
        +record_error()
        +get_snapshot()
    }
    
    class ResultFormatter {
        +format_result()
        +truncate_text()
        +summarize_variables()
    }
    
    MatlabMCPServer --> EnginePoolManager
    MatlabMCPServer --> JobTracker
    MatlabMCPServer --> JobExecutor
    MatlabMCPServer --> SessionManager
    MatlabMCPServer --> SecurityValidator
    MatlabMCPServer --> MetricsCollector
    
    EnginePoolManager --> MatlabEngineWrapper
    JobExecutor --> JobTracker
    JobExecutor --> EnginePoolManager
    JobTracker --> Job
    SessionManager --> Session
```

## Core Server Module

### `matlab_mcp.server`

#### `MatlabMCPServer`

Main server class orchestrating all components.

**Initialization:**
```python
MatlabMCPServer(config: AppConfig)
```

**Parameters:**
- `config` (AppConfig): Application configuration object

**Attributes:**
- `pool` (EnginePoolManager): Manages MATLAB engine lifecycle
- `tracker` (JobTracker): Tracks execution jobs
- `executor` (JobExecutor): Executes MATLAB code
- `sessions` (SessionManager): Manages user sessions
- `security` (SecurityValidator): Validates code safety
- `collector` (MetricsCollector | None): Collects metrics if enabled
- `store` (MetricsStore | None): Stores time-series metrics
- `config` (AppConfig): Application configuration

**Methods:**

```python
async _get_session_id(context: Context) -> str
```
Extract session ID from MCP context (stdio or SSE transport).

**Returns:** Session ID string

**Raises:** ValueError if session_id cannot be determined

---

```python
async _get_temp_dir(session_id: str) -> str | None
```
Get or create temporary directory for a session.

**Parameters:**
- `session_id` (str): Session identifier

**Returns:** Path to temp directory or None if session doesn't exist

---

#### `create_server(config: AppConfig) -> FastMCP`

Factory function to create a fully-configured FastMCP server instance.

**Parameters:**
- `config` (AppConfig): Application configuration

**Returns:** FastMCP server with all tools registered

**Example:**
```python
from matlab_mcp.config import load_config
from matlab_mcp.server import create_server

config = load_config("config.yaml")
server = create_server(config)
```

---

#### `main(argv: list[str] | None = None) -> int`

CLI entry point for the MATLAB MCP Server.

**Parameters:**
- `argv` (list[str] | None): Command-line arguments (defaults to sys.argv[1:])

**Returns:** Exit code (0 on success)

**Supported arguments:**
- `--config FILE`: Path to YAML configuration file
- `--stdio`: Use stdio transport (default)
- `--sse`: Use SSE transport

**Example:**
```bash
matlab-mcp --config ./config.yaml --stdio
```

---

## Configuration Module

### `matlab_mcp.config`

#### `AppConfig`

Top-level configuration object aggregating all sub-configurations.

**Attributes:**
- `server` (ServerConfig): Server transport and logging settings
- `pool` (PoolConfig): Engine pool sizing and health checks
- `execution` (ExecutionConfig): Code execution timeouts and isolation
- `workspace` (WorkspaceConfig): MATLAB workspace setup
- `toolboxes` (ToolboxesConfig): Toolbox filtering
- `custom_tools` (CustomToolsConfig): Custom tool definitions path
- `security` (SecurityConfig): Security constraints
- `code_checker` (CodeCheckerConfig): Code linting settings
- `output` (OutputConfig): Output formatting options
- `sessions` (SessionsConfig): Session limits and cleanup
- `monitoring` (MonitoringConfig): Monitoring subsystem settings

**Methods:**

```python
def resolve_paths(base_dir: Path) -> None
```
Resolve all relative filesystem paths to absolute paths.

**Parameters:**
- `base_dir` (Path): Base directory for relative path resolution

---

#### `ServerConfig`

General server transport and logging settings.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `name` | str | `"matlab-mcp-server"` | Server name |
| `transport` | Literal["stdio", "sse"] | `"stdio"` | Transport mode |
| `host` | str | `"0.0.0.0"` | Bind address for SSE |
| `port` | int | `8765` | Listen port for SSE |
| `log_level` | Literal["debug", "info", "warning", "error"] | `"info"` | Log level |
| `log_file` | str | `"./logs/server.log"` | Log file path |
| `result_dir` | str | `"./results"` | Result storage directory |
| `drain_timeout_seconds` | int | `300` | Graceful shutdown timeout |

---

#### `PoolConfig`

Engine pool sizing, scaling, and health management.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `min_engines` | int | `2` | Minimum engines to maintain |
| `max_engines` | int | `10` | Maximum engines allowed |
| `scale_down_idle_timeout` | int | `900` | Idle seconds before scale-down |
| `engine_start_timeout` | int | `120` | Engine startup timeout (seconds) |
| `health_check_interval` | int | `60` | Health check frequency (seconds) |
| `proactive_warmup_threshold` | float | `0.8` | Utilization % triggering scale-up |
| `queue_max_size` | int | `50` | Max pending requests |
| `matlab_root` | str \| None | `None` | MATLAB installation root |

---

#### `ExecutionConfig`

Code execution timeouts and workspace isolation.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `sync_timeout` | int | `30` | Sync execution timeout (seconds) |
| `max_execution_time` | int | `86400` | Max job runtime (seconds) |
| `workspace_isolation` | bool | `True` | Reset workspace between sessions |
| `engine_affinity` | bool | `False` | Bind sessions to engines |
| `temp_dir` | str | `"./temp"` | Session temp directory |
| `temp_cleanup_on_disconnect` | bool | `True` | Delete temp files on disconnect |

---

#### `SecurityConfig`

Function blocklist and upload protection.

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `blocked_functions_enabled` | bool | `True` | Enable blocklist checking |
| `blocked_functions` | List[str] | `[system, unix, dos, !, eval, feval, evalc, evalin, assignin, perl, python]` | Blocked MATLAB functions |
| `max_upload_size_mb` | int | `100` | Max upload file size |
| `require_proxy_auth` | bool | `False` | Acknowledge SSE behind auth proxy |

---

## Job Management

### `matlab_mcp.jobs.executor`

#### `JobExecutor`

Orchestrates MATLAB code execution lifecycle.

**Initialization:**
```python
JobExecutor(
    pool: EnginePoolManager,
    tracker: JobTracker,
    config: AppConfig,
    collector: MetricsCollector | None = None
)
```

**Methods:**

```python
async def execute(
    session_id: str,
    code: str,
    temp_dir: str | None = None
) -> dict
```

Execute MATLAB code with automatic sync/async routing.

**Parameters:**
- `session_id` (str): Session identifier
- `code` (str): MATLAB code to execute
- `temp_dir` (str | None): Session temporary directory

**Returns:** Dict with keys:
- `job_id` (str): Unique job identifier
- `status` (str): "completed", "running", "failed"
- `output` (str): Text output (if completed)
- `error` (str): Error message (if failed)
- `execution_time` (float): Execution duration (seconds)

**Raises:** 
- `BlockedFunctionError`: If blocked function detected
- `RuntimeError`: If no engine available

**Example:**
```python
result = await executor.execute(
    session_id="user-1",
    code="x = [1 2 3]; disp(x);",
    temp_dir="/tmp/session-1"
)
```

---

### `matlab_mcp.jobs.models`

#### `Job`

Represents a single MATLAB execution job.

**Attributes:**
- `job_id` (str): Unique job identifier (auto-generated UUID)
- `session_id` (str): Session that created the job
- `code` (str): MATLAB code executed
- `status` (JobStatus): Current job status
- `created_at` (datetime): Creation timestamp
- `started_at` (datetime | None): Execution start time
- `completed_at` (datetime | None): Completion timestamp
- `engine_id` (str | None): Assigned engine ID
- `result` (Any): Job result (if completed)
- `error` (str | None): Error message (if failed)
- `future` (Future | None): Async execution future

**Methods:**

```python
def mark_running(engine_id: str) -> None
```
Transition job to RUNNING state.

---

```python
def mark_completed(result: Any) -> None
```
Transition job to COMPLETED state.

---

```python
def mark_failed(error: str) -> None
```
Transition job to FAILED state.

---

```python
def mark_cancelled() -> None
```
Transition job to CANCELLED state.

---

```python
@property
def elapsed_seconds() -> float
```

Get elapsed execution time.

**Returns:** Seconds since job started (or 0 if not started)

---

#### `JobStatus`

Enumeration of job states.

```python
class JobStatus(Enum):
    PENDING = "pending"      # Waiting for engine
    RUNNING = "running"      # Executing
    COMPLETED = "completed"  # Successfully finished
    FAILED = "failed"        # Execution error
    CANCELLED = "cancelled"  # User cancelled
```

---

### `matlab_mcp.jobs.tracker`

#### `JobTracker`

Thread-safe CRUD operations for jobs.

**Methods:**

```python
def create_job(session_id: str, code: str) -> Job
```

Create a new job in PENDING state.

**Parameters:**
- `session_id` (str): Session identifier
- `code` (str): MATLAB code to execute

**Returns:** New Job instance

---

```python
def get_job(job_id: str) -> Job | None
```

Retrieve job by ID.

**Returns:** Job or None if not found

---

```python
def list_jobs(session_id: str, include_terminal: bool = False) -> List[Job]
```

List jobs for a session.

**Parameters:**
- `session_id` (str): Session identifier
- `include_terminal` (bool): Include COMPLETED/FAILED/CANCELLED jobs

**Returns:** List of Job instances

---

```python
def get_active_jobs(session_id: str) -> List[Job]
```

Get jobs in PENDING or RUNNING state.

---

```python
def cleanup_old_jobs(retention_seconds: int) -> int
```

Delete terminal jobs older than retention window.

**Parameters:**
- `retention_seconds` (int): Retention period in seconds

**Returns:** Number of jobs deleted

---

## Engine Pool Management

### `matlab_mcp.pool.manager`

#### `EnginePoolManager`

Manages a dynamic pool of MATLAB engines with auto-scaling.

**Initialization:**
```python
EnginePoolManager(
    config: PoolConfig,
    workspace_config: WorkspaceConfig
)
```

**Methods:**

```python
async def acquire(timeout: float | None = None) -> MatlabEngineWrapper
```

Acquire an available engine or wait for one.

**Parameters:**
- `timeout` (float | None): Wait timeout in seconds

**Returns:** Engine wrapper

**Raises:** 
- `TimeoutError`: If no engine available after timeout
- `RuntimeError`: If pool is shut down

**Example:**
```python
engine = await pool.acquire(timeout=10)
try:
    result = engine.execute("x = 1;")
finally:
    await pool.release(engine)
```

---

```python
async def release(engine: MatlabEngineWrapper) -> None
```

Return engine to the available pool.

---

```python
async def scale_up(target_count: int | None = None) -> None
```

Start additional engines up to max_engines.

---

```python
async def scale_down(idle_threshold: int) -> None
```

Stop engines idle longer than threshold.

---

```python
def get_status() -> dict
```

Get current pool status.

**Returns:** Dict with keys:
- `total_engines` (int): Total engines created
- `available` (int): Idle engines
- `busy` (int): In-use engines
- `max_engines` (int): Maximum allowed

**Example:**
```python
status = pool.get_status()
print(f"Utilization: {status['busy'] / status['total_engines']:.0%}")
```

---

### `matlab_mcp.pool.engine`

#### `MatlabEngineWrapper`

Wraps a single MATLAB engine instance.

**Initialization:**
```python
MatlabEngineWrapper(
    engine_id: str,
    pool_config: PoolConfig,
    workspace_config: WorkspaceConfig
)
```

**Methods:**

```python
def start() -> None
```

Start the MATLAB engine.

**Raises:** RuntimeError if startup fails

---

```python
def stop() -> None
```

Gracefully terminate the engine.

---

```python
def execute(
    code: str,
    nargout: int = 0,
    background: bool = False,
    stdout: IO | None = None
) -> Any
```

Execute MATLAB code in this engine.

**Parameters:**
- `code` (str): MATLAB code to run
- `nargout` (int): Expected return values
- `background` (bool): Run asynchronously
- `stdout` (IO | None): Output stream for capture

**Returns:** Result if sync, Future if async

**Raises:** RuntimeError if engine not started

**Example:**
```python
# Synchronous
result = engine.execute("x = [1 2 3]; sum(x)")

# Asynchronous
future = engine.execute("pause(5); disp('done')", background=True)
result = future.result(timeout=10)
```

---

```python
def health_check() -> bool
```

Test engine responsiveness.

**Returns:** True if engine healthy, False otherwise

---

```python
def mark_busy() -> None
```

Set engine state to BUSY.

---

```python
def mark_idle() -> None
```

Set engine state to IDLE and update last_idle_time.

---

```python
@property
def is_alive() -> bool
```

Check if engine process is running.

---

```python
@property
def idle_seconds() -> float
```

Seconds since engine transitioned to IDLE.

---

## Session Management

### `matlab_mcp.session.manager`

#### `SessionManager`

Manages isolated MATLAB execution contexts.

**Initialization:**
```python
SessionManager(config: SessionsConfig)
```

**Methods:**

```python
def create_session() -> str
```

Create a new session with isolated temp directory.

**Returns:** Session ID

---

```python
def get_session(session_id: str) -> Session | None
```

Retrieve session by ID.

---

```python
async def get_or_create_default(session_id: str = "default") -> Session
```

Get or create the default session.

---

```python
def destroy_session(session_id: str) -> None
```

Delete session and clean up temp files.

---

```python
async def cleanup_expired(
    max_idle_seconds: int,
    check_active_jobs: bool = True
) -> List[str]
```

Delete sessions idle longer than threshold.

**Parameters:**
- `max_idle_seconds` (int): Idle timeout
- `check_active_jobs` (bool): Skip sessions with running jobs

**Returns:** List of deleted session IDs

---

#### `Session`

Represents a user session.

**Attributes:**
- `session_id` (str): Unique session identifier
- `created_at` (datetime): Creation timestamp
- `last_activity` (datetime): Last access time
- `temp_dir` (Path): Session-specific temporary directory

**Methods:**

```python
def touch() -> None
```

Update last_activity timestamp.

---

```python
@property
def idle_seconds() -> float
```

Seconds since last activity.

---

## Security

### `matlab_mcp.security.validator`

#### `SecurityValidator`

Validates MATLAB code for dangerous operations.

**Initialization:**
```python
SecurityValidator(config: SecurityConfig, collector: MetricsCollector | None = None)
```

**Methods:**

```python
def check_code(code: str) -> None
```

Validate MATLAB code against blocklist.

**Raises:** `BlockedFunctionError` if dangerous function detected

**Example:**
```python
validator = SecurityValidator(config.security)
try:
    validator.check_code("system('rm -rf /')")
except BlockedFunctionError as e:
    print(f"Blocked: {e}")
```

---

```python
@staticmethod
def sanitize_filename(filename: str) -> str | None
```

Sanitize filename to prevent path traversal.

**Parameters:**
- `filename` (str): Input filename

**Returns:** Sanitized filename or None if invalid

**Example:**
```python
safe = SecurityValidator.sanitize_filename("../../../etc/passwd")  # Returns None
safe = SecurityValidator.sanitize_filename("data.csv")  # Returns "data.csv"
```

---

#### `BlockedFunctionError`

Exception raised when blocked function is detected.

```python
class BlockedFunctionError(Exception):
    """Raised when code uses blocked MATLAB function."""
    pass
```

---

## Output Formatting

### `matlab_mcp.output.formatter`

#### `ResultFormatter`

Transforms raw execution results into structured responses.

**Initialization:**
```python
ResultFormatter(config: OutputConfig)
```

**Methods:**

```python
def format_result(
    job_id: str,
    status: str,
    output: str = "",
    variables: dict | None = None,
    figures: list | None = None,
    files: list | None = None,
    execution_time: float = 0.0
) -> dict
```

Build complete result dictionary.

**Parameters:**
- `job_id` (str): Job identifier
- `status` (str): "completed", "failed", etc.
- `output` (str): Text output
- `variables` (dict | None): Workspace variables
- `figures` (list | None): Generated figures
- `files` (list | None): Output files
- `execution_time` (float): Execution duration

**Returns:** Structured result dict

---

```python
def _truncate_text(text: str, max_length: int) -> tuple[str, bool]
```

Truncate long text output.

**Parameters:**
- `text` (str): Input text
- `max_length` (int): Maximum length

**Returns:** Tuple of (truncated_text, was_truncated)

---

### `matlab_mcp.output.plotly_convert`

#### `load_plotly_json(json_file: Path) -> dict | None`

Load and validate Plotly figure JSON.

**Parameters:**
- `json_file` (Path): Path to JSON file

**Returns:** Parsed dict or None if invalid/missing

---

### `matlab_mcp.output.plotly_style_mapper`

#### `convert_matlab_figure_to_plotly(props: dict) -> dict`

Convert MATLAB figure properties to Plotly JSON.

**Parameters:**
- `props` (dict): MATLAB figure properties from `mcp_extract_props.m`

**Returns:** Plotly figure dict

**Example:**
```python
matlab_props = load_plotly_json(Path("figure.json"))
plotly_fig = convert_matlab_figure_to_plotly(matlab_props)
```

---

## Tools

### `matlab_mcp.tools.core`

#### `execute_code_impl(code: str, context: Context) -> dict`

Execute MATLAB code with security validation.

**Parameters:**
- `code` (str): MATLAB code
- `context` (Context): MCP context (contains session info)

**Returns:** Execution result dict

**Raises:** `BlockedFunctionError` if code contains blocked functions

**Example:**
```python
result = await execute_code_impl("x = [1 2 3]; sum(x)", context)
# Returns: {"status": "completed", "output": "ans = 6", "job_id": "..."}
```

---

#### `check_code_impl(code: str, context: Context) -> dict`

Lint MATLAB code.

**Parameters:**
- `code` (str): MATLAB code to check

**Returns:** Dict with `issues` list and `summary` string

---

#### `get_workspace_impl(context: Context) -> dict`

Get workspace variable summary.

**Returns:** Variables with type, size, value metadata

---

### `matlab_mcp.tools.jobs`

#### `get_job_status_impl(job_id: str, context: Context) -> dict`

Get job status with optional progress.

**Parameters:**
- `job_id` (str): Job identifier

**Returns:** Status dict with `job_id`, `status`, `elapsed_seconds`, `progress`

---

#### `get_job_result_impl(job_id: str, context: Context) -> dict`

Retrieve completed job result.

**Returns:** Result dict or error

---

#### `cancel_job_impl(job_id: str, context: Context) -> dict`

Cancel pending/running job.

---

#### `list_jobs_impl(context: Context) -> dict`

List all jobs in session.

**Returns:** Array of job dicts

---

### `matlab_mcp.tools.discovery`

#### `list_toolboxes_impl(context: Context) -> dict`

List available MATLAB toolboxes.

**Returns:** `{"toolboxes": [{"name": "...", "version": "..."}, ...]}`

---

#### `list_functions_impl(toolbox_name: str, context: Context) -> dict`

List functions in a toolbox.

**Parameters:**
- `toolbox_name` (str): Toolbox name (validated)

**Returns:** `{"functions": ["func1", "func2", ...]}`

---

#### `get_help_impl(function_name: str, context: Context) -> dict`

Get help text for a function.

**Parameters:**
- `function_name` (str): Function name (validated)

**Returns:** `{"help": "..."}`

---

### `matlab_mcp.tools.files`

#### `upload_data_impl(filename: str, content_base64: str, session_temp_dir: str, security: SecurityValidator, max_size_mb: int = 100) -> dict`

Upload file to session temp directory.

**Parameters:**
- `filename` (str): Target filename (sanitized)
- `content_base64` (str): Base64-encoded file content
- `session_temp_dir` (str): Session temp directory
- `security` (SecurityValidator): Security validator
- `max_size_mb` (int): Maximum file size

**Returns:** `{"status": "ok", "path": "...", "size_bytes": ...}` or error dict

---

#### `delete_file_impl(filename: str, session_temp_dir: str, security: SecurityValidator) -> dict`

Delete file from session temp directory.

---

#### `list_files_impl(session_temp_dir: str) -> dict`

List files in session temp directory.

**Returns:** `{"files": [{"name": "...", "size_bytes": ..., "modified": "..."}, ...]}`

---

#### `read_script_impl(filename: str, session_temp_dir: str, security: SecurityValidator) -> dict`

Read MATLAB script file.

**Parameters:**
- `filename` (str): `.m` file to read

**Returns:** `{"content": "..."}` or error dict

---

#### `read_data_impl(filename: str, session_temp_dir: str, format: str = "summary", security: SecurityValidator) -> dict`

Read data file (`.mat`, `.csv`, `.xlsx`, `.json`, `.txt`).

**Parameters:**
- `filename` (str): Data file
- `format` (str): `"summary"` or `"raw"`

**Returns:** Formatted data dict

---

#### `read_image_impl(filename: str, session_temp_dir: str, security: SecurityValidator) -> Image`

Read image file as MCP Image object.

**Parameters:**
- `filename` (str): Image file (`.png`, `.jpg`, `.gif`)

**Returns:** FastMCP Image object with embedded data

---

### `matlab_mcp.tools.admin`

#### `get_pool_status_impl(context: Context) -> dict`

Get engine pool status.

**Returns:** `{"total_engines": ..., "available": ..., "busy": ..., "max_engines": ...}`

---

### `matlab_mcp.tools.custom`

#### `load_custom_tools(config_file: Path) -> list[CustomToolDef]`

Load custom tool definitions from YAML.

**Parameters:**
- `config_file` (Path): Path to `custom_tools.yaml`

**Returns:** List of CustomToolDef instances

**Example:**
```yaml
# custom_tools.yaml
tools:
  - name: "fft_analysis"
    matlab_function: "signal_processing.fft_freq_bins"
    description: "Compute FFT frequency bins"
    parameters:
      signal:
        type: "array"
        description: "Input signal"
      fs:
        type: "number"
        description: "Sampling frequency"
    returns:
      type: "object"
      description: "Frequency domain result"
```

---

#### `make_custom_tool_handler(tool_def: CustomToolDef, executor: JobExecutor, context_func) -> Callable`

Generate async handler for custom tool.

**Parameters:**
- `tool_def` (CustomToolDef): Tool definition
- `executor` (JobExecutor): Job executor
- `context_func` (Callable): Function to get MCP context

**Returns:** Async function with proper signature

---

## Monitoring

### `matlab_mcp.monitoring.collector`

#### `MetricsCollector`

In-memory metrics aggregator with async persistence.

**Initialization:**
```python
MetricsCollector(
    pool: EnginePoolManager | None = None,
    tracker: JobTracker | None = None,
    sessions: SessionManager | None = None
)
```

**Methods:**

```python
def record_job_completion(execution_ms: float) -> None
```

Record successful job completion.

---

```python
def record_job_failure() -> None
```

Record job failure.

---

```python
def record_session_created() -> None
```

Record session creation.

---

```python
def record_blocked_attempt() -> None
```

Record blocked function attempt.

---

```python
def get_snapshot() -> dict
```

Get current metrics snapshot.

**Returns:** Dict with pool, jobs, sessions, errors, system metrics

---

### `matlab_mcp.monitoring.health`

#### `evaluate_health(collector: MetricsCollector) -> dict`

Assess server health status.

**Parameters:**
- `collector` (MetricsCollector): Metrics collector

**Returns:** Dict with:
- `status` (str): "healthy", "degraded", or "unhealthy"
- `uptime_seconds` (float): Server uptime
- `issues` (list): Detected issues
- `engine_availability` (str): Engine status
- `active_jobs` (int): Running jobs
- `active_sessions` (int): Active sessions

**Example:**
```python
health = evaluate_health(collector)
if health["status"] == "unhealthy":
    for issue in health["issues"]:
        print(f"⚠️ {issue}")
```

---

### `matlab_mcp.monitoring.store`

#### `MetricsStore`

Async SQLite time-series database.

**Initialization:**
```python
async def initialize(db_path: Path) -> None
```

Initialize database and create tables.

---

```python
async def insert_metrics(metrics: dict) -> None
```

Insert metrics snapshot.

---

```python
async def insert_event(event: dict) -> None
```

Insert structured event.

---

```python
async def get_latest() -> dict | None
```

Get most recent metrics snapshot.

---

```python
async def get_history(hours: int = 1) -> list[dict]
```

Get time-series metrics over period.

**Parameters:**
- `hours` (int): Hours of history to retrieve

**Returns:** List of metric dicts ordered by timestamp

---

```python
async def get_events(event_type: str | None = None, limit: int = 100) -> list[dict]
```

Get event log entries.

**Parameters:**
- `event_type` (str | None): Filter by
