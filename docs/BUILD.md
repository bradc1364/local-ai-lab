# Build guide

This guide describes the overall build path. Some exact installation choices can change between software releases, so check the official documentation linked below before installing a newer version.

## 1. Create the Ubuntu virtual machine

1. Install Oracle VirtualBox on Windows.
2. Download the Ubuntu Server ISO.
3. Create a new Linux virtual machine and attach the ISO.
4. Allocate CPU, memory and virtual disk space appropriate to the host laptop.
5. Use a network mode that allows the host to reach the services while keeping them off the public internet.
6. Install Ubuntu Server and update the system.

The project used a Windows 11 host with an Intel Core i5-10310U, 16 GB RAM and Intel UHD integrated graphics. The VM was later configured with 3 virtual CPUs. Do not assume the exact RAM or disk allocation from this guide; check the VM's own settings.

### VirtualBox settings

![VirtualBox VM settings](images/vm-settings.png)

![Additional VirtualBox settings](<images/vm-settings (2).png>)

![Further VirtualBox settings](<images/vm-settings (3).png>)

## 2. Install Docker

Install Docker Engine and the Compose plugin using the official Ubuntu instructions:
- [Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

Verify the installation:

```bash
docker --version
docker compose version
sudo docker ps
```

### Docker running

![Docker containers](images/docker.png)

## 3. Install Ollama

Install Ollama using the official instructions:
- [Ollama documentation](https://ollama.com/)

Check the version and service:

```bash
ollama --version
systemctl status ollama
```

Download models as required, for example:

```bash
ollama pull qwen3:0.6b
ollama pull qwen3:4b
ollama list
```

The exact model set changed during testing. Refer to the [testing page](TESTING.md) for the models and observations recorded.

## 4. Run Open WebUI

Open WebUI was run as a Docker container and connected to the Ollama service. The container version observed in the interface was 2.40.3.

The exact final Docker command and image digest were not retained in the project notes. For a new installation, follow the official [Open WebUI installation documentation](https://docs.openwebui.com/) and configure the Ollama connection for the network layout you choose.

After starting it, open the forwarded host port in a browser and confirm that the interface can see the Ollama models.

### Open WebUI interface

![Open WebUI](images/open-webui.png)

## 5. Run n8n

n8n was run in Docker. The tested setup used host networking so the container could reach the Ollama API at `http://127.0.0.1:11434`.

The project encountered a DNS resolution issue with `host.docker.internal` in the initial Docker bridge setup. Switching n8n to host networking resolved the connectivity problem in this environment.

For a fresh installation, follow the official [n8n Docker documentation](https://docs.n8n.io/hosting/installation/docker/). Store credentials and encryption keys securely. Do not publish environment files or secrets.

## 6. Build a basic workflow

The workflow experiment used:
- Manual Trigger
- AI Agent
- Ollama Chat Model
- Calculator tool

The trigger was a manual execution trigger. A chat trigger was not used in the captured workflow. The workflow returned correct arithmetic output during testing, but the available evidence did not conclusively confirm the Calculator tool's internal invocation trace.

### n8n workflow layout

![n8n workflow](images/n8n-layout.png)

![n8n workflow alternative view](<images/n8n-layout (2).png>)

## 7. Start and stop the environment

Start the VM in VirtualBox when you want to use the local AI environment. Stop it from Ubuntu using a normal shutdown, or shut it down from VirtualBox after the guest OS has finished stopping.

Inside Ubuntu, useful checks include:

```bash
sudo docker ps
ollama list
ollama ps
```

The VM can remain powered off while editing and publishing this GitHub documentation.
