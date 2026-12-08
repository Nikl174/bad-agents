# BadAgents: simple restrictions with podman

- namespace and network isolation with podman 
- use local network for local agents e.g. ollama (see appropriate READMEs)

## Run containers

```bash
podman run \
  --rm \
  --mount type=bind,src=./,dst=/home/nikl/agent_env,U=true \
  --userns=keep-id \
  -it \
  AGENT:latest
```
- `--rm` — remove container when closed
- `--mount` — mount the current directory inside the container; the path inside the container is configured in the Dockerfile
- `--userns=keep-id` — user inside has the same ID as your current user, so permissions are the same
- `-it` — run as an interactive shell that does not go into the background

**Locally run LLMs**

```bash
# without network isolation -> use all local interfaces inside of the container 
# usefull for local inference with e.g. ollama
# configured in the containers with http://host.containers.internal, e.g. for ollama on a server:
ssh -L 0.0.0.0:1234:127.0.0.1:31442 YOUR_SERVER
podman run --rm --mount type=bind,src=./,dst=/home/nikl/agent_env,U=true --network=pasta:--map-gw --userns=keep-id -it AGENT:latest
```

## Install dev tools into container

- just use the build image and create a new one e.g. with a tag:

```Dockerfile
from localhost/AGENT:latest

USER root
RUN pacman -S rust rust-analyzer
```

```bash
podman build -t AGENT:rust
```
