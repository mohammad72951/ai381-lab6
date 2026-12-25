# Cost & Benchmark Notes (Lab 6)

## Laptop vs Cloud-Size (2 vCPU, 4 GiB, $0.216/hr)

| Run | Model | Concurrency | TTFT median (s) | TTFT worst (s) | Tokens/s | $ per 1M tokens |
|---|---|---:|---:|---:|---:|---:|
| Laptop (RTX 5050 GPU, 8001) | qwen3:4b-instruct | 1 | 0.05 | 0.11 | 58.3 | n/a |
| Laptop (RTX 5050 GPU, 8001) | qwen3:4b-instruct | 4 | 0.11 | 39.82 | 15.4 | n/a |
| Cloud-size (CPU 2 vCPU / 4 GiB, 8003) | qwen2.5:3b | 1 | 0.40 | 0.50 | 2.9 | 20.99 |
| Cloud-size (CPU 2 vCPU / 4 GiB, 8003) | qwen2.5:3b | 4 | 42.08 | 44.78 | 4.6 | 12.91 |

- Cold start: Scale-to-zero saves idle cost, while the first request waits for the cold start.
- Hosted API vs self-hosted: A hosted pay-per-token API is cheaper when traffic is low, spiky, or intermittent, whereas a dedicated container only pays off under sustained high utilization.
