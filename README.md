# Project URL: https://roadmap.sh/projects/basic-dockerfile

# Docker Basic Guide

## Building the Docker Image

```bash
docker build -t my-app:latest .
```

## Running the Container

```bash
docker run -d --name my-app-container my-app:latest
```

## Viewing Logs

```bash
docker logs my-app-container
```

## Stopping the Container

```bash
docker stop my-app-container
```

## Removing the Container

```bash
docker rm my-app-container
```

## Additional Options

- **Port Mapping**: `docker run -p 8080:8080 my-app:latest`
- **Interactive Mode**: `docker run -it my-app:latest`
- **Environment Variables**: `docker run -e VAR_NAME=value my-app:latest`