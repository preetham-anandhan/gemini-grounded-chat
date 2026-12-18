# gemini-grounded-chat

A lightweight Python CLI application implementing a stateful, multi-turn chat session using the Google Gen AI SDK (`google-genai`) with real-time Google Search grounding.

## Features

- Uses `google-genai` (`genai.Client`) with the `gemini-2.5-flash` model.
- Enables real-time web grounding via `types.Tool(google_search=types.GoogleSearch())`.
- Maintains multi-turn conversation context using `client.chats.create(...)`.
- Prints the model response along with the web search queries executed by Google Search grounding (`grounding_metadata.web_search_queries`).
- Exits cleanly on `exit` or `quit`.

## Project Structure

```text
gemini-grounded-chat/
├── README.md
└── gemini_search_chat.py
```

## Setup and Run

### Prerequisites

- Python 3.9+
- A Gemini API key from Google AI Studio

### 1. Install Dependency

```bash
pip install google-genai
```

### 2. Configure Your API Key

Open `gemini_search_chat.py` and replace the placeholder string in `MY_API_KEY`:

```python
MY_API_KEY = "YOUR_GEMINI_API_KEY_HERE"
```

(The script currently reads `MY_API_KEY` directly from source rather than from environment variables.)

### 3. Run the Chat

```bash
python gemini_search_chat.py
```

Type your prompt at the prompt and enter `exit` or `quit` to stop.
