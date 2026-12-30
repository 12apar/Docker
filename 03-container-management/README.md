# Module 03 — Container Management

## Objective

Learn how to manage Docker containers throughout their lifecycle, configure environment variables, and control container resource consumption.

## 1. Container Lifecycle Management

Practised the following Docker commands:

| Command                    | Purpose                      |
| -------------------------- | ---------------------------- |
| `docker stop CONTAINER`    | Stops a running container    |
| `docker start CONTAINER`   | Starts a stopped container   |
| `docker restart CONTAINER` | Restarts a container         |
| `docker pause CONTAINER`   | Suspends container processes |
| `docker unpause CONTAINER` | Resumes suspended processes  |
| `docker rename OLD NEW`    | Renames a container          |
| `docker rm CONTAINER`      | Removes a stopped container  |

### Important concepts

- Stopping a container does not delete it.
- Starting a stopped container reuses the same container.
- Restarting stops and starts the container.
- Pausing suspends processes without stopping the container.
- Renaming changes the container name, not its ID.
- A stopped container must be removed before it can be deleted.

## 2. Environment Variables

Environment variables allow applications to receive configuration values without modifying application source code.

### Example

```powershell
docker run -e APP_ENV=development nginx
```

### How it works

1. The developer supplies an environment variable.
2. Docker makes the variable available to the container's process environment.
3. The application reads the variable.
4. The application uses its value to determine its behavior.

### Reading an environment variable in Python

```python
import os

environment = os.getenv("APP_ENV")
print(environment)
```

### Practical verification

```powershell
docker run --rm --name env-practice -e APP_ENV=development --entrypoint printenv nginx APP_ENV
```

Expected output:

```text
development
```

**Key learning:** Docker supplies the variable, but the application decides how to use it.

Environment variables are useful for configuration, but sensitive values such as passwords and API keys should use appropriate secret-management solutions.

## 3. Container Resource Limits

Docker allows resource consumption to be restricted.

### Memory limit

```powershell
--memory="256m"
```

Limits the container to a maximum of 256 MB of memory.

### CPU limit

```powershell
--cpus="0.5"
```

Limits the container to half a CPU core's processing capacity.

These are maximum limits, not guaranteed resource reservations.

### Practical implementation

```powershell
docker run -d --name resource-practice --memory="256m" --cpus="0.5" nginx
```

### Verify resource configuration

```powershell
docker inspect --format='Memory: {{.HostConfig.Memory}} bytes | NanoCPUs: {{.HostConfig.NanoCpus}}' resource-practice
```

Verified output:

```text
Memory: 268435456 bytes | NanoCPUs: 500000000
```

This confirmed:

- Memory limit: 256 MB.
- CPU limit: 0.5 CPU.

### Monitoring resources

```powershell
docker stats
```

Displays live container resource usage, including CPU and memory.

## 4. Practical Cleanup

Stopped and removed the temporary resource-testing container.

```powershell
docker stop resource-practice
docker rm resource-practice
```

The existing website containers remained unaffected.

## 5. Key Learnings

- Understand container lifecycle states.
- Manage running and stopped containers.
- Rename and remove containers.
- Pass configuration through environment variables.
- Understand how applications read environment variables.
- Apply CPU and memory limits.
- Verify resource configuration using `docker inspect`.
- Monitor resource usage using `docker stats`.

## Completion Status

**Module 03 — Container Management: Completed**

All planned concepts and practical exercises have been completed.
