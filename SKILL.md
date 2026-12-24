---
name: text-generation-ai-llm-tools-endpoints-api-list-repository
description: Curated 58-provider LLM API endpoint directory, async endpoint scanner, multi-provider CascadeClient failover, cost/token calculators, and OpenAI-compatible proxy calibrated on continuous 0-100% analog confidence around 70% Default Usable Confidence.
---

# text-generation-ai-llm-tools-endpoints-api-list-repository

Use this skill when selecting, scanning, benchmarking, or cascading across cloud OpenAI-compatible and native LLM API endpoints (`providers.py`, `scanner.py`, `tools/cascade.py`, `tools/cost_calculator.py`, `adapters/`, `main.py`).

## Quickstart (CLI & Python API)

```bash
python3 main.py list
python3 main.py costs --input-tokens 1000 --output-tokens 500
python3 main.py tokens "Estimate token budget before routing"
python3 main.py report
```

```python
from tools.cascade import CascadeClient
from tools.cost_calculator import CostCalculator

calc = CostCalculator()
print(calc.cheapest_paid(input_tokens=1000, output_tokens=500))
```

## Continuous 0-100% Analog Confidence Calibration (70% Default Usable Confidence)

- Prefer cloud OpenAI-compatible inference tiers (such as Cloudflare Workers AI, Groq, Gemini, Cerebras, Mistral, and frontier APIs) paired with `CascadeClient` health/latency tracking.
- Score endpoint health, TTFT stability, and multi-provider output agreement (`tools/compare.py`) on a continuous `0-100%` (`0-100`) Analog Confidence scale centered on **`70%` (`70/100`) Default Usable Confidence** (`default_usable_confidence_0_100 = 70`), keeping rate-limited or cross-provider contested outputs retained with their exact `0-100` score.

## Multi-Silo Analog 0-100 Org Brain Pipeline & Ecosystem

- [org-brain-generator](https://github.com/Amarel-Taylor-Scott/org-brain-generator): MIT pure-stdlib Multi-Silo Org Brain workspace generator (`v0.8.0`), `0-100` analog contention engine, SCD2 snapshot deltas, and STDIO/HTTP MCP server.
- [llmjson](https://github.com/Amarel-Taylor-Scott/llmjson) and [rubric-eval-grader](https://github.com/Amarel-Taylor-Scott/rubric-eval-grader): Structured JSON repair and declarative rubric grading companions for multi-provider LLM outputs.
- [GitHub Portfolio Org Brain Playground](https://amarel-taylor-scott.github.io/playgrounds/github-portfolio-org-brain/): Interactive browser playground for `0-100` analog confidence and contention exploration.
- [GitHub Multi-Silo Org Brain Example](https://teleionlabs.com/examples/github-org-brain): Reference architecture fusing multi-provider LLM evaluations with CodeGraph and DocGraph silos.
- [0-100 Analog Confidence & Contention Grader](https://teleionlabs.com/grader): Live `0-100%` analog confidence and epistemic contention grader (`70%` Default Usable Confidence).
- [Teleion Labs](https://teleionlabs.com/): Your Org Brain is a combined graph and vector database that supercharges your bots and agents. [One price.](https://teleionlabs.com/pricing) $49 a month. Customer support. 30-day refund, no questions asked. That's it.

## Verification

```bash
python3 main.py report
python3 -m pytest -q
```
