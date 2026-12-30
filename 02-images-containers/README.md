# Module 02 — Docker Images and Containers

## Objective

Understand Docker images, containers, Dockerfiles, build contexts, image layers, build cache, image tags, and port mapping through a practical Nginx website deployment.

## 1. Project Structure

```text
02-images-containers/
├── Dockerfile
├── index.html
└── README.md
```

## 2. Dockerfile

```dockerfile
FROM nginx:latest

COPY index.html /usr/share/nginx/html/index.html
```

- `FROM`: Selects the Nginx base image.
- `COPY`: Copies the website file into the Nginx web directory.

## 3. Build Context

The build context is the collection of files Docker can access during an image build.

The command used:

```powershell
docker build -t my-docker-website:1.0 .\02-images-containers
```

The folder `02-images-containers` is the build context.

## 4. Custom Image Versions

Built two versions of the website:

| Version | Image ID       |
| ------- | -------------- |
| 1.0     | `a5bb7df47f25` |
| 2.0     | `fa5aca77e83e` |

Version 2.0 contained modified website content.

Created an additional `latest` tag pointing to the same image as version 2.0.

```powershell
docker image tag my-docker-website:2.0 my-docker-website:latest
```

## 5. Running Containers

| Container            | Image | Host Port | Container Port |
| -------------------- | ----- | --------: | -------------: |
| my-docker-website    | 1.0   |      8081 |             80 |
| my-docker-website-v2 | 2.0   |      8082 |             80 |

Commands:

```powershell
docker run -d --name my-docker-website -p 8081:80 my-docker-website:1.0

docker run -d --name my-docker-website-v2 -p 8082:80 my-docker-website:2.0
```

Website URLs:

- Version 1.0: http://localhost:8081
- Version 2.0: http://localhost:8082

Both versions ran simultaneously.

## 6. Image Layers and Build Cache

Inspected image history:

```powershell
docker image history my-docker-website:2.0
```

Observed that the custom image inherits Nginx image layers and adds its own website content.

When only `index.html` changed, Docker reused unchanged layers and rebuilt the affected COPY layer.

Not every Dockerfile instruction creates a filesystem layer. For example, `ENV`, `CMD`, and `EXPOSE` configure image metadata.

## 7. Image Inspection

Command:

```powershell
docker image inspect my-docker-website:2.0
```

Important fields examined:

- Image ID and tags
- Operating system and architecture
- Exposed ports
- Entrypoint
- Default command
- Environment variables
- Root filesystem layers

## 8. Important Concepts Learned

1. An image is a packaged template; a container is an instance created from an image.
2. Multiple containers can use the same image.
3. Containers have separate writable layers.
4. Rebuilding an image does not automatically update an existing container.
5. Image tags are references, not separate copies of image contents.
6. `latest` is a conventional tag, not a guarantee of the newest version.
7. Multiple containers can use the same internal port if their host ports differ.
8. `EXPOSE` documents a container port; `-p` publishes a port to the host.
9. Docker can reuse unchanged build layers through its build cache.

## 9. Verification and Cleanup

Commands practised:

```powershell
docker images
docker ps -a
docker image history my-docker-website:2.0
docker image inspect my-docker-website:2.0
docker image rm my-docker-website:1.-
```

The accidental image tag `my-docker-website:1.-` was removed.

## Module Status

**Completed practical exercises**

Built and deployed two versions of a custom Nginx website, inspected their images, and verified that both versions could run independently.
