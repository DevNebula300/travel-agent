# AI Travel Agent

A smart travel assistant built with **LangGraph** that finds flights, books hotels, and can send personalized travel plans by email. The agent uses multiple LLMs, stateful conversations, and human-in-the-loop control for a seamless planning experience.

![AI Travel Assistant](images/ai-travel.png)

## Features

- **Stateful interactions** — The agent remembers the conversation and continues from where it left off.
- **Human-in-the-loop** — You review the travel plan before any email is sent.
- **Dynamic LLM usage** — Different models are used for tool calling (flight/hotel search) and for generating HTML email content.
- **Email automation** — Optionally send a formatted HTML email with flight and hotel details via SendGrid.
- **Tool-based search** — Integrates [SerpAPI](https://serpapi.com/) for Google Flights and Google Hotels search.

## How It Works

1. **LangGraph** defines a state graph with nodes: `call_tools_llm` → (optional) `invoke_tools` → … → `email_sender`.
2. The **tools LLM** (GPT-4o) decides when to call `flights_finder` and/or `hotels_finder`; it can make multiple tool calls in sequence.
3. **Checkpointing** (in-memory) keeps conversation state per `thread_id` so the agent can resume correctly.
4. The graph **interrupts** before `email_sender`; the Streamlit app only triggers the email step when you click “Send Email” and fill in sender/receiver/subject.
5. A separate **email LLM** converts the last assistant message (travel plan) into HTML, and **SendGrid** sends the email.

## Prerequisites

- **Python 3.11+**
- [Poetry](https://python-poetry.org/) (recommended) or pip
- API keys:
  - **OpenAI** — for the agent and email LLM
  - **SerpAPI** — for flight and hotel search
  - **SendGrid** — for sending emails (only if you use the email feature)

## Installation

Clone the repository and install dependencies with Poetry:

```bash
git clone <repository-url>
cd ai-travel-agent-main
poetry install
```

Or with pip:

```bash
pip install -e .
```

(Ensure you have the dependencies from `pyproject.toml` installed.)

## Configuration

Create a `.env` file in the project root (see `.env.example` if provided, or add one) with:

```env
OPENAI_API_KEY=your_openai_api_key
SERPAPI_API_KEY=your_serpapi_api_key
SENDGRID_API_KEY=your_sendgrid_api_key
```

- **OPENAI_API_KEY** — Required for the LangChain/LangGraph LLM calls.
- **SERPAPI_API_KEY** — Required for `flights_finder` and `hotels_finder` tools.
- **SENDGRID_API_KEY** — Required only when you use “Send Email” in the app.

## Running the App

Start the Streamlit UI:

```bash
poetry run streamlit run app.py
```

Or, if dependencies are installed in your environment:

```bash
streamlit run app.py
```

Then:

1. Enter a travel query (e.g. “Flights from NYC to Paris, Dec 1–10, and 4-star hotels in Paris”).
2. Click **Get Travel Information** — the agent will call the tools and show flight and hotel options.
3. Optionally choose **Yes** to send via email, fill in sender/receiver/subject, and click **Send Email**.

## Project Structure

```
.
├── app.py                 # Streamlit UI and session/thread handling
├── agents/
│   ├── agent.py          # LangGraph agent, tools LLM, email sender node
│   └── tools/
│       ├── flights_finder.py   # SerpAPI Google Flights tool
│       └── hotels_finder.py   # SerpAPI Google Hotels tool
├── images/
│   └── ai-travel.png
├── pyproject.toml        # Dependencies (Poetry)
├── poetry.lock
└── README.md
```

## Tech Stack

- **LangGraph** — Graph-based agent workflow and checkpointing
- **LangChain / LangChain OpenAI** — LLM and tool bindings
- **Streamlit** — Web UI
- **SerpAPI** — Flight and hotel search
- **SendGrid** — Transactional email

## License

MIT License — see [LICENSE](LICENSE) for details. Copyright (c) 2024 nirbar1985.
