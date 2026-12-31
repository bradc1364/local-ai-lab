# Models and performance observations

These figures are informal observations from interactive testing, not controlled benchmarks. They are approximate elapsed times reported during the build and should not be interpreted as tokens per second.

## Models recorded

Models present during testing included:
- `qwen2.5-coder:3b`
- `qwen3:4b`
- `gemma3:4b`
- `qwen3:0.6b`

The exact final installed set should be checked with `ollama list` before attempting to reproduce a test.

### Models visible in Ollama

![AI models available in Ollama](images/ai-models.png)

## Observed results

| Test | Approximate observation |
|---|---|
| Qwen3 0.6B, simple count prompt | About 14 seconds |
| Qwen3 4B, simple count prompt | About 20 seconds in one run |
| Qwen2.5 Coder 3B, simple count prompt | About 23 seconds |
| Qwen3 0.6B, arithmetic with reasoning | About 49–53 seconds |
| Qwen3 0.6B, arithmetic without reasoning | About 6 seconds |
| n8n agent with Qwen3 0.6B | About 22–37 seconds, around 109–119 output tokens |
| n8n agent with Qwen3 4B | One run took about 10 minutes 7 seconds for 198 output tokens |

A Qwen3 0.6B arithmetic test returned the correct result for `4587 × 923`: `4,233,801`.

## Memory observations

One `free -h` snapshot showed approximately:
- 7.3 GiB total memory visible in Ubuntu
- 4.5 GiB used
- 2.8 GiB buff/cache
- 2.7 GiB available

A later multi-model test showed available memory dropping to around 760 MiB. These are point-in-time readings, not fixed requirements.

## Repeating tests fairly

For better comparisons:
1. Use the same prompt for each model.
2. Start with a fresh model session.
3. Record whether the model was already loaded.
4. Keep context settings consistent.
5. Run each test several times.
6. Record elapsed time and output length.
7. Note system load and memory use.

Do not claim that an n8n tool was definitely invoked unless the execution trace visibly confirms it.
