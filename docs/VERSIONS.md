# Software versions and hardware

This page records versions reported during the project. They are included to help readers understand the tested environment, not as a recommendation to install only these versions.

## Host laptop

| Component | Recorded detail |
|---|---|
| Operating system | Windows 11 (exact build not recorded) |
| CPU | Intel Core i5-10310U |
| Memory | 16 GB RAM |
| Graphics | Intel UHD integrated graphics; inference was CPU-only |

## Virtual machine and software

| Component | Recorded version |
|---|---|
| Ubuntu Server | 26.04.1 LTS |
| Oracle VirtualBox | 7.2.6 |
| Docker Engine | 29.1.3, build `29.1.3-0ubuntu4.1` |
| Docker Compose | 2.40.3, package build `2.40.3+ds1-0ubuntu1` |
| Ollama | 0.40.26 |
| Open WebUI | 2.40.3 |
| n8n | 3.7.6 |

## Notes

- The Docker version string includes the Ubuntu package build suffix as reported by the user.
- The Open WebUI version was recorded from its interface.
- Exact container image digests were not recorded. For a fully repeatable deployment, pin image tags or digests and record them.
- Windows 11 build number was not recorded.
- VM RAM and virtual disk size should be treated as unconfirmed unless checked in VirtualBox settings.
