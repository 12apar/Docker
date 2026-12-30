# Module 04 - Docker Logs and Inspection

## 1. Understanding Container Logs

Docker logs show messages produced by a container's main process and application.

Command:

```powershell
docker logs CONTAINER_NAME
```

Types of logs:

- Startup messages
- HTTP access logs
- Application errors

HTTP status codes:

- `200` — Request successful.
- `304` — Not Modified; cached response can be used.
- `404` — Requested resource not found.

## 2. Filtering and Following Logs

Last 10 lines:

```powershell
docker logs --tail 10 CONTAINER_NAME
```

Logs from the last 5 minutes:

```powershell
docker logs --since 5m CONTAINER_NAME
```

Include timestamps:

```powershell
docker logs -t CONTAINER_NAME
```

Follow logs in real time:

```powershell
docker logs -f CONTAINER_NAME
```

Press `Ctrl + C` to stop following logs. The container continues running.

## 3. Inspecting Container Configuration

Inspect all container details:

```powershell
docker inspect CONTAINER_NAME
```

Display selected information:

```powershell
docker inspect --format='Status: {{.State.Status}} | IP: {{.NetworkSettings.IPAddress}} | Image: {{.Config.Image}}' CONTAINER_NAME
```

Important fields:

- `State.Status` — Container state.
- `State.ExitCode` — Main process exit status.
- `State.OOMKilled` — Whether the container was killed due to an out-of-memory condition.
- `Config.Image` — Image used by the container.
- `NetworkSettings.IPAddress` — Container IP address.
- `HostConfig.PortBindings` — Port mapping configuration.
- `HostConfig.Memory` — Configured memory limit.
- `HostConfig.NanoCpus` — Configured CPU limit.

A value of `0` for Memory or NanoCpus means no explicit limit was configured through those settings.

## 4. Diagnosing Container Failures

Check all containers:

```powershell
docker ps -a
```

Read container logs:

```powershell
docker logs CONTAINER_NAME
```

Inspect its state:

```powershell
docker inspect --format='Status: {{.State.Status}} | Exit code: {{.State.ExitCode}} | Error: {{.State.Error}}' CONTAINER_NAME
```

Common exit codes:

- `0` — Successful completion.
- `1` — Generic error.
- `127` — Command not found in a shell.

An exit code is a clue, not necessarily the complete explanation. Logs help identify the cause.

## 5. Failure Diagnosis Practical

Created a controlled failure:

```powershell
docker run --name debug-practice nginx nonexistent-command
```

Observed error:

```text
/docker-entrypoint.sh: 47: exec: nonexistent-command: not found
```

Inspected the container:

```text
Status: exited | Exit code: 127 | Error:
```

Read its logs and confirmed the same error.

Diagnosis:

- The container attempted to execute a command that did not exist.
- Its main process exited.
- Exit code `127` indicated that the command could not be found.

Removed the failed test container:

```powershell
docker rm debug-practice
```

Verified that both website containers remained running:

- `my-docker-website` — host port `8081`.
- `my-docker-website-v2` — host port `8082`.

## 6. Practical Troubleshooting Workflow

1. Use `docker ps -a` to check container state.
2. Use `docker logs` to identify application errors.
3. Use `docker inspect` to examine state and configuration.
4. Compare the evidence to identify the likely cause.
5. Fix the underlying issue and verify again.

## Key Takeaways

- `docker logs` helps explain what happened inside the application.
- `docker inspect` reveals container configuration and state.
- `docker ps -a` shows running and stopped containers.

Together, these commands form a basic Docker troubleshooting toolkit.

---

**Module 04 Status: Completed**
