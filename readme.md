# SimpleToolCall

Demo showing how to expose local Python functions as "tools" to a language model using a JSON tool schema and the Ollama client.

## Overview

This repository contains a Jupyter notebook (`simple_tool.ipynb`) and a JSON tool schema (`tool_schema.json`) that demonstrate a two-step agent loop:

- The model is given a set of tool definitions (JSON schema).
- The model may request a tool call; the notebook executes the requested tool(s) locally and returns the results to the model for a final answer.

## Files

- [simple_tool.ipynb](simple_tool.ipynb) — Example notebook that implements the tool-call loop.
- [tool_schema.json](tool_schema.json) — JSON schema listing the functions the model may call.
- [readme.md](readme.md) — This document.

## Prerequisites

- Python 3.8+ (3.10 recommended)
- `pip`
- An Ollama server or endpoint (the notebook uses `http://localhost:11434` by default)
- An Ollama API key set as `OLLAMA_API_KEY` (stored in a `.env` file for the notebook)

## Quick Setup

1. Create and activate a virtual environment:

    - PowerShell:
      ```powershell
      python -m venv .venv
      .\.venv\Scripts\Activate.ps1
      ```

    - CMD:
      ```cmd
      python -m venv .venv
      .\.venv\Scripts\activate
      ```

    - macOS / Linux:
      ```bash
      python3 -m venv .venv
      source .venv/bin/activate
      ```

2. Install the required Python packages:

    ```bash
    pip install ollama python-dotenv
    ```

3. Create a `.env` file in the repository root with your API key:

    ```text
    OLLAMA_API_KEY=your_api_key_here
    ```

4. Ensure the Ollama server is running and reachable at `http://localhost:11434`, or update the host in the notebook.

## Running the demo

1. Start Jupyter Lab / Notebook:

    ```bash
    jupyter lab
    ```

2. Open and run `simple_tool.ipynb` from top to bottom. The notebook:

    - Loads `tool_schema.json` into a `tools` variable.
    - Initializes an `ollama.Client` with the API key and host.
    - Sends a chat request with `tools=tool_schema` so the model knows the available functions.
    - If the model returns tool-call messages, the notebook maps the tool name to a local Python function, executes it, appends a `tool` message with the result, and requests the final answer from the model.

## Tool schema (summary)

The included `tool_schema.json` exposes these functions to the model:

- `sum_two_numbers(a: number, b: number)` — returns the numeric sum.
- `get_time_of_day(hour: integer)` — returns one of `morning`, `afternoon`, `evening`, or `night`.
- `get_current_time()` — returns the current time (hour, minute, second).

You can extend `tool_schema.json` to add additional tool definitions. Keep the JSON schema consistent with the client and the way the model expects function signatures.

## How it works (brief)

- The model is given a set of tools defined as JSON function schemas.
- When the model decides a tool should run, it returns a tool-call message (name + arguments).
- The notebook inspects `response["message"]["tool_calls"]`, finds the corresponding local function, runs it, and sends the result back as a `tool` role message.
- A follow-up `client.chat` call returns the final answer that may incorporate the tool outputs.

## Troubleshooting

- Missing API key: ensure `.env` contains `OLLAMA_API_KEY` and it's loaded by the notebook.
- Connection refused: verify the Ollama server is running and the `host` URL in the notebook is correct.
- Import errors: make sure dependencies are installed in the activated virtual environment.

## Security

Do not commit `.env` or any secrets to source control. Use environment variables or a secrets manager for production systems.

## Notes

This repository is a minimal example to illustrate tool-calling patterns. It is not hardened for production use — consider validation, error handling, rate limiting, and secure secret management for real deployments.
