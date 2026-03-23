# Troubleshooting

This guide helps you diagnose and fix common problems with the MATLAB MCP Server across installation, runtime, configuration, networking, and code execution scenarios.

## Overview

```mermaid
graph TD
    A[Problem Occurs] --> B{Category?}
    B -->|Engine/Pool| C[Installation & Startup]
    B -->|Code Won't Run| D[Runtime & Execution]
    B -->|Settings Not Working| E[Configuration]
    B -->|Can't Connect| F[Networking]
    B -->|Other| G[Advanced]
    C --> C1["See: MATLAB Engine Issues"]
    D --> D1["See: Code Execution Issues"]
    E --> E1["See: Configuration Issues"]
    F --> F1["See: Networking Issues"]
    G --> G1["See: Advanced Issues"]
```

---

## Installation & Startup

### MATLAB Engine Won't Start

**Symptom:**
- `Engine start timeout` in logs
- `matlab.engine not found` when running server
- `ModuleNotFoundError: No module named 'matlab'`

**Likely Causes:**
- MATLAB Engine API for Python not installed
- MATLAB version too old (< 2020b)
- MATLAB installation not found on PATH
- Engine API installed for different Python version

**Solution:**

1. **Verify MATLAB Engine API is installed:**
   ```bash
   python -c "import matlab.engine; print('OK')"
   ```
   If this fails, continue to step 2.

2. **Install the Engine API for your MATLAB version:**

   **Windows:**
   ```bash
   cd "C:\Program Files\MATLAB\R2024a\extern\engines\python"
   pip install .
   ```

   **macOS:**
   ```bash
   cd /Applications/MATLAB_R2024a.app/extern/engines/python
   pip install .
   ```

   **Linux:**
   ```bash
   cd /usr/local/MATLAB/R2024a/extern/engines/python
   pip install .
   ```

3. **Check MATLAB version:**
   ```bash
   matlab -r "version, exit"
   ```
   Must be **R2020b or later**. If older, upgrade MATLAB.

4. **Set `matlab_root` in config if MATLAB is not on PATH:**
   ```yaml
   pool:
     matlab_root: "/Applications/MATLAB_R2024a.app"  # macOS
     # or "C:\\Program Files\\MATLAB\\R2024a"        # Windows
   ```

5. **Increase engine start timeout if MATLAB is slow:**
   ```yaml
   pool:
     engine_start_timeout: 300  # 5 minutes instead of 120s
   ```

6. **Verify Python version matches MATLAB compatibility:**
   ```bash
   python --version  # Must match MATLAB's supported versions
   ```
   Consult your MATLAB release notes for compatible Python versions.

---

### Engine Crashes or Becomes Unresponsive

**Symptom:**
- Engine state shows STOPPED unexpectedly
- Health check failures in logs
- Jobs fail with "engine not alive"

**Likely Causes:**
- Unrecoverable MATLAB error in previous execution
- Out of memory (MATLAB workspace too large)
- Segmentation fault (rare, usually with specific toolboxes)
- Timeout in long-running operation

**Solution:**

1. **Check engine state via admin tool:**
   ```
   Call get_pool_status
   ```
   Look for `available` < `total_engines`.

2. **Enable debug logging to see error details:**
   ```yaml
   server:
     log_level: "debug"
   ```
   Then check logs for the exact failure reason.

3. **Increase health check frequency:**
   ```yaml
   pool:
     health_check_interval: 30  # Check every 30s instead of 60s
   ```

4. **Lower `max_execution_time` to fail fast on hangs:**
   ```yaml
   execution:
     max_execution_time: 3600  # 1 hour instead of 24 hours
   ```

5. **If on macOS, reduce `max_engines`** (known stability issue):
   ```yaml
   pool:
     max_engines: 4  # macOS limit
   ```

---

## Runtime & Execution

### Code Execution Times Out

**Symptom:**
- Job runs forever and never returns
- Progress updates stop
- Client eventually gets timeout error

**Likely Causes:**
- Infinite loop or unresponsive blocking operation
- Code waiting for user input
- Code accessing unreachable network resource
- MATLAB engine hung

**Solution:**

1. **Cancel the stuck job immediately:**
   Ask the AI agent to call `cancel_job` with the job ID.

2. **Check `sync_timeout` setting:**
   ```yaml
   execution:
     sync_timeout: 30  # Synchronous timeout before async promotion
     max_execution_time: 86400  # Hard timeout (24 hours)
   ```
   If your job should take longer, increase `sync_timeout`.

3. **Add progress reporting to debug long jobs:**
   ```matlab
   mcp_progress(__mcp_job_id__, progress_pct, sprintf('Step %d/%d', i, total));
   ```
   Check progress via `get_job_status` to verify the job is still making progress.

4. **Look for blocking operations** in your code:
   - `pause()`
   - `keyboard` (interactive debugger)
   - `input()` (waiting for console input)
   - Network calls without timeout
   
   Replace with non-blocking alternatives or add timeouts.

5. **Check available memory:**
   ```matlab
   memory  % Shows memory usage in MATLAB
   ```
   If memory is exhausted, your code may hang during allocation. Use `clearvars` to free memory.

---

### Blocked Function Error

**Symptom:**
- `BlockedFunctionError: Function 'system' is blocked`
- `BlockedFunctionError: Function 'eval' is blocked`

**Likely Causes:**
- Your code uses a dangerous function (intentionally blocked for security)
- You need to perform a task that requires the blocked function
- You're testing code that wasn't written for the sandbox

**Solution:**

**Option 1: Use MATLAB-native alternatives** (recommended)

| Blocked Function | MATLAB Alternative |
|---|---|
| `system('ls')` | `dir`, `cd`, `ls` (filesystem functions) |
| `unix('ls')` | Same as above |
| `eval('code')` | `feval(func_name, args)` or `str2func` |
| File operations | `movefile`, `copyfile`, `delete`, `mkdir` |
| Env vars | `getenv('VAR_NAME')` |

**Option 2: Disable blocking for trusted code** (team/personal use only)

Remove the specific function from the blocklist:
```yaml
security:
  blocked_functions_enabled: true
  blocked_functions:  # Remove "system" from this list
    - "eval"
    - "feval"
    - "unix"
    # "system" removed
```

**Option 3: Disable all blocking** (not recommended for production)

```yaml
security:
  blocked_functions_enabled: false
```

---

### Code Produces No Output

**Symptom:**
- `execute_code` returns empty output
- Variables appear to be unset
- No errors are raised

**Likely Causes:**
- Code ran but produced no console output (silent execution)
- Semicolon suppressing output
- Variables only exist in a local scope
- Workspace isolation cleared variables between calls

**Solution:**

1. **Add `disp()` to see intermediate values:**
   ```matlab
   result = expensive_calculation();
   disp(['Result: ', num2str(result)])  % Will appear in output
   ```

2. **Call `get_workspace` after `execute_code` to see all variables:**
   Ask the agent to call `get_workspace` to list all defined variables and their values.

3. **Check workspace isolation:**
   If enabled (default), `clear all` runs between sessions. Variables persist within a session but not across sessions.

4. **Return values explicitly:**
   MATLAB doesn't auto-print unless you omit the semicolon, but the server captures workspace variables:
   ```matlab
   x = 42  % No semicolon, but server still captures x
   ```

---

### Plotly Plot Conversion Failed

**Symptom:**
- Plot returns as static image only (no interactive Plotly version)
- No error message (silent failure)
- Some plots convert, others don't

**Likely Causes:**
- Plot type not supported (custom graphics, app objects)
- Figure properties not fully extracted
- Plotly JSON validation failed
- Too complex/large for Plotly conversion

**Supported Types:**
- ✅ Line plots
- ✅ Scatter plots
- ✅ Bar charts
- ✅ Histograms
- ✅ 3D surfaces
- ✅ Heatmaps
- ✅ Multi-axis subplots
- ❌ Custom graphics, patch objects, or app components

**Solution:**

1. **Enable debug logging** to see conversion errors:
   ```yaml
   server:
     log_level: "debug"
   ```
   Look for `plotly` or `extract_props` messages in the log.

2. **Use standard plotting functions:**
   ```matlab
   plot(x, y);        % ✅ Supported
   scatter(x, y);     % ✅ Supported
   patch(x, y);       % ❌ Not supported
   ```

3. **Disable Plotly conversion if not needed:**
   ```yaml
   output:
     plotly_conversion: false  # Return static images only
   ```

4. **Simplify complex layouts:**
   Split multi-panel figures into separate `figure()` calls if they use custom layouts:
   ```matlab
   figure('Position', [100 100 800 600]);  % ❌ Custom position
   % Better: use standard tiledlayout
   tiledlayout(2, 1);
   nexttile; plot(x, y);
   nexttile; plot(x, z);
   ```

---

### Result Truncated or Saved to File

**Symptom:**
- Output message says "Result saved to file: result_12345.txt"
- Values shown as `<array: 10000x1000>` instead of full data
- Inline text cut off mid-sentence

**Likely Causes:**
- Result exceeds `max_inline_text_length` (50,000 characters)
- Workspace has too many large variables
- Output contains a massive matrix/table

**Solution:**

1. **Access the full result file:**
   Use `read_data` or `get_job_result` to fetch the saved file.

2. **Increase truncation thresholds** (if safe for your setup):
   ```yaml
   output:
     max_inline_text_length: 100000  # Default: 50,000
     large_result_threshold: 50000   # Default: 10,000
   ```

3. **Reduce output size in code:**
   ```matlab
   % Instead of returning all 1M values:
   data = randn(1000000, 1);
   % Return only a summary:
   summary = [mean(data); std(data); min(data); max(data)];
   disp(summary)
   ```

4. **Clear unused variables:**
   ```matlab
   % Before expensive computation:
   clearvars
   ```

---

## Configuration

### Settings Not Taking Effect

**Symptom:**
- Configuration changes in `config.yaml` don't apply
- Server still uses old settings
- Environment variables ignored

**Likely Causes:**
- Configuration file not found or syntax error
- Server not restarted after config change
- Environment variable not set correctly
- Config file in wrong location

**Solution:**

1. **Verify config file is loaded:**
   ```bash
   matlab-mcp --config /path/to/config.yaml
   ```
   Check server startup log for: `Loaded config from: ...`

2. **Validate YAML syntax:**
   ```bash
   python -m yaml /path/to/config.yaml  # Checks for parse errors
   ```
   YAML is whitespace-sensitive; use spaces not tabs.

3. **Check environment variable format:**
   Environment variables override config file with `MATLAB_MCP_` prefix and double underscores for nesting:
   ```bash
   # Set pool min_engines to 4:
   export MATLAB_MCP_POOL__MIN_ENGINES=4
   
   # Set execution sync_timeout to 60:
   export MATLAB_MCP_EXECUTION__SYNC_TIMEOUT=60
   ```

4. **Restart the server after changes:**
   ```bash
   # Kill current server
   pkill -f matlab-mcp
   
   # Start with config:
   matlab-mcp --config ./config.yaml
   ```

5. **Check current effective config** via debug logging:
   ```yaml
   server:
     log_level: "debug"
   ```
   Server prints merged config on startup.

---

### Toolbox Functions Not Available

**Symptom:**
- `list_functions` returns empty list for a toolbox
- Function not found even though toolbox is installed
- Toolbox not listed in `list_toolboxes`

**Likely Causes:**
- Toolbox filtered out by `toolboxes` config
- Toolbox not actually installed
- Function name is incorrect

**Solution:**

1. **Check toolbox mode:**
   ```yaml
   toolboxes:
     mode: "whitelist"  # "all", "whitelist", or "blacklist"
     list:
       - "Signal Processing"  # Must match exact name
   ```

2. **List available toolboxes:**
   Call `list_toolboxes` to see exact names MATLAB reports.

3. **Use whitelist mode for security:**
   ```yaml
   toolboxes:
     mode: "whitelist"
     list:
       - "Signal Processing Toolbox"
       - "Statistics and Machine Learning Toolbox"
   ```

4. **Check function name:**
   Verify function exists in MATLAB:
   ```matlab
   help signal_name  % In MATLAB, not through server
   ```

---

## Networking

### SSE Connection Refused

**Symptom:**
- `ERR_CONNECTION_REFUSED` when connecting to SSE endpoint
- `Connection refused: localhost:8765`
- Agent can't reach the server

**Likely Causes:**
- Server not running
- Wrong port in config/agent config
- Firewall blocking port
- Server bound to wrong host (localhost vs 0.0.0.0)

**Solution:**

1. **Verify server is running:**
   ```bash
   ps aux | grep matlab-mcp
   ```

2. **Check configured port:**
   ```yaml
   server:
     port: 8765  # Default
     host: "0.0.0.0"  # 0.0.0.0 for remote, 127.0.0.1 for local
   ```

3. **Test local connection:**
   ```bash
   curl http://localhost:8765/health
   ```
   Should return JSON health status.

4. **Check firewall:**
   ```bash
   # macOS
   sudo lsof -i :8765
   
   # Linux
   sudo netstat -tlnp | grep 8765
   ```

5. **For remote access, use reverse proxy** (nginx, Caddy):
   ```nginx
   server {
       location /mcp {
           proxy_pass http://localhost:8765;
       }
   }
   ```
   Then connect agent to `https://yourdomain.com/mcp`.

6. **Enable SSE explicitly:**
   ```yaml
   server:
     transport: "sse"
   ```

---

### High Latency or Slow Responses

**Symptom:**
- Requests take 5+ seconds to respond
- Pool appears full (all engines busy)
- Requests queuing up

**Likely Causes:**
- Engine pool too small for concurrent requests
- Engine startup slow (MATLAB is slow to initialize)
- Code itself is genuinely slow
- Network latency (if using remote server)

**Solution:**

1. **Increase engine pool size:**
   ```yaml
   pool:
     min_engines: 4  # Start with more engines
     max_engines: 16  # Allow scaling up
   ```

2. **Reduce engine start timeout** if startup is slow:
   ```yaml
   pool:
     engine_start_timeout: 300  # Allow 5 minutes for MATLAB to start
   ```

3. **Enable proactive warmup** to keep engines ready:
   ```yaml
   pool:
     proactive_warmup_threshold: 0.8  # Start new engine if 80% busy
   ```

4. **Check queue length:**
   Call `get_pool_status` to see:
   - How many engines are busy
   - What the queue depth is
   - If bottleneck is pool or code

5. **For remote deployments, reduce network hops:**
   - Use CDN or caching proxy
   - Reduce result size with `max_inline_text_length`
   - Stream results incrementally

---

## Advanced Issues

### Engine Pool Never Scales Up

**Symptom:**
- `get_pool_status` shows all engines busy but no new engines created
- Jobs queue indefinitely
- Max engines not reached even under load

**Likely Causes:**
- `max_engines` set too low
- `proactive_warmup_threshold` not triggered
- Engine startup failing silently

**Solution:**

1. **Verify max_engines > min_engines:**
   ```yaml
   pool:
     min_engines: 2
     max_engines: 10  # Must be > min
   ```

2. **Check engine startup is working:**
   Enable debug logging and look for startup errors:
   ```yaml
   server:
     log_level: "debug"
   ```

3. **Lower proactive warmup threshold:**
   ```yaml
   pool:
     proactive_warmup_threshold: 0.6  # Start scaling at 60% utilization
   ```

4. **Manually trigger scaling** by checking pool:
   ```
   Call get_pool_status to see if new engines are created
   ```

---

### Memory Leak or Growing Memory Usage

**Symptom:**
- Server memory grows over time
- Never releases memory even after jobs complete
- Eventually runs out of memory

**Likely Causes:**
- Workspace not isolated between jobs
- Large figures not cleared
- Job results not cleaned up
- MATLAB engine memory not freed

**Solution:**

1. **Enable workspace isolation** (default):
   ```yaml
   execution:
     workspace_isolation: true  # Clears workspace between sessions
   ```

2. **Manually clear large variables:**
   ```matlab
   clear large_matrix
   clear functions
   ```

3. **Set shorter job retention:**
   ```yaml
   sessions:
     job_retention_seconds: 3600  # 1 hour (default: 24 hours)
   ```

4. **Monitor memory via dashboard:**
   Access `http://localhost:8766/dashboard` to see memory usage over time.

5. **Restart server periodically** (if memory leak persists):
   Add a systemd timer or cron job to restart every 24 hours.

---

### Custom Tools Not Registered

**Symptom:**
- Custom tools don't appear in MCP tools list
- Tool calls return "tool not found"
- YAML file exists but not loaded

**Likely Causes:**
- `custom_tools.yaml` file not found
- YAML syntax error
- Tool definitions invalid
- Config path is relative (not resolved correctly)

**Solution:**

1. **Check config file path:**
   ```yaml
   custom_tools:
     config_file: "./custom_tools.yaml"  # Relative to working directory
   ```

2. **Validate YAML syntax:**
   ```bash
   python -c "import yaml; yaml.safe_load(open('custom_tools.yaml'))"
   ```

3. **Check tool definitions:**
   ```yaml
   tools:
     - name: "my_function"
       matlab_function: "my_pkg.my_func"  # Must exist in MATLAB
       description: "Does something useful"
       parameters:
         x:
           type: "number"
           description: "Input value"
       returns:
         type: "object"
   ```

4. **Test tool in MATLAB directly:**
   ```matlab
   result = my_pkg.my_func(42)  % Should not error
   ```

5. **Enable debug logging:**
   ```yaml
   server:
     log_level: "debug"
   ```
   Look for messages about custom tool loading.

---

### Monitoring Dashboard Blank or Shows No Data

**Symptom:**
- Dashboard loads but shows zeros/empty
- Charts are empty
- Metrics endpoint returns empty objects

**Likely Causes:**
- Monitoring disabled in config
- Dashboard HTTP port not accessible
- Metrics store empty or not initialized
- JavaScript errors in browser console

**Solution:**

1. **Verify monitoring is enabled:**
   ```yaml
   monitoring:
     enabled: true
     dashboard_enabled: true
   ```

2. **Check dashboard URL:**
   ```
   http://localhost:8766/dashboard
   ```
   Port defaults to 8766; check `monitoring.http_port` in config.

3. **Check metrics are being recorded:**
   ```
   Call get_server_metrics via MCP tool
   ```
   Should return non-empty stats.

4. **Open browser console** (F12) and look for JavaScript errors:
   - Plotly.js not loading
   - API endpoint 404
   - CORS issues (if remote server)

5. **Rebuild metrics database:**
   ```bash
   rm ./monitoring/metrics.db  # Delete stale DB
   # Restart server—new DB will be created
   ```

---

## Debug Logging & Diagnostics

### Enable Debug Mode

Set log level to `debug` to see detailed server activity:

```yaml
server:
  log_level: "debug"
  log_file: "./logs/server.log"
```

Or via environment variable:
```bash
export MATLAB_MCP_SERVER__LOG_LEVEL=debug
matlab-mcp
```

Log file will show:
- Config loading and merging
- Engine pool operations (creation, scaling, health checks)
- Job execution details (start, finish, errors)
- Security validation decisions
- Monitoring events

### Collect Diagnostic Information

For bug reports, gather:

1. **Server version:**
   ```bash
   pip show matlab-mcp
   ```

2. **Environment info:**
   ```bash
   python --version
   matlab -r "version, exit"
   uname -a  # or `systeminfo` on Windows
   ```

3. **Config file (with sensitive info redacted):**
   ```bash
   cat config.yaml
   ```

4. **Last 100 lines of log file:**
   ```bash
   tail -100 ./logs/server.log > logs_excerpt.txt
   ```

5. **Pool status snapshot:**
   Call `get_pool_status` and save output

6. **Server health snapshot:**
   Call `get_server_health` and save output

7. **Minimal reproducible example:**
   Include exact MATLAB code that triggers the issue

### Common Log Patterns

| Log Message | Meaning | Action |
|---|---|---|
| `Loaded config from: ...` | Config successfully parsed | Check if paths are absolute |
| `Engine pool initialized: min=2 max=10` | Pool created with correct sizes | Verify settings |
| `Engine (engine-0) start timeout exceeded` | MATLAB took > 120s to start | Increase `engine_start_timeout` |
| `Health check failed: Engine unavailable` | Engine crashed or became unresponsive | Check MATLAB errors |
| `BlockedFunctionError: Function 'system' is blocked` | Security validation rejected code | Use alternative or disable |
| `Job promotion: sync→async timeout exceeded` | Code took > 30s, moved to background | Normal for long-running code |
| `SQLAlchemy warning: ...` | Database initialization message | Safe to ignore |

---

## Still Stuck?

### Get Help

1. **Check the FAQ:** [FAQ page](./FAQ.md) for common questions
2. **Review examples:** [Examples page](./Examples.md) for working code samples
3. **Read Configuration guide:** [Configuration page](./Configuration.md) for all settings
4. **Check Architecture guide:** [Architecture page](./Architecture.md) to understand data flow

### Report an Issue

Visit the **issue tracker** on GitHub:
- Check if your issue is already reported
- Include diagnostics from section above
- Provide minimal reproducible example
- Specify your platform (Windows/macOS/Linux) and MATLAB version

### Community Channels

- **GitHub Discussions:** Ask questions, share tips
- **GitHub Issues:** Report bugs
- **Pull Requests:** Contribute fixes or features

---

## Diagnostic Flowchart

```mermaid
flowchart TD
    A["Problem Occurs"] --> B{"Can you<br/>import matlab.engine?"}
    B -->|No| C["→ See: MATLAB Engine Won't Start"]
    B -->|Yes| D{"Does code<br/>execute at all?"}
    D -->|No| E["→ See: Code Execution Issues"]
    D -->|Yes| F{"Is output<br/>correct?"}
    F -->|No| G{"Is result<br/>truncated?"}
    G -->|Yes| H["→ See: Result Truncated"]
    G -->|No| I["→ See: Code Produces No Output"]
    F -->|Yes| J{"Are settings<br/>being applied?"}
    J -->|No| K["→ See: Settings Not Taking Effect"]
    J -->|Yes| L{"Can you<br/>connect to<br/>server?"]
    L -->|No| M["→ See: SSE Connection Refused"]
    L -->|Yes| N["✅ System Working<br/>Enable debug logging<br/>for detailed insights"]
```
