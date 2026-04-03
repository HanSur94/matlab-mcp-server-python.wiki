# API Reference

This document provides a comprehensive reference for all public APIs, classes, and functions in the MATLAB MCP Server project, organized by module and subsystem.

```mermaid
classDiagram
    class MatlabMCPServer {
        +pool: EnginePoolManager
        +tracker: JobTracker
        +executor: JobExecutor
        +sessions: SessionManager
        +security: SecurityValidator
        +config: AppConfig
        +monitoring: MetricsCollector
    }
    
    class EnginePoolManager {
        +acquire() Future[MatlabEngineWrapper]
        +release(engine: MatlabEngineWrapper)
        +get_status() dict
        +run_health_checks()
    }
    
    class MatlabEngineWrapper {
        +execute(code: str, background: bool) Future
        +start()
        +stop()
        +is_alive() bool
        +health_check() bool
    }
    
    class JobExecutor {
        +execute(code: str, session_id: str) dict
    }
    
    class JobTracker {
        +create_job(session_id: str) Job
        +get_job(job_id: str) Optional[Job]
        +list_jobs(session_id: str) list[Job]
        +prune()
    }
    
    class Job {
        +id: str
        +session_id: str
        +status: JobStatus
        +result: Optional[dict]
        +error: Optional[str]
        +mark_running()
        +mark_completed(result: dict)
        +mark_failed(error: str)
    }
    
    class SessionManager {
        +create_session(session_id: str) Session
        +get_session(session_id: str) Optional[Session]
        +destroy_session(session_id: str)
        +cleanup_expired()
    }
    
    class SecurityValidator {
        +check_code(code: str)
        +sanitize_filename(filename: str) str
    }
    
    class MetricsCollector {
        +record_event(event_type: str)
        +snapshot() dict
        +sample_status()
    }
    
    class BearerAuthMiddleware {
        +__init__(app: ASGI3App, token: Optional[str])
        +__call__(scope: dict) Awaitable
    }
    
    MatlabMCPServer --> EnginePoolManager
    MatlabMCPServer --> JobTracker
    MatlabMCPServer --> JobExecutor
    MatlabMCPServer --> SessionManager
    MatlabMCPServer --> SecurityValidator
    MatlabMCPServer --> MetricsCollector
    
    EnginePoolManager --> MatlabEngineWrapper
    JobExecutor --> JobTracker
    JobTracker --> Job
    SessionManager --> Session
```

---

## Server Module (`src/matlab_mcp/server.py`)

### `MatlabMCPServer`

Main server orchestrator that manages all subsystems.

```python
class MatlabMCPServer:
    """Orchestrates MATLAB MCP server with pooling, jobs, sessions, and monitoring."""
    
    pool: EnginePoolManager
    tracker: JobTracker
    executor: JobExecutor
    sessions: SessionManager
    security: SecurityValidator
    monitoring: Optional[MetricsCollector]
    config: AppConfig
```

**Initialization:**
```python
server = MatlabMCPServer(
    config: AppConfig,
    monitoring_enabled: bool = True
) -> MatlabMCPServer
```

### `create_server(config: AppConfig) -> FastMCP`

Factory function that creates and configures a FastMCP server with all tools registered and lifespan management.

**Returns:** FastMCP server instance ready for `run(transport=..., host=..., port=...)`

**Parameters:**
- `config` (AppConfig): Configuration loaded from YAML or environment

**Example:**
```python
from matlab_mcp.config import load_config
from matlab_mcp.server import create_server

config = load_config("config.yaml")
mcp = create_server(config)
mcp.run(transport="stdio")
```

### `main()`

CLI entry point for the server.

**Signature:**
```python
def main() -> None
```

**Arguments:**
- `--transport {stdio,sse,http}`: Transport mode (default: stdio)
- `--host HOST`: Server bind address (default: 127.0.0.1)
- `--port PORT`: Server port (default: 8765 for HTTP)
- `--config CONFIG`: Path to config.yaml (default: auto-discovery)
- `--generate-token`: Generate a random 64-char bearer token and print env var snippets, then exit
- `--inspect`: Start server in inspect mode (no MATLAB required, tools return canned responses)

**Example:**
```bash
matlab-mcp --transport sse --host 0.0.0.0 --port 8765
matlab-mcp --generate-token
```

---

## Configuration Module (`src/matlab_mcp/config.py`)

### `load_config(path: Optional[str] = None) -> AppConfig`

Load configuration from YAML file with environment variable overrides.

**Parameters:**
- `path` (Optional[str]): Path to config.yaml. If None, searches current directory and default locations.

**Returns:** Fully validated AppConfig instance

**Raises:**
- `FileNotFoundError`: If config file not found
- `pydantic.ValidationError`: If config values fail validation

**Example:**
```python
from matlab_mcp.config import load_config

config = load_config("examples/config_multiuser.yaml")
print(config.server.port)  # 8765
```

### `AppConfig`

Top-level configuration container with all subsystem settings.

```python
class AppConfig(BaseModel):
    server: ServerConfig
    pool: PoolConfig
    execution: ExecutionConfig
    security: SecurityConfig
    sessions: SessionConfig
    workspace: WorkspaceConfig
    monitoring: MonitoringConfig
    output: OutputConfig
    hitl: Optional[HITLConfig] = None
```

### `ServerConfig`

Server transport, host, and port settings.

```python
class ServerConfig(BaseModel):
    transport: Literal["stdio", "sse", "streamablehttp"] = "stdio"
    host: str = "127.0.0.1"
    port: int = 8765
    stateless_http: bool = False
```

**Environment Overrides:**
- `MATLAB_MCP_SERVER_TRANSPORT`: e.g., "sse"
- `MATLAB_MCP_SERVER_HOST`: e.g., "0.0.0.0"
- `MATLAB_MCP_SERVER_PORT`: e.g., "8000"
- `MATLAB_MCP_SERVER_STATELESS_HTTP`: "true" or "false"

### `PoolConfig`

Engine pool sizing and health check settings.

```python
class PoolConfig(BaseModel):
    min_engines: int = 2
    max_engines: int = 10
    engine_timeout: float = 300.0
    health_check_interval: float = 60.0
    acquire_timeout: float = 30.0
```

### `ExecutionConfig`

Job execution timeouts and workspace settings.

```python
class ExecutionConfig(BaseModel):
    sync_timeout: float = 10.0
    max_job_queue: int = 100
    job_retention_hours: int = 24
    async_job_check_interval: float = 2.0
```

---

## Pool Module (`src/matlab_mcp/pool/`)

### `EnginePoolManager`

Manages a pool of MATLAB engines with elastic scaling.

```python
class EnginePoolManager:
    """Manages lifecycle of MATLAB engine pool with dynamic scaling."""
    
    async def acquire() -> MatlabEngineWrapper
    """
    Acquire an engine from the pool. Blocks if all engines busy; scales up if possible.
    
    Returns:
        MatlabEngineWrapper: Available engine in IDLE state
    
    Raises:
        asyncio.TimeoutError: If acquire_timeout exceeded
        RuntimeError: If no engines available and cannot scale further
    """
    
    async def release(engine: MatlabEngineWrapper) -> None
    """
    Return engine to available pool. Marks as IDLE and resets workspace.
    
    Parameters:
        engine: Engine to return
    """
    
    def get_status() -> dict
    """
    Get current pool status.
    
    Returns:
        Dict with keys:
        - available: int, number of available engines
        - total: int, total engines (started + pending)
        - busy: int, currently executing engines
        - starting: int, engines in STARTING state
        - capacity_utilization: float, 0.0-1.0
    """
    
    async def run_health_checks() -> None
    """
    Check health of all idle engines, replace dead ones.
    Called by background task every health_check_interval seconds.
    """
```

**Example:**
```python
from matlab_mcp.pool.manager import EnginePoolManager
from matlab_mcp.config import PoolConfig

config = PoolConfig(min_engines=2, max_engines=8)
pool = EnginePoolManager(config)

engine = await pool.acquire()
try:
    result = await engine.execute("x = 1:10")
finally:
    await pool.release(engine)
```

### `MatlabEngineWrapper`

Wraps a single MATLAB engine instance with lifecycle management.

```python
class MatlabEngineWrapper:
    """Wraps MATLAB engine with state machine and lifecycle methods."""
    
    state: EngineState
    engine_id: str
    
    async def start() -> None
    """
    Start the MATLAB engine process. Transitions STOPPED → STARTING → IDLE.
    
    Raises:
        RuntimeError: If engine fails to start or already started
    """
    
    async def stop() -> None
    """Stop the engine. Transitions any state → STOPPED."""
    
    def is_alive() -> bool
    """Check if engine process is still running."""
    
    async def execute(
        code: str,
        background: bool = False,
        timeout: Optional[float] = None
    ) -> Union[dict, Future]
    """
    Execute MATLAB code in this engine.
    
    Parameters:
        code: MATLAB code string
        background: If True, return Future immediately; if False, wait for completion
        timeout: Max seconds to wait (ignored if background=True)
    
    Returns:
        If background=False:
            dict with keys: stdout, stderr, variables, error
        If background=True:
            concurrent.futures.Future that resolves to above dict
    
    Raises:
        RuntimeError: If engine not in IDLE state
        asyncio.TimeoutError: If timeout exceeded (sync only)
    """
    
    async def health_check() -> bool
    """
    Simple health check via eval('1+1'). 
    
    Returns:
        True if engine healthy, False if dead
    """
```

**Example:**
```python
from matlab_mcp.pool.engine import MatlabEngineWrapper

wrapper = MatlabEngineWrapper(engine_id="eng_1", config=config)
await wrapper.start()

result = await wrapper.execute("x = [1 2 3]; mean(x)")
print(result["variables"]["x"])  # [1 2 3]

await wrapper.stop()
```

---

## Jobs Module (`src/matlab_mcp/jobs/`)

### `JobExecutor`

Orchestrates full lifecycle of code execution from submission through completion.

```python
class JobExecutor:
    """Orchestrates code execution with hybrid sync/async semantics."""
    
    async def execute(
        code: str,
        session_id: str,
        job_id: Optional[str] = None
    ) -> dict
    """
    Execute MATLAB code synchronously (up to sync_timeout) or asynchronously.
    
    Parameters:
        code: MATLAB code string (already security-validated)
        session_id: Session for workspace isolation
        job_id: Pre-assigned job ID (auto-generated if None)
    
    Returns:
        dict with:
        - job_id: str
        - status: "pending" (async) or "completed" (sync)
        - stdout: str (only if sync completed)
        - stderr: str (only if sync completed)
        - result: dict (only if sync completed)
        - error: str (only if sync completed with error)
    
    Raises:
        ValueError: If code fails security check
        RuntimeError: If no engines available
    """
```

**Example:**
```python
from matlab_mcp.jobs.executor import JobExecutor

executor = JobExecutor(pool, tracker, security, config)

result = await executor.execute("x = randn(1000000, 1000); mean(x)", "session_1")
if result["status"] == "pending":
    print(f"Job {result['job_id']} running asynchronously")
else:
    print(f"Result: {result['result']}")
```

### `JobTracker`

Thread-safe registry of all jobs (active and historical).

```python
class JobTracker:
    """Thread-safe job registry with CRUD operations."""
    
    def create_job(session_id: str) -> Job
    """
    Create a new job in PENDING state.
    
    Parameters:
        session_id: Session that owns this job
    
    Returns:
        Job instance with auto-generated UUID and timestamps
    """
    
    def get_job(job_id: str) -> Optional[Job]
    """Retrieve job by ID, or None if not found."""
    
    def list_jobs(session_id: str, limit: int = 100) -> list[Job]
    """
    List all jobs for a session, ordered by creation time (newest first).
    
    Parameters:
        session_id: Filter by session
        limit: Max results to return
    """
    
    def prune() -> int
    """
    Remove completed jobs older than job_retention_hours.
    
    Returns:
        Number of jobs pruned
    """
```

**Example:**
```python
from matlab_mcp.jobs.tracker import JobTracker

tracker = JobTracker(retention_hours=24)

job = tracker.create_job("session_1")
print(job.id)  # UUID
print(job.status)  # JobStatus.PENDING

job.mark_running()
job.mark_completed({"result": 42})

jobs = tracker.list_jobs("session_1")
```

### `Job` (Dataclass)

Represents a single code execution request with full lifecycle state.

```python
@dataclass
class Job:
    id: str  # UUID
    session_id: str
    status: JobStatus  # PENDING, RUNNING, COMPLETED, FAILED, CANCELLED
    created_at: float  # Unix timestamp
    started_at: Optional[float] = None
    finished_at: Optional[float] = None
    error: Optional[str] = None
    result: Optional[dict] = None
    engine_id: Optional[str] = None
    
    def mark_running() -> None
    """Transition PENDING → RUNNING, set started_at."""
    
    def mark_completed(result: dict) -> None
    """Transition RUNNING → COMPLETED, set result and finished_at."""
    
    def mark_failed(error: str) -> None
    """Transition RUNNING → FAILED, set error and finished_at."""
    
    def mark_cancelled() -> None
    """Transition any → CANCELLED, set finished_at."""
    
    @property
    def elapsed_seconds() -> float
    """Seconds since creation (or duration if finished)."""
```

---

## Session Module (`src/matlab_mcp/session/`)

### `SessionManager`

Manages user sessions with workspace isolation.

```python
class SessionManager:
    """Manages per-user sessions with workspace isolation."""
    
    def create_session(session_id: str) -> Session
    """
    Create a new session with isolated temp directory.
    
    Parameters:
        session_id: Unique session identifier
    
    Returns:
        Session instance
    
    Raises:
        RuntimeError: If session already exists or max_sessions exceeded
    """
    
    def get_session(session_id: str) -> Optional[Session]
    """Retrieve session by ID, or None if not found."""
    
    def destroy_session(session_id: str) -> None
    """Destroy session and clean up temp directory."""
    
    async def cleanup_expired() -> int
    """
    Remove sessions idle longer than session_timeout.
    
    Returns:
        Number of sessions destroyed
    """
```

**Example:**
```python
from matlab_mcp.session.manager import SessionManager
from matlab_mcp.config import SessionConfig

config = SessionConfig(session_timeout=3600)
sessions = SessionManager(config)

session = sessions.create_session("user_alice")
print(session.temp_dir)  # /tmp/matlab_mcp/user_alice_<uuid>

sessions.destroy_session("user_alice")
```

### `Session` (Dataclass)

Represents a single user session.

```python
@dataclass
class Session:
    id: str  # Session identifier
    temp_dir: str  # Path to session-specific temp directory
    created_at: float  # Unix timestamp
    last_active: float  # Unix timestamp (updated on each access)
    
    @property
    def idle_seconds() -> float
    """Seconds since last activity."""
```

---

## Security Module (`src/matlab_mcp/security/`)

### `SecurityValidator`

Validates MATLAB code against blocked functions and sanitizes filenames.

```python
class SecurityValidator:
    """Validates MATLAB code and filenames against security policy."""
    
    def check_code(code: str) -> None
    """
    Validate MATLAB code for blocked functions.
    
    Parameters:
        code: MATLAB code string
    
    Raises:
        BlockedFunctionError: If blocked function detected
    
    Example:
        >>> validator.check_code("x = system('ls')")
        BlockedFunctionError: Blocked function 'system' at line 1
    """
    
    def sanitize_filename(filename: str) -> str
    """
    Sanitize filename to prevent path traversal and invalid characters.
    
    Parameters:
        filename: Original filename
    
    Returns:
        Safe filename with invalid characters removed
    
    Raises:
        ValueError: If filename contains path traversal or is empty after sanitization
    
    Example:
        >>> validator.sanitize_filename("../../etc/passwd")
        ValueError: Path traversal detected
    """
```

**Blocked Functions (by default):**
- `system`, `unix`, `dos` — shell execution
- `eval`, `evalc` — dynamic code execution  
- `feval` with string — dynamic function calls
- Custom list configurable via SecurityConfig

**Example:**
```python
from matlab_mcp.security.validator import SecurityValidator
from matlab_mcp.config import SecurityConfig

config = SecurityConfig(blocked_functions=["system", "eval"])
validator = SecurityValidator(config)

try:
    validator.check_code("x = system('pwd')")  # Raises
except BlockedFunctionError as e:
    print(f"Blocked: {e}")

safe_file = validator.sanitize_filename("data_2024.csv")
```

---

## Authentication Module (`src/matlab_mcp/auth/`)

### `BearerAuthMiddleware`

Pure-ASGI middleware that validates bearer tokens on HTTP requests.

```python
class BearerAuthMiddleware:
    """
    HTTP middleware that validates Authorization: Bearer <token> headers.
    
    Bypasses auth for /health endpoint and OPTIONS pre-flight requests.
    Returns HTTP 401 Unauthorized with WWW-Authenticate header on failure.
    """
    
    def __init__(
        self,
        app: ASGI3App,
        token: Optional[str] = None
    ) -> None
    """
    Initialize middleware.
    
        Parameters:
            app: ASGI application to wrap
            token: Bearer token from MATLAB_MCP_AUTH_TOKEN env var (or None if auth disabled)
        """
    
    async def __call__(self, scope: dict, receive, send) -> None
    """
    ASGI callable. Checks Authorization header before forwarding to wrapped app.
        
        Returns:
            HTTP 401 if token present but missing/invalid header
            HTTP 200 (via app) if token absent (auth disabled) or header matches
        """
```

**Configuration:**
- Token read from `MATLAB_MCP_AUTH_TOKEN` environment variable at server startup
- If not set, all requests accepted (no auth enforced)

**Example:**
```python
import os
from matlab_mcp.auth.middleware import BearerAuthMiddleware

os.environ["MATLAB_MCP_AUTH_TOKEN"] = "abc123def456"

middleware = BearerAuthMiddleware(app, token=os.environ.get("MATLAB_MCP_AUTH_TOKEN"))

# Client request must include: Authorization: Bearer abc123def456
```

---

## Tools Module (`src/matlab_mcp/tools/`)

### Core Execution Tools

#### `execute_code_impl(code: str, show_figures: bool = True) -> dict`

Execute MATLAB code and return results.

**Parameters:**
- `code` (str): MATLAB code to execute
- `show_figures` (bool): Convert figures to Plotly JSON (default: True)

**Returns:**
```python
{
    "job_id": str,  # Unique job identifier
    "status": "completed" | "pending",
    "stdout": str,  # Captured output (sync only)
    "variables": dict,  # Workspace variables (sync only)
    "figures": list[dict],  # Plotly figures (sync only, if show_figures=True)
    "error": str,  # Error message (if failed)
}
```

**Raises:**
- `BlockedFunctionError`: If code contains blocked functions
- `RuntimeError`: If no engines available

**Example (Sync):**
```python
result = await execute_code_impl("x = 1:10; mean(x)", show_figures=False)
print(result)
# {
#   "job_id": "550e8400-e29b-41d4-a716-446655440000",
#   "status": "completed",
#   "stdout": "ans = 5.5000\n",
#   "variables": {"x": [1, 2, ..., 10], "ans": 5.5},
# }
```

**Example (Async):**
```python
# Long-running job
result = await execute_code_impl("eig(randn(5000))", show_figures=False)
print(result["status"])  # "pending"
print(result["job_id"])  # UUID — use to poll get_job_status_impl
```

#### `check_code_impl(code: str) -> dict`

Check MATLAB code for style issues and warnings via `checkcode()`.

**Parameters:**
- `code` (str): MATLAB code to check

**Returns:**
```python
{
    "issues": list[dict],  # Each: {line, column, message, id, severity}
    "error_count": int,
    "warning_count": int,
}
```

**Example:**
```python
result = await check_code_impl("x=1+2")
print(result)
# {
#   "issues": [{"line": 1, "severity": "warning", "message": "Missing space around operator"}],
#   "error_count": 0,
#   "warning_count": 1,
# }
```

#### `get_workspace_impl() -> dict`

List all variables in the current session's workspace.

**Returns:**
```python
{
    "variables": list[dict],  # Each: {name, type, size, value (truncated)}
}
```

**Example:**
```python
result = await get_workspace_impl()
print(result)
# {
#   "variables": [
#     {"name": "x", "type": "double", "size": "1x10", "value": "[1 2 3 ...]"},
#     {"name": "myFunc", "type": "function_handle", "size": "1x1", "value": "@myFunc"},
#   ]
# }
```

### File Operations Tools

#### `upload_data_impl(filename: str, data_base64: str) -> dict`

Upload a file to the session's temp directory.

**Parameters:**
- `filename` (str): Target filename (sanitized)
- `data_base64` (str): Base64-encoded file content

**Returns:**
```python
{
    "filename": str,
    "size_bytes": int,
    "path": str,  # Full path in session temp directory
}
```

**Raises:**
- `ValueError`: If filename invalid (path traversal, bad chars) or exceeds size limit

**Example:**
```python
import base64

data = base64.b64encode(b"x,y\n1,2\n3,4").decode()
result = await upload_data_impl("data.csv", data)
print(result)
# {
#   "filename": "data.csv",
#   "size_bytes": 16,
#   "path": "/tmp/matlab_mcp/session_1/data.csv",
# }
```

#### `delete_file_impl(filename: str) -> dict`

Delete a file from the session's temp directory.

**Parameters:**
- `filename` (str): File to delete (relative to session temp dir)

**Returns:**
```python
{
    "filename": str,
    "deleted": bool,
}
```

**Example:**
```python
result = await delete_file_impl("data.csv")
print(result)
# {"filename": "data.csv", "deleted": True}
```

#### `list_files_impl() -> dict`

List all files in the session's temp directory.

**Returns:**
```python
{
    "files": list[dict],  # Each: {name, size_bytes, modified}
    "total_size_bytes": int,
}
```

#### `read_script_impl(filename: str) -> dict`

Read a `.m` MATLAB script file from the session directory.

**Parameters:**
- `filename` (str): Script filename

**Returns:**
```python
{
    "filename": str,
    "content": str,
    "lines": int,
}
```

#### `read_image_impl(filename: str) -> dict`

Read an image file and return as base64 PNG.

**Parameters:**
- `filename` (str): Image filename (supported: PNG, JPEG, GIF, etc.)

**Returns:**
```python
{
    "filename": str,
    "mime_type": "image/png" | "image/jpeg",
    "data_base64": str,
    "width": int,
    "height": int,
    "thumbnail_base64": str,  # Resized to max 200px width
}
```

#### `read_data_impl(filename: str) -> dict`

Read structured data files (`.mat`, `.csv`, `.xlsx`, `.json`).

**Parameters:**
- `filename` (str): Data file path

**Returns:**
```python
{
    "filename": str,
    "format": "mat" | "csv" | "json" | "xlsx",
    "data": dict | list,  # Format-dependent
}
```

### Job Management Tools

#### `get_job_status_impl(job_id: str) -> dict`

Check status of an async job.

**Parameters:**
- `job_id` (str): UUID from async execute_code_impl call

**Returns:**
```python
{
    "job_id": str,
    "status": "pending" | "running" | "completed" | "failed" | "cancelled",
    "progress": Optional[dict],  # {percentage: float, message: str} if job running
    "elapsed_seconds": float,
}
```

#### `get_job_result_impl(job_id: str) -> dict`

Retrieve full results of a completed job.

**Parameters:**
- `job_id` (str): UUID

**Returns:**
```python
{
    "job_id": str,
    "status": "completed" | "failed",
    "stdout": str,
    "stderr": str,
    "variables": dict,
    "figures": list[dict],  # Plotly JSON
    "error": Optional[str],
}
```

#### `cancel_job_impl(job_id: str) -> dict`

Cancel a pending or running job.

**Parameters:**
- `job_id` (str): UUID

**Returns:**
```python
{
    "job_id": str,
    "cancelled": bool,
}
```

#### `list_jobs_impl(limit: int = 50) -> dict`

List jobs for the current session.

**Parameters:**
- `limit` (int): Max results

**Returns:**
```python
{
    "jobs": list[dict],  # Each: {id, status, created_at, elapsed_seconds}
    "total": int,
}
```

### Discovery Tools

#### `list_toolboxes_impl() -> dict`

List installed MATLAB toolboxes via `ver()`.

**Returns:**
```python
{
    "toolboxes": list[dict],  # Each: {name, version, release}
    "matlab_version": str,
}
```

#### `list_functions_impl(toolbox_name: str) -> dict`

List functions in a toolbox via `help()`.

**Parameters:**
- `toolbox_name` (str): Toolbox name (e.g., "Symbolic Math Toolbox")

**Returns:**
```python
{
    "toolbox": str,
    "functions": list[str],
}
```

#### `get_help_impl(function_name: str) -> dict`

Get help text for a MATLAB function.

**Parameters:**
- `function_name` (str): Function name (sanitized)

**Returns:**
```python
{
    "function": str,
    "help_text": str,
}
```

### Admin Tools

#### `get_pool_status_impl() -> dict`

Get engine pool status and utilization metrics.

**Returns:**
```python
{
    "available": int,  # Idle engines
    "total": int,  # Total started engines
    "busy": int,  # Currently executing
    "capacity_utilization": float,  # 0.0-1.0
    "min_engines": int,
    "max_engines": int,
}
```

### Monitoring Tools

#### `get_server_metrics_impl() -> dict`

Get current server metrics snapshot.

**Returns:**
```python
{
    "timestamp": float,  # Unix timestamp
    "pool": dict,  # Engine pool status
    "jobs": dict,  # Completed, failed, cancelled counts
    "execution_time_p50": float,  # Median execution time (seconds)
    "execution_time_p95": float,
    "sessions": dict,  # Active session count
    "system": dict,  # CPU, memory usage
}
```

#### `get_server_health_impl() -> dict`

Evaluate server health status.

**Returns:**
```python
{
    "status": "healthy" | "degraded" | "unhealthy",
    "uptime_seconds": float,
    "issues": list[str],  # Descriptive issues if degraded
    "active_jobs": int,
    "active_sessions": int,
    "engines": dict,  # Available, total, busy
}
```

#### `get_error_log_impl(hours: int = 24) -> dict`

Get recent error events from monitoring store.

**Parameters:**
- `hours` (int): Look back period

**Returns:**
```python
{
    "events": list[dict],  # Each: {timestamp, type, message, count}
    "total_errors": int,
    "period_hours": int,
}
```

### Custom Tools

#### `load_custom_tools(config_path: str) -> list[dict]`

Load custom tool definitions from YAML file.

**Parameters:**
- `config
