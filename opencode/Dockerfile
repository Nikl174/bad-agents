FROM archlinux:base

RUN pacman -Sy --noconfirm opencode git tree ripgrep

# remove cache and unnecessary files
RUN pacman -Scc --noconfirm

RUN useradd -m nikl

USER nikl
RUN mkdir -p /home/nikl/.config/opencode

COPY ./opencode.json  /home/nikl/.config/opencode/opencode.jsonc
COPY ./cli.json /home/nikl/.config/opencode/

#RUN chown nikl:nikl /home/nikl/.config/opencode/opencode.jsonc

WORKDIR /home/nikl/agent_env

CMD opencode
