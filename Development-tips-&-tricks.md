# Development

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

