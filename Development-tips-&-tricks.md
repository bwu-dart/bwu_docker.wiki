# Development

## Run Docker inside Docker
I use this for testing purposes. When I started developing **bwu_docker** the
most recent Docker version available as deb package only had a very limited
remote API implementation, but there was a Docker image available containing
the most recent Docker version: https://github.com/jpetazzo/dind

### Run dind
```sh
docker run --privileged -d -p 1234:1234 -e PORT=1234 jpetazzo/dind
# 80dcdef... (id of the created container)
docker exec -ti 80dcdef /bin/sh
```

And then I run the **bwu_docker** unit tests just against `http://localhost:1234`

## Sniff Docker command line client communication

To see what the Docker command line client sends/receives to the Docker service
for various commands use
  
```sh
# on one terminal  
sudo socat -t100 -v UNIX-LISTEN:/tmp/proxysocket.sock,mode=777,reuseaddr,fork \
    UNIX-CONNECT:/var/run/docker.sock

# on a second terminal  
export DOCKER_HOST="unix:///tmp/proxysocket.sock" 
```
For more details see 
[Use socat to sniff Docker CLI commands](http://stackoverflow.com/questions/20363659/linking-containers-via-docker-remote-api).

## Similar projects

To see how they do things:

- https://github.com/apocas/dockerode (node.js module)
- https://github.com/swipely/docker-api (Ruby)
- https://github.com/docker/docker-py (Python)
- a more complete list is here https://docs.docker.com/reference/api/remote_api_client_libraries/

## Docker Remote API issues to follow
- [Proposal for New and Improved Remote API](https://github.com/docker/docker/issues/5893)