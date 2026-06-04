# ✈️ FlightAI — Airline AI Customer Support Assistant

A multi-modal AI-powered customer support assistant for a fictional airline called **FlightAI**, built as a hands-on LLM engineering project. The assistant handles natural-language queries, looks up real ticket prices from a database, speaks its responses aloud, and generates destination images — all inside a Gradio web UI.

---

## 🧠 What It Does

FlightAI is a conversational AI assistant that can:

- **Answer customer questions** about flights in a short, courteous manner
- **Look up ticket prices** for any destination city by querying a local SQLite database via OpenAI **tool/function calling**
- **Speak its responses** using OpenAI's text-to-speech model (`gpt-4o-mini-tts`)
- **Generate destination artwork** in a vibrant pop-art style using OpenAI's image generation model (`gpt-image-1`)

---

## 🏗️ How It Works

### Architecture Overview

```
User Message (Gradio UI)
        │
        ▼
  GPT-4.1-mini (Chat)
        │
        ├── finish_reason == "tool_calls"?
        │         │
        │         ▼
        │   handle_tool_calls()
        │         │
        │         ▼
        │   SQLite DB (prices.db)  ──► get_ticket_price(city)
        │         │
        │         ▼
        │   Tool result injected back into messages
        │         │
        │         ▼
        └── Final LLM response
                  │
        ┌─────────┼─────────┐
        ▼         ▼         ▼
  Chat history  Audio    Destination
   (Chatbot)   (TTS)     Image (gpt-image-1)
```

### Step-by-Step Flow

1. **User sends a message** via the Gradio Blocks UI.
2. The message is appended to the conversation history and sent to **GPT-4.1-mini** along with a `get_ticket_price` tool definition.
3. If the model decides it needs a price, it returns `finish_reason == "tool_calls"`, triggering the tool handler.
4. The tool handler parses the city name, queries **SQLite** for the price, and appends the result back to the message thread.
5. The LLM is called again with the tool result, producing a final natural-language reply.
6. The reply is sent to **`gpt-4o-mini-tts`** to generate spoken audio.
7. If a city was mentioned in the tool call, **`gpt-image-1`** generates a pop-art travel image of that destination.
8. All three outputs — chat reply, audio, image — are returned to the Gradio UI simultaneously.

---

## 🔧 Tech Stack

| Component                   | Technology                                  |
| --------------------------- | ------------------------------------------- |
| **LLM (Chat)**              | OpenAI `gpt-4.1-mini`                       |
| **Image Generation**        | OpenAI `gpt-image-1`                        |
| **Text-to-Speech**          | OpenAI `gpt-4o-mini-tts` (voice: `onyx`)    |
| **Tool / Function Calling** | OpenAI Function Calling API                 |
| **Database**                | SQLite (`prices.db`)                        |
| **UI Framework**            | [Gradio](https://gradio.app/) (`gr.Blocks`) |
| **Language**                | Python 3.12+                                |
| **Environment**             | Jupyter Notebook                            |
| **Config**                  | `python-dotenv` (`.env` file for API keys)  |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.12+
- Anaconda or a virtual environment
- An [OpenAI API key](https://platform.openai.com/account/api-keys) with access to chat, image, and TTS models

### Installation

```bash
pip install openai gradio python-dotenv pillow requests
```

### Environment Setup

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=sk-proj-...
```

### Running

Open the notebook in Jupyter and run all cells:

```bash
jupyter notebook Airline_AI_Assistant.ipynb
```

The Gradio UI will launch at `http://127.0.0.1:786x/` and embed directly in the notebook output.

> **Login credentials (as set in the notebook):**  
> Username: `patrick` | Password: `testing`

---

## 💡 Key Concepts Demonstrated

- **Function / Tool Calling** — teaching the LLM when to call external tools and how to parse structured arguments
- **Agentic loop** — the model iterates until `finish_reason != "tool_calls"`, a pattern foundational to agentic AI
- **Multi-modal output** — combining text, audio, and images in a single AI pipeline
- **Gradio `gr.Blocks`** — building a custom multi-panel UI with chatbot, image, and audio components wired to Python callbacks
- **SQLite integration** — lightweight persistent storage for domain data (ticket prices)

---

## 🛠️ Extending the Project

Ideas for extending this assistant:

- Add a **flight booking tool** (simulate `book_flight(city, date, seat_class)`)
- Add **multi-city support** to generate images for all mentioned destinations
- Connect to a **real flights API** (e.g., Amadeus, Skyscanner)
- Add **streaming responses** for a more real-time feel
- Deploy publicly with `gr.launch(share=True)`

---

## ⚠️ Notes

- If you hit a `billing_hard_limit_reached` error, top up your OpenAI credits at [platform.openai.com/billing](https://platform.openai.com/billing).
