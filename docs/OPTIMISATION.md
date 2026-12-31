# Optimisation for modest CPU-only hardware

The tested host was an Intel Core i5-10310U laptop with 16 GB RAM and Intel UHD integrated graphics. Model inference ran on the CPU; integrated graphics memory should not be treated as dedicated VRAM.

## Practical recommendations

1. **Prefer smaller quantised models.** Models around 0.6B–3B parameters were more practical than larger models on this CPU.
2. **Run one model at a time.** Check loaded models with `ollama ps`. Stop unused models to reduce memory pressure.
3. **Keep context length sensible.** A larger context can increase memory use and slow inference. Increase it only when the task needs it.
4. **Avoid running unnecessary containers.** Stop n8n or other services when they are not needed.
5. **Give the host enough resources.** The laptop still needs CPU and RAM for Windows, browser tabs and other applications.
6. **Use the VM as an on-demand environment.** Shut it down when finished to release the resources allocated to it.

## CPU bottleneck observed

The following screenshot shows the CPU bottleneck encountered during testing.

![CPU bottleneck during testing](images/cpu-bottle-neck-problem.png)

## Useful commands

```bash
ollama list
ollama ps
free -h
nproc
sudo docker ps
sudo docker stop n8n
sudo docker start n8n
```

Container names may differ on another installation.

## Important limitations

- CPU inference can be slow, particularly for larger models and reasoning-heavy prompts.
- Results vary with prompt length, context, model quantisation, system load and temperature.
- Do not treat one successful test as proof that a model is suitable for every coding, cybersecurity or automation task.
- Reducing the VM's CPU or RAM allocation can preserve more resources for Windows, but may reduce inference performance.
