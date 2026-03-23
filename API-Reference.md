# API Reference

This document provides a comprehensive reference for all public APIs, classes, and functions exposed by the MATLAB MCP Server.

## Architecture Overview

```mermaid
graph TB
    subgraph Client["Client Layer"]
        Agent["AI Agent<br/>(Claude, Cursor, etc.)"]
    end
    
    subgraph MCP["MCP Protocol Layer"]
        MCPServer["FastMCP Server<br/>(stdio/SSE)"]
    end
    
    subgraph Core["Core Server Components"]
        JobTracker["Job Tracker<br/>(lifecycle mgmt)"]
        EnginePool["Engine Pool Manager<br/>(dynamic scaling)"]
        JobExecutor["Job Executor<br/>(sync/async)"]
        SessionMgr["Session Manager<br/>(isolation)"]
        Security["Security Validator<br/>(blocklist)"]
    end
    
    subgraph Output["Output Processing"]
        ResultFormatter["Result Formatter<br/>(truncation, sizing)"]
        PlotlyConverter["Plotly Converter<br/>(MATLAB→interactive)"]
        Thumbnail["Thumbnail Generator<br/>(image resizing)"]
    end
    
    subgraph MATLAB["MATLAB Layer"]
        EngineInst["MATLAB Engine Instance<br/>(code execution)"]
    end
    
    subgraph Monitoring["Monitoring & Health"]
        Collector["Metrics Collector<br/>(stats & events)"]
        HealthEval["Health Evaluator<br/>(status assessment)"]
        MetricsStore["Metrics Store<br/>(SQLite persistence)"]
    end
    
    Agent -->|MCP Tools| MCPServer
    MCPServer -->|routes calls| JobTracker
    MCPServer -->|acquires engines| EnginePool
    MCPServer -->|manages sessions| SessionMgr
    MCPServer -->|validates code| Security
    JobExecutor -->|creates/updates| JobTracker
    JobExecutor -->|requests engines| EnginePool
    EnginePool -->|manages| EngineInst
    EngineInst -->|executes MATLAB| Core
    Core -->|formats output| ResultFormatter
    ResultFormatter -->|converts plots| PlotlyConverter
    ResultFormatter -->|generates thumbnails| Thumbnail
    MCPServer -->|records metrics| Collector
    Collector -->|stores data| MetricsStore
    Collector -->|evaluates| HealthEval
```

---

## Module: Configuration System (`matlab_mcp.config`)

### Class: `AppConfig`

Top-level application configuration that aggregates all sub-configurations and applies environment variable overrides.

**Signature:**
```python
class AppConfig(BaseModel):
    server: ServerConfig
    pool: PoolConfig
    execution: ExecutionConfig
    workspace: WorkspaceConfig
    toolboxes: ToolboxesConfig
    custom_tools: CustomToolsConfig
    security: SecurityConfig
    code_checker: CodeCheckerConfig
    output: OutputConfig
    sessions: SessionsConfig
    monitoring: MonitoringConfig
```

**Methods:**

#### `resolve_paths(base_dir: Path) -> None`
Resolve all relative filesystem paths to absolute paths relative to `base_dir`.

**Parameters:**
- `base_dir` (Path): Base directory for resolving relative paths

**Returns:** None

**Raises:** `ValueError` if pool constraints are invalid (min_engines > max_engines)

**Example:**
```python
from matlab_mcp.config import load_config
from pathlib import Path

config = load_config(Path("./config.yaml"))
# All paths are now absolute
print(config.execution.temp_dir)  # /home/user/project/temp
```

### Function: `load_config(config_path: Optional[Path]) -> AppConfig`

Load configuration from YAML file with environment variable overrides.

**Signature:**
```python
def load_config(config_path: Optional[Path]) -> AppConfig
```

**Parameters:**
- `config_path` (Optional[Path]): Path to YAML config file. If None, uses defaults.

**Returns:** `AppConfig` - Fully configured application instance

**Environment Variable Overrides:**
- Prefix: `MATLAB_MCP_`
- Format: `MATLAB_MCP_<SECTION>_<KEY>` (case-insensitive, underscores for nesting)
- Example: `MATLAB_MCP_POOL_MAX_ENGINES=15` sets `pool.max_engines`

**Example:**
```python
import os
from matlab_mcp.config import load_config

os.environ["MATLAB_MCP_POOL_MAX_ENGINES"] = "20"
config = load_config(None)
assert config.pool.max_engines == 20
```

### Class: `ServerConfig`

General server settings including transport mode and logging.

**Attributes:**
| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `name` | str | `"matlab-mcp-server"` | Server name |
| `transport` | Literal["stdio", "sse"] | `"stdio"` | Protocol transport mode |
| `host` | str | `"0.0.0.0"` | Bind address for SSE |
| `port` | int | `8765` | Bind port for SSE |
| `log_level` | Literal["debug", "info", "warning", "error"] | `"info"` | Logging level |
| `log_file` | str | `"./logs/server.log"` | Log file path |
| `result_dir` | str | `"./results"` | Directory for storing results |
| `drain_timeout_seconds` | int | `300` | Timeout for cleanup on shutdown |

### Class: `PoolConfig`

MATLAB engine pool configuration with auto-scaling parameters.

**Attributes:**
| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `min_engines` | int | `2` | Minimum engine instances |
| `max_engines` | int | `10` | Maximum engine instances |
| `scale_down_idle_timeout` | int | `900` | Seconds before scaling down idle engines |
| `engine_start_timeout` | int | `120` | Max seconds to wait for engine startup |
| `health_check_interval` | int | `60` | Seconds between health checks |
| `proactive_warmup_threshold` | float | `0.8` | Utilization threshold for proactive warmup (0.0–1.0) |
| `queue_max_size` | int | `50` | Max pending acquire requests |
| `matlab_root` | Optional[str] | `None` | Custom MATLAB installation path |

### Class: `ExecutionConfig`

Code execution timeouts and workspace isolation settings.

**Attributes:**
| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `sync_timeout` | int | `30` | Seconds before promoting to async (0 = always async) |
| `max_execution_time` | int | `86400` | Absolute timeout for any job (seconds) |
| `workspace_isolation` | bool | `True` | Clear workspace between sessions |
| `engine_affinity` | bool | `False` | Pin sessions to same engine |
| `temp_dir` | str | `"./temp"` | Session temp directory root |
| `temp_cleanup_on_disconnect` | bool | `True` | Delete temp files when session ends |

### Class: `SecurityConfig`

Security controls for blocking dangerous MATLAB functions.

**Attributes:**
| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `blocked_functions_enabled` | bool | `True` | Enable function blocklist |
| `blocked_functions` | List[str] | `["system", "unix", "dos", "!", ...]` | Blocked MATLAB functions |
| `max_upload_size_mb` | int | `100` | Maximum file upload size (MB) |
| `require_proxy_auth` | bool | `False` | Acknowledge reverse proxy auth setup |

**Default Blocked Functions:**
`system`, `unix`, `dos`, `!`, `eval`, `feval`, `evalc`, `evalin`, `assignin`, `perl`, `python`

### Class: `OutputConfig`

Output formatting and visualization conversion.

**Attributes:**
| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `plotly_conversion` | bool | `True` | Convert MATLAB plots to Plotly JSON |
| `static_image_format` | Literal["png", "jpg", "svg"] | `"png"` | Static image export format |
| `static_image_dpi` | int | `150` | DPI for static images |
| `thumbnail_enabled` | bool | `True` | Generate image thumbnails |
| `thumbnail_max_width` | int | `400` | Thumbnail max width (px) |
| `large_result_threshold` | int | `10000` | Bytes before flagging as "large" |
| `max_inline_text_length` | int | `50000` | Max inline text response (bytes) |

### Class: `SessionsConfig`

Session lifecycle and job retention.

**Attributes:**
| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `max_sessions` | int | `50` | Maximum concurrent sessions |
| `session_timeout` | int | `3600` | Idle timeout (seconds) |
| `job_retention_seconds` | int | `86400` | Keep job metadata for (seconds) |

### Class: `MonitoringConfig`

Monitoring subsystem settings.

**Attributes:**
| Attribute | Type | Default | Description |
|-----------|------|---------|-------------|
| `enabled` | bool | `True` | Enable metrics collection |
| `sample_interval` | int | `10` | Sampling interval (seconds) |
| `retention_days` | int | `7` | Metrics retention (days) |
| `db_path` | str | `"./monitoring/metrics.db"` | SQLite database path |
| `dashboard_enabled` | bool | `True` | Enable HTTP dashboard |
| `http_port` | int | `8766` | Dashboard HTTP port |

---

## Module: Job Management (`matlab_mcp.jobs`)

### Enum: `JobStatus`

Job execution status.

**Values:**
```python
PENDING = "pending"          # Created, waiting to run
RUNNING = "running"          # Executing
COMPLETED = "completed"      # Finished successfully
FAILED = "failed"            # Finished with error
CANCELLED = "cancelled"      # Cancelled by user
```

### Class: `Job`

Represents a single MATLAB code execution request.

**Attributes:**
| Attribute | Type | Description |
|-----------|------|-------------|
| `job_id` | str | Unique job identifier (auto-generated UUID) |
| `session_id` | str | Parent session ID |
| `code` | str | MATLAB code to execute |
| `status` | JobStatus | Current execution status |
| `created_at` | float | Creation timestamp (seconds since epoch) |
| `started_at` | Optional[float] | Execution start timestamp |
| `completed_at` | Optional[float] | Completion timestamp |
| `engine_id` | Optional[str] | Engine instance ID (when acquired) |
| `result` | Optional[dict] | Result dict (on completion) |
| `error_type` | Optional[str] | Exception type (on failure) |
| `error_message` | Optional[str] | Error message (on failure) |
| `future` | Optional[MockFuture] | Async execution future |

**Methods:**

#### `mark_running(engine_id: str) -> None`
Transition job to RUNNING state.

**Parameters:**
- `engine_id` (str): ID of acquired engine

**Returns:** None

#### `mark_completed(result: dict) -> None`
Transition job to COMPLETED state.

**Parameters:**
- `result` (dict): Execution result

**Returns:** None

#### `mark_failed(error_type: str, message: str) -> None`
Transition job to FAILED state.

**Parameters:**
- `error_type` (str): Exception class name
- `message` (str): Error message

**Returns:** None

#### `mark_cancelled() -> None`
Transition job to CANCELLED state.

**Returns:** None

### Class: `JobTracker`

Thread-safe registry of all jobs (active and historical).

**Methods:**

#### `create_job(session_id: str, code: str) -> Job`
Create a new job in PENDING state.

**Parameters:**
- `session_id` (str): Parent session ID
- `code` (str): MATLAB code to execute

**Returns:** `Job` - New job instance

**Example:**
```python
from matlab_mcp.jobs.tracker import JobTracker

tracker = JobTracker()
job = tracker.create_job("session-1", "x = 1:10;")
print(job.job_id)  # e.g., "d4c9f2a0-..."
print(job.status)  # JobStatus.PENDING
```

#### `get_job(job_id: str) -> Optional[Job]`
Retrieve a job by ID.

**Parameters:**
- `job_id` (str): Job ID

**Returns:** `Optional[Job]` - Job instance or None

#### `list_jobs(session_id: Optional[str] = None) -> List[Job]`
List all jobs, optionally filtered by session.

**Parameters:**
- `session_id` (Optional[str]): Filter by session ID

**Returns:** `List[Job]` - Matching jobs

#### `prune_old_jobs(retention_seconds: int) -> int`
Remove terminal jobs older than retention period.

**Parameters:**
- `retention_seconds` (int): Age threshold in seconds

**Returns:** `int` - Number of pruned jobs

### Class: `JobExecutor`

Orchestrates MATLAB code execution with hybrid sync/async semantics.

**Signature:**
```python
class JobExecutor:
    def __init__(
        self,
        pool: EnginePoolManager,
        tracker: JobTracker,
        config: AppConfig,
        collector: Optional[MetricsCollector] = None,
    ) -> None
```

**Parameters:**
- `pool`: Engine pool manager
- `tracker`: Job tracker instance
- `config`: Application configuration
- `collector`: Optional metrics collector for event recording

**Methods:**

#### `async execute(session_id: str, code: str, temp_dir: Optional[str] = None) -> dict`

Execute MATLAB code with automatic sync→async promotion.

**Signature:**
```python
async def execute(
    self,
    session_id: str,
    code: str,
    temp_dir: Optional[str] = None,
) -> dict
```

**Parameters:**
- `session_id` (str): Session ID
- `code` (str): MATLAB code to execute
- `temp_dir` (Optional[str]): Session temp directory

**Returns:** `dict` with keys:
- `status` ("completed" | "pending" | "failed")
- `job_id` (str): Job ID
- `text` (str): Output text (if completed)
- `error` (dict): Error details (if failed)

**Behavior:**
1. Creates job in PENDING state
2. Acquires engine from pool
3. Injects `MCP_JOB_ID` and `MCP_TEMP_DIR` into workspace
4. Starts code execution in background
5. Waits up to `sync_timeout` seconds
   - If completes: returns `status="completed"` with result
   - If times out: returns `status="pending"` with job_id
6. On error: returns `status="failed"` with error details

**Raises:** None (errors are wrapped in result dict)

**Example:**
```python
from matlab_mcp.jobs.executor import JobExecutor

executor = JobExecutor(pool, tracker, config)

# Sync execution (completes within timeout)
result = await executor.execute("s-1", "x = 1:10; mean(x)")
assert result["status"] == "completed"
print(result["text"])  # "ans = 5.5"

# Async execution (long-running job)
result = await executor.execute("s-1", "for i=1:1e6, x(i)=i; end")
assert result["status"] == "pending"
print(result["job_id"])  # "abc123-def456"
```

---

## Module: Engine Pool (`matlab_mcp.pool`)

### Enum: `EngineState`

Engine lifecycle state.

**Values:**
```python
STOPPED = "stopped"           # Not initialized
STARTING = "starting"         # Initialization in progress
IDLE = "idle"                 # Ready for use
BUSY = "busy"                 # Executing code
```

### Class: `MatlabEngineWrapper`

Wraps a single MATLAB engine instance with lifecycle management.

**Methods:**

#### `mark_busy() -> None`
Transition to BUSY state.

#### `mark_idle() -> None`
Transition to IDLE state.

#### `is_alive() -> bool`
Check if engine is alive (responds to trivial eval).

**Returns:** `bool` - True if engine is responsive

#### `async start() -> bool`
Initialize the MATLAB engine.

**Returns:** `bool` - True on success

**Raises:** `RuntimeError` on timeout or failure

#### `async stop() -> None`
Terminate the MATLAB engine.

#### `async execute(code: str) -> Any`
Execute MATLAB code synchronously.

**Parameters:**
- `code` (str): MATLAB code

**Returns:** `Any` - Code output

**Raises:** `MatlabExecutionError` on code error

#### `async execute_background(code: str) -> Future`
Execute MATLAB code asynchronously.

**Parameters:**
- `code` (str): MATLAB code

**Returns:** `Future` - Returns `concurrent.futures.Future`

#### `reset_workspace() -> None`
Clear workspace: `clear all`, restore default paths, re-run startup commands.

### Class: `EnginePoolManager`

Manages a dynamic pool of MATLAB engines with auto-scaling.

**Signature:**
```python
class EnginePoolManager:
    def __init__(
        self,
        config: PoolConfig,
        workspace_config: WorkspaceConfig,
        collector: Optional[MetricsCollector] = None,
    ) -> None
```

**Parameters:**
- `config`: Pool configuration
- `workspace_config`: Workspace setup settings
- `collector`: Optional metrics collector

**Methods:**

#### `async acquire() -> MatlabEngineWrapper`

Acquire an engine from the pool.

**Returns:** `MatlabEngineWrapper` - Available engine

**Behavior:**
- Returns idle engine if available
- Scales up (creates new engine) if below max_engines
- Queues request if at capacity
- Waits up to `engine_start_timeout` for new engine to start

**Raises:** `TimeoutError` if no engine becomes available

**Example:**
```python
pool = EnginePoolManager(config.pool, config.workspace)
engine = await pool.acquire()
try:
    result = engine.execute("x = 1:10;")
finally:
    await pool.release(engine)
```

#### `async release(engine: MatlabEngineWrapper) -> None`

Return an engine to the pool.

**Parameters:**
- `engine`: Engine to release

**Returns:** None

#### `async shutdown() -> None`

Stop all engines and shut down the pool.

**Returns:** None

#### `get_status() -> dict`

Get current pool status.

**Returns:** `dict` with keys:
- `total_engines` (int)
- `available` (int)
- `busy` (int)
- `max_engines` (int)
- `queue_size` (int)
- `utilization_pct` (float): (busy / total) * 100

**Example:**
```python
status = pool.get_status()
print(f"Utilization: {status['utilization_pct']:.1f}%")
```

---

## Module: Security (`matlab_mcp.security`)

### Exception: `BlockedFunctionError`

Raised when code contains a blocked MATLAB function.

**Signature:**
```python
class BlockedFunctionError(Exception):
    pass
```

### Class: `SecurityValidator`

Validates MATLAB code against security policies.

**Signature:**
```python
class SecurityValidator:
    def __init__(self, config: SecurityConfig) -> None
```

**Parameters:**
- `config`: Security configuration

**Methods:**

#### `check_code(code: str) -> None`

Check if code contains blocked functions.

**Parameters:**
- `code` (str): MATLAB code to check

**Returns:** None

**Raises:** `BlockedFunctionError` if blocked function detected

**Behavior:**
- Strips string literals and comments before checking
- Uses regex patterns with word boundaries
- Supports function call syntax: `func()` and command syntax: `func arg`

**Example:**
```python
from matlab_mcp.security.validator import SecurityValidator
from matlab_mcp.config import SecurityConfig

validator = SecurityValidator(SecurityConfig())

# Raises BlockedFunctionError
validator.check_code("system('rm -rf /')")

# Passes (string literal)
validator.check_code("msg = 'call system function';")

# Passes (comment)
validator.check_code("% system('cmd') - commented out")
```

#### `sanitize_filename(filename: str) -> Optional[dict]`

Validate and sanitize a filename.

**Parameters:**
- `filename` (str): Filename to validate

**Returns:** `Optional[dict]` - None if valid, or error dict if invalid

**Validation:**
- Rejects path traversal: `..`, `./`, `\`
- Allows only alphanumeric, dot, dash, underscore
- Maximum 255 characters
- Not empty or just whitespace

**Example:**
```python
# Returns None (valid)
validator.sanitize_filename("mydata.mat")

# Returns error dict
result = validator.sanitize_filename("../../etc/passwd")
assert result is not None
assert result["status"] == "failed"
```

---

## Module: Sessions (`matlab_mcp.session`)

### Class: `Session`

Represents a user session with temporary workspace.

**Attributes:**
| Attribute | Type | Description |
|-----------|------|-------------|
| `session_id` | str | Unique session identifier |
| `temp_dir` | str | Session temporary directory |
| `created_at` | float | Creation timestamp |
| `last_accessed_at` | float | Last access timestamp |

**Methods:**

#### `touch() -> None`
Update last access timestamp (for idle timeout tracking).

### Class: `SessionManager`

Manages session lifecycle and temporary directories.

**Signature:**
```python
class SessionManager:
    def __init__(self, config: Optional[SessionsConfig]) -> None
```

**Parameters:**
- `config`: Sessions configuration (uses defaults if None)

**Methods:**

#### `create_session() -> Session`

Create a new session.

**Returns:** `Session` - New session instance

**Raises:** `RuntimeError` if max_sessions exceeded

**Example:**
```python
manager = SessionManager(config.sessions)
session = manager.create_session()
print(session.session_id)   # e.g., "sess-abc123"
print(session.temp_dir)      # e.g., "/tmp/matlab-mcp/sess-abc123"
```

#### `get_session(session_id: str) -> Optional[Session]`

Retrieve a session by ID.

**Parameters:**
- `session_id` (str): Session ID

**Returns:** `Optional[Session]` - Session or None

#### `destroy_session(session_id: str) -> bool`

Delete a session and its temporary directory.

**Parameters:**
- `session_id` (str): Session ID

**Returns:** `bool` - True if destroyed, False if not found

#### `list_active_sessions() -> List[Session]`

List all non-expired sessions.

**Returns:** `List[Session]` - Active sessions

#### `cleanup_expired_sessions() -> int`

Remove sessions exceeding idle timeout.

**Returns:** `int` - Number of cleaned sessions

---

## Module: Output Formatting (`matlab_mcp.output`)

### Class: `ResultFormatter`

Structures MATLAB execution results for MCP responses.

**Signature:**
```python
class ResultFormatter:
    def __init__(self, config: OutputConfig) -> None
```

**Parameters:**
- `config`: Output configuration

**Methods:**

#### `format_text(text: str) -> dict`

Format text output with truncation if needed.

**Parameters:**
- `text` (str): Output text

**Returns:** `dict` with keys:
- `text` (str): Formatted text (possibly truncated)
- `truncated` (bool): True if text was truncated
- `file` (Optional[str]): Path to full text file (if saved)

**Example:**
```python
from matlab_mcp.output.formatter import ResultFormatter
from matlab_mcp.config import OutputConfig

formatter = ResultFormatter(OutputConfig(max_inline_text_length=1000))

large_output = "x" * 10000
result = formatter.format_text(large_output)
assert result["truncated"] is True
assert len(result["text"]) <= 1000
```

#### `format_variables(variables: dict) -> dict`

Summarize workspace variables.

**Parameters:**
- `variables` (dict): Variable name → value mapping

**Returns:** `dict` - Variable summaries with type/size info

**Example:**
```python
result = formatter.format_variables({
    "x": [1, 2, 3],
    "msg": "hello",
    "matrix": [[1, 2], [3, 4]],
})
# result = {
#     "x": {"type": "list", "size": 3},
#     "msg": {"type": "str", "value": "hello"},
#     "matrix": {"type": "list", "size": 2},
# }
```

#### `success(result: Any, job_id: str) -> dict`

Build a success response dict.

**Parameters:**
- `result` (Any): Execution result
- `job_id` (str): Job ID

**Returns:** `dict` - Formatted response

#### `error(error: Exception, job_id: str) -> dict`

Build an error response dict.

**Parameters:**
- `error` (Exception): Exception that occurred
- `job_id` (str): Job ID

**Returns:** `dict` - Error response with traceback

---

## Module: Monitoring (`matlab_mcp.monitoring`)

### Class: `MetricsCollector`

Gathers execution metrics in memory with async event recording.

**Signature:**
```python
class MetricsCollector:
    def __init__(
        self,
        store: Optional[MetricsStore] = None,
    ) -> None
```

**Parameters:**
- `store`: Optional async SQLite metrics store

**Methods:**

#### `record_event(event_type: str, data: dict) -> None`

Record an event asynchronously.

**Parameters:**
- `event_type` (str): Event type (e.g., "job_completed", "job_failed")
- `data` (dict): Event data

**Returns:** None

**Event Types:**
- `job_completed`: Job finished successfully
- `job_failed`: Job failed with error
- `session_created`: New session opened
- `session_destroyed`: Session closed
- `blocked_attempt`: Security blocklist triggered
- `health_failure`: Health check failed

**Example:**
```python
collector.record_event("job_completed", {
    "job_id": "abc123",
    "execution_ms": 150,
    "code": "x = 1:10;",
})
```

#### `record_execution(
    execution_time_ms: float,
    success: bool,
) -> None`

Record code execution timing.

**Parameters:**
- `execution_time_ms` (float): Execution time in milliseconds
- `success` (bool): True if successful

**Returns:** None

#### `get_snapshot() -> dict`

Get current metrics snapshot.

**Returns:** `dict` with keys:
- `jobs_completed` (int)
- `jobs_failed` (int)
- `avg_execution_ms` (float)
- `p95_execution_ms` (float)
- `p99_execution_ms` (float)
- `uptime_seconds` (float)

**Example:**
```python
snapshot = collector.get_snapshot()
print(f"Average execution: {snapshot['avg_execution_ms']:.1f}ms")
print(f"P95: {snapshot['p95_execution_ms']:.1f}ms")
```

### Function: `evaluate_health(
    pool: EnginePoolManager,
    tracker: JobTracker,
    sessions: SessionManager,
    collector: Optional[MetricsCollector],
) -> dict`

Assess overall server health.

**Signature:**
```python
def evaluate_health(
    pool: EnginePoolManager,
    tracker: JobTracker,
    sessions: SessionManager,
    collector: Optional[MetricsCollector],
) -> dict
```

**Parameters:**
- `pool`: Engine pool manager
- `tracker`: Job tracker
- `sessions`: Session manager
- `collector`: Optional metrics collector

**Returns:** `dict` with keys:
- `status` ("healthy" | "degraded" | "unhealthy")
- `uptime_seconds` (float)
- `issues` (List[str]): List of detected issues
- `pool` (dict): Pool status
- `jobs` (dict): Job counts
- `sessions` (dict): Session counts

**Status Logic:**
- **Healthy**: < 80% pool utilization, no recent errors
- **Degraded**: 80–95% utilization OR recent errors
- **Unhealthy**: > 95% utilization OR > 10% error rate OR queue overflow

**Example:**
```python
from matlab_mcp.monitoring.health import evaluate_health

health = evaluate_health(pool, tracker, sessions, collector)
if health["status"] == "unhealthy":
    print("Issues detected:")
    for issue in health["issues"]:
        print(f"  - {issue}")
```

### Class: `MetricsStore`

Async SQLite persistence for metrics and events.

**Signature:**
```python
class MetricsStore:
    async def __init__(self, db_path: str) -> None
```

**Parameters:**
- `db_path` (str): Path to SQLite database file

**Methods:**

#### `async initialize() -> None`

Create tables and indexes.

**Returns:** None

#### `async close() -> None`

Close database connection.

**Returns:** None

#### `async insert_metrics(metrics: dict) -> None`

Insert a metrics snapshot.

**Parameters:**
- `metrics` (dict): Metrics data

**Returns:** None

#### `async insert_event(event_type: str, data: dict) -> None`

Insert an event record.

**Parameters:**
- `event_type` (str): Event type
- `data` (dict): Event data

**Returns:** None

#### `async get_latest(limit: int = 100) -> List[dict]`

Retrieve recent metrics/events.

**Parameters:**
- `limit` (int): Maximum records to return

**Returns:** `List[dict]` - Records in chronological order

---

## Module: Main Server (`matlab_mcp.server`)

### Class: `MatlabMCPServer`

Orchestrates all server components and manages lifespan.

**Signature:**
```python
class MatlabMCPServer:
    def __init__(self, config: AppConfig) -> None
```

**Parameters:**
- `config`: Application configuration

**Attributes:**
| Attribute | Type | Description |
|-----------|------|-------------|
| `config` | AppConfig | Application configuration |
| `pool` | EnginePoolManager | Engine pool manager |
| `tracker` | JobTracker | Job tracker |
| `executor` | JobExecutor | Job executor |
| `sessions` | SessionManager | Session manager |
| `security` | SecurityValidator | Security validator |
| `collector` | Optional[MetricsCollector] | Metrics collector (if enabled) |
| `store` | Optional[MetricsStore] | Metrics store (if enabled) |

### Function: `create_
