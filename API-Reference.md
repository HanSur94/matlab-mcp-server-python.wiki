# API Reference

This page documents all public APIs, classes, and functions exposed by the MATLAB MCP Server across JavaScript, MATLAB/Objective-C, and Python implementations.

## Architecture Overview

```mermaid
classDiagram
    class MatlabMCPServer {
        -pool: EnginePoolManager
        -tracker: JobTracker
        -executor: JobExecutor
        -sessions: SessionManager
        -security: SecurityValidator
        -formatter: ResultFormatter
        -config: AppConfig
        +execute_code_impl(code: str) dict
        +check_code_impl(code: str) dict
        +get_workspace_impl() dict
        +execute_code_impl_with_hitl(code: str, ctx: Context) dict
    }
    
    class EnginePoolManager {
        -engines: list[MatlabEngineWrapper]
        -queue: asyncio.Queue
        +acquire() MatlabEngineWrapper
        +release(engine: MatlabEngineWrapper)
        +get_status() dict
        +shutdown()
    }
    
    class MatlabEngineWrapper {
        -engine: matlab.engine.MatlabEngine
        -state: EngineState
        -workspace: dict
        +eval(code: str, background: bool = False)
        +health_check()
        +clear_workspace()
    }
    
    class JobExecutor {
        -pool: EnginePoolManager
        -tracker: JobTracker
        -config: AppConfig
        +execute(session_id: str, code: str, temp_dir: str) Job
        -inject_job_context(engine, job, temp_dir)
        -safe_serialize(value) JSON
        -build_result(engine, job) dict
    }
    
    class JobTracker {
        -jobs: dict[str, Job]
        +create_job(session_id: str, code: str) Job
        +get_job(job_id: str) Job | None
        +list_jobs(session_id: str) list[Job]
        +prune(retention_seconds: int)
    }
    
    class SessionManager {
        -sessions: dict[str, Session]
        +create_session(session_id: str | None) Session
        +get_session(session_id: str) Session | None
        +get_or_create_default() Session
        +cleanup_idle_sessions()
    }
    
    class SecurityValidator {
        -blocked_functions: set[str]
        -enabled: bool
        +check_code(code: str) None | BlockedFunctionError
        +sanitize_filename(filename: str) str
    }
    
    class ResultFormatter {
        -max_inline_text_length: int
        +format_result(output: str, variables: dict, figures: list, files: list) dict
        -truncate_text(text: str) dict
        -summarize_variable(name: str, value: Any) dict
    }
    
    class BearerAuthMiddleware {
        -token: str | None
        +__call__(scope, receive, send) ASGI
    }
    
    class HITLConfig {
        -enabled: bool
        -protected_functions: set[str]
        -protect_file_ops: bool
        -all_execute: bool
    }
    
    MatlabMCPServer --> EnginePoolManager
    MatlabMCPServer --> JobExecutor
    MatlabMCPServer --> JobTracker
    MatlabMCPServer --> SessionManager
    MatlabMCPServer --> SecurityValidator
    MatlabMCPServer --> ResultFormatter
    MatlabMCPServer --> HITLConfig
    JobExecutor --> EnginePoolManager
    JobExecutor --> JobTracker
    EnginePoolManager --> MatlabEngineWrapper
```

---

## Python API

### Core Server Module (`src/matlab_mcp/server.py`)

#### Class: `MatlabMCPServer`

Main MCP server class that orchestrates all components and exposes MCP tools.

```python
class MatlabMCPServer:
    def __init__(self, config: AppConfig) -> None
```

**Parameters:**
- `config` (`AppConfig`): Complete application configuration including server, pool, execution, security, and monitoring settings

**Attributes:**
- `pool` (`EnginePoolManager`): Engine pooling and lifecycle management
- `tracker` (`JobTracker`): Job tracking and status polling
- `executor` (`JobExecutor`): Job execution orchestration
- `sessions` (`SessionManager`): Session and workspace management
- `security` (`SecurityValidator`): Code and filename security validation
- `formatter` (`ResultFormatter`): Result formatting and output structuring
- `config` (`AppConfig`): Runtime configuration

**Example:**
```python
from matlab_mcp.config import load_config
from matlab_mcp.server import MatlabMCPServer

config = load_config("config.yaml")
server = MatlabMCPServer(config)
```

**Exceptions:**
- Raises `ValueError` if config validation fails or required components cannot initialize

---

#### Function: `main()`

CLI entry point for the server with argument parsing and transport selection.

```python
def main() -> None
```

**Parameters:** None (reads from `sys.argv`)

**CLI Arguments:**
- `--config PATH`: Path to YAML configuration file (default: `config.yaml`)
- `--transport {stdio,sse,streamablehttp}`: Override transport (default: from config)
- `--generate-token`: Generate and print a 64-character hex bearer token, then exit

**Behavior:**
- Loads configuration from YAML and environment variable overrides
- Warns if token-like keys are found in config YAML
- Warns if HTTP/SSE transport selected without `MATLAB_MCP_AUTH_TOKEN` environment variable
- Selects transport branch and starts server via `FastMCP.run()`
- Handles keyboard interrupt gracefully

**Example:**
```bash
# Start with default config
matlab-mcp

# Generate a token for auth
matlab-mcp --generate-token
# Output: 8f2a9c1d5e7b3f4a8c2d9e1b5f7a3c8d9e1b5f7a3c8d9e1b5f7a3c8d9e1b5f

# Start with HTTP transport
matlab-mcp --transport streamablehttp
```

---

### Configuration Module (`src/matlab_mcp/config.py`)

#### Function: `load_config(path: Path | None) -> AppConfig`

Load complete server configuration from YAML file and environment variable overrides.

**Parameters:**
- `path` (`Path | None`): Path to `config.yaml` file; if `None` or file missing, uses all defaults

**Returns:** `AppConfig` — complete validated configuration

**Behavior:**
- Parses YAML from file if present
- Applies environment variable overrides using `MATLAB_MCP_*` prefix
- Resolves relative paths to absolute paths
- Warns if token-like keys found in raw YAML data
- Validates all fields via Pydantic models

**Exceptions:**
- Raises `yaml.YAMLError` if YAML is malformed
- Raises `ValidationError` if configuration values fail type/constraint validation

**Example:**
```python
from matlab_mcp.config import load_config

# Load from file with env overrides
config = load_config(Path("config.yaml"))

# Load defaults only
config = load_config(None)

# Check configuration
print(config.server.transport)  # "stdio" or "sse" or "streamablehttp"
print(config.pool.max_engines)  # 10 (default)
```

---

#### Class: `AppConfig`

Root configuration model containing all sub-configurations.

```python
class AppConfig(BaseModel):
    server: ServerConfig
    pool: PoolConfig
    execution: ExecutionConfig
    output: OutputConfig
    security: SecurityConfig
    sessions: SessionsConfig
    monitoring: MonitoringConfig | None
    hitl: HITLConfig
    workspace: WorkspaceConfig
```

**Attributes:**
- `server` (`ServerConfig`): Transport, host, port, logging
- `pool` (`PoolConfig`): Engine pool sizing and scaling
- `execution` (`ExecutionConfig`): Execution timeouts and workspace isolation
- `output` (`OutputConfig`): Result formatting and plot conversion
- `security` (`SecurityConfig`): Blocked functions, upload limits
- `sessions` (`SessionsConfig`): Session limits and timeouts
- `monitoring` (`MonitoringConfig | None`): Metrics collection (optional)
- `hitl` (`HITLConfig`): Human-in-the-loop approval gates
- `workspace` (`WorkspaceConfig`): MATLAB startup paths and commands

**Example:**
```python
config = load_config(None)
print(f"Transport: {config.server.transport}")
print(f"Max engines: {config.pool.max_engines}")
print(f"Sync timeout: {config.execution.sync_timeout}s")
```

---

#### Class: `ServerConfig`

HTTP server and transport configuration.

```python
class ServerConfig(BaseModel):
    name: str = "matlab-mcp-server"
    transport: Literal["stdio", "sse", "streamablehttp"] = "stdio"
    host: str = "127.0.0.1"
    port: int = 8765
    log_level: str = "info"
    drain_timeout_seconds: int = 300
    stateless_http: bool = False
```

**Attributes:**
- `name` (`str`): Server identifier (default: `"matlab-mcp-server"`)
- `transport` (`Literal["stdio", "sse", "streamablehttp"]`): Protocol for agent communication
  - `"stdio"`: Single-user, local; no auth needed
  - `"sse"`: Multi-user via Server-Sent Events; deprecated but backward-compatible
  - `"streamablehttp"`: Multi-user via streamable HTTP; recommended for remote agents
- `host` (`str`): Bind address (default: `"127.0.0.1"` for Windows no-admin compatibility)
- `port` (`int`): Listen port (default: `8765`)
- `log_level` (`str`): Python logging level (default: `"info"`)
- `drain_timeout_seconds` (`int`): Graceful shutdown timeout (default: `300`)
- `stateless_http` (`bool`): Enable stateless mode for multi-instance deployments (default: `False`)

**Environment Variable Overrides:**
- `MATLAB_MCP_SERVER_TRANSPORT` → `transport`
- `MATLAB_MCP_SERVER_HOST` → `host`
- `MATLAB_MCP_SERVER_PORT` → `port`
- `MATLAB_MCP_SERVER_LOG_LEVEL` → `log_level`

**Example:**
```yaml
# config.yaml
server:
  transport: streamablehttp
  host: 127.0.0.1
  port: 8765
  stateless_http: false
```

---

#### Class: `PoolConfig`

MATLAB engine pool configuration.

```python
class PoolConfig(BaseModel):
    min_engines: int = 2
    max_engines: int = 10
    scale_down_idle_timeout: int = 900
    engine_start_timeout: int = 120
    health_check_interval: int = 60
    proactive_warmup_threshold: float = 0.8
    queue_max_size: int = 50
    matlab_root: str | None = None
```

**Attributes:**
- `min_engines` (`int`): Minimum engines to keep warm (default: `2`)
- `max_engines` (`int`): Maximum engines to scale to (default: `10`)
- `scale_down_idle_timeout` (`int`): Seconds to idle before removing excess engines (default: `900`)
- `engine_start_timeout` (`int`): Seconds to wait for engine startup (default: `120`)
- `health_check_interval` (`int`): Seconds between periodic health checks (default: `60`)
- `proactive_warmup_threshold` (`float`): Pool utilization threshold to start warming new engines (default: `0.8`)
- `queue_max_size` (`int`): Max pending execution requests to queue (default: `50`)
- `matlab_root` (`str | None`): Explicit MATLAB installation root; if `None`, auto-detected

**Environment Variable Overrides:**
- `MATLAB_MCP_POOL_MIN_ENGINES` → `min_engines`
- `MATLAB_MCP_POOL_MAX_ENGINES` → `max_engines`

**Example:**
```yaml
# config.yaml
pool:
  min_engines: 2
  max_engines: 16
  scale_down_idle_timeout: 600
```

---

#### Class: `ExecutionConfig`

Code execution and job configuration.

```python
class ExecutionConfig(BaseModel):
    sync_timeout: int = 30
    max_execution_time: int = 86400
    workspace_isolation: bool = True
    engine_affinity: bool = False
    temp_cleanup_on_disconnect: bool = True
```

**Attributes:**
- `sync_timeout` (`int`): Seconds before promoting sync job to async (default: `30`)
- `max_execution_time` (`int`): Max seconds to run a single job (default: `86400` = 24h)
- `workspace_isolation` (`bool`): Isolate workspaces by session (default: `True`)
- `engine_affinity` (`bool`): Sticky-route sessions to same engine when possible (default: `False`)
- `temp_cleanup_on_disconnect` (`bool`): Clean up session temp directory on disconnect (default: `True`)

**Example:**
```yaml
execution:
  sync_timeout: 30
  max_execution_time: 3600  # 1 hour max
```

---

#### Class: `SecurityConfig`

Code and file security configuration.

```python
class SecurityConfig(BaseModel):
    blocked_functions_enabled: bool = True
    blocked_functions: set[str] = {
        "system", "unix", "dos", "eval", "evalin",
        "assignin", "disp", "load", "save", "delete",
        "rmdir", "mkdir", "cd"
    }
    max_upload_size_mb: int = 100
    require_proxy_auth: bool = False
```

**Attributes:**
- `blocked_functions_enabled` (`bool`): Enforce blocked function checks (default: `True`)
- `blocked_functions` (`set[str]`): Function names that trigger `BlockedFunctionError` (default: dangerous I/O functions)
- `max_upload_size_mb` (`int`): Max file upload size in MB (default: `100`)
- `require_proxy_auth` (`bool`): Require reverse proxy authentication header (default: `False`)

**Example:**
```yaml
security:
  blocked_functions_enabled: true
  blocked_functions:
    - system
    - eval
    - load
  max_upload_size_mb: 500
```

---

#### Class: `HITLConfig`

Human-in-the-loop approval gate configuration.

```python
class HITLConfig(BaseModel):
    enabled: bool = False
    protected_functions: set[str] = set()
    protect_file_ops: bool = False
    all_execute: bool = False
```

**Attributes:**
- `enabled` (`bool`): Enable HITL approval gates (default: `False`)
- `protected_functions` (`set[str]`): Function names requiring approval before execution (default: empty)
- `protect_file_ops` (`bool`): Require approval for upload/delete file operations (default: `False`)
- `all_execute` (`bool`): Require approval for all code execution (overrides protected functions) (default: `False`)

**Example:**
```yaml
hitl:
  enabled: true
  protected_functions:
    - system
    - eval
  protect_file_ops: true
  all_execute: false
```

---

### Engine Pool Module (`src/matlab_mcp/pool/manager.py`)

#### Class: `EnginePoolManager`

Manages a pool of MATLAB engine instances with auto-scaling.

```python
class EnginePoolManager:
    def __init__(self, config: PoolConfig, workspace_config: WorkspaceConfig) -> None
```

**Parameters:**
- `config` (`PoolConfig`): Pool sizing and scaling configuration
- `workspace_config` (`WorkspaceConfig`): MATLAB workspace setup (paths, startup code)

**Methods:**

##### `async def acquire() -> MatlabEngineWrapper`

Acquire an engine from the pool, waiting if necessary.

**Returns:** `MatlabEngineWrapper` — available MATLAB engine

**Exceptions:**
- Raises `TimeoutError` if no engine becomes available within queue timeout
- Raises `RuntimeError` if pool is shut down

**Example:**
```python
engine = await pool.acquire()
try:
    engine.eval("x = 1:10;")
finally:
    await pool.release(engine)
```

---

##### `async def release(engine: MatlabEngineWrapper) -> None`

Release an engine back to the pool for reuse.

**Parameters:**
- `engine` (`MatlabEngineWrapper`): Engine to release

**Exceptions:** None — failures to release are logged but not raised

**Example:**
```python
await pool.release(engine)
```

---

##### `def get_status() -> dict`

Get current pool status snapshot.

**Returns:**
```python
{
    "total_engines": int,
    "available": int,
    "busy": int,
    "max_engines": int,
    "utilization_pct": float,  # (busy / total) * 100
}
```

**Example:**
```python
status = pool.get_status()
print(f"Pool: {status['available']}/{status['total_engines']} available")
```

---

##### `async def shutdown() -> None`

Gracefully shut down all engines.

**Behavior:**
- Waits for all in-flight jobs to complete (up to `drain_timeout_seconds`)
- Closes MATLAB engines
- Clears internal state

**Example:**
```python
await pool.shutdown()
```

---

### Job Execution Module (`src/matlab_mcp/jobs/executor.py`)

#### Class: `JobExecutor`

Orchestrates MATLAB job execution from request to result formatting.

```python
class JobExecutor:
    def __init__(self, pool: EnginePoolManager, tracker: JobTracker, 
                 config: AppConfig, collector: MetricsCollector | None = None) -> None
```

**Parameters:**
- `pool` (`EnginePoolManager`): Engine pool to acquire from
- `tracker` (`JobTracker`): Job tracking system
- `config` (`AppConfig`): Complete application config
- `collector` (`MetricsCollector | None`): Optional metrics collection (default: `None`)

**Methods:**

##### `async def execute(session_id: str, code: str, temp_dir: str | None = None) -> dict`

Execute MATLAB code synchronously or asynchronously.

**Parameters:**
- `session_id` (`str`): Session identifier for workspace isolation
- `code` (`str`): MATLAB code to execute
- `temp_dir` (`str | None`): Temporary directory for workspace files; if `None`, job context not injected

**Returns:**
```python
{
    "status": "completed" | "running" | "error",
    "output": str,  # stdout/stderr
    "variables": dict[str, dict],  # {name: {type, size, value}}
    "execution_time": float,  # seconds
    "job_id": str,  # for async promotion
    "figures": list[dict],  # Plotly JSON
    "files": list[str],  # generated files
}
```

**Behavior:**
- Validates code via `SecurityValidator` — raises `BlockedFunctionError` if violations detected
- Requests HITL approval if enabled
- Acquires engine from pool
- Injects job context (`__mcp_job_id__`, `__mcp_temp_dir__`)
- Executes code with `sync_timeout` limit
- If timeout exceeded, promotes to async background execution
- Captures stdout/stderr and workspace variables
- Converts figures to Plotly JSON
- Returns formatted result

**Exceptions:**
- Raises `BlockedFunctionError` if code contains blocked functions and security is enabled
- Raises `TimeoutError` if no engine available
- Raises `RuntimeError` if pool is shut down

**Example:**
```python
result = await executor.execute(
    session_id="user-123",
    code="x = 1:10; y = sin(x);",
    temp_dir="/tmp/session-user-123"
)
print(result["status"])  # "completed" or "running"
print(result["variables"]["x"])  # {type: "double", size: [1, 10], value: ...}
```

---

### Job Tracking Module (`src/matlab_mcp/jobs/tracker.py`)

#### Class: `JobTracker`

Tracks all MATLAB execution jobs (active and historical).

```python
class JobTracker:
    def __init__(self) -> None
```

**Methods:**

##### `def create_job(session_id: str, code: str) -> Job`

Create a new job and add it to tracking.

**Parameters:**
- `session_id` (`str`): Session this job belongs to
- `code` (`str`): MATLAB code for the job

**Returns:** `Job` — newly created job object with auto-generated `job_id`

**Example:**
```python
job = tracker.create_job(session_id="user-123", code="x = 1:100000;")
print(job.job_id)  # "abc123-def456-..."
```

---

##### `def get_job(job_id: str) -> Job | None`

Retrieve a job by ID.

**Parameters:**
- `job_id` (`str`): Job identifier

**Returns:** `Job | None` — job object if found, else `None`

**Example:**
```python
job = tracker.get_job("abc123-def456")
if job:
    print(f"Job status: {job.status}")
```

---

##### `def list_jobs(session_id: str) -> list[Job]`

List all jobs in a session.

**Parameters:**
- `session_id` (`str`): Session identifier

**Returns:** `list[Job]` — all jobs (active and completed) in the session

**Example:**
```python
jobs = tracker.list_jobs("user-123")
for job in jobs:
    print(f"{job.job_id}: {job.status}")
```

---

##### `def prune(retention_seconds: int) -> int`

Remove completed/failed jobs older than retention period.

**Parameters:**
- `retention_seconds` (`int`): Age threshold in seconds

**Returns:** `int` — number of jobs removed

**Example:**
```python
removed = tracker.prune(retention_seconds=86400)  # 24 hours
print(f"Pruned {removed} old jobs")
```

---

#### Class: `Job`

Represents a single MATLAB code execution job.

```python
class Job:
    job_id: str
    session_id: str
    code: str
    status: JobStatus  # PENDING | RUNNING | COMPLETED | FAILED | CANCELLED
    engine_id: str | None
    created_at: float
    started_at: float | None
    completed_at: float | None
    result: dict | None
    error: str | None
```

**Attributes:**
- `job_id` (`str`): Unique job identifier (auto-generated UUID)
- `session_id` (`str`): Session ID for workspace isolation
- `code` (`str`): MATLAB code to execute
- `status` (`JobStatus`): Current job status
- `engine_id` (`str | None`): ID of engine running this job (if assigned)
- `created_at` (`float`): Unix timestamp of creation
- `started_at` (`float | None`): Unix timestamp of execution start
- `completed_at` (`float | None`): Unix timestamp of completion
- `result` (`dict | None`): Execution result (output, variables, figures)
- `error` (`str | None`): Error message if failed

**Methods:**

##### `def mark_running(engine_id: str) -> None`

Transition job to RUNNING state.

##### `def mark_completed(result: dict) -> None`

Transition job to COMPLETED state with result.

##### `def mark_failed(error: str) -> None`

Transition job to FAILED state with error message.

##### `def elapsed_seconds() -> float`

Calculate elapsed time in seconds (from creation to now or completion).

**Example:**
```python
job.mark_running("engine-0")
# ... code executes ...
job.mark_completed({"output": "ans = 5050", "variables": {}})
print(f"Elapsed: {job.elapsed_seconds()}s")
```

---

### Session Management Module (`src/matlab_mcp/session/manager.py`)

#### Class: `SessionManager`

Manages user sessions and workspace isolation.

```python
class SessionManager:
    def __init__(self, config: SessionsConfig, executor: JobExecutor) -> None
```

**Parameters:**
- `config` (`SessionsConfig`): Session limits and timeouts
- `executor` (`JobExecutor`): Job executor (for cleanup callbacks)

**Methods:**

##### `def create_session(session_id: str | None = None) -> Session`

Create a new session with optional explicit ID.

**Parameters:**
- `session_id` (`str | None`): Explicit session ID; if `None`, auto-generate UUID

**Returns:** `Session` — newly created session

**Exceptions:**
- Raises `RuntimeError` if session count exceeds `max_sessions`
- Raises `ValueError` if `session_id` already exists

**Example:**
```python
session = sessions.create_session()
print(session.session_id)  # UUID or provided ID
print(session.temp_dir)  # /tmp/matlab_mcp/session-<id>
```

---

##### `def get_session(session_id: str) -> Session | None`

Retrieve a session by ID.

**Parameters:**
- `session_id` (`str`): Session identifier

**Returns:** `Session | None` — session if found, else `None`

**Example:**
```python
session = sessions.get_session("user-123")
if session:
    print(f"Workspace: {session.temp_dir}")
```

---

##### `def get_or_create_default() -> Session`

Get or create a default session for single-user deployments.

**Returns:** `Session` — default session (persistent across calls)

**Example:**
```python
session = sessions.get_or_create_default()
print(session.session_id)  # "default"
```

---

##### `async def cleanup_idle_sessions() -> int`

Remove sessions idle longer than `session_timeout`.

**Returns:** `int` — number of sessions cleaned up

**Behavior:**
- Skips sessions with active jobs
- Removes temp directory
- Updates internal tracking

**Example:**
```python
cleaned = await sessions.cleanup_idle_sessions()
print(f"Cleaned {cleaned} idle sessions")
```

---

#### Class: `Session`

Represents a user session with workspace isolation.

```python
class Session:
    session_id: str
    temp_dir: str
    created_at: float
    last_active: float
```

**Attributes:**
- `session_id` (`str`): Unique session identifier
- `temp_dir` (`str`): Temporary directory for workspace files and uploads
- `created_at` (`float`): Unix timestamp of creation
- `last_active` (`float`): Unix timestamp of last activity

**Methods:**

##### `def idle_seconds() -> float`

Calculate seconds since last activity.

**Example:**
```python
if session.idle_seconds() > 3600:
    print("Session idle for over 1 hour")
```

---

### Security Module (`src/matlab_mcp/security/validator.py`)

#### Class: `SecurityValidator`

Validates MATLAB code and filenames against security policy.

```python
class SecurityValidator:
    def __init__(self, config: SecurityConfig) -> None
```

**Parameters:**
- `config` (`SecurityConfig`): Blocked functions and upload limits

**Methods:**

##### `def check_code(code: str) -> None`

Validate code against blocked functions and shell escapes.

**Parameters:**
- `code` (`str`): MATLAB code to validate

**Exceptions:**
- Raises `BlockedFunctionError` if code contains blocked functions or shell escapes (`!` or backticks)

**Behavior:**
- Strips string literals and comments to avoid false positives
- Detects exact function name matches and shell escapes
- Case-insensitive comparison

**Example:**
```python
try:
    validator.check_code("x = 1:10;")  # OK
    validator.check_code("system('ls');")  # Raises BlockedFunctionError
except BlockedFunctionError as e:
    print(f"Security violation: {e}")
```

---

##### `def sanitize_filename(filename: str) -> str`

Remove path traversal attempts and invalid characters from filenames.

**Parameters:**
- `filename` (`str`): Raw filename from user

**Returns:** `str` — sanitized filename safe for filesystem operations

**Behavior:**
- Removes `../`, `..\\`, and absolute paths
- Removes null bytes and control characters
- Replaces spaces with underscores (optional)

**Example:**
```python
safe = validator.sanitize_filename("../../etc/passwd")
print(safe)  # "etcpasswd" or similar

safe = validator.sanitize_filename("my data file.csv")
print(safe)  # "my_data_file.csv"
```

---

#### Exception: `BlockedFunctionError`

Raised when code contains blocked functions.

```python
class BlockedFunctionError(Exception):
    def __init__(self, message: str, function_name: str) -> None
```

**Attributes:**
- `message` (`str`): Human-readable error description
- `function_name` (`str`): Name of the blocked function detected

**Example:**
```python
try:
    validator.check_code("system('rm -rf /');")
except BlockedFunctionError as e:
    print(f"Blocked: {e.function_name}")  # "system"
```

---

### Output Formatting Module (`src/matlab_mcp/output/formatter.py`)

#### Class: `ResultFormatter`

Formats MATLAB execution results into MCP-compatible responses.

```python
class ResultFormatter:
    def __init__(self, config: OutputConfig) -> None
```

**Parameters:**
- `config` (`OutputConfig`): Output formatting preferences

**Methods:**

##### `def format_result(output: str, variables: dict[str, Any], figures: list[dict], files: list[str], error: str | None = None) -> dict`

Build a complete MCP result response.

**Parameters:**
- `output` (`str`): Captured stdout/stderr from execution
- `variables` (`dict[str, Any]`): Workspace variables as name→value dict
- `figures` (`list[dict]`): Plotly JSON figure objects
- `files` (`list[str]`): Filenames generated during execution
- `error` (`str | None`): Error message if execution failed

**Returns:**
```python
{
    "status": "completed" | "error",
    "output": str,  # possibly truncated with file ref
    "variables": {
        "name": {
            "type": str,  # "double", "char", "logical", "struct", ...
            "size": list[int],  # [rows, cols] or [1, 1] for scalars
            "value": str | float | bool,  # human-readable
        }
    },
    "figures": [dict],  # Plotly JSON
    "files": [str],  # generated filenames
    "execution_time": float,  # seconds
    "error": str | None,  # if error occurred
}
```

**Example:**
```python
result = formatter.format_result(
    output="ans = 55\n",
    variables={"x": [1, 2,
