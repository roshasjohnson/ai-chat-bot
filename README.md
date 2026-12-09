# Penguin AI

A small AI chatbot: a FastAPI backend that sends each message to Mistral's `mistral-large-latest` model, and a plain HTML, CSS and JavaScript frontend with no framework.

## Features

- One `POST /chat` endpoint that takes a message and returns the model's reply
- Replies rendered with basic Markdown: headings, bullet and numbered lists, code blocks and links
- A "Penguin is thinking..." indicator while the reply loads
- Clean dark chat interface with message bubbles
- User input and model output are escaped before display, so neither can inject HTML into the page

## Tech stack

| Part | Built with |
| --- | --- |
| Backend | Python, FastAPI, Pydantic, Uvicorn, Mistral Python SDK |
| Frontend | HTML, CSS, JavaScript |
| Config | `python-dotenv` reads the API key from a `.env` file |

## Run it locally

You need a Mistral API key from [console.mistral.ai](https://console.mistral.ai/).

```bash
git clone https://github.com/roshasjohnson/ai-chat-bot.git
cd ai-chat-bot

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

echo "MISTRAL_API_KEY=your-key-here" > .env
uvicorn main:app --reload
```

The API now runs at `http://127.0.0.1:8000`. To use the chat page against it, set `API_URL` at the top of `main.js` to `http://127.0.0.1:8000/chat`, then open `index.html` in your browser.

## API

`POST /chat`

```json
{ "message": "How far is the Sun from Earth?" }
```

Response:

```json
{ "reply": "The average distance between the Sun and Earth is about 150 million kilometres (1 AU)." }
```

FastAPI also serves interactive API docs at `http://127.0.0.1:8000/docs`.

## Project layout

| File | Holds |
| --- | --- |
| `main.py` | FastAPI app, CORS setup and the `/chat` endpoint |
| `index.html` | Chat page markup |
| `main.js` | Sends messages, renders replies, escapes HTML |
| `style.css` | Chat interface styles |
