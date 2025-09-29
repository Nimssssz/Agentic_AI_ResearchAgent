# Agentic AI Research Agent

An AI-powered investigative journalist agent using Google Gemini and web research tools.

## Features

- Deep investigative research with DuckDuckGo and Newspaper4k  
- Fact-checking and cross-referencing information  
- Generates NYT-style investigative reports  
- Uses Google Gemini language model

## Setup

Install dependencies:

```bash
pip install agno google-genai ddgs newspaper4k lxml_html_clean
```

Set your Google API key:

```python
import os
os.environ["GOOGLE_API_KEY"] = "<YOUR_GOOGLE_API_KEY>"
```

## Usage

Run your research agent script with a custom query:

```python
research_agent.print_response(
    "Decentralized learning platforms using blockchain OR peer-to-peer networks for education AND secure knowledge sharing AND privacy AND scalability",
    stream=True,
)
```
