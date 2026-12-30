# Troubleshooting record

This page records issues encountered during the build and the fixes that worked in the tested environment. It distinguishes observed fixes from causes that were not conclusively established.

## Open WebUI was not reachable

The interface initially did not open from the Windows browser. VirtualBox NAT port forwarding was reviewed and adjusted. After the networking was corrected, the interface became reachable.

**Lesson:** verify the guest service, container port mapping and VirtualBox port forwarding separately.

## n8n could not resolve `host.docker.internal`

The command `getent hosts host.docker.internal` returned no address in the initial Docker bridge-network arrangement.

**Fix used:** n8n was recreated with host networking and the Ollama Chat Model base URL was set to:

```text
http://127.0.0.1:11434
```

This worked in the tested Ubuntu VM. Host networking behaves differently across operating systems; do not assume this exact configuration is portable to Docker Desktop on Windows or macOS.

## n8n timezone typo

The timezone was initially entered as `Europe/Londone`.

**Fix:** correct it to:

```text
Europe/London
```

The setup used both `TZ` and `GENERIC_TIMEZONE` environment variables.

## Model performance was inconsistent

Qwen3 4B response times varied substantially between runs. One run was much slower than another.

**Lesson:** informal timings are affected by system load, model loading, prompt size and reasoning settings. Record multiple runs and avoid presenting one timing as a guaranteed result.

## n8n node connection and request errors

During workflow setup, errors included a bad-request message and a socket-closed error. The workflow later executed successfully, but the exact root cause of those earlier errors was not conclusively identified.

**Lesson:** check node connections, model availability, base URL, logs and request settings before changing multiple settings at once.
