# glassdesk

A knowledge assistant for one enterprise customer whose every step is visible: ask a question,
watch the agent search the governed knowledge base, get an answer with citations.
Built on lite-agent (the tool loop) and llm-steward (governed KB and memory, over HTTP).

Design: `docs/glassdesk-design.md`. Current plan: `docs/superpowers/plans/`.

```
cd backend && uv sync && cp .env.example .env   # fill it in
uv run glassdesk serve                         # http://127.0.0.1:8740
```

## Model on your own subscription (lite-aicli)

When glassdesk runs on the same computer as you, its model calls can use your own Claude subscription
instead of Ollama or an API key, through lite-aicli's local endpoint (no connector or hub: those are for an
app hosted elsewhere). Checked 2026-11-30 end to end (agent, knowledge-base search, cited answer) with
`claude-haiku-5-5` on lite-aicli v0.2.0.

```
uv tool install "lite-aicli[claude,serve] @ https://github.com/ArthurGao/lite-aicli/releases/download/v0.2.0/lite_aicli-0.2.0-py3-none-any.whl"
liteaicli accept-risk                          # once; read the notice
# ~/.config/liteaicli/config.toml (mode 600): a `claude` upstream listing the models, and daily caps
export LITEAICLI_LOCAL_TOKEN=…                 # any long random value; glassdesk sends the same one
liteaicli doctor && liteaicli serve            # http://127.0.0.1:8761
```

Then set the four commented `aicli` lines in `backend/.env` (see `backend/.env.example`). The endpoint binds
loopback only, so this does not work from the compose stack in `deploy/`: a container cannot reach the
computer's 127.0.0.1.
