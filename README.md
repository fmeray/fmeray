# Hi, I'm Fatma

**AI & Automation Analyst**. I build LLM and agent-based solutions and automate business workflows, with a background in supply chain and finance.

Before moving into AI, I spent time at DHL Supply Chain and Linedata, where I automated financial workflows, built KPI reporting with Python, SQL and Power BI, and coordinated 25+ stakeholders across Finance, IT and Operations on a global dashboard. I like projects where data, process knowledge and AI come together to make real work easier.

## Featured Projects

| Project | What it does | Stack |
|---|---|---|
| [Olive](#olive) | AI personal shopper for independent German fashion brands | Pinecone, LangGraph, OpenAI, Streamlit, LangSmith |
| [Green Warehouse Network](#green-warehouse-network) | CO₂- or cost-optimal warehouse network with backup sites and a what-if chat agent | PuLP, LangGraph, OpenAI, Streamlit |
| [FREITAG AI Content Studio](#freitag-ai-content-studio) | On-brand, source-grounded marketing drafts with human approval | Pinecone, OpenAI, Gradio |
| [AI Podcast Studio](#ai-podcast-studio) | Turns academic PDFs into short audio recaps | OpenAI, pydub, Gradio |
| [Kleindeutschland](#kleindeutschland) | Telegram-to-Airtable vocabulary workflow for German learners | n8n, Telegram, OpenAI, Airtable |

### Olive

An AI-powered local personal shopper for **independent German fashion brands**. It turns natural-language requests or outfit photos into **grounded, shoppable lookbooks** with verified prices and direct boutique links, so independent labels without structured web schemas are easy to discover.

- **Retrieval:** agentic RAG in Python (Pinecone + `text-embedding-3-small`) with city, budget and product-first filtering
- **Agent:** LangGraph `StateGraph` + OpenAI `gpt-4o-mini` for multimodal styling, memory and human-in-the-loop brand onboarding
- **App:** bilingual (DE/EN) Streamlit editorial UI with live lookbook grids and a slide-over reviewer drawer
- **Data:** Firecrawl structured JSON extraction and storefront snapshots from independent brand websites

[View the repo](https://github.com/fmeray/Olive-AI-Local-Personal-Shopper)

### Green Warehouse Network

Plans a warehouse network that minimizes **CO₂ or cost**, with a **primary and a backup warehouse for every customer**, so no single site failure leaves a customer unserved. A chat agent turns plain-English what-ifs ("use electric trucks", "demand grows 30%") into solved scenarios and shows exactly what changed.

- **Optimization:** mixed-integer model in Python (PuLP + CBC) with failure-capacity constraints
- **Agent:** LangGraph + OpenAI for scenario parsing, validation and explanations
- **App:** Streamlit dashboard with map, failure simulation and a downloadable report
- **Data:** OpenRouteService road distances, Climatiq emission factors

[View the repo](https://github.com/fmeray/Green-Warehouse-Network)

### FREITAG AI Content Studio

An AI-powered content studio for the Swiss upcycled-bag brand **FREITAG**. It turns a single brief into **on-brand, source-grounded drafts** for LinkedIn, Instagram, newsletters and email, with a mandatory human review step so nothing is published without approval.

- **Retrieval:** RAG in Python (OpenAI `text-embedding-3-small` + Pinecone) over chunked official FREITAG pages and secondary industry research
- **Generation:** OpenAI LLM with channel-specific Markdown prompt templates and a feedback-driven revision loop
- **App:** Gradio interface and CLI that separate prompt building, drafting, reviewer feedback, approval and delivery
- **Delivery:** optional one-click publishing to the LinkedIn and Instagram APIs, plus SMTP email and newsletter sending, gated behind explicit approval

[View the repo](https://github.com/fmeray/FREITAG-AI-Content-Studio)

### AI Podcast Studio

A research-to-podcast generator that turns **dense academic PDFs** into **short, listenable audio recaps**. It distills each paper into its five most important insights and narrates them as a spoken script, so research can be absorbed on the go instead of read line by line.

- **Ingestion:** PDF text extraction with `pypdf` plus regex-based cleaning to strip noise before it reaches the model
- **Script:** OpenAI `gpt-4o-mini` with a structured prompt that identifies the top five insights and writes them as a conversational recap
- **Audio:** OpenAI `tts-1` text-to-speech (`alloy` voice) with `pydub`, exporting a ready-to-play MP3
- **App:** Gradio web interface: upload a paper, then get the recap script and an embedded audio player side by side

[View the repo](https://github.com/fmeray/BrainBite-YourPodcastStudio)

### Kleindeutschland

A Telegram-to-Airtable workflow for **German learners who save words everywhere and find them nowhere**. Send a messy note from your phone and it comes back as one clean entry with the **meaning, source and examples**: one place instead of Notes, Notion and 40 screenshots.

- **Capture:** Telegram bot as the only input, so saving a word takes one message
- **Cleanup:** OpenAI `gpt-4o-mini` turns free-form notes into dictionary form (infinitive with *zu*, noun with article), meaning, formal and informal examples, and the source (series, podcast, episode)
- **Storage:** Airtable table with status tracking (New word, Still learning, Memorized)
- **Duplicates:** looks the word up first and adds the new example to the existing entry
- **Built with:** n8n, Telegram Bot API, OpenAI API, Airtable

*Next up: flashcards and a Notion version, because collecting words is not the same as learning them.*

[View the workflow](https://github.com/fmeray/Kleindeutschland-multi-app-integration)
