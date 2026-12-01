# Development Environment

Planned setup on Ubuntu 24.04 (WSL2). Installed versions will be added after the setup is complete.

```bash
sudo apt update
sudo apt install -y git build-essential cmake pkg-config libpqxx-dev shellcheck
# Docker Engine: https://docs.docker.com/engine/install/ubuntu/
sudo usermod -aG docker "$USER"   # log out / in afterwards
docker run --rm hello-world
```
