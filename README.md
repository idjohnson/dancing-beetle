# dancing-beetle

The Dancing Beetle — a small React single-page application built with Create React App.

This repository contains the source for the app and a multi-stage `Dockerfile` to build and serve a production bundle using nginx.

Repository: https://github.com/idjohnson/dancing-beetle

DockerHub image: https://hub.docker.com/r/idjohnson/dancing-beetle-app

## Usage

Run the app locally for development:

```bash
npm install
npm start
```

Open http://localhost:3000 to view the app.

## Build for production locally (without Docker)

```bash
npm install
npm run build
```

The production assets will be created in the `build/` directory.

## Build and run with Docker (local)

From the project root (where `Dockerfile` is located):

Build the Docker image locally:

```bash
docker build -t dancing-beetle-app:latest .
```

Run the container on port 8080:

```bash
docker run --rm -p 8080:80 dancing-beetle-app:latest
```

Visit http://localhost:8080 to see the production app served by nginx.

## Use the image from Docker Hub

A pre-built image is available at Docker Hub: `idjohnson/dancing-beetle-app:latest`.

Pull and run the latest published image:

```bash
docker pull idjohnson/dancing-beetle-app:latest
docker run --rm -p 8080:80 idjohnson/dancing-beetle-app:latest
```

Notes:
- Using the Docker Hub `latest` tag is convenient for quick testing and deployments, but it may be updated over time. For reproducible deployments, pin to a specific tag or digest if one is provided.
- If you need private images or automated deployments, consider pushing tags (for example `v1.0.0`) and using those in your CI/CD or deployment manifests.

## Contributing

Contributions are welcome. Open a PR or issue on the GitHub repo.
