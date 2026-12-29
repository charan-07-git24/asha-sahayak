# asha-sahayak

A Pipecat AI voice agent built with a cascade pipeline (STT → LLM → TTS).

## Configuration

- **Bot Type**: Telephony
- **Transport(s)**: Twilio
- **Pipeline**: Cascade
  - **STT**: Deepgram
  - **LLM**: Groq
  - **TTS**: Sarvam

## Setup

### Setting Up Twilio

#### 1. Create a TwiML Bin

A TwiML Bin tells Twilio how to handle incoming calls. You'll create one that establishes a WebSocket connection to your bot.

1. Go to the [Twilio Console](https://console.twilio.com)
2. Navigate to **TwiML Bins** → **My TwiML Bins**
3. Click the **+** to create a new TwiML Bin
4. Name your bin and add the TwiML:

    **For Local Development:**

    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <Response>
      <Connect>
        <Stream url="wss://your-url.ngrok.io/ws" />
      </Connect>
    </Response>
    ```

    Replace `your-url.ngrok.io` with your ngrok URL.

    **For Pipecat Cloud:**

    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <Response>
      <Connect>
        <Stream url="wss://api.pipecat.daily.co/ws/twilio">
          <Parameter name="_pipecatCloudServiceHost"
            value="AGENT_NAME.ORGANIZATION_NAME"/>
        </Stream>
      </Connect>
    </Response>
    ```

    Replace:
    - `AGENT_NAME` with the name of the agent you deployed to Pipecat Cloud
    - `ORGANIZATION_NAME` with the name of your Pipecat Cloud organization

5. Click **Save**

#### 2. Assign TwiML Bin to Your Phone Number

1. Navigate to **Phone Numbers** → **Manage** → **Active Numbers**
2. Click on your Twilio phone number
3. In the "Voice Configuration" section:
   - Set "A call comes in" to **TwiML Bin**
   - Select the TwiML Bin you created
4. Click **Save configuration**

### Server

1. **Navigate to server directory**:

   ```bash
   cd server
   ```

2. **Install dependencies**:

   ```bash
   uv sync
   ```

3. **Configure environment variables**:

   ```bash
   cp .env.example .env
   # Edit .env and add your API keys
   ```

4. **Run the bot**:

   ```bash
   uv run bot.py
   ```

   The runner serves every transport; the caller selects which one (a web/mobile
   client picks its transport when it connects; a telephony provider connects to
   `/ws`). To talk to the bot locally, open http://localhost:7860/client. It runs
   over SmallWebRTC, a dev dependency that the Docker image (`uv sync --no-dev`)
   leaves out.

   For telephony, expose the bot with a public tunnel and point your provider's
   webhook at it:

   ```bash
   ngrok http 7860
   # then set the provider's webhook to wss://<your-ngrok-host>/ws
   ```

## Testing with evals

This project includes behavioral evals: scripted conversations that drive the bot headless — no live call needed. Starter scenarios live in `server/evals/`; edit them as your bot takes shape and copy them to add more.

The eval tooling is a dev dependency: `uv sync` installs it, and the Docker image, which syncs with `--no-dev`, leaves it out. A deployed bot needs nothing extra: `create_transport()` in `bot.py` builds the eval transport when the harness connects.

From `server/`, run the bot, then drive scenarios against it from a second terminal (the bot stays up across runs):

```bash
uv run bot.py
# In another terminal:
uv run pipecat eval run evals/starter_text.yaml -v    # fast text-mode check
uv run pipecat eval run evals/starter_audio.yaml -v   # full audio round trip (local models, no API keys)
```

`eval:` criteria are scored by a judge LLM — a local Ollama by default (`ollama pull gemma4:12b`). The comments in the scenario files cover the schema and how to use an OpenAI judge instead.

## Project Structure

```
asha-sahayak/
├── server/              # Python bot server
│   ├── bot.py           # Main bot implementation
│   ├── evals/           # Behavioral eval scenarios
│   ├── pyproject.toml   # Python dependencies
│   ├── .env.example     # Environment variables template
│   ├── .env             # Your API keys (git-ignored)
│   └── ...
├── .gitignore           # Git ignore patterns
└── README.md            # This file
```
## Building with an AI coding agent

This project is ready for Claude Code, Codex, or another coding agent: `AGENTS.md` tells the agent how to extend, run, and test this bot.

### The Context Hub

The **Pipecat Context Hub** is a local index of Pipecat docs, examples, and API source that your agent queries over MCP, so it writes current APIs instead of outdated ones from its training data. `pipecat init` registers its MCP server with the coding agents it finds, unless you passed `--no-context-hub`; if yours isn't set up, run `pipecat context-hub install --no-refresh`. Build the index once, before your first session (a few minutes and about 900 MB):

```bash
pipecat context-hub refresh
```

The MCP server won't start against an empty index, and MCP servers load at session start, so restart a session that was already open. Re-run the same command after you upgrade Pipecat to pick up newer content. For an editor without a CLI, such as Cursor, VS Code, or Zed, `pipecat context-hub install --print-config` prints the config to paste. See the [Pipecat Context Hub docs](https://docs.pipecat.ai/api-reference/context-hub) for the full setup.

### Your first prompt: write a spec, not a wish

Your transport and services are already in place, so describe what the bot should do. A prompt like this gets a working bot on the first pass. Copy it and edit:

```text
Make this bot a phone assistant for my flower shop, Field & Flower, that
takes customer orders.

The bot should be able to:
  - list the available bouquets
  - check if a specific flower is in stock
  - add a flower to the order
  - get a summary of the order
  - set the delivery details
  - place the order
  - end the call

When the call starts, the bot greets the caller with exactly:
"This is Field & Flower, your local flower shop. How can I help you today?"

This is a demo: use a mock backend for the flower data, and "place the
order" only needs to log the order.
```

- **List the capabilities.** Each line becomes a tool the bot can call; vague verbs become vague tools.
- **Quote wording that matters.** If a greeting, name, or phrase must be exact, give it verbatim; otherwise the LLM improvises.
- **Say what's mock and what's real**, so the agent builds the backend you asked for and nothing more.
- **Change services or transports in plain words** ("use a different TTS"); the agent swaps them in the existing bot.

Once the first version works, iterate one feature at a time. The agent checks its own work with the eval harness (see [Testing with evals](#testing-with-evals)), so "run the evals" is a fair ask after any change. It stops and asks for API keys rather than inventing them.

## Learn More

- [Pipecat Documentation](https://docs.pipecat.ai/)
- [Pipecat GitHub](https://github.com/pipecat-ai/pipecat)
- [Pipecat Examples](https://github.com/pipecat-ai/pipecat-examples)
- [Discord Community](https://discord.gg/pipecat)