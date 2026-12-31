# Module 05 - Docker Configuration

## 1. Understanding Docker Build Arguments (ARG)

`ARG` defines variables available during image building.

Example:

```dockerfile
ARG APP_VERSION=1.0
RUN echo "Building version: ${APP_VERSION}"
```

Build using the default value:

```powershell
docker build -t config-demo:v3 .
```

Override the default value:

```powershell
docker build -t config-demo:v4 --build-arg APP_VERSION=2.0 .
```

**Observation:**

- Default build used version `1.0`.
- Overridden build used version `2.0`.
- `--build-arg` changes the build-time argument without editing the Dockerfile.

## 2. Understanding Environment Variables (ENV)

`ENV` defines environment variables that are available during image building and container runtime.

Example:

```dockerfile
ENV APP_ENV=development
CMD ["sh", "-c", "echo Environment: $APP_ENV"]
```

Run the container:

```powershell
docker run --rm config-demo:v4
```

Expected output:

```text
Environment: development
```

Override the environment variable at runtime:

```powershell
docker run --rm -e APP_ENV=production config-demo:v4
```

Expected output:

```text
Environment: production
```

**Observation:**

- The same image can run with different environment configurations.
- Runtime overrides do not require rebuilding the image.

## 3. ARG vs ENV

| Feature                | ARG                      | ENV                       |
| ---------------------- | ------------------------ | ------------------------- |
| Main purpose           | Build-time configuration | Environment configuration |
| Available during build | Yes                      | Yes                       |
| Available at runtime   | Not by default           | Yes                       |
| Override               | `--build-arg`            | `docker run -e`           |

Neither ARG nor ENV should be used as a substitute for proper secret management.

## 4. Environment Files (.env)

Environment files allow multiple variables to be managed together.

Example `.env` configuration:

```env
APP_ENV=production
APP_VERSION=3.0
APP_DEBUG=false
```

Load the file into a container:

```powershell
docker run --rm --env-file .env config-demo:v4
```

Expected output:

```text
Environment: production
```

## 5. Inspecting Environment Variables

Display all container environment variables:

```powershell
docker run --rm --env-file .env alpine:latest printenv
```

Display selected variables:

```powershell
docker run --rm --env-file .env alpine:latest printenv APP_ENV APP_VERSION APP_DEBUG
```

Expected output:

```text
production
3.0
false
```

**Observation:**

- Docker successfully loaded all three variables.
- The Dockerfile command only displayed APP_ENV.
- `printenv` allowed us to verify all loaded variables independently.

## 6. Important Docker Configuration Concepts

- `ARG` is primarily for build-time configuration.
- `ENV` provides default environment variables in an image.
- `-e` overrides environment variables when starting a container.
- `--env-file` loads multiple environment variables from a file.
- `--rm` automatically removes a container after it exits.

**Security practices:**

- Never commit actual secret values to GitHub.
- Use `.env.example` to document required variable names and sample values.
- Keep actual `.env` files out of version control.
- Use appropriate secret-management mechanisms for production deployments.

## Key Takeaways

This practical demonstrated how Docker separates build-time configuration from runtime configuration.

The same image can be reused across development, testing, and production by changing its runtime environment variables.

---

**Module 05 Status: Completed**
