FROM archlinux:base

# Get pi
RUN pacman -Syu --noconfirm npm ripgrep fd vim
RUN npm install -g --ignore-scripts @earendil-works/pi-coding-agent
# remove cache and unnecessary files
RUN pacman -R --noconfirm npm
RUN pacman -Scc --noconfirm

RUN useradd -m nikl

USER nikl
RUN mkdir -p /home/nikl/.pi/agent
COPY ./models.json ./settings.json /home/nikl/.pi/agent/

WORKDIR /home/nikl/agent_env
CMD pi
