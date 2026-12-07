# Opencode environemnt

```bash
podman build -t opencode .

podman run --rm --mount type=bind,src=./,dst=/home/nikl/agent_env,U=true --network=pasta:--map-gw --userns=keep-id -it opencode:latest
```
