# 📰 AI Market News Digest

**An n8n workflow that collects shipping and maritime news, uses an LLM to filter out noise, and emails a daily summary.**
Built with Llama 3.3 70B (Groq), RSS feeds, Apify and JavaScript.

![n8n](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-Llama%203.3%2070B-F55036)
![Apify](https://img.shields.io/badge/Apify-LinkedIn%20scraping-97D700)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

![Workflow canvas](docs/images/workflow-canvas.png)

---

## 🎯 The problem

Keeping up with industry news means checking many sources every day and deciding what matters.
This workflow does the collecting, filtering and summarising automatically and delivers one structured email.

## ⚙️ How it works

```mermaid
flowchart LR
    A[▶️ Manual trigger] --> B[📡 Splash247 RSS feeds<br/>4 categories]
    A --> C[🔗 LinkedIn posts<br/>via Apify]
    B --> D[🧹 Last 7 days<br/>remove duplicates]
    C --> D
    D --> E[🔁 Loop in batches of 7]
    E --> F[🤖 AI Agent<br/>Llama 3.3 70B on Groq]
    F -->|relevant| G[⏳ Wait]
    F -->|IRRELEVANT| X[🗑️ dropped]
    G --> E
    E -->|all batches done| H[🧾 JavaScript builds<br/>HTML email]
    H --> I[📧 Send email via SMTP]
```

1. **Collect.** Four Splash247 RSS feeds (regulatory, environment, bunkering, renewables) and LinkedIn posts from a list of profile and company pages, scraped through an Apify actor.
2. **Clean.** Keep only items from the last 7 days and remove duplicates by URL.
3. **Merge.** Items from all sources are combined into one stream, each tagged with its source.
4. **Summarise and filter.** The AI Agent reads each item. Noise (for example offshore wind construction, shipyard news, appointments, promotions and greetings) returns the single word `IRRELEVANT` and is dropped. Relevant items get a headline and a 2 to 3 sentence summary.
5. **Batch.** Items run in batches of 7 with a wait between batches.
6. **Deliver.** A JavaScript node builds one HTML email with a section per source (Splash247, LinkedIn, RSS feeds), each summary linking to the original, and sends it by SMTP.

The pipeline saves about 3 hours of manual research.

## 🧰 Tech stack

| Layer | Tool |
|---|---|
| Orchestration | n8n |
| LLM | Llama 3.3 70B Versatile via Groq |
| Sources | Splash247 RSS feeds, LinkedIn posts via Apify |
| Processing | n8n Filter, Remove Duplicates, Merge and Loop nodes, JavaScript |
| Delivery | Email (SMTP) |

## 🚀 Set it up

1. In n8n, go to Workflows → Import from file and choose [`workflow/ai-market-news-digest.json`](workflow/ai-market-news-digest.json).
2. **Groq:** add your Groq API key to the Groq Chat Model node.
3. **Apify:** replace `YOUR_APIFY_TOKEN` with your own token in the HTTP Request nodes that call Apify.
4. **LinkedIn targets:** in the `HTTP Request3` node, replace the example profile URLs with the pages you want to follow.
5. **Email:** add your SMTP credentials to the Send an Email node and replace `sender@example.com` and `recipient@example.com`.
6. Click **Execute workflow**.

No keys, tokens or passwords are stored in this repository. The exported workflow contains no credentials, so you connect your own.

## 📝 Notes

- The branch that searches LinkedIn by keyword (HTTP Request, HTTP Request1, HTTP Request2) is disabled in this export, along with a few other nodes (If and Filter3).
- The AI Agent prompt is in [`prompts/summarisation-prompt.md`](prompts/summarisation-prompt.md).

## 📁 Repository structure

```
ai-market-news-digest/
├── README.md
├── workflow/
│   └── ai-market-news-digest.json   # importable n8n workflow (no credentials)
├── prompts/
│   └── summarisation-prompt.md      # AI Agent instructions
└── docs/
    └── images/
        └── workflow-canvas.png
```

---

**Urvashi Kori** · Data / Research Analyst
🔗 [LinkedIn](https://linkedin.com/in/urvashi07)
