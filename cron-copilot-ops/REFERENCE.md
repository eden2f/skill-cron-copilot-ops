# CronCopilot Detailed Reference

> **Source**: [GitHub](https://github.com/eden2f/cron-copilot) | [Gitee](https://gitee.com/eden2f/cron-copilot)
>
> CronCopilot is a Python-based cron job management and monitoring system providing task scheduling, script management, execution monitoring, alert notifications, and self-healing capabilities.

> **Compatibility**: This reference is based on CronCopilot v0.1.0.

---

## Table of Contents

1. [Complete CLI Command Reference](#1-complete-cli-command-reference)
2. [Configuration File Reference](#2-configuration-file-reference)
3. [Schedule Expression Syntax](#3-schedule-expression-syntax)
4. [Holiday Configuration](#4-holiday-configuration)
5. [Alert & Notification Configuration](#5-alert--notification-configuration)
6. [Virtual Environment Isolation](#6-virtual-environment-isolation)
7. [Daemon Process Management](#7-daemon-process-management)
8. [Monitoring & Metrics](#8-monitoring--metrics)
9. [Troubleshooting Guide](#9-troubleshooting-guide)
10. [Complete Usage Examples](#10-complete-usage-examples)

---

## 1. Complete CLI Command Reference

### Global Options

All commands accept the following global options:

| Option | Short | Description |
|--------|-------|-------------|
| `--config <path>` | `-c` | Specify a custom configuration file path (default: `~/.croncopilot/config.yaml`). |
| `--verbose` | `-v` | Enable verbose/debug output. |

---

### `croncopilot init`

Initialize CronCopilot configuration and directory structure.

```bash
croncopilot init
```

**Behavior:**
- Creates the default configuration file at `~/.croncopilot/config.yaml`
- Initializes the SQLite database at `~/.croncopilot/data.db`
- Creates the log directory at `~/.croncopilot/logs/`
- Creates the scripts directory at `~/.croncopilot/scripts/`
- Creates the script versions directory at `~/.croncopilot/script_versions/`

If the configuration already exists, a prompt will ask whether to overwrite.

---

### `croncopilot start [OPTIONS]`

Start the CronCopilot scheduler.

```bash
# Foreground mode (default)
croncopilot start

# Daemon (background) mode
croncopilot start --daemon
```

| Option | Short | Description |
|--------|-------|-------------|
| `--daemon` | `-d` | Run as a background daemon process. PID is written to `~/.croncopilot/croncopilot.pid`. |
| `--foreground` | `-f` | Run in foreground mode (default behavior). Logs are printed to stdout/stderr. |

**Foreground mode**: The scheduler runs in the current terminal session. Logs are printed to stdout/stderr. Press `Ctrl+C` to stop gracefully.

**Daemon mode**: The process detaches from the terminal, writes its PID to `~/.croncopilot/croncopilot.pid`, and redirects output to the configured log file.

**Single-instance protection**: If another instance is already running, `croncopilot start` will stop it before starting a new one.

---

### `croncopilot stop`

Stop a running CronCopilot daemon process.

```bash
croncopilot stop
```

**Behavior:**
- Reads the PID from `~/.croncopilot/croncopilot.pid`
- Sends `SIGTERM` to the process for graceful shutdown
- Waits for the process to finish current task executions
- Removes the PID file after successful shutdown
- If the process does not respond within the timeout, sends `SIGKILL`

---

### `croncopilot status`

Display the current running status of CronCopilot.

```bash
croncopilot status
```

**Output includes:**
- Daemon running state (running / stopped)
- PID (if running)
- List of registered tasks (name, schedule type, status, priority)

---

### `croncopilot health`

Perform a system health check on CronCopilot.

```bash
croncopilot health
```

**Output includes:**
- CPU usage percentage with threshold comparison
- Memory usage percentage with threshold comparison
- Disk usage percentage with threshold comparison
- Load average (where available)

---

### `croncopilot task add [OPTIONS]`

Register a new scheduled task.

```bash
croncopilot task add --name <NAME> --script <SCRIPT> --schedule-type <TYPE> --schedule <EXPR> [OPTIONS]
```

| Option | Short | Required | Default | Description |
|--------|-------|----------|---------|-------------|
| `--name` | `-n` | **Yes** | — | Unique task name identifier. |
| `--script` | `-s` | **Yes** | — | Script path to execute (can be a registered script name or direct path). |
| `--schedule-type` | `-t` | **Yes** | — | Scheduling type: `cron`, `interval`, `daily`, `weekly`, `monthly`. |
| `--schedule` | `-S` | **Yes** | — | Schedule expression (format depends on `--schedule-type`). |
| `--priority` | `-p` | No | `5` | Task priority from 1 (lowest) to 10 (highest). Higher priority tasks execute first when multiple tasks are scheduled simultaneously. |
| `--holiday-mode` | | No | `none` | Holiday handling mode: `none`, `workday_only`, `holiday_only`, `skip_holiday`, `skip_workday`. |
| `--max-instances` | | No | `1` | Maximum number of concurrent running instances of this task (minimum 1). |
| `--depends-on` | | No | — | Task name this task depends on (can specify multiple times for multiple dependencies). The task will only execute after all dependencies complete successfully. |
| `--timeout` | | No | `3600` | Maximum execution time in seconds (minimum 1). The task is killed if it exceeds this limit. |
| `--max-retries` | | No | `3` | Number of retry attempts on failure (minimum 0). |
| `--description` | | No | — | Human-readable description of the task. |
| `--category` | | No | — | Task category for organization. |

**Example:**

```bash
croncopilot task add \
  --name daily-report \
  --script generate_report.py \
  --schedule-type cron \
  --schedule "30 9 * * 1-5" \
  --priority 8 \
  --holiday-mode workday_only \
  --timeout 1800 \
  --max-retries 3
```

**Automatic reload**: After adding a task, if the daemon is running, it will be automatically notified to reload the task list (via SIGHUP).

---

### `croncopilot task update <name> [OPTIONS]`

Update an existing task.

```bash
croncopilot task update daily-report [OPTIONS]
```

| Option | Description |
|--------|-------------|
| `--new-name` | New task name. |
| `--script` | New script path or registered script name. |
| `--schedule-type` | New schedule type: `cron`, `daily`, `weekly`, `monthly`, `interval`. |
| `--schedule` | New schedule expression. |
| `--priority` | New priority (1-10). |
| `--timeout` | New timeout in seconds. |
| `--max-retries` | New maximum retry attempts. |
| `--max-instances` | New maximum concurrent instances. |
| `--category` | New category (use empty string to clear). |
| `--description` | New description (use empty string to clear). |
| `--holiday-mode` | New holiday mode: `none`, `workday_only`, `holiday_only`, `skip_holiday`, `skip_workday`. |
| `--enable / --disable` | Enable or disable the task. |

**Behavior:**
- Only the specified fields are updated; unspecified fields remain unchanged.
- After update, the running daemon is automatically notified to reload tasks (via SIGHUP).
- Both schedule-type and schedule must be updated together if you change the schedule.

**Example:**

```bash
# Change the schedule and increase priority
croncopilot task update daily-report \
  --schedule "0 8 * * 1-5" \
  --priority 9

# Temporarily disable a task
croncopilot task update daily-report --disable
```

---

### `croncopilot task remove <name>`

Remove a registered task by name.

```bash
croncopilot task remove daily-report
```

| Option | Short | Description |
|--------|-------|-------------|
| `--force` | `-f` | Skip confirmation prompt and force remove the task. |

**Behavior:**
- Removes the task from the database
- Execution history is preserved
- If the task is currently running, it will complete its current execution
- After removal, the running daemon is automatically notified to reload the task list (via SIGHUP)

---

### `croncopilot task list`

List all registered tasks.

```bash
croncopilot task list
```

| Option | Short | Description |
|--------|-------|-------------|
| `--category <name>` | `-c` | Filter tasks by category. |
| `--status <state>` | `-s` | Filter tasks by status (`enabled` / `disabled`). |

**Output columns:** Name, Schedule Type, Schedule, Priority, Status, Holiday Mode, Category.

---

### `croncopilot task run <name>`

Manually trigger an immediate execution of a task.

```bash
croncopilot task run daily-report
```

**Behavior:**
- Executes the task once immediately, regardless of schedule
- Respects `--max-instances` limits
- Execution is recorded in history
- Does not affect the next scheduled execution time
- **Skips holiday checks** (manual execution always runs even if it's a holiday)

---

### `croncopilot task history <name>`

View the execution history of a task.

```bash
croncopilot task history daily-report
```

| Option | Short | Description |
|--------|-------|-------------|
| `--days <N>` | `-d` | View execution history for the last N days (default: 30). |
| `--limit <N>` | `-l` | Show the latest N records (default: 20). |
| `--stats-only` | — | Show statistics summary only (total runs, success/failure counts, average duration, last run). |

**Statistics output includes:**
- Total runs in the time period
- Success count and percentage
- Failure count and percentage
- Average, minimum, and maximum duration
- Last run time and status

**Execution records output columns:**
- Start Time
- Status (success/failure/running/pending, color-coded)
- Trigger Type (scheduled/manual/retry)
- Duration
- Exit Code
- Error message (if any)

---

### `croncopilot script add [OPTIONS]`

Register a script for use with tasks.

```bash
croncopilot script add --path <PATH> [OPTIONS]
```

| Option | Short | Required | Default | Description |
|--------|-------|----------|---------|-------------|
| `--path` | `-p` | **Yes** | — | Absolute or relative path to the script file. |
| `--name` | `-n` | No | filename stem | Registered name for the script. Defaults to the filename without extension. |
| `--venv` | | No | — | Path to a Python virtual environment to use for execution. |
| `--author` | `-a` | No | — | Script author. |
| `--description` | `-d` | No | — | Script description. |
| `--category` | `-c` | No | — | Script category for organization. |

**Behavior:**
- Creates a backup copy in `~/.croncopilot/script_versions/`
- Records script metadata (hash, size, registration time, version history)

---

### `croncopilot script remove <name>`

Remove a registered script.

```bash
croncopilot script remove generate_report
```

| Option | Description |
|--------|-------------|
| `--delete-file` | Also delete the actual script file from disk (by default, only the registration is removed). |

**Note:** Tasks using this script will not be disabled automatically; they will continue to reference the script path.

---

### `croncopilot script list`

List all registered scripts.

```bash
croncopilot script list
```

| Option | Short | Description |
|--------|-------|-------------|
| `--category <name>` | `-c` | Filter scripts by category. |

**Output columns:** Name, Author, Category, Version Count, Path.

---

### `croncopilot script info <name>`

Show detailed information about a registered script.

```bash
croncopilot script info generate_report
```

**Output includes:**
- Name, file path, author, description, category
- Virtual environment path (if set)
- File hash (if available)
- Version count
- Creation and last modified timestamps
- Full version history (timestamps and version paths)

---

### `croncopilot script update <name> [OPTIONS]`

Update a registered script's file path or metadata.

```bash
croncopilot script update generate_report [OPTIONS]
```

| Option | Short | Default | Description |
|--------|-------|---------|-------------|
| `--path` | `-p` | — | New script file path. When specified, the new file replaces the old one; if content differs, the old version is automatically backed up to `~/.croncopilot/script_versions/`. |
| `--author` | `-a` | — | New author name. |
| `--description` | `-d` | — | New description (use empty string to clear). |
| `--category` | `-c` | — | New category (use empty string to clear). |
| `--venv` | | — | New virtual environment path. |

**Behavior:**
- Only the specified fields are updated; unspecified fields remain unchanged.
- When `--path` is specified, the new script file is copied to the managed scripts directory. If the file content has changed, the previous version is automatically backed up before replacement.
- If neither `--path` nor any metadata option is given, the command prints a usage hint and exits.

**Examples:**

```bash
# Upgrade the script file (auto-backs up old version if content differs)
croncopilot script update generate_report --path /opt/scripts/report_v2.py

# Update metadata only
croncopilot script update generate_report --author "Eden" --description "v2.0 with CSV support"

# Change virtual environment
croncopilot script update generate_report --venv /opt/venvs/report-v2
```

---

## 2. Configuration File Reference

The default configuration file is located at `~/.croncopilot/config.yaml`.

```yaml
# =============================================================================
# CronCopilot Default Configuration
# =============================================================================

# Scheduler Configuration
scheduler:
  max_workers: 4          # Thread pool maximum worker threads
  max_instances: 1        # Same task maximum concurrent instances
  timezone: "Asia/Shanghai"

# Storage Configuration
storage:
  db_path: "~/.croncopilot/data.db"

# Logging Configuration
log:
  log_dir: "~/.croncopilot/logs"
  level: "INFO"           # DEBUG / INFO / WARNING / ERROR / CRITICAL
  max_days: 30            # Log retention days
  json_format: true       # Output logs in JSON format

# Alert Configuration
alert:
  failure_immediate: true              # Alert immediately on failure
  consecutive_failure_threshold: 3     # Alert after N consecutive failures
  cooldown_seconds: 300                # Cooldown period between alerts for same task

  email:
    enabled: false
    smtp_host: ""
    smtp_port: 587
    use_tls: true
    username: ""
    password: ""
    sender: ""
    recipients: []

# Recovery and Health Check Configuration
recovery:
  max_retries: 3          # Maximum retry attempts
  retry_delay: 10.0       # Initial retry delay in seconds
  backoff_factor: 2.0     # Exponential backoff factor
  health_check_interval: 60  # Health check interval in seconds
  cpu_threshold: 90.0     # CPU usage alert threshold (%)
  memory_threshold: 90.0  # Memory usage alert threshold (%)
  disk_threshold: 90.0    # Disk usage alert threshold (%)
  task_timeout: 3600      # Task timeout in seconds

# Script Management Configuration
script:
  script_dir: "~/.croncopilot/scripts"
  version_dir: "~/.croncopilot/script_versions"
  max_versions: 10        # Max versions per script to retain

# PID File Path
pid_file: "~/.croncopilot/croncopilot.pid"
```

### Configuration Field Details

| Section | Field | Type | Validation | Description |
|---------|-------|------|------------|-------------|
| `scheduler.max_workers` | int | ≥1 | Maximum concurrent task threads. Increase for I/O-heavy workloads. |
| `scheduler.max_instances` | int | ≥1 | Default maximum concurrent instances per task. |
| `scheduler.timezone` | string | — | IANA timezone string for interpreting cron expressions. |
| `storage.db_path` | string | — | SQLite database file path, supports ~ expansion. |
| `log.level` | string | DEBUG/INFO/WARNING/ERROR/CRITICAL | Minimum log level. |
| `log.log_dir` | string | — | Log directory path. |
| `log.max_days` | int | ≥1 | Log retention days. |
| `log.json_format` | bool | — | Whether to output logs in JSON format. |
| `alert.failure_immediate` | bool | — | Trigger alert immediately on any task failure. |
| `alert.consecutive_failure_threshold` | int | ≥1 | Trigger alert after N consecutive failures. |
| `alert.cooldown_seconds` | int | ≥0 | Prevent alert spam by enforcing minimum seconds between alerts per task. |
| `alert.email.enabled` | bool | — | Enable email notification channel. |
| `alert.email.smtp_host` | string | Required if email enabled | SMTP server hostname. |
| `alert.email.smtp_port` | int | — | SMTP server port (typically 587 for TLS, 465 for SSL). |
| `alert.email.use_tls` | bool | — | Enable TLS encryption for SMTP. |
| `alert.email.username` | string | — | SMTP username (if required). Can also be set via `CRONCOPILOT_SMTP_USER` env var. |
| `alert.email.password` | string | — | SMTP password (if required). Can also be set via `CRONCOPILOT_SMTP_PASSWORD` env var. |
| `alert.email.sender` | string | — | From address for alert emails. |
| `alert.email.recipients` | list[string] | Required if email enabled | List of recipient email addresses. |
| `recovery.max_retries` | int | ≥0 | Default maximum retry attempts per task. |
| `recovery.retry_delay` | float | ≥0 | Initial retry delay in seconds. |
| `recovery.backoff_factor` | float | ≥1.0 | Exponential backoff multiplier (2.0 = delay doubles each retry). |
| `recovery.health_check_interval` | int | — | Health check interval in seconds. |
| `recovery.cpu_threshold` | float | 0-100 | CPU usage alert threshold (%). |
| `recovery.memory_threshold` | float | 0-100 | Memory usage alert threshold (%). |
| `recovery.disk_threshold` | float | 0-100 | Disk usage alert threshold (%). |
| `recovery.task_timeout` | int | ≥1 | Default task timeout in seconds. |
| `script.script_dir` | string | — | Script storage directory. |
| `script.version_dir` | string | — | Script version history directory. |
| `script.max_versions` | int | ≥1 | Max versions to retain per script. |
| `pid_file` | string | — | PID file path for daemon mode. |

---

## 3. Schedule Expression Syntax

### Standard Cron Expression (5-field)

```
┌───────── minute (0-59)
│ ┌─────── hour (0-23)
│ │ ┌───── day of month (1-31)
│ │ │ ┌─── month (1-12)
│ │ │ │ ┌─ day of week (0-6, 0=Sunday)
│ │ │ │ │
* * * * *
```

**Special Characters:**

| Character | Description | Example |
|-----------|-------------|---------|
| `*` | Any value | `* * * * *` — every minute |
| `,` | Value list separator | `1,15,30 * * * *` — at minute 1, 15, and 30 |
| `-` | Range of values | `1-5` — Monday through Friday (in day-of-week) |
| `/` | Step values | `*/15 * * * *` — every 15 minutes |

**Common Cron Expressions:**

| Expression | Description |
|------------|-------------|
| `* * * * *` | Every minute |
| `*/5 * * * *` | Every 5 minutes |
| `0 * * * *` | Every hour at minute 0 |
| `0 9 * * *` | Every day at 09:00 |
| `30 9 * * 1-5` | Weekdays at 09:30 |
| `0 0 * * *` | Every day at midnight |
| `0 9,18 * * *` | Every day at 09:00 and 18:00 |
| `0 0 1 * *` | First day of every month at midnight |
| `0 0 * * 0` | Every Sunday at midnight |
| `0 0 1 1 *` | January 1st at midnight (yearly) |
| `0 */2 * * *` | Every 2 hours |
| `0 9 * * 1` | Every Monday at 09:00 |
| `15 10 1,15 * *` | 1st and 15th of each month at 10:15 |

### Interval Expression

Format: `<number><unit>`

| Unit | Description | Example |
|------|-------------|---------|
| `s` | Seconds | `30s` — every 30 seconds |
| `m` | Minutes | `5m` — every 5 minutes |
| `h` | Hours | `2h` — every 2 hours |
| `d` | Days | `1d` — every day |

Use with `--schedule-type interval`:

```bash
croncopilot task add --name heartbeat --script ping.py \
  --schedule-type interval --schedule "30s"
```

### Preset Schedule Types

**daily**: Runs once per day. The `--schedule` value specifies the time in `HH:MM` format.

```bash
croncopilot task add --name daily-cleanup --script cleanup.py \
  --schedule-type daily --schedule "03:00"
```

**weekly**: Runs once per week. The `--schedule` value specifies `<DAY>@HH:MM` where DAY is `mon`, `tue`, `wed`, `thu`, `fri`, `sat`, `sun`.

```bash
croncopilot task add --name weekly-report --script report.py \
  --schedule-type weekly --schedule "mon@09:00"
```

**monthly**: Runs once per month. The `--schedule` value specifies `<DAY>@HH:MM` where DAY is 1-31.

```bash
croncopilot task add --name monthly-billing --script billing.py \
  --schedule-type monthly --schedule "1@00:00"
```

---

## 4. Holiday Configuration

CronCopilot includes built-in support for Chinese statutory holidays (中国法定节假日), enabling intelligent scheduling that accounts for holidays and adjusted workdays (调休).

### Holiday Data Source

Holiday data is provided by the `chinesecalendar` library. Update this package annually to get the latest holiday data:

```bash
pip install -U chinesecalendar
```

Holiday data includes:
- All Chinese statutory holidays (Spring Festival, National Day, etc.)
- Adjusted workdays (调休/补班 — weekend days that become workdays)
- Regular weekends (Saturday and Sunday)

### Holiday Modes

Set via `--holiday-mode` when adding a task:

#### `none` (default)

The task runs according to its schedule with **no holiday awareness**. Weekends and holidays are treated as regular days.

```bash
croncopilot task add --name always-run --script job.py \
  --schedule "0 9 * * *" --holiday-mode none
```

#### `workday_only`

The task runs **only on workdays**:
- Skips Saturdays and Sundays (unless they are adjusted workdays / 调休)
- Skips Chinese statutory holidays
- **Executes** on adjusted workdays (调休日 that fall on weekends)

```bash
croncopilot task add --name weekday-report --script report.py \
  --schedule "0 9 * * *" --holiday-mode workday_only
```

**Example behavior for Spring Festival week:**
- Adjusted workday (Sat before Spring Festival): **Executes** ✓
- Spring Festival holidays (Mon-Fri): **Skipped** ✗
- Regular Saturday/Sunday: **Skipped** ✗

#### `holiday_only`

The task runs **only on holidays** (statutory holidays and regular weekends). It does **not** run on adjusted workdays.

```bash
croncopilot task add --name holiday-backup --script backup.py \
  --schedule "0 2 * * *" --holiday-mode holiday_only
```

#### `skip_holiday`

The task runs on **all days except Chinese statutory holidays**. Regular weekends are treated normally (task executes if schedule matches).

```bash
croncopilot task add --name skip-holiday-job --script job.py \
  --schedule "0 9 * * *" --holiday-mode skip_holiday
```

#### `skip_workday`

The task runs **only on non-workdays** — it skips regular workdays (Monday–Friday, excluding holidays) and adjusted workdays (调休), but executes on weekends and statutory holidays.

```bash
croncopilot task add --name weekend-maintenance --script maintenance.py \
  --schedule "0 3 * * *" --holiday-mode skip_workday
```

**Comparison:**

| Day Type | `none` | `workday_only` | `holiday_only` | `skip_holiday` | `skip_workday` |
|----------|----------|----------------|-----------------|----------------|----------------|
| Regular weekday | ✓ Run | ✓ Run | ✗ Skip | ✓ Run | ✗ Skip |
| Regular weekend | ✓ Run | ✗ Skip | ✓ Run | ✓ Run | ✓ Run |
| Statutory holiday | ✓ Run | ✗ Skip | ✓ Run | ✗ Skip | ✓ Run |
| Adjusted workday (调休) | ✓ Run | ✓ Run | ✗ Skip | ✓ Run | ✗ Skip |

---

## 5. Alert & Notification Configuration

### Email Notification (SMTP)

Configure in `config.yaml` under `alert.email`:

```yaml
alert:
  email:
    enabled: true
    smtp_host: "smtp.gmail.com"
    smtp_port: 587
    use_tls: true
    username: "your-email@gmail.com"
    password: "your-app-password"
    sender: "CronCopilot <croncopilot@your-domain.com>"
    recipients:
      - "admin@your-domain.com"
      - "oncall@your-domain.com"
```

For security, you can set SMTP credentials via environment variables instead:
- `CRONCOPILOT_SMTP_USER`
- `CRONCOPILOT_SMTP_PASSWORD`

These environment variables take precedence over values in the config file.

### Alert Trigger Conditions

#### Immediate Failure Alert

Triggered when **any** task execution fails (non-zero exit code, exception, or timeout).

```yaml
alert:
  failure_immediate: true
```

#### Consecutive Failure Alert

Triggered when a task fails **N times in a row**. Useful for distinguishing transient errors from persistent issues.

```yaml
alert:
  consecutive_failure_threshold: 3  # alert after 3 consecutive failures
```

#### Alert Cooldown

To prevent alert flooding, a cooldown period can be set per task:

```yaml
alert:
  cooldown_seconds: 300  # 5 minutes between repeated alerts for the same task
```

---

## 6. Virtual Environment Isolation

CronCopilot supports running each script in its own isolated Python virtual environment, preventing dependency conflicts between tasks.

### Specifying a Virtual Environment

When registering a script:

```bash
# Create a venv for the script
python3 -m venv /opt/venvs/report-env
/opt/venvs/report-env/bin/pip install pandas openpyxl

# Register the script with its venv
croncopilot script add \
  --path /opt/scripts/generate_report.py \
  --name generate_report \
  --venv /opt/venvs/report-env
```

### How It Works

When a task associated with a venv-configured script executes:
1. CronCopilot uses the venv's Python interpreter (`<venv>/bin/python`)
2. Only packages installed in that venv are available to the script
3. The system Python environment is unaffected

### Best Practices

1. **One venv per project group**: Scripts with shared dependencies can share a venv.

   ```bash
   # Shared venv for all reporting scripts
   python3 -m venv /opt/venvs/reporting
   /opt/venvs/reporting/bin/pip install -r /opt/scripts/reporting/requirements.txt
   ```

2. **Pin dependency versions**: Use `requirements.txt` with pinned versions.

   ```
   pandas==2.1.0
   openpyxl==3.1.2
   ```

3. **Separate conflicting dependencies**: If two scripts need different versions of the same library, use separate venvs.

   ```bash
   croncopilot script add --path script_a.py --name script-a --venv /opt/venvs/env-a
   croncopilot script add --path script_b.py --name script-b --venv /opt/venvs/env-b
   ```

4. **Document venv contents**: Keep a `requirements.txt` alongside each venv for reproducibility.

---

## 7. Daemon Process Management

### Foreground vs. Daemon Mode

| Aspect | Foreground (`croncopilot start`) | Daemon (`croncopilot start -d`) |
|--------|------|--------|
| Terminal attachment | Attached, logs to stdout | Detached, logs to file |
| Stop method | `Ctrl+C` | `croncopilot stop` |
| Survives terminal close | No | Yes |
| PID file | Created at `~/.croncopilot/croncopilot.pid` | Created at `~/.croncopilot/croncopilot.pid` |
| Recommended for | Development, debugging | Production deployment |

### PID File Management

- Location: `~/.croncopilot/croncopilot.pid`
- Created on both foreground and daemon start
- Removed on clean shutdown
- Stale PID files are automatically detected and cleaned up

### Graceful Shutdown

When `croncopilot stop` is issued:
1. `SIGTERM` is sent to the daemon process
2. The scheduler stops accepting new task executions
3. Currently running tasks are allowed to finish
4. PID file is removed

### Configuration Hot Reload (SIGHUP)

The scheduler automatically monitors the config file for changes and reloads when modified. You can also manually trigger a reload by sending SIGHUP:

```bash
kill -HUP $(cat ~/.croncopilot/croncopilot.pid)
```

**What is reloaded:**
- Configuration settings (alert, log, recovery thresholds)
- Task definitions (automatically reloaded via CLI commands)

**What is NOT reloaded (requires restart):**
- Database path
- Scheduler `max_workers`
- PID file path

### System Service Deployment (Manual)

The `croncopilot service` command is not exposed in the CLI, but you can use the Python API or manually create service files.

Templates are available in the `deploy/` directory of the source repository.

#### systemd Service (Linux)

Create `/etc/systemd/system/croncopilot.service`:

```ini
[Unit]
Description=CronCopilot - Python Cron Job Manager
After=network.target

[Service]
Type=forking
User=croncopilot
Group=croncopilot
PIDFile=/home/croncopilot/.croncopilot/croncopilot.pid
ExecStart=/usr/local/bin/croncopilot start --daemon
ExecStop=/usr/local/bin/croncopilot stop
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Then:

```bash
sudo systemctl daemon-reload
sudo systemctl enable croncopilot
sudo systemctl start croncopilot

# Check status
sudo systemctl status croncopilot
```

#### launchd Service (macOS)

Create `~/Library/LaunchAgents/com.croncopilot.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN"
  "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.croncopilot</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/croncopilot</string>
        <string>start</string>
        <string>--daemon</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
    <key>KeepAlive</key>
    <true/>
    <key>StandardOutPath</key>
    <string>/Users/you/.croncopilot/logs/croncopilot.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/you/.croncopilot/logs/croncopilot.err</string>
</dict>
</plist>
```

Then:

```bash
launchctl load ~/Library/LaunchAgents/com.croncopilot.plist

# Unload the service
launchctl unload ~/Library/LaunchAgents/com.croncopilot.plist
```

### Windows Service (via WSL2)

CronCopilot can run inside WSL2 on Windows:

```bash
# Inside WSL2
croncopilot start --daemon

# To auto-start with WSL, add to ~/.bashrc or ~/.profile:
croncopilot start --daemon 2>/dev/null || true
```

For a more robust setup, configure a Windows Task Scheduler entry to launch WSL and start CronCopilot on boot.

---

## 8. Monitoring & Metrics

### Task Execution Tracking

Every task execution is recorded with:
- Execution ID (unique identifier)
- Start and end timestamps
- Duration in seconds
- Exit code
- Status: `success`, `failure`, `timeout`, `killed`, `running`, `pending`
- Error message (if any)
- Trigger type: `scheduled`, `manual`, `retry`

### System Resource Metrics

CronCopilot periodically collects system resource metrics:

| Metric | Description | Alert Threshold |
|--------|-------------|-----------------|
| CPU Usage (%) | System-wide CPU utilization | `recovery.cpu_threshold` |
| Memory Usage (%) | System RAM utilization | `recovery.memory_threshold` |
| Disk Usage (%) | Disk space utilization | `recovery.disk_threshold` |
| Load Average | System load average (where available) | — |

### Execution History & Statistics

View task execution history and statistics:

```bash
# Full history for a specific task
croncopilot task history daily-report

# Statistics only
croncopilot task history daily-report --stats-only

# System health check
croncopilot health
```

**Available statistics:**
- Total executions in time period
- Success / failure counts and percentages
- Average, minimum, and maximum execution duration
- Last execution result and timestamp

---

## 9. Troubleshooting Guide

### Task Not Executing on Schedule

**Symptoms:** Task is registered but does not run at the expected time.

**Solutions:**
1. Verify the scheduler is running: `croncopilot status`
2. Check the task is enabled: `croncopilot task list`
3. Verify the schedule expression: double-check field order (min hour day month weekday)
4. Check timezone configuration in `config.yaml` (`scheduler.timezone`)
5. Check holiday mode — task may be skipped due to holiday settings
6. Review logs: Check the logs in `~/.croncopilot/logs/`

### Script Execution Failure

**Symptoms:** Task runs but reports failure status.

**Solutions:**
1. Check the execution history for error messages: `croncopilot task history <name>`
2. Test the script manually: `python3 /path/to/script.py`
3. If using a venv, verify the venv is valid: `<venv>/bin/python --version`
4. Check file permissions: `ls -la /path/to/script.py`
5. Check the task timeout setting — task may be killed before completion

### Daemon Unexpectedly Exits

**Symptoms:** The daemon process stops without `croncopilot stop` being called.

**Solutions:**
1. Check the logs in `~/.croncopilot/logs/` for errors before the crash
2. Verify available memory — OOM killer may have terminated the process
3. Check PID file status: `cat ~/.croncopilot/croncopilot.pid`
4. Use systemd or launchd with `Restart=on-failure` for automatic recovery
5. Check disk space — full disks can cause database write failures

### Configuration Hot Reload Not Working

**Symptoms:** Changes to `config.yaml` are not reflected automatically.

**Solutions:**
1. Manual reload: `kill -HUP $(cat ~/.croncopilot/croncopilot.pid)`
2. Check logs for reload confirmation or errors
3. Some settings require a full restart (see [Daemon Process Management](#7-daemon-process-management))
4. Validate YAML syntax: `python3 -c "import yaml; yaml.safe_load(open('config.yaml'))"`

### Database Locking Issues

**Symptoms:** "database is locked" errors in logs.

**Solutions:**
1. Check for external processes accessing the database file
2. Verify only one instance of CronCopilot is running
3. Ensure the database directory is writable

### Permission Issues

**Symptoms:** "Permission denied" errors when executing scripts or writing logs.

**Solutions:**
1. Verify the CronCopilot process user has read access to script files
2. Verify write access to log directories: `ls -la ~/.croncopilot/logs/`
3. Verify write access to the database file directory
4. If running as a systemd service, check the `User` and `Group` settings
5. For venv scripts, ensure the venv Python binary is executable

---

## 10. Complete Usage Examples

### Example 1: Getting Started — First Cron Task

Install CronCopilot, initialize, and create your first scheduled task.

```bash
# Clone repository
git clone https://gitee.com/eden2f/cron-copilot
cd cron-copilot

# Install CronCopilot
pip install .

# Initialize configuration and directories
croncopilot init

# Create a simple script
cat > ~/scripts/hello.py << 'EOF'
import datetime
print(f"Hello from CronCopilot! Current time: {datetime.datetime.now()}")
EOF

# Register the script
croncopilot script add --path ~/scripts/hello.py --name hello

# Create a task that runs every 5 minutes
croncopilot task add \
  --name hello-world \
  --script hello \
  --schedule-type interval \
  --schedule "5m"

# Start CronCopilot in foreground to verify
croncopilot start

# (In another terminal) Check status
croncopilot status
```

### Example 2: Holiday-Aware Workday Report

Configure a report task that runs only on Chinese workdays.

```bash
# Register the report script
croncopilot script add --path /opt/scripts/daily_report.py --name daily-report

# Create task: runs at 09:30 on workdays only (skips weekends & holidays)
croncopilot task add \
  --name workday-report \
  --script daily-report \
  --schedule-type cron \
  --schedule "30 9 * * *" \
  --holiday-mode workday_only \
  --priority 8 \
  --timeout 1800 \
  --max-retries 2 \
  --description "Generate daily business report on workdays"
```

### Example 3: Script with Virtual Environment Isolation

Register a script with its own isolated Python environment.

```bash
# Create a dedicated virtual environment
python3 -m venv /opt/venvs/data-pipeline
/opt/venvs/data-pipeline/bin/pip install pandas==2.1.0 sqlalchemy==2.0.20 requests==2.31.0

# Register the script with venv
croncopilot script add \
  --path /opt/scripts/data_pipeline.py \
  --name data-pipeline \
  --venv /opt/venvs/data-pipeline

# Create task
croncopilot task add \
  --name etl-pipeline \
  --script data-pipeline \
  --schedule-type cron \
  --schedule "0 2 * * *" \
  --timeout 7200 \
  --description "Nightly ETL data pipeline"
```

### Example 4: Task Dependency Chain (A → B → C)

Set up three tasks where B depends on A, and C depends on B.

```bash
# Register scripts
croncopilot script add --path /opt/scripts/extract.py --name extract
croncopilot script add --path /opt/scripts/transform.py --name transform
croncopilot script add --path /opt/scripts/load.py --name load

# Task A: Extract data (no dependencies)
croncopilot task add \
  --name etl-extract \
  --script extract \
  --schedule-type cron \
  --schedule "0 1 * * *" \
  --priority 10 \
  --timeout 3600

# Task B: Transform data (depends on A)
croncopilot task add \
  --name etl-transform \
  --script transform \
  --schedule-type cron \
  --schedule "0 1 * * *" \
  --depends-on etl-extract \
  --priority 8 \
  --timeout 3600

# Task C: Load data (depends on B)
croncopilot task add \
  --name etl-load \
  --script load \
  --schedule-type cron \
  --schedule "0 1 * * *" \
  --depends-on etl-transform \
  --priority 6 \
  --timeout 1800
```

When triggered, `etl-extract` runs first. Upon success, `etl-transform` starts. Upon its success, `etl-load` runs.

### Example 5: Email Alert Notification

Configure CronCopilot to send email alerts on task failures.

```bash
# Edit config.yaml to enable email alerts
cat >> ~/.croncopilot/config.yaml << 'EOF'

# Override alert settings
alert:
  failure_immediate: true
  consecutive_failure_threshold: 3
  cooldown_seconds: 300

  email:
    enabled: true
    smtp_host: "smtp.gmail.com"
    smtp_port: 587
    use_tls: true
    username: "your-email@gmail.com"
    password: "your-app-specific-password"
    sender: "CronCopilot <croncopilot@your-domain.com>"
    recipients:
      - "admin@your-domain.com"
      - "oncall@your-domain.com"
EOF

# Reload configuration if daemon is running
kill -HUP $(cat ~/.croncopilot/croncopilot.pid)
```

Or use environment variables for credentials:
```bash
export CRONCOPILOT_SMTP_USER="your-email@gmail.com"
export CRONCOPILOT_SMTP_PASSWORD="your-app-password"
croncopilot start --daemon
```

### Example 6: Updating Tasks and Automatic Reload

Modify tasks without restarting the daemon.

```bash
# Start daemon
croncopilot start --daemon

# Add a task running every hour
croncopilot task add \
  --name hourly-check \
  --script health_check.py \
  --schedule-type interval \
  --schedule "1h"

# Later, decide to change the schedule to every 30 minutes
croncopilot task update hourly-check --schedule "30m"

# (The daemon automatically reloads the updated task)

# Verify the change
croncopilot task list
```

### Example 7: Batch Managing Multiple Tasks

Set up and manage a suite of related cron tasks.

```bash
# Register all scripts at once
for script in backup.py cleanup.py report.py sync.py monitor.py; do
  croncopilot script add --path /opt/scripts/$script --name ${script%.py}
done

# Create a batch of tasks
croncopilot task add --name nightly-backup \
  --script backup --schedule-type cron --schedule "0 2 * * *" --priority 10 --timeout 7200

croncopilot task add --name log-cleanup \
  --script cleanup --schedule-type cron --schedule "0 3 * * *" --priority 5 --timeout 600 \
  --depends-on nightly-backup

croncopilot task add --name daily-report \
  --script report --schedule-type cron --schedule "0 9 * * 1-5" --priority 8 --timeout 1800 \
  --holiday-mode workday_only

croncopilot task add --name data-sync \
  --script sync --schedule-type interval --schedule "15m" --priority 7 \
  --max-instances 1 --max-retries 2

croncopilot task add --name system-monitor \
  --script monitor --schedule-type interval --schedule "5m" --priority 9

# List all tasks to verify
croncopilot task list

# Manually test one task
croncopilot task run daily-report

# Check its execution
croncopilot task history daily-report
```
