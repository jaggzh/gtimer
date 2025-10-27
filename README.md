# gtimer - Persistent Timer for Script Coordination

A lightweight timer utility that persists state in `/tmp`, allowing multiple independent processes to coordinate around shared timeouts. Perfect for situations where scripts, cron jobs, or separate programs need to check "is the time window still open?"

## Why gtimer?

Most timing problems are solved with `sleep` or `timeout`. But when you need **multiple independent processes** to coordinate around a shared deadline without a database or complex IPC, gtimer fills the gap.

**The core pattern**: One process starts a timer, other processes (running separately, maybe as different users) can check if time remains.

## Installation
```bash
# Copy to your bin directory
cp gtimer ~/bin/
chmod +x ~/bin/gtimer

# Or create a shorter alias
cd ~/bin && ln -s gtimer timer
```

## Usage
```
Usage: gtimer [OPTIONS] [DURATION]

DURATION           Duration without flag (e.g., gtimer 10s)
  -d, -t, --dur      Duration (e.g., 10s, 1.5m, 2h, 90)
  -n, --name         Timer name (default: "default")
  -s, --start-sleep  Sleep before starting timer
  
  --new              Create a new timer (resets if exists)
  --refresh          Reset/restart an existing timer
  
  --status, --st     Show time remaining in seconds
  --min              Show time remaining in minutes (implies --status)
  --hours            Show time remaining in hours (implies --status)
  --hms              Show time in HH:MM:SS format (implies --status)
  --float            Use floating point for time display
  
  -U, --no-user      Don't include UID in timer name (global timer)
  --sid              Include session ID in timer name
  
  -v, --verbose      Debug output to stderr
  -h, --help         Show this help

ENVIRONMENT:
  GTIMER_PFX         Prefix for timer names (e.g., "myproject")
  GTIMER_UID         Set to 0 to disable UID in names by default

EXIT STATUS:
  0    Timer is running (time remains)
  1    Timer expired or doesn't exist
```

## Basic Examples
```bash
# Simple loop that runs for 5 minutes
while gtimer 5m; do
    echo "Working..."
    ./do_work.sh
    sleep 10
done

# Check if a timer is still active
if gtimer -n mytask; then
    echo "Task timer still running"
fi

# Check remaining time
gtimer --status -n mytask              # 142 (seconds)
gtimer --st --float -n mytask          # 142.384729
gtimer --min -n mytask                 # 2 (minutes)
gtimer --hms -n mytask                 # 00:02:22
gtimer --hms --float -n mytask         # 00:02:22.384729

# Create/restart a timer explicitly
gtimer --new -n backup 24h             # Create new (or reset existing)
gtimer --refresh -n backup 24h         # Same as --new
```

## Real-World Use Cases

### 1. Voice Assistant / Manual Task Tracking

Perfect for "don't remind me again for X hours" scenarios:
```bash
# You just did your stretches, set a cooldown
gtimer --new -n back_stretches 6h

# Cron job checks independently (different process)
*/30 * * * * gtimer -n back_stretches || notify-send "Time to stretch your back!"
```

**Why gtimer?** The voice assistant and cron job are completely separate processes. No need for a database or shared state management.

### 2. Rate Limiting Across Multiple Scripts

Multiple scripts hitting the same API need to share rate limit state:
```bash
# Each script can check/update the shared window
export GTIMER_PFX="api"

if ! gtimer -n ratelimit; then
    # New rate limit window
    gtimer --new -n ratelimit 1h
    echo "0" > /tmp/api_calls_${UID}
fi

calls=$(cat /tmp/api_calls_${UID})
if (( calls < 100 )); then
    curl https://api.example.com/endpoint
    echo $((calls + 1)) > /tmp/api_calls_${UID}
else
    echo "Rate limited. $(gtimer --min -n ratelimit) minutes remaining"
    exit 1
fi
```

**Why gtimer?** Multiple unrelated scripts can coordinate rate limits without complex IPC or a central service.

### 3. Maintenance Windows

Deployment script sets a maintenance window; monitoring scripts check it:
```bash
# deploy.sh - runs once
echo "Starting deployment..."
gtimer --new --no-user -n maintenance 2h
./deploy_app.sh
echo "Deployment complete. Maintenance window active for:"
gtimer --hms --no-user -n maintenance

# health_check.sh - runs every 5 minutes via cron
if gtimer --no-user -n maintenance; then
    echo "In maintenance window, skipping alerts"
    exit 0
fi

# Normal health checks with alerting
./check_services.sh --alert-on-failure
```

**Why gtimer?** Monitoring runs as a different user/process. `--no-user` flag creates a system-wide timer both can see.

### 4. Build Cache Freshness

Skip expensive rebuilds if we built recently:
```bash
# Check if cached build is still fresh
if gtimer -n build_cache; then
    echo "Using cached build (fresh for $(gtimer --st -n build_cache)s more)"
    exit 0
fi

# Expensive build process
echo "Cache expired, rebuilding..."
make clean && make all
gtimer --new -n build_cache 1h
```

**Why gtimer?** Simple cache invalidation without tracking timestamps manually.

### 5. Deployment Timeout with Progress

Abort a deployment if it takes too long:
```bash
deploy_with_timeout() {
    gtimer --new -n deploy 30m
    
    ./deploy_app.sh &
    deploy_pid=$!
    
    while kill -0 $deploy_pid 2>/dev/null; do
        if ! gtimer -n deploy; then
            echo "Deployment timeout!"
            kill $deploy_pid
            return 1
        fi
        
        remaining=$(gtimer --min -n deploy)
        echo -ne "\rDeploying... ${remaining}m remaining   "
        sleep 5
    done
    
    wait $deploy_pid
}
```

### 6. Cron-Based Backup Monitoring

Start a timer manually, cron checks if it expires:
```bash
# After backup completes, start 24h timer
gtimer --new -n server_backup 24h

# Cron job checks every hour: 0 * * * *
if ! gtimer -n server_backup; then
    echo "Backup overdue!" | mail -s "Alert" admin@example.com
fi
```

**Why gtimer?** Decouples the backup process from monitoring. They don't need to know about each other.

### 7. Service Restart Throttling

Prevent restart loops by limiting restarts per time window:
```bash
safe_restart() {
    local service="$1"
    
    if ! gtimer -n restart_window; then
        # New window, reset counter
        gtimer --new -n restart_window 10m
        echo "0" > /tmp/restart_count_${UID}
    fi
    
    count=$(cat /tmp/restart_count_${UID})
    if (( count >= 3 )); then
        echo "Too many restarts. Wait $(gtimer --min -n restart_window) minutes"
        return 1
    fi
    
    systemctl restart "$service"
    echo $((count + 1)) > /tmp/restart_count_${UID}
    echo "Restarted $service (attempt $((count + 1))/3)"
}
```

### 8. Temporary Firewall Rules

Open a port temporarily, auto-close after timeout:
```bash
# open_port.sh - run once
sudo iptables -A INPUT -p tcp --dport 8080 -j ACCEPT
gtimer --new --no-user -n port_8080 1h
echo "Port 8080 opened for 1 hour"

# check_ports.sh - cron every minute: * * * * *
for timer in /tmp/timer_port_*; do
    [[ -f "$timer" ]] || continue
    port=${timer##*port_}
    
    if ! gtimer --no-user -n "port_${port}"; then
        sudo iptables -D INPUT -p tcp --dport "$port" -j ACCEPT
        echo "Auto-closed port $port (timer expired)"
    fi
done
```

### 9. SSH Session Duration Tracking

Remind users about long-running SSH sessions:
```bash
# Add to ~/.bashrc on production servers
if [[ -n "$SSH_CONNECTION" ]]; then
    export GTIMER_PFX="ssh"
    
    # Start 30-minute timer if not exists
    gtimer -n session >/dev/null 2>&1 || gtimer --new -n session 30m
    
    # Check on each prompt
    check_session() {
        if ! gtimer -n session >/dev/null 2>&1; then
            echo -e "\n⚠️  Session over 30 minutes old"
            gtimer --new -n session 30m
        fi
    }
    
    PROMPT_COMMAND="check_session"
fi
```

### 10. Test Retry with Total Timeout

Retry flaky tests but give up after a total time limit:
```bash
run_with_retries() {
    gtimer --new -n test_timeout 10m
    attempt=1
    
    while gtimer -n test_timeout; do
        echo "Attempt $attempt ($(gtimer --min -n test_timeout)m remaining)..."
        
        if pytest tests/flaky/; then
            echo "Tests passed!"
            return 0
        fi
        
        sleep $((2 ** attempt))  # Exponential backoff
        ((attempt++))
    done
    
    echo "Timeout after $attempt attempts"
    return 1
}
```

## Timer Naming

By default, timers are per-user to avoid conflicts:
```bash
# Creates: /tmp/timer_1002_default
gtimer 5m

# Creates: /tmp/timer_1002_mytask
gtimer -n mytask 10m

# Creates: /tmp/timer_1002_myproject_mytask
export GTIMER_PFX="myproject"
gtimer -n mytask 10m

# Creates: /tmp/timer_myproject_mytask (system-wide, all users)
export GTIMER_PFX="myproject"
gtimer --no-user -n mytask 10m
```

Use naming conventions for organization:
```bash
gtimer -n exercises.back 6h
gtimer -n exercises.legs 4h
gtimer -n work.deploy 2h
gtimer -n work.maintenance 1h
```

## Tips

- **Per-user by default**: Timers include your UID to prevent conflicts
- **System-wide timers**: Use `--no-user` for timers shared across users
- **Environment variables**: Set `GTIMER_PFX` to namespace all timers in a script
- **Disable UID**: `export GTIMER_UID=0` to make `--no-user` the default
- **Session-specific**: Use `--sid` for timers that should be shell-session-specific
- **Check without creating**: `gtimer -n foo` returns exit code 0/1 without creating timer
- **Time remaining**: Use `--status`, `--min`, `--hours`, or `--hms` for display

## When NOT to Use gtimer

- **Simple delays**: Use `sleep 10` instead of `gtimer 10s` in a loop
- **Single-process timeouts**: Use `timeout 30s command` for simple command timeouts
- **Complex state**: Use a proper database if you need more than "is time up?"
- **Persistence across reboots**: Timers are in `/tmp` and don't survive reboots

## The Core Insight

gtimer solves one problem really well: **letting independent processes coordinate around a shared deadline**. 

If your problem is "I need multiple scripts/crons/services to know if we're still in a time window," gtimer is your tool. For everything else, stick to `sleep`, `timeout`, or proper state management.

## License

MIT