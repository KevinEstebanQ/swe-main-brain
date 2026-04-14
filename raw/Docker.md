[[IBM backend]]

## DockerFile Example
```python
FROM alpine
CMD ["echo", "Hello World"]
```
FROM - > defines the base image
CMD -> runs command line interface lines, this will print out hello world in the therminal

## Docker Build Commnad
```python
docker build -t my-app:v1 .
```
docker build -> command
-t -> tag
my-app -> repository
:v1 ->  version
. -> current directory

## Docker image verification
```bash
$ docker images
```
output: 
```python
REPOSITORY  TAG  IMAGE ID      CREATED    SIZE
my-app      v1    b8b15c59b352  2 min ago 78.2MB
```
## Docker Run
```bash
$ docker run my-app:v1
```
1. runs the image and app output hello world
```bash
$ docker ps -a 
```
1. verify details of created container
## other commands
| Docker command | Purpose | Example |
|----------------|--------|--------|
| build | Creates container images from a Dockerfile | `docker build -t my-app:v1` |
| images | Lists all images, repositories, tags, and sizes | `docker images` |
| run | Creates a container from an image | `docker run -p 8080:80 nginx` |
| push | Stores images in a configured registry | `docker push my-app:v1` |
| pull | Retrieves images from a configured registry | `docker pull nginx` |
## Image naming format
```bash
hostname/repository:tag
```

## Docker File Example
```python
# Use the official Node.js image as the base image
FROM node:14

# Set environment variables
ENV NODE_ENV=production
ENV PORT=3000

# Set the working directory
WORKDIR /app

# Copy package.json and package-lock.json files
COPY package*.json ./

# Install dependencies
RUN npm install --production

# Copy the rest of the application code
COPY . .

# Add additional file
ADD public/index.html /app/public/index.html

# Expose the port on which the application will run
EXPOSE $PORT

# Specify the default command to run when the container starts
CMD ["node", "app.js"]

# Labeling the image
LABEL version="1.0"
LABEL description="Node.js application Docker image"
LABEL maintainer="Your Name"

# Healthcheck to ensure the container is running correctly
HEALTHCHECK --interval=30s --timeout=10s --start-period=5s --retries=3 CMD curl -fs http://localhost:$PORT || exit 1

# Set a non-root user for security purposes
USER node
```

## Docker CLI
|                                 |                                                                              |
| ------------------------------- | ---------------------------------------------------------------------------- |
| **docker build**                | Builds an image from a Dockerfile.                                           |
| **docker build . -t**           | Builds the image and tags the image id.                                      |
| **docker container rm**         | Removes a container.                                                         |
| **docker images**               | Lists the images.                                                            |
| **docker ps**                   | Lists the containers.                                                        |
| **docker ps -a**                | Lists the containers that ran and exited successfully.                       |
| **docker pull**                 | Pulls the latest image or repository from a registry.                        |
| **docker push**                 | Pushes an image or a repository to a registry.                               |
| **docker run**                  | Runs a command in a new container.                                           |
| **docker run -p**               | Runs the container by publishing the ports.                                  |
| **docker stop**                 | Stops one or more running containers.                                        |
| **docker stop $(docker ps -q)** | Stops all running containers.                                                |
| **docker tag**                  | Creates a tag for a target image that refers to a source image.              |
| **docker –version**             | Displays the version of the Docker CLI.                                      |
| **exit**                        | Closes the terminal session.                                                 |
| **export MY_NAMESPACE**         | Exports a namespace as an environment variable.                              |
| **git clone**                   | Clones the git repository that contains the artifacts needed.                |
| **ibmcloud cr images**          | Lists images in the IBM Cloud Container Registry.                            |
| **ibmcloud cr login**           | Logs your local Docker daemon into IBM Cloud Container Registry.             |
| **ibmcloud cr namespaces**      | Views the namespaces you have access to.                                     |
| **ibmcloud cr region-set**      | Ensures that you are targeting the region appropriate to your cloud account. |
| **ibmcloud target**             | Provides information about the account you’re targeting.                     |
| **ibmcloud version**            | Displays the version of the IBM Cloud CLI.                                   |
| **ls**                          | Lists the contents of this directory to see the artifacts.                   |
| docker kill <container_id><br>  | kills a running container                                                    |
