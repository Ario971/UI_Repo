---
id: "nairolab-ke/strathmore-school_ai-app-builders-program_nov-dec-holidays-2026"
name: "NAIROlab-ke/Strathmore-School_AI-App-Builders-Program_Nov-Dec-Holidays-2026"
url: "https://github.com/NAIROlab-ke/Strathmore-School_AI-App-Builders-Program_Nov-Dec-Holidays-2026"
date: "2026-11-30"
source: "awesome-claude-code"
category: "awesome_lists"
kind: "mcp_server"
compatibility: 83
momentum: 49
risk: 35
integration_effort: 48
expected_gain: 87
composite: 70
replacement_target: ""
related_articles: [{"title":"New audio model: LFM3-Audio-2B","date":"2026-10-27","topic":"Local LLMs","similarity":0.187,"file":"/home/runner/work/UI_Repo/UI_Repo/knowledge/feed/Local LLMs/2026-10-27/17-new-audio-model-lfm3-audio-2b.md"}]
pros: ["Recently updated (2026-11-30)","Apache-2.0 license","1 GitHub stars","Matches 1 saved Feed article(s)"]
cons: ["No clear install command found in README"]
readme_quality: 78
has_ci: false
has_tests: false
setup_steps_count: 0
dependency_files: []
install_commands: []
risk_flags: []
status: "new"
---

# NAIROlab-ke/Strathmore-School_AI-App-Builders-Program_Nov-Dec-Holidays-2026

November/December 2026 Holiday Program for www.strathmore.ac.ke students. A course on building AI apps for typical AI paradigms (e.g. Multimodal, RAG, tool use, AI agents, Text-to-SQL) using opensource AI components/stacks.

URL: https://github.com/NAIROlab-ke/Strathmore-School_AI-App-Builders-Program_Nov-Dec-Holidays-2026

## Why it matters
You saved an article on 2026-10-27 about Local LLMs; this candidate overlaps with "New audio model: LFM3-Audio-2B" and may turn that reading into a practical workflow improvement.

## Pros
+ Recently updated (2026-11-30)
+ Apache-2.0 license
+ 1 GitHub stars
+ Matches 1 saved Feed article(s)

## Cons
- No clear install command found in README

## Repository Inspection
README quality: 78/100
CI detected: no
Tests mentioned: no
Setup steps estimate: 0

Dependency files:
- none detected

Install commands found:
- none detected

Risk flags:
- none detected

## Install
Nothing runs automatically. Review the upstream README before running any install command.

## README
<h1> Welcome to the "AI App Builders" Program!</h1>
	
<img width="794" height="1123" alt="Remix — A4 portrait@1x" src="https://github.com/user-attachments/assets/4e162a63-9abf-422b-9624-8fd9029a2019" />

<!-- <img width="1393" height="777" alt="NAIROlab co ke" src="https://github.com/user-attachments/assets/5f3004c9-a41f-4924-8a62-15e6bc06f1a2" /> -->

</div>

## About This Course

November/December 2026 Holiday Program for [Strathmore School](https://www.strathmore.ac.ke/) students. A course on building **self-hosted** and **edge** AI apps for typical AI paradigms (e.g. Multimodal, RAG, AI agents) using opensource AI components and stacks.

**This program subscribes to:**

- **Complete setups**
  
  Students get both the finished apps and the full Python code behind it. All the AI models/apps can be run inside a Google Colab session in the cloud.
  
- **Modern AI Paradigms**
  
  Our case studies are guided by practical AI paradigms such as _Retrieval Augmented-Generation (RAG)_, Multimodality, Tool use, Function calling, AI agents, _Model Context Protocol (MCP)_, and Text-to-SQL
  
- **Open-Source, Open-Weights, and DIY Setups**
  
  We emphasize AI components and stacks that are publicly available for download and self-hosting:
  
  - Data Privacy first
  - No API billing
  - No Credit cards
  - No Rate limits  

## Slides

1. [Applied LLMs: The Big Picture](https://drive.google.com/file/d/1ofoLVHo2In_F0rd8rsIum7kWF5YRhUO7/view?usp=drive_link)
2. [Inside the Models: Tokens, Embeddings, Vector Databases](https://drive.google.com/file/d/1gGDWHjJdi05USaYA6P6KNdW3BqE08ihs/view?usp=drive_link)
3. [Inside an Agent: Messages, Tools and the Loop](https://drive.google.com/file/d/1UyhkVT-4wWjUUDmFcOC-sZGm_LimQDza/view?usp=drive_link)
4. [AI Data Analyst: Text2SQL, Databases and Charts](https://drive.google.com/file/d/1Bib4G1eQoYJ5gTsBvG95hbfBmZB-Tu5S/view?usp=drive_link)
5. [An Agent that checks its own Work](https://drive.google.com/file/d/1eXwkh_GsNKnodwZZg_IBg9wjGTo-5HLQ/view?usp=drive_link)



## Colab Notebooks

A language model on its own can only predict the next word, so it guesses, sometimes confidently and wrongly. An agent wraps the model in a simple loop: it decides what to do, acts by calling a tool (running Python code, searching documents, querying a database), observes the result, and repeats until it can give an answer it has checked. 

<img src="ai-agents.png">
 
Each app below is that same loop with a different tool: Code fixes date and letter-counting mistakes, document search grounds answers in a handbook, and SQL turns 92 years of World Cup data into charts. 

Students get both the working app and its full code: beginners start by experimenting with the app, while experienced coders extend it. The apps run on small, open models (Qwen3) inside Google Colab, with no paid AI service. That makes their mistakes easier to see, so students learn not just to build AI apps, but when to trust them and how to check their work.

---

### Python for AI Agents

[![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1bYlqNORWIoQS1qKtk5szgVMczQE5Krn9)

### Working around LLM Limitations with agentic AI

[![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1RMxUH2_omLJ2H1y4f-79f1NkB8lkdmEI)

- Large language models (LLMs) sometimes give confident but wrong answers a.k.a **hallucinations**, especially when they answer straight from the prompt, i.e. **zero-shot** mode.
- Other issues arise from internal mechanisms e.g. tokenization (i.e. handling text as tokens (words or pieces of words) rather than individual characters).
- These limitations are more pronounced with the smaller, self-hosted models that we'll be using e.g. Qwen.
- This video shows an AI agent checking its answer by running code instead of guessing, reducing hallucination [![YouTube Video](https://img.shields.io/badge/YouTube-Watch%20Video-red?style=for-the-badge&logo=youtube)](https://youtu.be/XmSW0WxyhFw) 
- This video shows an agent using a tool to allow an LLM to count individual letters of words, circumventing limitations due to tokenization [![YouTube Video](https://img.shields.io/badge/YouTube-Watch%20Video-red?style=for-the-badge&logo=youtube)](https://youtu.be/XNNcMLpdb3g)

---

### Answering questions from your own documents (RAG)

[![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1NUTMP2q99FXAalZuNzQ3fv8wf-xk0hPO)

- An LLM only knows what it learned in training. RAG lets it search documents it has never seen, such as a school handbook, before answering.
- This video shows the agent finding the answer in a handbook and quoting its source [![YouTube Video](https://img.shields.io/badge/YouTube-Watch%20Video-red?style=for-the-badge&logo=youtube)](https://youtu.be/sGuqe05esxo)

---

### Text-to-SQL: an AI data analyst

[![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1zuLeuSNHVh2jZ00e0FKUSF33TpnA5lQ6)

- An LLM can turn a plain-English question into a database query (SQL). An AI agent goes further: it reads the database's error messages, fixes its own queries, and the app turns the results into charts.
- It still makes mistakes, so the SQL is always shown. Students learn to check the AI's work, not just trust it.

- This video shows the agent analysing 92 years of men's World Cup data [![YouTube Video](https://img.shields.io/badge/YouTube-Watch%20Video-red?style=for-the-badge&logo=youtube)](https://youtu.be/_kUbgBJPulk)

---

### Multimodality: Helping a vision model with image tools

[![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1NzGY2ni-TJNzCYGPvjtmogZRRgCig2Gz)

- A small vision language model (VLM) can make mistakes about what's in an image. External tools, such as an object detector (e.g. YOLO!) and cropping, help it check its own work.
- [![YouTube Video](https://img.shields.io/badge/YouTube-Watch%20Video-red?style=for-the-badge&logo=youtube)](https://youtu.be/-8sPzFp-DHI)

---

# Daily Activities

## Program Overview (23rd Nov)

- Applied LLM Concepts:
	- Choice of LLM (pretraining, fine-tuning, RL, distillation, thinking, size)
 	- Type of language model input (prompts and instructions, RAG, skills, memory, visual data)
  	- Output action (tool calls, web APIs, MCP)
  	- Nature of app's loop (agents vs workflows, handwritten vs framework vs managed agents) 	
- Google Colab infrastructure for self-hosted AI Backend: Ollama server, Qwen3:8b
  
## Our First App (24th Nov)

- Food finder app
- [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1mqAYr89-7BvHO6zIkNoFOnZMKPh60iAb)
  
## Vibe Coding our First App (25th Nov)

We use an existing template to vibe code a new app on frontier model of choice (Claude, ChatGPT, Gemini)

### Colab Notebook Template

- AI App builder template (Text2SQL) [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1yWHpLd-OdR-gcJPHwcz8YrL0lsqJ-nOO)
- Under the hood: SQL and Pandas [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1t4VVfSJVwp5icra9Oi6U97sXJ2td1TFX)

### Procedure

- Paste `ai_app_builder_template.ipynb` to a new chat along with the prompt "We are going to develop an app based on the notebook template attached."
- Use the following [example prompts](https://drive.google.com/file/d/1pxzvFlq6_AvZOiApo8fqp2XslIhw9zbW/view?usp=drive_link) on the frontier model

## Retrieval Augmented Generation, RAG (26th Nov)

- [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1VnPDew9jHtH-p6HMqvq6vTQcZ5qUAGZy)
- [RAG Slides](https://drive.google.com/file/d/1owQd0GU5PKKx8lbxTPgj7XBsUtM5AZBL/view?usp=drive_link)
- [Class Exercise](https://drive.google.com/file/d/1agXi8h5Qk-7840xPXqd1xjxLTi4eZtUi/view?usp=sharing)
- [Society Constution](https://drive.google.com/file/d/1tIvoVxzlaVBLlf_owzAMxUKRxzWASGdj/view?usp=drive_link)
- [Five-a-Side](https://drive.google.com/file/d/1YDMdnkPOcjgCgFsQbgHdQZBYrW5lz59P/view?usp=drive_link)
- [Phone care terms](https://drive.google.com/file/d/1eQMSfycAcX576Ubtphk3bxSJddMz62rE/view?usp=drive_link)

## Vibe Coding the Frontend: Browser-based App (27th Nov)

- **Ollama Server [Backend]** [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://drive.google.com/file/d/1uTqSneK9b9u6g0vsiHDFfMU3H79AUZgg/view?usp=sharing)
<!-- - [Chat Demo (HTML)](https://drive.google.com/file/d/1mukN3ly7cfj4WMrZsWdvO5qweavCuATX/view?usp=sharing) -->
- **Shoe Store Demo [Frontend]**
	- [Kicks Shop - Ollama/Qwen3:8b Backend (HTML)](https://drive.google.com/file/d/1bIm_Zz1lpF-jRVAoJzVVXuhUNDHgvQK1/view?usp=sharing)
    - [Kicks Shop - No Backend (HTML)](https://drive.google.com/file/d/16aclOL9DmUm487Zb0Va3ZbT8e9fHmWnL/view?usp=sharing)
    - [NAIROlab App Template](https://drive.google.com/file/d/1JCbD2NIH60_s7_DZDnp5qtoMnGPk434d/view?usp=drive_link) 
    
- **Docs**
	- [Build Your Own AI App A Shop With AI Search (Text2SQL).pdf](https://drive.google.com/file/d/1E-uatlX5EhhH6UXyCaYUhUnUddW6CMcI/view?usp=sharing)
 	- [Build Your Own AI App Ask Your Documents (RAG).pdf](https://drive.google.com/file/d/1sCIQ-Tu-g2ENnDE5tU9vjCzo6PhOGJ_6/view?usp=sharing)

## Vibe Coding the Frontend: Progressive Web App, PWA  (30th Nov)

The browser-based app (HTML) we built on 27th Nov can be made into an (Android) app. There are a number of options including (starting from the least complex):

**1. Progressive Web App:** The HTML page is **hosted over HTTPS** (e.g. via GitHub Pages), with two small extra files: `manifest.json` (the app's name, icon and colours) and a service worker, `sw.js`. Opened in Chrome on Android, the page can be installed from Chrome's menu.

**2. Android package via [PWABuilder](pwabuilder.com):** Once the PWA is hosted, PWABuilder can package it as a signed Android app, using a Trusted Web Activity. The package can be installed directly on a phone or published on Google Play.

**3. [Capacitor](capacitorjs.com) native wrapper:** Capacitor bundles the page inside the Android app, so the app runs without a website (i.e. hosting). Through plugins, it can also use native features such as the camera and the file system. However, this approach requires Node.js, npm and Android Studio, which together take several gigabytes.

**Resources:**

- **Ollama Server [Backend]** [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://drive.google.com/file/d/1g-yutq_68rJaRRr1PBhzdqBmblTa5TyC/view?usp=drive_link)
- **Shoe Store Demo [Frontend]**
	- [Kicks Shop - Ollama/Qwen3:8b Backend (PWA)](https://drive.google.com/file/d/1rOjwLldC1tUaIKa2ffLCBDe0G07Ot2P-/view?usp=drive_link)
- **Docs**
	- [Build Your Own AI App (PWA) - A Shop with AI Search (Text2SQL).pdf](https://drive.google.com/file/d/1kEyUUvpaxeCfpTrmEmEsNDPR5X7ohtYJ/view?usp=drive_link) 

---

### Capstone Projects

<!--
### A) School Sports Activity Planner

- Given a list of sports activities (by a student), the AI agent should be able to recommend a schedule for the week/month based on time of day, weather forecast, facility maintanance schedules, School calender, National calender, etc
    
### B) Fully-Edge Photo Album Assistant

- A **privacy first** and **offline** AI assistant capable of indexing a user's private collection of photos and retrieving them according to cross-modal queries (i.e. text prompts or image semantic searches)


-->


<!--
### AI Application Foundations

- We setup and explore the following basic AI Application Workflow

  <img src="basic-ai-app-workflow.png">
  
- Activities

  * Chat
  * _Visual Question Answering (VQA)_
  * Model switching for performance comparison and multimodality
-->
<!--
### C) Classroom / Lab 

- [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/112DSm11HmI3j-Ousy5XHJ-vXQUvWiOah)
  
### D) Outcome

- _"I understand the essential components and structure of a DIY AI application."_
-->
<!--
## Building Custom AI App (Connecting AI to Software)

- We explore a few common use cases e.g.
	
  <img src="streamlit-text2sql.png">

- Activities
	
	* Text-to-SQL
	* Data analysis and Visualization of SQL query results (Charts, Graphs)
-->
<!--
### C) Classroom / Lab

- [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1282oV3I0y7MJoC5g0uhpVZuHcbFNeIbV)

### D) Outcome

- _"I can build a custom frontend to extend AI app usability"_
-->
<!--
## RAG Pipelines (Connecting AI to Knowledge)

- We explore and construct RAG pipelines for documents and images
	
	<img src="doc-img-rag.png">

- Activities
	- Summarize documents (PDFs, Markdown, etc) with an offline engine
	- Offline cross-modal semantic search on a private collection of images
-->  
<!--
### C) Classroom / Lab

- [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1lovtOi-YHYqpTAolaFedJIygIGlErUfa)
  
### D) Outcome
- _"I can build AI apps that can retrieve and analyze **privately** stored information."_
-->
<!--
## AI Agents (Connecting AI to Systems)

- We employ [Qwen-Agent](https://github.com/QwenLM/Qwen-Agent) for a fully edge AI solution capable of tool use, function calling, and MCP
  
  <img src="ai-agents.png">

- Activities
	- Connect/Implement tools e.g. Calculator tool, Weather tool, Web search tool, Home automation tool
<!--
### C) Classroom / Lab

- [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/112DSm11HmI3j-Ousy5XHJ-vXQUvWiOah)
  
  
### D) Outcome
- _"I can automate how AI takes actions and interacts with external systems."_
-->
<!--
Notice this is not yet CrewAI territory.

No need for:

```text
Planner Agent
Research Agent
Writer Agent
Critic Agent
```
-->
<!--
## Capstone Projects
-->

