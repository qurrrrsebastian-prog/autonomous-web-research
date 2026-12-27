# Job Search Agent

Searches the web for job openings, compares them with a list of skills and gives each one a match score.

A learning project from June 2026, built with AI assistance.

## What it does

- Writes the search queries, reads the results and scores them.
- Save, compare and review past searches.
- Exports results to CSV.

## Good to know

When a search returns too few results, the app shows built-in demo jobs. Those are examples, not real openings.

## Run it

The AI features need a free [Groq](https://console.groq.com) API key in `GROQ_API_KEY`.

```bash
git clone https://github.com/qurrrrsebastian-prog/autonomous-web-research.git
cd autonomous-web-research
pip install -r requirements.txt
export GROQ_API_KEY="your_key"   # PowerShell: $env:GROQ_API_KEY="your_key"
streamlit run app.py
```

## Built with

Python, Streamlit, Groq (Llama 3.3 70B), DuckDuckGo Search, BeautifulSoup, SQLite

MIT License · [Avatar Putra Sigit](https://github.com/qurrrrsebastian-prog)
