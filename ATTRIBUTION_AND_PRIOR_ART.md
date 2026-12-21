# Attribution and Prior Art

`text-generation-ai-llm-tools-endpoints-api-list-repository` is a clean-room MIT-licensed Python catalog and multi-provider toolkit built on standard open API conventions and open-source Python clients (`openai`, `httpx`, `rich`, `python-dotenv`, `pyyaml`; no third-party library source code is vendored):

1. **OpenAI Chat Completions Wire Format**: Uses the widely adopted `/v1/chat/completions` REST/JSON schema as a cross-provider interoperability surface alongside native adapters for Anthropic Messages, Cohere Chat v2, and Google Gemini `generateContent`.
2. **Reason + Act (`ReActAgent`)**: Informed by Shunyu Yao, Jeffrey Zhao, Dian Yu, Nan Du, Izhak Shafran, Karthik Narasimhan, and Yuan Cao, *"ReAct: Synergizing Reasoning and Acting in Language Models"*, ICLR 2023.
3. **Circuit-Breaking Cascade Failover (`CascadeClient`)**: Applies cooldown-aware provider failover and token-bucket rate limiting (`RateLimiter`) across heterogeneous inference endpoints.
4. **Provider Trademarks**: All listed API provider and model names belong to their respective organizations; verify current rate limits and terms directly with each provider.

## Related Open-Core & Hosted Ecosystem

- [org-brain-generator](https://github.com/Amarel-Taylor-Scott/org-brain-generator) (MIT): Multi-Silo Org Brain generator with continuous `0-100%` analog confidence calibration (`70%` Default Usable Confidence) and MCP server.
- [llm-inference-engines-directory](https://github.com/Amarel-Taylor-Scott/llm-inference-engines-directory) (MIT): Companion directory of LLM serving and inference engines.
- [0-100 Analog Confidence & Contention Grader](https://teleionlabs.com/grader) and [Vault Plans](https://teleionlabs.com/pricing): Continuous `0-100%` confidence/contention grading and Free Sandbox + Pro/Team/Agency Multi-Silo Org Brain vaults.
