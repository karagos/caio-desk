<p align="center"><img src="pictures/banner.png" alt="CAIO Desk. Your AI workspace, on your Mac." width="100%"></p>

<p align="center">
  <a href="https://github.com/karagos/caio-desk/releases/latest"><img src="https://img.shields.io/github/v/release/karagos/caio-desk?style=for-the-badge&label=version&color=A84C31&labelColor=1D1914" alt="Newest version"></a>
  <img src="https://img.shields.io/badge/macOS-26%20or%20later-A84C31?style=for-the-badge&logo=apple&logoColor=white&labelColor=1D1914" alt="macOS 26 or later">
  <img src="https://img.shields.io/badge/Apple%20chip-M1%20or%20later-A84C31?style=for-the-badge&logo=apple&logoColor=white&labelColor=1D1914" alt="Apple chip, M1 or later">
  <img src="https://img.shields.io/badge/Installer%20approved%20by-Apple-3B7350?style=for-the-badge&logo=apple&logoColor=white&labelColor=1D1914" alt="Installer approved by Apple">
  <img src="https://img.shields.io/badge/Local%20AI-works%20offline-3B7350?style=for-the-badge&labelColor=1D1914" alt="Works offline with local AI models">
  <a href="https://github.com/danny-avila/LibreChat/tree/v0.8.9"><img src="https://img.shields.io/badge/Built%20on-LibreChat%200.8.9-3B7350?style=for-the-badge&labelColor=1D1914" alt="Built on LibreChat 0.8.9"></a>
</p>

<h3 align="center">The complete LibreChat as one Mac app. Install it, open it, work.</h3>

<p align="center">
  <a href="https://github.com/karagos/caio-desk/releases/latest/download/CAIO-Desk-Installer.dmg"><img src="pictures/download.png" alt="Download for Mac" width="300"></a><br>
  <sub>Free download · 115 MB installer, signed and approved by Apple</sub>
</p>

<p align="center">
  <a href="#why-caio-desk">Why</a> ·
  <a href="#lower-costs">Lower costs</a> ·
  <a href="#use-the-plan-you-already-pay-for">Your plans</a> ·
  <a href="#improve-from-a-rough-request-to-a-good-one">Improve</a> ·
  <a href="#check-a-second-ai-looks-at-the-answer">Check</a> ·
  <a href="#ai-assistants-a-team-for-your-department">AI assistants</a> ·
  <a href="#see-it">See it</a> ·
  <a href="#everything-it-can-do">All features</a> ·
  <a href="#install-it">Install</a> ·
  <a href="#where-your-work-goes">Privacy</a> ·
  <a href="#technology">Technology</a> ·
  <a href="#questions">Questions</a>
</p>

---

## Why CAIO Desk

[LibreChat](https://www.librechat.ai) is one of the best open AI workspaces there is: many AI services in one place, your own documents, agents, code, web search. But it is made for servers. To run all of it yourself you normally need Docker, a Terminal, configuration files, and time to keep a dozen services working together.

**CAIO Desk takes that work away.** Everything is inside one app, already connected and tested. It is made for people who want to use AI, not run a server: executives, consultants, lawyers, accountants, teachers, small companies.

| | LibreChat, set up by hand | CAIO Desk |
|---|---|---|
| **Install** | Docker, Git and a Terminal | Open the installer, press *Install* |
| **Settings** | Text files you write yourself | Simple pages with buttons |
| **Questions about your documents** | A separate service, a database and an indexing model | Included, works on your Mac |
| **Running code, Excel in and out** | A separate service to install and secure | Included, in a closed space on your Mac |
| **Scanned pages** | Needs an outside service or your own | Included, in English and Greek |
| **Backups** | You plan and write them | Every day by itself, encrypted |
| **Updates** | By hand, and you repair what breaks | One button. It goes back by itself if something fails |

You get the full LibreChat, and its program is not changed. CAIO Desk hides one button, *Delete account*: here it would delete every chat and lock you out of your own app.

## Lower costs

- **Use the plan you already pay for.** ChatGPT and Claude work here with your own subscription, without a key. [See how](#use-the-plan-you-already-pay-for).
- **Local AI models cost nothing per message.** Run them on your own Mac with [LM Studio](https://lmstudio.ai) or [Ollama](https://ollama.com), or on a stronger Mac in your office. No subscription, no price per word.
- **One strong Mac can serve the others.** A Mac Studio in the office can run the model, and every CAIO Desk in the same network can use it.
- **Pay only for what you use online.** With your own key you pay the AI service directly for each use, instead of a monthly seat for every person, used or not. CAIO Desk adds nothing on top.
- **Use the right AI for the job.** Everyday work on the free local model, difficult questions on a paid one. You switch in the same window.
- **A plan B.** Choose *Best available* and set the order yourself. When one AI is down or its limit is reached, the next one takes over, down to your local model.

## Use the plan you already pay for

New in 0.8.0. If you have ChatGPT or Claude, you can use the same plan inside CAIO Desk, next to your local models, your documents and your Excel files.

<p align="center"><img src="pictures/plans.png" alt="The page Your AI plans, with ChatGPT, Claude and Best available" width="80%"></p>

- **Your own sign-in.** CAIO Desk works through the original programs on your Mac: the ChatGPT app from OpenAI and Claude Code from Anthropic. It never sees your password.
- **All models of your plan, with their exact names.** A new one is missing? Add it by name.
- **Choose how long the AI thinks,** from low to max, next to the message box.
- **Best available:** one choice in the chat, with a plan B. Every answer says which AI wrote it. If your local model fails, your message is never sent to an online one instead.
- **No surprise costs.** The limits of your plan count here too. Extra usage that costs money stays off until you switch it on.

Both are switched off until you turn them on. OpenAI and Anthropic make the rules for their plans. They can change them, or limit an account, without telling you first. If you want to be independent of that, use a key or a local model.

## Improve: from a rough request to a good one

New in 0.9.0. Most people know what they need, but not how to ask an AI for it. Write it in your own words and press **Improve**.

- **You get a clear and complete request** in the same box. Read it, change it, send it yourself. *Undo* brings your first text back.
- **It asks when something is missing.** Up to three short questions, with ready answers to tap.
- **It knows your job.** On the page *My work* you say once what you do and what your company does. Then a finance director and a quality manager get different requests for the same words.
- **The AI is told to be honest.** For important work the request also asks what is sure, what was assumed, what is missing, and what you should check first.

Improve adds instructions made by CAIO Group to your text. They go to the AI you chose, not to CAIO. It works with your plan, your key and larger local models. Small local models are often too slow or too weak for it.

## Check: a second AI looks at the answer

New in 0.10.0. AI writes well, also when it is wrong. For an answer that matters, press **Check** under it.

- **Another AI reads** your question, the answer and the files of the chat. If Claude wrote it, ChatGPT can check it, and the other way round.
- **You get a short report:** wrong, not proven, missing, right, and what to confirm first. Every point names its place, so you can look yourself.
- **One press asks for a corrected answer.** The request comes into the message box. You send it.
- **You are asked before a chat goes to a new AI.** An answer from a local AI goes online only after your yes, each time.

Two AIs can be wrong together. A report shows you where to look. It does not prove that an answer is right.

## AI assistants: a team for your department

New in 0.11. An AI assistant is a ready-made specialist for one business task. For example: it checks an invoice against the signed contract and tells you what to pay.

- **They come as one file from CAIO Group,** as a team for a department, for example finance. Double-click it. You see what each assistant does before anything is set up.
- **Every assistant says what it does,** what you provide and what you receive. Press *Start*, add your files, and review the result.
- **Try it without risk.** Sample files with invented figures come along, and the page tells you what a good answer finds in them.
- **You choose the AI** for the whole team and can change it later. An assistant can be marked to work only with an AI on your Mac or in your own network.
- **You stay in charge.** You can read and change every assistant. When a newer file comes, your own changes stay.

The team files are made by CAIO Group for each company. They are not part of the free download. An assistant can be wrong: check a figure before you use it.

## See it

**Ask your own documents.** It answers from your files and shows where it found each point.

<p align="center"><img src="pictures/documents.png" alt="A question answered from four company documents" width="92%"></p>

**Give it a spreadsheet.** It calculates, draws the chart and gives you a new Excel file.

<p align="center"><img src="pictures/excel.png" alt="Totals and a chart from an Excel file" width="92%"></p>

**Let it build small tools.** Pages, calculators and diagrams appear next to the chat, ready to try.

<p align="center"><img src="pictures/tool.png" alt="A small calculator that the AI made, next to the chat" width="92%"></p>

<table>
  <tr>
    <td width="50%"><img src="pictures/models.png" alt="The page for local AI models"><br><sub><b>Local models:</b> found by themselves, switched on with one click</sub></td>
    <td width="50%"><img src="pictures/agents.png" alt="Building an agent"><br><sub><b>Agents:</b> your own assistants, no programming</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="pictures/best.png" alt="An answer from three documents, signed with the AI that wrote it"><br><sub><b>Best available:</b> every answer says which AI wrote it</sub></td>
    <td width="50%"><img src="pictures/plans.png" alt="The page Your AI plans"><br><sub><b>Your AI plans:</b> on, off and the order, in one place</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="pictures/backups.png" alt="The page for backups"><br><sub><b>Backups:</b> encrypted, every day, by themselves</sub></td>
    <td width="50%"><img src="pictures/dark.png" alt="CAIO Desk in dark colours"><br><sub><b>Light or dark:</b> the whole app follows</sub></td>
  </tr>
</table>

<sub>The pictures show the real app. The person, the company, its documents, its numbers and the used parts of the plans are invented.</sub>

## Everything it can do

### What CAIO Desk adds

- One installer, no Docker, no Terminal, no server
- Finds LM Studio, Ollama and Inference Radar by itself, and any other address that speaks the OpenAI format
- Your ChatGPT or Claude plan in the same chat, with a fallback order you choose
- Teams of ready AI assistants for a department, from a signed file by CAIO Group
- A thinking button for local models too, with only the levels each model has
- Pages for status, keys, plans, models, backups and updates, in plain words
- Document search on your Mac, with an indexing model that understands English, Greek and many other languages
- Reads scanned PDFs and photos of printed text, in English and Greek
- A closed Linux space for running code, away from your files and from the internet
- Encrypted daily backups, a recovery code for a new Mac, and restore with one button
- Safe updates that keep your chats, and a button to go back
- Everything locked to your Mac: no other computer and no other account on it can read your chats

### Chat

- OpenAI, Anthropic, Google, Mistral, xAI, DeepSeek, Groq and OpenRouter with your own key, and local models without any key
- Change the AI in the middle of a conversation, or ask two at the same time
- Edit, repeat and continue answers. Branch a conversation and try another way
- See the thinking of models that show it
- Pictures as questions, for models that can see
- Presets, saved prompts and a prompt library
- Projects, bookmarks, and search in all your past chats
- Memories: write down what every AI should know about you, or let an agent keep them for you. You can change, delete or switch them off at any time
- Temporary chats that are not kept
- Import your conversations from ChatGPT. Export as picture, Markdown, text or data

### Documents and data

- PDF, Word, Excel, PowerPoint, text and images
- Questions across many documents, with the source of each answer
- Excel files in, new Excel files out, with formulas, totals and charts
- Word, PowerPoint and PDF files made by the AI
- Runs Python, JavaScript, TypeScript and shell scripts

### Agents and tools

- Build your own assistants without programming, with their own instructions, files and tools
- An agent marketplace, and agents that hand work to other agents
- Skills: reusable instructions for work you do again and again
- MCP, the open standard for connecting outside services and tools
- Scheduled tasks: an agent does its work at the time you choose, while the Mac is awake and the app is open or in the menu bar
- Web search with sources, switched on only when you want it

### Create

- Web pages, React apps and diagrams next to the chat, with full screen and export
- Images with OpenAI, Stable Diffusion, Flux or an MCP service
- Dictate and listen, with an OpenAI or Groq key

### For the whole team

- Light, dark, system and high-contrast looks, and more than 30 languages for the chat
- Admin panel for settings, roles and permissions
- Keyboard use and screen readers

<details>
<summary><b>What needs something extra from you</b></summary>

| Feature | What it needs |
|---|---|
| Online AI services | Your own key from the service |
| Your ChatGPT plan | The ChatGPT app on this Mac, signed in |
| Your Claude plan | Claude Code from Anthropic on this Mac, signed in with your own Claude plan |
| Local AI models | LM Studio, Ollama or another program that runs them. A Mac with 16 GB of memory can run small models, larger ones need more |
| Microphone and reading aloud | An OpenAI or Groq key. Reading aloud needs OpenAI |
| Making images | A key for the image service, or your own image program |
| Connected services through MCP | An account with that service |
| Previews of web pages, text documents, Word and PowerPoint files | Internet, for ready-made building blocks. Without it, Word and PowerPoint files show in a simple view |

</details>

## Install it

1. [**Download the installer**](https://github.com/karagos/caio-desk/releases/latest/download/CAIO-Desk-Installer.dmg) and open it.
2. Double-click **Install CAIO Desk** and press **Install**. It downloads about 3.7 GB and puts the app into Applications. You can stop and go on later.
3. Press **Open CAIO Desk**. The first start takes a few minutes, because it sets up its parts once.
4. Switch on a local model or a plan you already have, or paste a key. Start your first chat.

**You need:** a Mac with an Apple chip (M1 or later), macOS 26 or later, and 20 GB of free space. The app itself uses 5 to 6 GB of memory when everything runs, so 16 GB or more is a good start. It is not tested yet on a Mac with 8 GB. A local AI model needs its own memory on top.

macOS shows the developer as *Stefanos Karagkos*, the name on CAIO Group's Apple account.

## Where your work goes

| | With a local model | With an online AI service or your plan |
|---|---|---|
| Chats and settings | Stay on your Mac | Stay on your Mac |
| Your messages and attached files | Stay on your Mac or in your network | Are sent to that service |
| Reading and indexing documents | On your Mac | On your Mac |
| Running code | On your Mac | On your Mac |

- **Web search** uses the internet, only when you switch it on. Your search words go to a search service.
- **Previews** of pages and documents load ready-made building blocks from the internet, and a page the AI builds can contact other websites. It cannot use your login to CAIO Desk.
- **Pictures from other websites** in an answer wait for your click, because the address of a picture can carry a piece of your chat. You see first which site it comes from.
- **Memories** go along with your messages to the AI you use. With an online AI they are sent to that service.
- **Updates:** once a day the app looks at this page. Nothing about you is sent.
- **No tracking.** CAIO Group receives nothing from the app.
- Your keys are encrypted, and the secret that opens them is in the Mac's Keychain.

Keep your **recovery code** (in *Backups*) in a safe place. A new Mac needs it to open a backup.

## Technology

<p>
  <img src="https://img.shields.io/badge/Electron-45-2B2E3A?style=flat-square&logo=electron&logoColor=9FEAF9" alt="Electron">
  <img src="https://img.shields.io/badge/Node.js-24-2B2E3A?style=flat-square&logo=nodedotjs&logoColor=5FA04E" alt="Node.js">
  <img src="https://img.shields.io/badge/React-LibreChat-2B2E3A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/MongoDB-8.0-2B2E3A?style=flat-square&logo=mongodb&logoColor=47A248" alt="MongoDB">
  <img src="https://img.shields.io/badge/PostgreSQL-pgvector-2B2E3A?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL with pgvector">
  <img src="https://img.shields.io/badge/Meilisearch-1.35-2B2E3A?style=flat-square&logo=meilisearch&logoColor=FF5CAA" alt="Meilisearch">
  <img src="https://img.shields.io/badge/llama.cpp-Metal-2B2E3A?style=flat-square" alt="llama.cpp">
  <img src="https://img.shields.io/badge/Docker-inside-2B2E3A?style=flat-square&logo=docker&logoColor=2496ED" alt="Docker, hidden inside">
  <img src="https://img.shields.io/badge/Debian-13-2B2E3A?style=flat-square&logo=debian&logoColor=D70A53" alt="Debian">
  <img src="https://img.shields.io/badge/Python-code%20space-2B2E3A?style=flat-square&logo=python&logoColor=FFD43B" alt="Python">
  <img src="https://img.shields.io/badge/MCP-ready-2B2E3A?style=flat-square" alt="Model Context Protocol">
</p>

| Part | What it does here |
|---|---|
| [LibreChat 0.8.9](https://github.com/danny-avila/LibreChat) | The workspace itself, complete and unchanged |
| [Electron](https://www.electronjs.org) | The Mac app around it |
| [MongoDB](https://www.mongodb.com) | Keeps chats and settings, with a password only your Mac knows |
| [Meilisearch](https://www.meilisearch.com) | Finds words in past chats |
| [llama.cpp](https://github.com/ggml-org/llama.cpp) with [bge-m3](https://huggingface.co/BAAI/bge-m3) | Makes documents searchable, on your Mac's own chip |
| [PostgreSQL](https://www.postgresql.org) with [pgvector](https://github.com/pgvector/pgvector) | Keeps the document index |
| [Tesseract](https://github.com/tesseract-ocr/tesseract) | Reads scanned pages |
| [LibreChat Code Interpreter](https://github.com/LibreChat-AI/code-interpreter) | Runs code in a closed space |
| Apple's Virtualization, through [vfkit](https://github.com/crc-org/vfkit) | Holds the hidden Linux space where those services run |

How it is protected: every part listens only on your own Mac, code runs in a sandbox inside a separate Linux space without internet, backups are encrypted with AES-256, updates are signed and checked file by file, every version is signed with CAIO Group's Apple certificate, and the installer is notarized by Apple.

## Questions

<details><summary><b>Do I need to know anything technical?</b></summary><br>No. If you can install an app and copy a key, you can use it.</details>

<details><summary><b>What does it cost?</b></summary><br>The download is free. Local models cost nothing per message. If you use an online AI service with a key, you pay that service directly for your use. A ChatGPT or Claude plan you already have can be used without a key.</details>

<details><summary><b>Is it safe to use my ChatGPT or Claude plan here?</b></summary><br>You sign in with OpenAI or Anthropic themselves, never with CAIO Desk, and each person uses only their own plan. The companies make the rules for their plans and can change them or limit an account, so the choice is yours. Everything else in CAIO Desk works without it.</details>

<details><summary><b>Does it work without internet?</b></summary><br>Yes, with a local model. Chats, documents, scans, Excel and code all work offline. Web search and online AI services need the internet, and so do some previews.</details>

<details><summary><b>Which local model should I take?</b></summary><br>For answering from documents and working with Excel, choose a model that can use tools. In LM Studio, <i>gpt-oss-20b</i> is a good start for a Mac with 32 GB of memory. With 16 GB, take a smaller one.</details>

<details><summary><b>Why is it so large?</b></summary><br>The app takes 3.9 GB, and with its working files about 16 GB on your Mac. LibreChat itself is only a small part of that. The rest is what normally needs a server: databases, document search, a scan reader and a complete Linux for running code.</details>

<details><summary><b>Is there a version for Windows or for Intel Macs?</b></summary><br>No. It uses parts of macOS 26 and the Apple chip.</details>

<details><summary><b>What happens to my chats when I update?</b></summary><br>They stay. A backup is made first, and if the new version does not start properly, the earlier one comes back by itself.</details>

<details><summary><b>How do I remove it?</b></summary><br>Quit the app and move it to the Trash. Your chats are in your Library folder, under Application Support, CAIO Desk. Delete that folder too if you want nothing left.</details>

## Thanks and licences

CAIO Desk stands on the work of others, above all [LibreChat](https://github.com/danny-avila/LibreChat) by Danny Avila and its community. If you like the workspace, give them a star.

CAIO Desk is an independent app by CAIO Group. It is not made, endorsed or supported by the LibreChat project, OpenAI, Anthropic or any other company named here. All names belong to their owners. Every program inside keeps its own licence: [list with links to the sources](licences/LICENCES.txt) · [full texts](licences/texts) · [Linux packages](licences/Linux-packages.txt). You find the same inside the app, under Help.

---

<p align="center"><b>Stefanos Karagos · CAIO Group</b><br>AI training and advisory for companies<br><a href="https://wearecaio.com">wearecaio.com</a></p>
