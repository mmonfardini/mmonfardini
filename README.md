<h3 align="center">Sup, I'm Matheus (or Matt)</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/matheus-monfardini/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://docs.google.com/document/d/1jveU7X3jKGud28tBeStF-c7Ko6aXRIoBPMigFIWgnVs/edit?usp=sharing"><img src="https://img.shields.io/badge/Contact-181717?style=for-the-badge&logo=googledocs&logoColor=white" alt="Contact"></a>
</p>

I'm a software engineer. I build systems from scratch and keep them running (mostly, lol).

I'd call myself a [full-cycle developer](https://netflixtechblog.com/full-cycle-developers-at-netflix-a08c31f83249) - I design it, code it, deploy it, and when sh*t hits the fan I'm right there fixing it because I'm the one who built the damn thing.

Backend, frontend, infra - I don't really care about layers, I just want the thing to work smoothly as an F1 pit stop. My go-to is Python and Next.js but honestly whatever gets the job done (I do love a good challenge and more than that, I love learning by doing it). My whole purpose is to create good products that would simply make people's life easier (since I was a kid, I dreamt of increasing shareholder value - kidding, but you get the picture, right?)

If you're working on something cool, [hit me up](https://docs.google.com/document/d/1jveU7X3jKGud28tBeStF-c7Ko6aXRIoBPMigFIWgnVs/edit?usp=sharing).

<p align="center">
  <img src="img/terminal.gif" alt="Terminal: 212 PRs merged in Balcão, 68 in Copilot, 12 services online, 829 tests passing, PRs per month from July to December 2026" width="100%">
</p>

---

## Work

<table>
  <tr>
    <td width="50%"><img src="img/copilot.png" alt="Copilot"></td>
    <td width="50%"><img src="img/balcao.png" alt="Balcão"></td>
  </tr>
</table>

### Copilot - AI auditor for innovation grant proposals

Reads each project from Google Drive, checks it against the funding call's rules and tells the consultant what is missing before submission and after approval.

- FastAPI, React, RAG over 221 projects
- Funding-call rules edited by the team through propose, review, test and publish, with no deploy
- 829 backend and 188 front-end tests, plus 168 browser checks against a mocked API · all on every PR, mutation tested

### Balcão - internal operations platform

Time tracking, CRM and document control for the funding team, replacing spreadsheets.

- Next.js, PostgreSQL (RLS, triggers), Pipedrive and Google Drive sync
- 1,714 unit tests and 39 browser e2e tests against a mocked API · run before every push and on every PR · automatic deploy after merge

### Engineering standards

- **Test-first:** TDD with property-based tests, plus mutation testing on every branch
- **Regression against production data** before every merge: same inputs, prod vs branch, and the only diff allowed is the one the PR promises
- **Database migrations** ship with a dry-run and a tested undo
- **AI code review in two passes** on every PR, then a human (also known as me, duh) reviews it again (and again, and again) and merges

<details>
<summary><b>How the AI code review works on my side</b></summary>

<br>

```mermaid
flowchart LR
    PR([Pull request]) --> G{Rules gate<br/>10 checks in CI}
    G -- fails --> PR
    G -- passes --> A[Reviewer A<br/>data flow and security]
    G -- passes --> B[Reviewer B<br/>edge cases and failures]
    A --> X{Cross-check<br/>reproduction required}
    B --> X
    X -- confirmed --> T[Red test, fix,<br/>mutation testing]
    T -- next round --> PR
    X -- outside the PR --> K[Ticket]
    X -- nothing left --> H([Human review<br/>and merge])
```

1. **Rules gate:** 10 checks in CI before anyone reads the code (schema regenerated with migrations, grants, tests, no secrets, ticket, changelog, PR description, commit title).
2. **Two reviewers, clean context:** each reads the diff and the full files it touches, with a different lens.
3. **No reproduction, no finding:** every finding needs a concrete input and the wrong result it produces; style is a nit.
4. **Cross-check:** only what both reviewers agree on is posted; a reviewer that can't show what it checked returns *inconclusive*, never "looks good".
5. **Red test first:** a confirmed finding becomes a failing test, then the fix, then mutation testing again.
6. **Stopping rule:** findings on code the PR didn't touch become tickets; declined findings are justified in the PR.
7. **Bots never approve or block:** a human reads it all and merges.

</details>

## Stack

**Languages**

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white" alt="SQL">
  <img src="https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt="C#">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java">
</p>

**Frameworks**

<p>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js">
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React">
  <img src="https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white" alt="Express">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain">
  <img src="https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white" alt="Pydantic">
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS">
  <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite">
</p>

**Data**

<p>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/ChromaDB-FF6446?style=for-the-badge" alt="ChromaDB">
</p>

**AI**

<p>
  <img src="https://img.shields.io/badge/Claude-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude">
  <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge" alt="OpenAI">
  <img src="https://img.shields.io/badge/Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Gemini">
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face">
</p>

**Infra & DevOps**

<p>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Traefik-24A1C1?style=for-the-badge&logo=traefikproxy&logoColor=white" alt="Traefik">
  <img src="https://img.shields.io/badge/PM2-2B037A?style=for-the-badge&logo=pm2&logoColor=white" alt="PM2">
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" alt="GitHub Actions">
</p>

**Testing**

<p>
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white" alt="pytest">
  <img src="https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white" alt="Vitest">
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge" alt="Playwright">
</p>

**Learning now**

<p>
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin">
</p>

## Open source

<table>
  <tr>
    <td width="50%"><a href="https://github.com/mmonfardini/cait-sith"><img src="img/cait-sith.png" alt="Cait Sith: Google Chat bot for any LLM, with optional RAG"></a></td>
    <td width="50%"><a href="https://github.com/mmonfardini/gba-native"><img src="img/gba-native.png" alt="GBA Native: turns GBA games into native Windows programs"></a></td>
  </tr>
</table>

**[Cait Sith](https://github.com/mmonfardini/cait-sith)** · pluggable Google Chat bot with an optional RAG pipeline. One `config.yaml`, custom handlers, Docker-ready. <p>
**[GBA Native](https://github.com/mmonfardini/gba-native)** · turns gba games into native Windows programs. Game selector, smoothing filter, remappable controls. </p>

---

🧩 Fun facts:

- I do calisthenics. Not a gym bro, just like moving my own weight around.
- I always start games on the hardest difficulty because struggling is half the fun.
- Nioh is my favorite game (not Nioh 1, but 2, cuz creating your own character is worth it alone).
- Soulslikes and RPGs in general are the best genres in gaming and I will die on that hill.
