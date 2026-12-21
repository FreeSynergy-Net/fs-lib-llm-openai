# Checklist: fs-lib-llm-openai

This repo is the adapter for the OpenAI API (API path), behind the shared LLM contract.

- [ ] AI-7: OpenAI API adapter with the conformance kit green - waits for AI-1 (LLM contract); AI-0 may replace this repo by a pinned existing crate behind our trait; the user decides whether the API path is wanted

Prepared with the help of an AI assistant (Claude).
- [ ] 21.12. OpenAI-compatible adapter · Covers OpenAI and compatible local servers (llama.cpp, Qwen, vLLM)
- [ ] 21.12. The repo has no CI workflow · pushes and branches run no check at all; add the shared check and Windows jobs before the first code lands
