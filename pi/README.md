# Container for pi
- inspired from [here](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/containerization.md)

## Setup
```bash
podman build -t pi .
podman run --rm --mount type=bind,src=./,dst=/home/nikl/agent_env,U=true --userns=keep-id -it pi:latest

# With local network bind, which allows to connect to locally bound ports
podman run --rm --mount type=bind,src=./,dst=/home/nikl/agent_env,U=true --network=pasta:--map-gw --userns=keep-id -it pi:latest
```
For live config edits without rebuilding, bind-mount the folder over the agent dir directly:

```bash
podman run --rm --mount type=bind,src=./,dst=/home/nikl/agent_env,U=true \
  --mount type=bind,src=~/.pi,dst=/home/nikl/.pi/agent,U=true \
  --network=pasta:--map-gw --userns=keep-id -it pi:latest
```
