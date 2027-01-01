<img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:0f172a,50:1d4ed8,100:06b6d4&text=Abdelrhman%20Aiiob&fontColor=ffffff&fontSize=54&fontAlignY=38&desc=Backend%20%26%20Full-Stack%20Engineer&descSize=20&descAlignY=60&animation=fadeIn" width="100%" alt="Abdelrhman Aiiob" />

<div align="center">

[![Typing](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3200&pause=900&color=22D3EE&center=true&vCenter=true&width=720&lines=Python+%2B+Django+in+production;APIs+that+stay+fast+under+real+data;React+%2B+TypeScript+front+ends+that+feel+instant;AI+features+wired+to+real+business+data;I+ship+it%2C+test+it%2C+and+keep+it+running)](https://github.com/AbdelrhmanAiiob)

<a href="mailto:abdelrhmanaiiob@gmail.com"><img src="https://img.shields.io/badge/Email-abdelrhmanaiiob%40gmail.com-0f172a?style=for-the-badge&logo=gmail&logoColor=22d3ee" alt="Email" /></a>
<a href="mailto:aiiob@icloud.com"><img src="https://img.shields.io/badge/Email-aiiob%40icloud.com-0f172a?style=for-the-badge&logo=icloud&logoColor=22d3ee" alt="Second email" /></a>
<a href="https://www.linkedin.com/in/abdelrhman-aiiob-9379213a9/"><img src="https://img.shields.io/badge/LinkedIn-Abdelrhman%20Aiiob-0f172a?style=for-the-badge&logo=linkedin&logoColor=22d3ee" alt="LinkedIn" /></a>
<img src="https://komarev.com/ghpvc/?username=AbdelrhmanAiiob&style=for-the-badge&color=0f172a&label=PROFILE+VIEWS" alt="Profile views" />

</div>

<br/>

## About me

I build backend systems and the products on top of them. I take a project from the first data model to the Linux server it runs on: the Django API, the database, the React interface, the Nginx and Cloudflare setup, and the tests that keep all of it honest.

- I work **solo end to end** on production projects for real companies and real teams.
- I write **service-layer code with tests**, and I check query counts so a page does not quietly turn into 300 SQL calls.
- I treat **security as part of the build**: login lockout, strict headers and CSP, input hardening, secrets kept out of git.
- I use **AI tools in my workflow** and I also **build AI features**: LLM chat that calls tools over real data, with model and cost control.

<br/>

## Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=py,django,postgres,redis,nginx,linux,docker,cloudflare&perline=8" alt="Backend and infrastructure" />
<br/>
<img src="https://skillicons.dev/icons?i=react,ts,js,tailwind,vite,html,css,playwright&perline=8" alt="Frontend and testing" />
<br/>
<img src="https://skillicons.dev/icons?i=git,github,postman,vscode&perline=8" alt="Tooling" />

</div>

| Area | What I use |
| :-- | :-- |
| **Backend** | Python, Django, Django REST Framework, service layers, background jobs, REST design |
| **Data** | PostgreSQL (tuning, indexes, query audits), Redis caching, SQLite for local work |
| **Frontend** | React, TypeScript, server-side rendering with React Router, Vite, TanStack Query, Tailwind CSS |
| **Infrastructure** | Linux VPS, Nginx reverse proxy, Gunicorn, Cloudflare (DNS, SSL, security), Docker basics |
| **AI** | Claude (Anthropic), Gemini and Groq APIs, tool calling, structured output, prompt and model design, provider fallback |
| **Quality** | Django test suites, Playwright end-to-end, N+1 audits, security review |

<br/>

## Featured projects

### [RadioNabra](https://radionabra.com): podcasts and writing platform

> **Role:** Solo full-stack developer, from the data model to the server &nbsp;·&nbsp; **Repository:** private, commercial client project

An Arabic platform where people listen to podcast programs and read stories and articles, and where the team publishes its own work. It started on Django templates, and is now a React site on a Django API.

- **Front end:** **React 19** and **TypeScript**, rendered on the server with **React Router**, right to left, with a light and dark theme and a **Three.js** microphone on the home page.
- **Listening and reading:** an audio player that keeps playing between pages and remembers where you stopped, and a reading mode with its own font, size and paper colour.
- **Accounts:** members sign in with an email or Google, save episodes and articles into playlists, comment and get notifications.
- **Studio:** publishers upload audio and write in a rich text editor, a manager reviews before anything goes live, and a guided tour explains it the first time.
- **API:** **Django REST Framework** on **PostgreSQL**, with roles, rate limits, cleaned HTML, and images and audio made lighter on upload.
- **Search engines:** complete pages in the first response, structured data, a sitemap, and descriptions written automatically.
- **Server:** a 1 GB **Linux VPS** with **Nginx**, **Gunicorn** and **Node.js** behind **Cloudflare**, updated with one command.
- **Tested:** 58 backend tests, and every page opened on twelve screen sizes, from small phones to tablets.

<table>
<tr>
<td width="50%"><img src="assets/radionabra-home.png" alt="RadioNabra home page" /></td>
<td width="50%"><img src="assets/radionabra-episodes.png" alt="RadioNabra episodes in the dark theme" /></td>
</tr>
<tr>
<td align="center"><sub>Home page</sub></td>
<td align="center"><sub>Episodes in the dark theme</sub></td>
</tr>
<tr>
<td><img src="assets/radionabra-phone.png" alt="RadioNabra on a phone" /></td>
<td><img src="assets/radionabra-studio.png" alt="Adding an episode in the RadioNabra studio" /></td>
</tr>
<tr>
<td align="center"><sub>On a phone</sub></td>
<td align="center"><sub>The studio, with a demo account</sub></td>
</tr>
</table>

<br/>

<br/>

### Tonight: AI movie and TV discovery &nbsp;`in progress`

> **Role:** Solo full-stack developer &nbsp;·&nbsp; **Status:** close to release

Helps you decide what to watch tonight, by browsing or by talking to an AI assistant.

- **Discovery:** movies, TV series, anime and nostalgia (Spacetoon and 90s Arabic cartoons) on the **TMDB** API, with filters, direct search, a details view and an Arabic and English interface.
- **Roach, the AI chat bot:** built on **Groq** and **Gemini** with fallback between providers. It understands exclusions like "nothing violent", reference titles and episode counts, keeps conversation memory per session and supports regenerate.
- **Resilient backend:** a circuit breaker for upstream failures, stale-while-revalidate **Redis** caching with a different lifetime per content type, input sanitization, and Arabic text normalization with language detection.
- **Learning loop:** every chat turn is logged (provider, latency, regenerate signal) so the prompts improve from real usage.
- **Interface:** **React 19, Vite and Tailwind** with an animated cinematic background, a guided first-visit tour with a help assistant, SEO page titles and a chat interface.

<table>
<tr>
<td width="50%"><img src="assets/tonight-home.png" alt="Tonight home page" /></td>
<td width="50%"><img src="assets/tonight-chat.png" alt="Tonight AI chat bot recommending movies" /></td>
</tr>
<tr>
<td align="center"><sub>Home page</sub></td>
<td align="center"><sub>Roach, the AI chat bot, recommending movies</sub></td>
</tr>
</table>

<br/>

<br/>

### PlayerHub: order tracking and operations platform

> **Role:** Main developer, working with one other developer &nbsp;·&nbsp; **Repository:** private, built for a company

A team uses it every day to follow digital-goods orders from the sale to delivery. Profit, shifts, seller performance and disputes live in one place instead of five spreadsheets and a chat app.

<table>
<tr>
<td width="50%" valign="top">

**Backend**
- Django 6 and DRF on PostgreSQL with Redis caching
- Every write goes through a service layer that records a history entry, and deletes are soft
- Sales read from the marketplaces' own APIs, followed until they finish and matched to the purchase made for them
- Per-order fee and profit breakdown by marketplace
- Every order counts at the second it was sold, in shares, bonuses, payroll and the closing
- Time-tracking sync that starts, pauses and ends shifts automatically, within seconds
- A seven-part share of the team per seller, daily and weekly bonuses with manager review, and monthly payroll
- Encrypted credentials vault

</td>
<td width="50%" valign="top">

**Frontend and AI**
- React 19 and TypeScript with TanStack Query
- Order board with game cards or a fast table, a page for each order, and a sidebar that fits each role
- An assistant on Claude or Gemini, switchable with one setting
- Tool calling over the team's own data, plus a separate assistant for disputes
- Dashboards for any date range, with every fee and every part of a share shown step by step
- Guided rules tour covering eleven marketplaces

</td>
</tr>
</table>

```mermaid
flowchart LR
    U[Team in the browser] -->|React 19 + TypeScript| N[Nginx + CSP]
    N --> D[Django + DRF]
    D --> S[Service layer]
    S --> P[(PostgreSQL)]
    S --> R[(Redis)]
    S --> H[History log]
    D --> C[Claude]
    D --> G[Gemini on Vertex AI]
    M[Marketplace APIs] --> S
    D --> T[Time-tracking sync]
    T --> S
```

**More features:**
- Order workflow: a live board with stages and filters, a per-order timeline, a delivery screen, items orders with quantities, a keyword matcher that ranks live offers to find a replacement account, a client directory with bulk actions, per-order chat with resume codes, and voice notes.
- AI assistant: creates and edits orders from chat messages and pasted screenshots, fills purchases and extra buyer payments from a screenshot or text, calls tools over real order data with every change confirmed first, and has a separate mode for dispute and refund chats. It runs on Claude or Gemini, and Gemini writes down the voice notes.
- Shifts: clock-in sync starts, pauses and ends shifts automatically, with long-break tracking and an end-of-shift alert.
- Reports: pages for the business and the website, filled from the orders, Google Analytics, Search Console, Microsoft Clarity and Bing.
- Money: per-order marketplace fee and profit breakdown, extra payments on one order, dashboards for any day, month or range filtered by shift, a closing and review page that ranks the sellers, and Google Sheets exports in the accountant's own layout.
- Control: roles, a switch for each part of the app per person, two-step sign-in for the owner, every edit kept on the order's timeline, an encrypted credentials vault with a lockout and audit log, and a guided rules tour for eleven marketplaces.

**Tested:** 3,500 backend tests, 288 Playwright end-to-end tests on desktop and phone, and query-count tests that keep N+1 queries out.

<table>
<tr>
<td width="50%"><img src="assets/playerhub-orders-light.png" alt="PlayerHub order board" /></td>
<td width="50%"><img src="assets/playerhub-overview-dark.png" alt="PlayerHub team dashboard in the dark theme" /></td>
</tr>
<tr>
<td align="center"><sub>The live order board</sub></td>
<td align="center"><sub>Team dashboard in the dark theme</sub></td>
</tr>
<tr>
<td><img src="assets/playerhub-order.png" alt="PlayerHub order page" /></td>
<td><img src="assets/playerhub-sites-dark.png" alt="PlayerHub sites directory in the dark theme" /></td>
</tr>
<tr>
<td align="center"><sub>An order from sale to delivery</sub></td>
<td align="center"><sub>The directory of 346 marketplaces</sub></td>
</tr>
<tr>
<td colspan="2"><img src="assets/playerhub-chat-dark.png" alt="PlayerHub AI assistant creating an order" /></td>
</tr>
<tr>
<td colspan="2" align="center"><sub>The AI assistant beside the order board</sub></td>
</tr>
</table>

<sub>The screenshots use demo data, not real orders, and the assistant chat in the screenshot is a written sample.</sub>

<br/>

## How I work

| | |
| :-- | :-- |
| **Simple first** | The smallest version that works end to end, then layers on top of it. |
| **Tested** | A change is finished when the tests pass, not when it compiles. |
| **Measured** | I look at query counts and bundle sizes before I call something fast. |
| **Safe by default** | Secrets in `.env`, hardened inputs, strict headers, rate limits on login. |
| **Readable** | Code that the next person can follow without asking me. |

<br/>

## Activity

<div align="center">

<img src="https://github-readme-streak-stats.herokuapp.com/?user=AbdelrhmanAiiob&theme=radical&hide_border=true" alt="GitHub streak" />

</div>

<br/>

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&color=0:06b6d4,50:1d4ed8,100:0f172a&section=footer" width="100%" alt="" />
