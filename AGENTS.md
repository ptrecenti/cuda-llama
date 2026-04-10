# Agent Instructions

## Environment & Setup
- **Service**: Runs `llama-server` via Docker Compose.
- **Command**: `docker compose up -d` to start the server.
- **API Base URL**: `http://127.0.0.1:8089/v1`
- **Hardware**: Requires NVIDIA GPU (Jetson Orin).

## Key Constraints
- **Context Window**: 131,072 tokens (server) / 128,000 tokens (client `opencode.json` limit).
- **Model**: Gemma 4 26B (Q4_K_M GGUF).
- **Tool Parsing**: Uses `raw-function-call` and `json` parsers.