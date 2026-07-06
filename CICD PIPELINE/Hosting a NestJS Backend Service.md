This guide explains how to set up a CI/CD pipeline for a NestJS backend service so that changes pushed to the repository can be built, published as a Docker image, and deployed automatically to a hosted server/domain.

The pipeline is designed around a simple deployment flow:

1. Developers push or merge code into the configured branch.
2. TeamCity detects the repository change and starts the build configuration.
3. TeamCity builds the NestJS application using the repository `Dockerfile`.
4. The generated Docker image is tagged and pushed to Harbor.
5. The production server pulls the latest image and restarts the service using Docker Compose.
6. Portainer can then be used to inspect and manage the running container.

The target use case in this guide is a NestJS backend service running inside Docker. The same pattern can be reused for other backend services by changing the service name, exposed port, image name, and deployment directory.
## Technologies Used
The technologies used in this scenario are:
- **Github** - VCN/SVN for version control
- **TeamCity** - Trigger the build,push and deploy to production servers
- **Portainer** - Good ui to manage the actively running containers
- **Harbour** - Docker images registry
- **Delinea** - Server management
## CI/CD Architecture Overview
At a high level, GitHub acts as the source of truth for the application code, TeamCity is responsible for build orchestration, Harbor stores the Docker images, and the production server runs the containerized NestJS service.

The important separation of responsibilities is as follows:
- **GitHub** stores the application source code, Dockerfile, Docker Compose file, and deployment-related configuration.
- **TeamCity** checks out the code from GitHub, executes Docker build and push steps, then connects to the production server using SSH for deployment.
- **Harbor** stores versioned Docker images so the production server does not need to rebuild the application from source.
- **Production server** only needs Docker, Docker Compose, the runtime `docker-compose.yaml`, and the `.env` file required by the service.
- **Portainer** provides a UI for confirming container status, logs, port mappings, restart behavior, and resource usage.
- **Delinea** is used to manage server access and credentials securely.
## Branch Strategy
We will be using the development branch for triggers (on commit or merge)

The `development` branch is the branch TeamCity will monitor. Whenever a commit is pushed or a merge is completed into this branch, TeamCity can automatically trigger the pipeline. This helps ensure that every change deployed to the target environment follows the same repeatable process.

For production-grade environments, it is recommended to keep branch usage clear:
- `development` can trigger deployment to a development or staging environment.
- `main` or `release/*` can trigger deployment to production.
- Pull requests should be reviewed before merging into a deployment branch.

In this guide, the `development` branch is used as the trigger branch.
## Repository Docker Setup
The first step involves setting up docker on the repository that and for nest js we will have the following documents:
- `Dockerfile`
- `docker-compose.yaml`

The `Dockerfile` defines how the NestJS application is built and packaged into a runtime image. The `docker-compose.yaml` defines how the service runs as a container, including its port mapping, environment variables, restart policy, volume mounts, and resource limits.
### Dockerfile
The Dockerfile uses a multi-stage build. The first stage installs dependencies and builds the NestJS project. The second stage creates a smaller runtime image that only contains the compiled `dist` output and production dependencies.

This approach is preferred because the production container does not need the full source code, development dependencies, or build tooling. It keeps the final runtime image cleaner and smaller.
```dockerfile

# ---- build stage ----
FROM node:24.12.0 AS build

WORKDIR /usr/src/app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# ---- runtime stage ----
FROM node:24.12.0-slim

WORKDIR /usr/src/app
ENV NODE_ENV=production
COPY --from=build /usr/src/app/package*.json ./
RUN npm ci --omit=dev && npm cache clean --force
COPY --from=build /usr/src/app/dist ./dist
RUN mkdir -p /usr/src/app/logs

# match your Nest listen port
EXPOSE 7100
CMD ["sh", "-c", "node dist/main.js 2>&1 | tee -a /usr/src/app/logs/app.log"]
```

Key technical points from this Dockerfile:
- `node:24.12.0 AS build` is used as the build stage where the application is compiled.
- `npm ci` is used instead of `npm install` to install dependencies based on the lock file, which makes builds more predictable.
- `npm run build` generates the compiled NestJS output under the `dist` folder.
- `node:24.12.0-slim` is used for the runtime stage to reduce the final image footprint.
- `NODE_ENV=production` ensures the application runs in production mode.
- `npm ci --omit=dev` installs only production dependencies in the runtime image.
- The `dist` folder is copied from the build stage into the final image.
- The `/usr/src/app/logs` directory is created so the application can write logs inside the container.
- The container exposes port `7100`, which should match the port configured in the NestJS application.
- The `CMD` starts the compiled NestJS application and also writes logs to `/usr/src/app/logs/app.log`.
### docker-compose.yaml
The Docker Compose file defines how the NestJS service is started locally or on the server. It maps the container port to the host, loads environment variables from `.env`, mounts logs to the host machine, and applies a memory limit.
```yaml
services:
  ocr-ms:
    container_name: ocr-ms
    build:
      context: .
    env_file:
      - .env
    ports:
      - '7108:7100'
    restart: always
    volumes:
      - ./logs:/usr/src/app/logs
    deploy:
      resources:
        limits:
          memory: 128m
```

Important details in this Compose file:
- `ocr-ms` is the service name used by Docker Compose.
- `container_name: ocr-ms` gives the running container a fixed readable name.
- `build.context: .` tells Docker Compose to build the image from the current directory.
- `env_file: .env` injects environment-specific variables into the container.
- `ports: '7108:7100'` maps host port `7108` to container port `7100`.
- `restart: always` ensures Docker attempts to restart the service if it stops or the host reboots.
- `./logs:/usr/src/app/logs` persists application logs on the server outside the container lifecycle.
- The memory limit prevents the service from consuming unlimited server memory.

For the production server, the Compose file can reference an already-built Harbor image instead of building from source. This makes deployment faster because the server only pulls and runs the image.
## Configuring TeamCity
The next step is configuring the steps in TeamCity(TC):
- Create a build configuration.
- Connect the build configuration to the GitHub repository.
- Configure the branch trigger.
- Add a Docker build step.
- Add a Docker push step.
- Add an SSH deployment step.
### Create a Build Config in TeamCity
Create a build config in TC
![[Pasted image 20260520101947.png]] 

A TeamCity build configuration represents the CI/CD pipeline for this NestJS service. It contains the VCS connection, build steps, deployment steps, triggers, and any parameters required during execution.

When creating the build configuration, place it under the correct TeamCity project so it is easy to locate and manage later. The build configuration should be named clearly based on the service being deployed.
### General Tab Configuration
Give it a good name under the General Tab:
![[Pasted image 20260520102015.png]]

Under the **General** tab, provide a clear and consistent name for the build configuration. The name should identify the application, service, or environment being deployed.
For example:
- `Build OCR NestJS Engine`
- `Deploy OCR NestJS Engine`
- `OCR NestJS Engine - Development`

A good naming convention helps the team quickly identify which pipeline belongs to which service, especially when multiple backend services are managed in the same TeamCity instance.
## Connecting TeamCity to GitHub
The next step is connecting the build on TC to our Github repository:
![[Pasted image 20260520102100.png]]

Here we will have to authorize github using our personal access token to be able to fetch our files successfully.

TeamCity needs access to the GitHub repository so it can check out the application source code during every pipeline run. This is configured under the Version Control Settings or VCS Roots section.

The GitHub connection should include:
- Repository URL
- Authentication method
- GitHub personal access token
- Default branch
- Branch filter if only specific branches should trigger builds
- Checkout rules if only part of the repository should be checked out

The personal access token should have only the minimum permissions required to read the repository. Avoid using tokens with unnecessary administrative permissions.

If the repository is private, TeamCity will not be able to fetch the source code unless the GitHub token is valid and has access to the repository.
## Configuring the Build Steps
Next step is configuring the build step:
The pipeline has three main steps:
- **Build step** - Builds the NestJS service into a Docker image using the repository `Dockerfile`.
- **Push step** - Pushes the generated Docker image to Harbor.
- **Deploy step** - Connects to the target server over SSH, pulls the image, and restarts the container using Docker Compose.

![[Pasted image 20260520102229.png]]

Build step is used to build our application an output file will be generated (you may refer to the docker files attached above)

Push step is used to push our build into an image and host it on a public docker registry and in our case it is harbor. A project has to exist and be made publicly accessible so that our server can be able to pull the already built image

Deploy stage just triggers the server to pull the hosted image and run the container on the server

The build and push steps should use the same image name and tag. This is important because the deployment server will pull the exact image reference from Harbor.

A typical image naming pattern is:
```text
<harbor-host>/<project-name>/<service-name>:<tag>
```

For example:
```text
192.168.124.184:8085/ocr-engine/ocr-nestjs-engine:v1.0.0
```
  
For better traceability, tags can also include the TeamCity build number or Git commit hash.
## Step 1: Docker Build Step
The first step will be a docker step:
![[Pasted image 20260520102320.png]]

This step builds the Docker image from the source code checked out by TeamCity. The Dockerfile is read from the repository, the build context is passed to Docker, and the final image is tagged using the configured Harbor image name.
- Dockerfile source - Since we have connected the VCS/Repo, and our DockerFile is file then the option we choose is File
- Path to file - Here is the DockerFile that will be used to build our image
- Context folder - here we use . meaning the DockerFile will be found in the current source folder(or current working directory)
- Image platform - Here we choose any but we are hosting on a unix environment
- Image name:tag - Here we add our registry URL where the built image will be pushed
- Additional arguments for the command - Additional arguments that will be passed to the docker command.

Additional technical notes for this step:
- The Dockerfile path should match the exact filename in the repository.
- The context folder should usually be `.` when the Dockerfile is at the root of the repository.
- The image tag configured here must match the tag used in the push step.
- If the target server runs Linux, the image should be built for a Linux-compatible platform.
- Build arguments should only be used for non-sensitive build-time values.
- Secrets such as database passwords, API keys, and tokens should not be passed as Docker build arguments. They should be provided at runtime through `.env` or a secrets manager.

## Step 2: Push Image to Harbor Registry
The Second step is the Push the image to registry step:
This is also a Docker step
![[Pasted image 20260520102450.png]]

We also add the docker registry URL for push scenarios

The Project name ../ocr-engine/... has to exist in Harbor(Public registry)

This step pushes the Docker image built in the previous step into Harbor. Harbor acts as the central image registry where the production server can pull the image from during deployment.

Before this step can succeed, confirm the following:
- The Harbor registry URL is reachable from the TeamCity agent.
- The Harbor project already exists.
- TeamCity has valid registry credentials.
- The image name follows the Harbor project path.
- The tag used in the build step is the same tag pushed in this step.
- The target server can pull the image from Harbor.  

If Harbor is private, the production server must also be authenticated using `docker login` or configured credentials. If the Harbor project is public, the server can pull the image without registry authentication.

## Step 3: SSH Deployment Step
The Final step is the deployment step:
This is an SSH step
![[Pasted image 20260520102544.png]]

The target is our Production Server which is an IPv4 address

Authentication method is the root and password one used for SSH into the server IP

The commands below just access our directory and run the docker compose build command
```bash
    cd ocr-engine/ocr-nestjs-engine
    docker compose down --volumes
    docker compose pull
    docker compose up -d
```

The SSH step connects to the production server and runs deployment commands remotely. The deployment directory must already exist on the server and must contain the runtime `docker-compose.yaml` and `.env` file.

The command sequence performs the following actions:
- `cd ocr-engine/ocr-nestjs-engine` moves into the service deployment directory.
- `docker compose down --volumes` stops the running container and removes related Compose-managed volumes.
- `docker compose pull` pulls the latest image defined in the server-side `docker-compose.yaml`.
- `docker compose up -d` starts the service in detached mode.

Be careful with `docker compose down --volumes` because it removes named and anonymous volumes managed by the Compose project. This is acceptable for stateless services, but it should be reviewed carefully if the service stores important runtime data in Docker volumes.

For production environments, SSH access should ideally use a dedicated deployment user with limited permissions instead of direct root access. Password-based SSH can work, but key-based authentication is usually safer and easier to automate.
## Server Directory Setup
The next step is heading over to our server and ensure the folder above is available:
![[Pasted image 20260520102644.png]]

The above ensures that the ocr-engine folder/directory is available. Here is where we put our docker-file.yaml and our .env

The production server must have a dedicated directory for this service. This directory contains the files required to run the already-built Docker image.

Expected files on the server include:
- `docker-compose.yaml`
- `.env`
- `logs/` directory, if logs are mounted from the container to the host. For Grafana purposes

The source code does not need to exist on the production server if the Compose file uses the Harbor image directly. The server only needs enough configuration to pull and run the image.
## Production Docker Compose File on Server
![[Pasted image 20260520102729.png]]

Our docker-compose file references the registry URL where we pushed our image

This just to ensure the building container process is fast since we are just running our image.

On the server, the Compose file should reference the Harbor image instead of building from source. This keeps deployment fast and predictable because the image has already been built and tested by TeamCity.

The production Compose file should include:
- The Harbor image URL
- Container name
- Restart policy
- Host-to-container port mapping
- `.env` reference
- Log volume mount if file-based logs are required
- Any resource limits required by the service

This separation means TeamCity is responsible for building and publishing the image, while the server is responsible only for pulling and running it.

## Deployment Validation
After the deployment step completes, validate that the service is running correctly.
Recommended checks:
```bash
docker ps
```

Use this to confirm that the container is running.
```bash
docker compose logs -f
```

Use this to inspect startup logs and confirm that the NestJS application started without errors.
```bash
curl http://<server-ip>:<host-port>
```

Use this to confirm that the service is reachable on the mapped host port.

In Portainer, also check:
- Container status
- Restart count
- Exposed ports
- Environment variables
- Container logs
- Memory usage
- Image version currently running
## Important Operational Notes
The `.env` file should not be committed to GitHub if it contains secrets. It should be created directly on the server or managed through a secure secret-management approach.

The Harbor image tag should be managed carefully. Using only `latest` can make rollbacks difficult because it is not always clear which version is running. Versioned tags such as `v1.0.0`, build numbers, or commit hashes are easier to trace.

The Docker Compose file used in the repository may be different from the Docker Compose file used on the server. The repository Compose file can be useful for local builds, while the server Compose file should normally use the Harbor image directly.

For better reliability, consider adding a health endpoint to the NestJS application, for example `/health`, and use it for deployment validation after the container starts.
## Summary
This setup provides a repeatable CI/CD process for hosting a NestJS backend service. GitHub stores the code, TeamCity handles the build and deployment workflow, Harbor stores the built Docker image, and the production server runs the service using Docker Compose.

The key benefit of this approach is that the production server does not build the application from source. It only pulls a prebuilt image from Harbor and restarts the container, making deployment faster, cleaner, and easier to manage.