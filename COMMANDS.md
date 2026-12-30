# Useful commands

Run these inside the Ubuntu VM unless otherwise stated.

## System

```bash
lsb_release -a
uname -a
free -h
nproc
df -h
```

## Docker

```bash
docker --version
docker compose version
sudo docker ps
sudo docker ps -a
sudo docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}"
sudo docker logs --tail 100 CONTAINER_NAME
sudo docker stop CONTAINER_NAME
sudo docker start CONTAINER_NAME
```

## Ollama

```bash
ollama --version
ollama list
ollama ps
ollama show qwen3:4b
```

## Service checks

```bash
systemctl status ollama
sudo docker ps
```

## Safety

Do not paste command output containing secrets into public issues or documentation. Avoid publishing full environment dumps or unredacted `docker inspect` output.
