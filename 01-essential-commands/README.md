# 01 — Essential Docker Commands

## Objective

Learn and practise essential Docker CLI commands for downloading images, creating containers, managing container lifecycles, and troubleshooting applications.

## Environment

- OS: Windows 11
- Docker Desktop: Linux containers using WSL2
- Terminal: PowerShell
- Image registry: Docker Hub
- Image: Nginx

## 1. Pull Images

```powershell
docker pull nginx
```

Downloads the Nginx image from Docker Hub.

- Image: nginx:latest
- Image ID: d7651a0bea49
- Disk usage: 244 MB
- Content size: 66.9 MB

## 2. Run Containers

```powershell
docker run -d --name my-nginx -p 8080:80 nginx
```

Creates and starts a container in detached mode.

- `-d`: Runs in background.
- `--name`: Assigns a container name.
- `-p 8080:80`: Maps host port 8080 to container port 80.

Verified the Nginx welcome page at http://localhost:8080.

## 3. List Images and Containers

```powershell
docker images
docker ps
docker ps -a
```

- `docker images`: Lists locally available images.
- `docker ps`: Lists running containers.
- `docker ps -a`: Lists all containers, including stopped containers.

## 4. Stop, Start and Remove Containers

```powershell
docker stop my-nginx
docker start my-nginx
docker rm my-nginx
```

Observations:

- Stopping a container does not delete it.
- Starting a stopped container reuses the existing container.
- Removing a container does not remove its image.
- The same image can create multiple containers.

Verified that the container ID remained unchanged after restarting.

## 5. View Container Logs

```powershell
docker logs nginx-practice
docker logs --tail 10 nginx-practice
```

Examined Nginx startup messages and HTTP access logs.

Example access log:

```text
172.17.0.1 - - [30/Dec/2026:03:25:48 +0000] "GET / HTTP/1.1" 200 896 "-" "curl/8.23.0" "-"
```

Observations:

- HTTP method: GET
- Requested path: /
- HTTP status: 200
- Client: curl

## 6. Inspect Containers

```powershell
docker inspect nginx-practice
```

Examined:

- Container ID and name.
- Container running state.
- Image ID.
- Port bindings.
- Network configuration.
- Environment variables.
- Mounts.
- Restart policy.
- Privileged mode.

Observed container IP: 172.17.0.2

Observed bridge gateway: 172.17.0.1

Port mapping: 8080:80

## Key Learnings

1. Images are templates used to create containers.
2. Containers are instances created from images.
3. Multiple containers can use the same image.
4. Stopping and removing a container are different operations.
5. Docker logs help troubleshoot applications.
6. Docker inspect reveals detailed container configuration.
7. Docker Desktop can run Linux containers on Windows using WSL2.

## Practical Status

All exercises in this module completed successfully.
