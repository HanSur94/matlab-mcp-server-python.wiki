# API Reference

## Overview

The MATLAB MCP Server exposes a comprehensive set of APIs for executing MATLAB code, managing asynchronous jobs, discovering toolboxes, managing files, and monitoring server health. This reference documents all public APIs, classes, and functions organized by module.

## Architecture

```mermaid
classDiagram
    class MatlabMCPServer {
        +EnginePoolManager pool
        +JobTracker tracker
        +JobExecutor executor
        +SessionManager sessions
        +SecurityValidator security
        +MetricsCollector collector
        +create_server() FastMCP
    }
    
    class EnginePoolManager {
        +acquire() MatlabEngineWrapper
        +release(engine)
        +get_status() dict
        +health_check()
    }
    
    class JobExecutor {
        +execute(session_id, code, temp_dir) dict
        -inject_job_context()
        -build_result()
        -wait_for_completion()
    }
    
    class JobTracker {
        +create_job() Job
        +get_job(job_id) Job
        +list_jobs(session_id) List~Job~
    }
    
    class Job {
        +job_id: str
        +session_id: str
        +code: str
        +status: JobStatus
        +mark_running()
        +mark_completed()
        +mark_failed()
    }
    
    class SessionManager {
        +create_session() Session
        +get_session(session_id) Session
        +destroy_session(session_id)
    }
    
    class SecurityValidator {
        +check_code(code) list
        +sanitize_filename(name) str
    }
    
    MatlabMCPServer --> EnginePoolManager
    MatlabMCPServer --> JobTracker
    MatlabMCPServer --> JobExecutor
    MatlabMCPServer --> SessionManager
    MatlabMCPServer --> SecurityValidator
    JobExecutor --> JobTracker
    JobExecutor --> EnginePoolManager
    JobTracker --> Job
```

## Module: `matlab_mcp.server`

### `MatlabMCPServer`

Main server orchestrator class that ties together all components.

**Constructor:**
```python
MatlabMCPServer(
    config: AppConfig,
    pool: EnginePoolManager,
    tracker: JobTracker,
    executor: JobExecutor,
    sessions: SessionManager,
    security: SecurityValidator,
    collector: Optional[MetricsCollector] = None
)
```

**Methods:**

#### `create_server() -> FastMCP`
```python
async def create_server() -> FastMCP
```
- **Returns:** Configured FastMCP instance with all tools registered
- **Description:** Factory function that builds and configures a FastMCP server instance with lifespan context manager, session helpers, and all tool implementations.
- **Raises:** `ConfigError` if configuration validation fails

**Example:**
```python
from matlab_mcp.server import create_server
from matlab_mcp.config import load_config

config = load_config("config.yaml")
server = await create_server()
await server.run()
```

---

## Module: `matlab_mcp.pool`

### `MatlabEngineWrapper`

Wraps a single MATLAB engine instance with lifecycle management.

**Constructor:**
```python
MatlabEngineWrapper(
    engine_id: str,
    matlab_root: Optional[str] = None
)
```

**Properties:**

| Name | Type | Description |
|------|------|-------------|
| `engine_id` | str | Unique engine identifier |
| `state` | EngineState | Current state (STOPPED, STARTING, IDLE, BUSY) |
| `is_idle` | bool | True if engine is not busy |
| `idle_duration_seconds` | float | Seconds since last use |
| `is_alive` | bool | True if engine is responsive |

**Methods:**

#### `async start() -> None`
- **Description:** Start the MATLAB engine and initialize workspace
- **Raises:** `EngineStartError` if startup fails after timeout
- **Timeout:** Configurable via `config.pool.engine_start_timeout`

#### `async execute(code: str) -> dict`
```python
async def execute(
    code: str,
    background: bool = False,
    stdout: Optional[IO] = None,
    stderr: Optional[IO] = None
) -> Union[dict, MockFuture]
```
- **Parameters:**
  - `code` (str): MATLAB code to execute
  - `background` (bool): If True, return immediately with a future; if False, block until completion
  - `stdout` (IO, optional): Stream to capture MATLAB disp output
  - `stderr` (IO, optional): Stream to capture errors
- **Returns:** Result dict if synchronous; MockFuture if background=True
- **Raises:** `MatlabExecutionError` if code fails

#### `async health_check() -> bool`
- **Returns:** True if engine responds to a simple ping command
- **Description:** Non-blocking health verification

#### `async reset_workspace() -> None`
- **Description:** Clear all variables and restore default paths
- **MATLAB Command:** `clear all; fclose all; restoredefaultpath`

#### `async quit() -> None`
- **Description:** Gracefully terminate the engine

---

### `EnginePoolManager`

Manages a dynamic pool of MATLAB engine wrappers.

**Constructor:**
```python
EnginePoolManager(
    config: PoolConfig,
    collector: Optional[MetricsCollector] = None
)
```

**Methods:**

#### `async acquire() -> MatlabEngineWrapper`
- **Returns:** An idle engine from the pool
- **Blocking:** Will queue the request if no engines are available (up to `queue_max_size`)
- **Auto-scale:** May start additional engines up to `max_engines` if needed
- **Raises:** `NoEngineAvailable` if queue is full
- **Timeout:** Respects `engine_start_timeout`

**Example:**
```python
engine = await pool.acquire()
try:
    result = await engine.execute("x = magic(3); disp(x);")
finally:
    await pool.release(engine)
```

#### `async release(engine: MatlabEngineWrapper) -> None`
- **Parameters:**
  - `engine` (MatlabEngineWrapper): Engine to return to idle pool
- **Description:** Mark engine as available for reuse. Engine state must be IDLE.

#### `get_status() -> dict`
```python
def get_status() -> dict
```
- **Returns:** 
  ```python
  {
      "total": int,           # Total started engines
      "available": int,       # Idle and ready
      "busy": int,            # Currently executing
      "max": int              # Max allowed
  }
  ```

#### `async health_check() -> None`
- **Description:** Ping all engines, replace dead ones, scale down if needed
- **Interval:** Runs automatically every `health_check_interval` seconds

#### `async shutdown() -> None`
- **Description:** Gracefully terminate all engines

---

## Module: `matlab_mcp.jobs`

### `Job`

Dataclass representing a single execution request with lifecycle tracking.

**Fields:**

| Name | Type | Description |
|------|------|-------------|
| `job_id` | str | Unique job identifier (auto-generated UUID) |
| `session_id` | str | Associated session ID |
| `code` | str | MATLAB code to execute |
| `status` | JobStatus | Current state (PENDING, RUNNING, COMPLETED, FAILED, CANCELLED) |
| `engine_id` | Optional[str] | Assigned engine ID |
| `created_at` | float | Unix timestamp of creation |
| `started_at` | Optional[float] | Unix timestamp when execution began |
| `completed_at` | Optional[float] | Unix timestamp when execution ended |
| `result` | Optional[dict] | Result data if COMPLETED |
| `error_type` | Optional[str] | Exception class name if FAILED |
| `error_message` | Optional[str] | Exception message if FAILED |
| `future` | Optional[MockFuture] | Background execution future (async jobs) |

**Methods:**

#### `mark_running(engine_id: str) -> None`
- **Parameters:**
  - `engine_id` (str): ID of engine executing the job
- **Description:** Transition to RUNNING state and record start time

#### `mark_completed(result: dict) -> None`
- **Parameters:**
  - `result` (dict): Result data to store
- **Description:** Transition to COMPLETED state, record end time, and store result

#### `mark_failed(error_type: str, message: str) -> None`
- **Parameters:**
  - `error_type` (str): Exception class name (e.g., "MatlabExecutionError")
  - `message` (str): Exception message
- **Description:** Transition to FAILED state and record error details

#### `mark_cancelled() -> None`
- **Description:** Transition to CANCELLED state

#### `@property elapsed_seconds() -> float`
- **Returns:** Seconds elapsed since job creation (or completion if completed)

---

### `JobStatus` (Enum)

```python
class JobStatus(Enum):
    PENDING = "pending"        # Awaiting execution
    RUNNING = "running"        # Actively executing
    COMPLETED = "completed"    # Finished successfully
    FAILED = "failed"          # Execution error
    CANCELLED = "cancelled"    # User-initiated cancellation
```

---

### `JobTracker`

Thread-safe registry for managing job lifecycle and history.

**Constructor:**
```python
JobTracker(
    retention_seconds: int = 86400  # Default 24 hours
)
```

**Methods:**

#### `create_job(session_id: str, code: str) -> Job`
- **Parameters:**
  - `session_id` (str): Associated session
  - `code` (str): MATLAB code
- **Returns:** New Job with auto-generated UUID
- **Description:** Create a job in PENDING state

#### `get_job(job_id: str) -> Optional[Job]`
- **Parameters:**
  - `job_id` (str): Job ID to retrieve
- **Returns:** Job object or None if not found

#### `list_jobs(session_id: Optional[str] = None) -> list[Job]`
- **Parameters:**
  - `session_id` (str, optional): Filter by session; None returns all jobs
- **Returns:** List of Job objects matching filter

#### `has_active_jobs(session_id: str) -> bool`
- **Parameters:**
  - `session_id` (str): Session to check
- **Returns:** True if any PENDING or RUNNING jobs exist for session
- **Description:** Used for graceful session cleanup

---

### `JobExecutor`

Orchestrates the complete lifecycle of a MATLAB code execution request.

**Constructor:**
```python
JobExecutor(
    pool: EnginePoolManager,
    tracker: JobTracker,
    config: AppConfig,
    collector: Optional[MetricsCollector] = None
)
```

**Methods:**

#### `async execute(session_id: str, code: str, temp_dir: Optional[str] = None) -> dict`

Hybrid sync/async code execution with automatic promotion.

- **Parameters:**
  - `session_id` (str): Session executing the code
  - `code` (str): MATLAB code to run
  - `temp_dir` (str, optional): Session's temporary working directory
  
- **Returns:** Dictionary with keys:
  - `status` (str): "completed" or "pending"
  - `job_id` (str): Unique job identifier
  - If status=="completed": includes result fields (see below)
  - If status=="pending": includes optional `message` field
  
- **Result Fields (on sync completion):**
  ```python
  {
      "status": "completed",
      "job_id": "...",
      "text": str,                    # Captured stdout
      "variables": dict,              # Workspace variables
      "figures": list,                # Generated figures (Plotly JSON)
      "files": list,                  # Generated files
      "execution_time": float,        # Seconds
      "warnings": list,               # MATLAB warnings
      "error": Optional[str]          # Error message if failed
  }
  ```

- **Behavior:**
  1. Creates a Job in the tracker
  2. Acquires an engine from the pool
  3. Injects job context variables (`mcp_job_id`, `mcp_session_id`, etc.)
  4. Starts background execution via `engine.execute(background=True)`
  5. Waits up to `sync_timeout` seconds
  6. If completes: returns result inline (status="completed")
  7. If timeout: promotes to async and returns immediately (status="pending")
  
- **Raises:** Internal errors are caught and returned as result with `status="failed"` and `error` field

- **Example:**
```python
executor = JobExecutor(pool, tracker, config)

# Short operation (sync)
result = await executor.execute("my_session", "x = 1:10; mean(x)")
assert result["status"] == "completed"

# Long operation (async)
result = await executor.execute("my_session", "tic; for i=1:10000000, end; toc")
assert result["status"] == "pending"
job_id = result["job_id"]

# Poll for async completion
job = tracker.get_job(job_id)
while job.status == JobStatus.RUNNING:
    await asyncio.sleep(1)
    job = tracker.get_job(job_id)
    
if job.status == JobStatus.COMPLETED:
    print(f"Result: {job.result}")
```

---

## Module: `matlab_mcp.session`

### `Session`

Dataclass representing a user session with isolated workspace.

**Fields:**

| Name | Type | Description |
|------|------|-------------|
| `session_id` | str | Unique session identifier |
| `temp_dir` | str | Absolute path to session temp directory |
| `created_at` | float | Unix timestamp of creation |
| `last_activity_at` | float | Unix timestamp of last activity |

**Methods:**

#### `@property idle_seconds() -> float`
- **Returns:** Seconds since last activity

#### `touch() -> None`
- **Description:** Update `last_activity_at` to current time

---

### `SessionManager`

Manages the lifecycle of isolated user sessions.

**Constructor:**
```python
SessionManager(
    base_temp_dir: str,
    config: SessionsConfig,
    collector: Optional[MetricsCollector] = None
)
```

**Methods:**

#### `create_session() -> Session`
- **Returns:** New Session with unique ID and temp directory
- **Raises:** `MaxSessionsExceeded` if session count >= `max_sessions`
- **Side effect:** Creates session temp directory on disk

#### `get_session(session_id: str) -> Optional[Session]`
- **Parameters:**
  - `session_id` (str): Session to retrieve
- **Returns:** Session object or None

#### `destroy_session(session_id: str) -> None`
- **Parameters:**
  - `session_id` (str): Session to destroy
- **Description:** Delete session and its temp directory (recursive)
- **Side effect:** Removes directory tree from disk

#### `cleanup_expired_sessions() -> None`
- **Description:** Automatically called periodically; destroys sessions idle > `session_timeout`

---

## Module: `matlab_mcp.security`

### `SecurityValidator`

Enforces security policies on MATLAB code before execution.

**Constructor:**
```python
SecurityValidator(
    config: SecurityConfig,
    collector: Optional[MetricsCollector] = None
)
```

**Methods:**

#### `check_code(code: str) -> list[dict]`

Scans MATLAB code for security violations.

- **Parameters:**
  - `code` (str): MATLAB code to validate
  
- **Returns:** List of violation dicts (empty if valid):
  ```python
  {
      "function": str,         # Blocked function name
      "line": int,             # Line number (or -1 if unknown)
      "message": str           # Description
  }
  ```
  
- **Behavior:**
  - If `blocked_functions_enabled` is False, returns empty list
  - Strips string literals and comments before checking (prevents false positives)
  - Uses precompiled regex patterns for efficiency
  - Logs violations to collector (if enabled)
  
- **Example:**
```python
validator = SecurityValidator(config)

# Valid code
issues = validator.check_code("x = system('ls')  % OK, only in comment")
assert len(issues) == 0

# Invalid code
issues = validator.check_code("system('rm -rf /')")
assert len(issues) == 1
assert issues[0]["function"] == "system"
```

#### `sanitize_filename(filename: str) -> Optional[str]`

Sanitizes filenames to prevent path traversal attacks.

- **Parameters:**
  - `filename` (str): Filename to sanitize
  
- **Returns:** Sanitized filename or None if invalid
  
- **Rules:**
  - Rejects paths with `/` or `\`
  - Rejects `..` and `.`
  - Allows only `[a-zA-Z0-9._-]`
  - Rejects empty strings
  
- **Example:**
```python
assert validator.sanitize_filename("data.csv") == "data.csv"
assert validator.sanitize_filename("../../../etc/passwd") is None
assert validator.sanitize_filename("file (1).txt") is None  # parentheses not allowed
```

---

## Module: `matlab_mcp.output`

### `ResultFormatter`

Formats raw MATLAB execution results into structured MCP response dictionaries.

**Constructor:**
```python
ResultFormatter(config: OutputConfig)
```

**Methods:**

#### `format_result(engine: MatlabEngineWrapper, raw_result: Any, job: Job, temp_dir: Optional[str]) -> dict`

Constructs a complete result dictionary from execution outputs.

- **Parameters:**
  - `engine` (MatlabEngineWrapper): The engine that executed code
  - `raw_result` (Any): Return value from MATLAB (usually None for scripts)
  - `job` (Job): The job object with captured stdout/stderr
  - `temp_dir` (str, optional): Session temp directory for file discovery
  
- **Returns:**
  ```python
  {
      "text": str,                # Truncated/formatted stdout
      "variables": dict,          # Workspace variable summaries
      "figures": list,            # Plotly JSON figure objects
      "files": list,              # Files generated in temp_dir
      "warnings": list,           # MATLAB warnings
      "execution_time": float     # Seconds elapsed
  }
  ```
  
- **Behavior:**
  - Captures and truncates stdout (default 50KB)
  - If text exceeds `large_result_threshold`, saves to file and includes file path
  - Queries workspace with `whos` and summarizes each variable
  - Scans temp directory for generated figures (JSON) and data files
  - Converts MATLAB figures to Plotly format (if `plotly_conversion` enabled)
  - Extracts MATLAB warnings from engine output
  
- **Example:**
```python
formatter = ResultFormatter(config)
result = formatter.format_result(engine, None, job, session_temp_dir)

print(f"Output:\n{result['text']}")
print(f"Vars: {list(result['variables'].keys())}")
if result['figures']:
    print(f"Generated {len(result['figures'])} figure(s)")
```

---

## Module: `matlab_mcp.config`

### `AppConfig`

Aggregates all configuration subsystems (dataclass, validated with Pydantic).

**Fields:**

| Name | Type | Default |
|------|------|---------|
| `server` | ServerConfig | (see below) |
| `pool` | PoolConfig | (see below) |
| `execution` | ExecutionConfig | (see below) |
| `workspace` | WorkspaceConfig | (see below) |
| `output` | OutputConfig | (see below) |
| `security` | SecurityConfig | (see below) |
| `sessions` | SessionsConfig | (see below) |
| `monitoring` | MonitoringConfig | (see below) |
| `custom_tools` | Optional[str] | None |

---

### `ServerConfig`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `name` | str | `"matlab-mcp-server"` | Server display name |
| `transport` | str | `"stdio"` | `"stdio"` or `"sse"` |
| `host` | str | `"0.0.0.0"` | SSE bind address |
| `port` | int | `8765` | SSE port |
| `log_level` | str | `"info"` | Logging level |
| `drain_timeout_seconds` | int | `300` | Server shutdown timeout |
| `result_dir` | str | `"./results"` | Output directory (relative or absolute) |

---

### `PoolConfig`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `min_engines` | int | `2` | Minimum idle engines to maintain |
| `max_engines` | int | `10` | Maximum total engines |
| `scale_down_idle_timeout` | int | `900` | Seconds before scaling down excess engines |
| `engine_start_timeout` | int | `120` | Seconds to wait for engine startup |
| `health_check_interval` | int | `60` | Seconds between health checks |
| `proactive_warmup_threshold` | float | `0.8` | Utilization threshold to pre-start new engines |
| `queue_max_size` | int | `50` | Max pending requests |
| `matlab_root` | Optional[str] | None | MATLAB installation root (auto-detect if None) |

---

### `ExecutionConfig`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `sync_timeout` | int | `30` | Seconds before promoting to async |
| `max_execution_time` | int | `86400` | Max total execution time (24h) |
| `workspace_isolation` | bool | `True` | Run `clear all` between sessions |
| `engine_affinity` | bool | `False` | Sticky session-to-engine mapping |
| `temp_cleanup_on_disconnect` | bool | `True` | Delete session temp on destroy |
| `temp_dir` | str | `"/tmp"` | Base temp directory (relative or absolute) |

---

### `OutputConfig`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `plotly_conversion` | bool | `True` | Convert MATLAB figures to Plotly JSON |
| `static_image_format` | str | `"png"` | Format for static images |
| `static_image_dpi` | int | `150` | DPI for static images |
| `thumbnail_enabled` | bool | `True` | Generate thumbnails |
| `thumbnail_max_width` | int | `400` | Max thumbnail width (pixels) |
| `large_result_threshold` | int | `10000` | Chars before saving to file |
| `max_inline_text_length` | int | `50000` | Max inline result text (chars) |

---

### `SecurityConfig`

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `blocked_functions_enabled` | bool | `True` | Enable function blocklist |
| `blocked_functions` | list[str] | `["system", "unix", "dos", "!", "eval", ...]` | Blocked function names |
| `max_upload_size_mb` | int | `100` | Max file upload size |
| `require_proxy_auth` | bool | `False` | Acknowledge reverse proxy auth |

---

### `load_config(path: Optional[Path]) -> AppConfig`

Factory function to load and validate configuration.

- **Parameters:**
  - `path` (Path, optional): Path to YAML config file; None uses defaults
  
- **Returns:** Validated AppConfig instance
  
- **Behavior:**
  - Loads YAML file (if provided)
  - Applies environment variable overrides (prefix `MATLAB_MCP_`)
  - Resolves relative paths to absolute
  - Validates constraints (min_engines <= max_engines, etc.)
  
- **Raises:** `ConfigError` if validation fails
  
- **Example:**
```python
from matlab_mcp.config import load_config

# Load from file with env var overrides
config = load_config("config.yaml")

# Use defaults only
config = load_config(None)

# Env var override example (in shell):
# export MATLAB_MCP_POOL_MAX_ENGINES=20
# export MATLAB_MCP_SERVER_TRANSPORT=sse
```

---

## Module: `matlab_mcp.monitoring`

### `MetricsCollector`

Accumulates in-memory metrics and delegates persistent storage to MetricsStore.

**Constructor:**
```python
MetricsCollector(config: MonitoringConfig)
```

**Methods:**

#### `record_event(event_type: str, details: dict) -> None`

Log a named event with metadata (fire-and-forget).

- **Parameters:**
  - `event_type` (str): Event category (e.g., "job_completed", "session_created")
  - `details` (dict): Event-specific metadata
  
- **Supported events:**
  - `"job_completed"`: `{job_id, execution_ms, code, output}`
  - `"job_failed"`: `{job_id, code, error}`
  - `"session_created"`: `{session_id_short}`
  - `"blocked_function"`: `{function}`
  - `"health_check_fail"`: `{engine_id}`
  
- **Side effect:** Increments relevant counters; async write to store

#### `get_counters() -> dict`

- **Returns:**
  ```python
  {
      "completed_total": int,
      "failed_total": int,
      "cancelled_total": int,
      "total_created_sessions": int,
      "error_total": int,
      "blocked_attempts": int,
      "health_check_failures": int
  }
  ```

#### `get_execution_stats() -> dict`

- **Returns:**
  ```python
  {
      "avg_execution_ms": float,
      "p95_execution_ms": float
  }
  ```

#### `get_current_snapshot() -> dict`

Complete metrics snapshot matching dashboard schema:

- **Returns:**
  ```python
  {
      "timestamp": str,               # ISO 8601
      "pool": {
          "total": int,
          "available": int,
          "busy": int,
          "max": int,
          "utilization_pct": float
      },
      "jobs": {
          "active": int,
          "completed_total": int,
          "failed_total": int,
          "avg_execution_ms": float
      },
      "sessions": {
          "active": int,
          "total_created": int
      },
      "errors": {
          "total": int,
          "blocked_attempts": int
      },
      "system": {
          "uptime_seconds": float,
          "memory_mb": Optional[float],
          "cpu_percent": Optional[float]
      }
  }
  ```

#### `async sample_once() -> None`

- **Description:** Sample pool, tracker, sessions, and system metrics once; write to store
- **Called by:** Periodic sampling task (if monitoring enabled)

---

### `MetricsStore`

Async SQLite-based persistent metrics storage.

**Constructor:**
```python
MetricsStore(db_path: str)
```

**Methods:**

#### `async initialize() -> None`
- **Description:** Create database and tables if not exist

#### `async insert_metric(category: str, metric_name: str, value: Any, timestamp: Optional[str] = None) -> None`
- **Parameters:**
  - `category` (str): Category namespace (e.g., "pool", "system")
  - `metric_name` (str): Metric name (e.g., "total_engines")
  - `value` (Any): Numeric or string value
  - `timestamp` (str, optional): ISO 8601 string; defaults to now
- **Side effect:** Error-tolerant; logs on failure instead of raising

#### `async record_event(event_type: str, details: dict) -> None`
- **Parameters:**
  - `event_type` (str): Event type
  - `details` (dict): JSON-serializable details
- **Side effect:** Persists to events table

#### `async get_latest(count: int = 1000) -> dict`
- **Returns:** Latest metrics snapshot

#### `async get_history(metric_path: str, hours: int = 24) -> list[dict]`
- **Parameters:**
  - `metric_path` (str): Path like "pool.total_engines"
  - `hours` (int): Lookback window
- **Returns:** Time-series data points

#### `async get_events(event_type: Optional[str] = None, limit: int = 100) -> list[dict]`
- **Parameters:**
  - `event_type` (str, optional): Filter by type; None returns all
  - `limit` (int): Max rows returned
- **Returns:** Recent events

#### `async close() -> None`
- **Description:** Close database connection

---

## Module: `matlab_mcp.tools.core`

### `execute_code_impl(code: str, session_id: str, temp_dir: str, executor: JobExecutor, security: SecurityValidator) -> dict`

Execute MATLAB code with security validation.

- **Parameters:**
  - `code` (str): MATLAB code to execute
  - `session_id` (str): Associated session
  - `temp_dir` (str): Session temp directory
  - `executor` (JobExecutor): Executor instance
  - `security` (SecurityValidator): Security validator
  
- **Returns:** MCP tool response dict
  ```python
  {
      "status": "ok" | "error",
      "job_id": str,              # if status=="ok"
      "output": str,              # if status=="ok" and sync
      ...                          # if status=="ok" and sync, result fields
      "message": str              # if status=="error"
  }
  ```
  
- **Behavior:**
  1. Validate code with `security.check_code()`
  2. If blocked: return error response without creating job
  3. Execute via executor (may be sync or promoted to async)
  4. Return result or job_id

---

### `check_code_impl(code: str, temp_dir: str) -> dict`

Lint MATLAB code using `checkcode`/`mlint`.

- **Parameters:**
  - `code` (str): MATLAB code to check
  - `temp_dir` (str): Session temp directory
  
- **Returns:**
  ```python
  {
      "status": "ok",
      "issues": [
          {
              "line": int,
              "column": int,
              "message": str,
              "severity": "error" | "warning"
          }
      ],
      "summary": str              # e.g., "2 warning(s), 0 error(s)"
  }
  ```

---

### `get_workspace_impl(executor: JobExecutor, session_id: str) -> dict`

Retrieve current workspace variables via MATLAB `whos`.

- **Parameters:**
  - `executor` (JobExecutor): Executor instance
  - `session_id` (str): Associated session
  
- **Returns:** Same format as `execute_code_impl` (runs `whos` command internally)

---

## Module: `matlab_mcp.tools.jobs`

### `
