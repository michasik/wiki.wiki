# Dockerfile
## Basic Dockerfile
```
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
```

# Commands

## Build docker container image
```
docker build .
```
`-t` tag (human-readable name of image):
```
docker build -t some-name .
```

## Starting a container
```
docker run -d -p 3000:3000 some-name
```
`-d` means detached - in the background

`-p` port mapping - host's port 3000 to the container's port 3000

`-dp` flags can be written together

## Other
#### Get list of running docker containers:
```
docker ps
```
---
#### Stop container:
```
docker stop <the-container-id>
```
#### Remove container:
```
docker rm <the-container-id>
```
#### Stop and Remove container:
```
docker rm -f <the-container-id>
```
---