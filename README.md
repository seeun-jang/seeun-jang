# Seeun (Meline) Jang

I'm an undergraduate in **AI Software Engineering** based in Seoul, South Korea, focused on **backend development, AI agents and applied AI security**. I build Python services, APIs, data-backed systems and reproducible evaluation environments, from architecture and implementation to testing and release. I also build user interfaces to make these systems accessible. I'm open to internships and early-career roles in Korea and abroad.

**Highlights**
- **First open-source release — [EVIDENARC](https://github.com/seeun-jang/EVIDENARC)**: Built and published a model-independent runtime authorization and adversarial testing toolkit for AI agents under the MIT License. Available on [PyPI](https://pypi.org/project/evidenarc/0.2.0.dev1/) and submitted to the Drawerrr AI Prompt Injection Safety Challenge as an independent student project.
- **Backend engineering — [LOOP AI DB](https://github.com/seeun-jang/LOOP-AI-DB)**: Designed a relational data model and FastAPI/PostgreSQL service for AI-assisted study management.
- **Hackathons**:
  - [NEXTERA](https://github.com/seeun-jang/NEXTERA): decision agent for GPU data-center operations, built for the Trillion Agent AI Hackathon 2026 (Track 1).
  - [Uni-Study](https://github.com/seeun-jang/uni-study): AI study-routine dashboard, built for the 2026 Microsoft vibe-coding hackathon.
- **Team lead, RE:ROLL**: Led an online party-game team and owned the UI/UX, audio-visual assets, final integration and presentation.
- **Team lead, PMPH**: Led a four-person, eight-week robotics project, [HazardScout-AI](https://github.com/seeun-jang/HazardScout-AI), planning the project and designing the robot's situation-assessment logic.
- **Tutoring program**: Built [Who Is AI?](https://github.com/seeun-jang/Who-is-AI), a real-time five-player social deduction game with a hidden AI player.
- **Clubs**: Java club (Poly-Mate and Java mini-projects) and PASS (C and algorithms).

**Backend, AI & infrastructure**

<p>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
<img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
<img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub%20Actions">
<img src="https://img.shields.io/badge/Java-007396?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
<img src="https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white" alt="Oracle">
<img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini">
</p>

**Frontend & additional languages**

<p>
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React">
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit">
<img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C">
<img src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt="C#">
</p>

## Featured Projects

### [EVIDENARC — AI Agent Security](https://github.com/seeun-jang/EVIDENARC)

<a href="https://github.com/seeun-jang/EVIDENARC"><img src="https://raw.githubusercontent.com/seeun-jang/EVIDENARC/main/docs/assets/evidenarc-banner.png" alt="EVIDENARC — Security, backed by evidence" width="100%"></a>

**My first open-source Python package.** Model-independent runtime authorization, least-privilege tool execution, bounded safe replanning and verifiable execution evidence. Released as a research preview.

- **10/10** benign coding tasks completed and **0** unauthorized effects in the protected coding-agent evaluation.
- **72** controlled A/B/C runs across two local models on the same 12-case benchmark.
- **225** automated test executions across Windows, Ubuntu and Docker.

<sub>Python · FastAPI · SQLite · Docker · Ollama · OpenCode · MIT</sub>

[Source & documentation](https://github.com/seeun-jang/EVIDENARC) · [PyPI](https://pypi.org/project/evidenarc/0.2.0.dev1/) · [Reproducible Security Lab](https://github.com/seeun-jang/EVIDENARC/tree/main/examples/security-lab) · [Technical documentation](https://github.com/seeun-jang/EVIDENARC/tree/main/docs) · [CI results](https://github.com/seeun-jang/EVIDENARC/actions/runs/51399660632)

### Backend, databases & AI agents

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/seeun-jang/LOOP-AI-DB"><img src="https://raw.githubusercontent.com/seeun-jang/seeun-jang/main/assets/loop-light.jpg" alt="LOOP AI" width="100%"></a>
<h3><a href="https://github.com/seeun-jang/LOOP-AI-DB">LOOP AI</a></h3>
Database-backed AI study management system with a FastAPI service and relational PostgreSQL schema for learning sessions, Q&amp;A, practice problems and progress statistics. A separate Java desktop edition is also available.<br>
<sub>FastAPI · PostgreSQL · Java Swing · Oracle</sub><br>
<b><a href="https://loop-ai-db.onrender.com">Live app</a></b> · <a href="https://github.com/seeun-jang/JavaTermProject">Desktop edition</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/seeun-jang/NEXTERA"><img src="https://raw.githubusercontent.com/seeun-jang/seeun-jang/main/assets/nextera-light.png" alt="NEXTERA" width="100%"></a>
<h3><a href="https://github.com/seeun-jang/NEXTERA">NEXTERA</a></h3>
Decision agent for GPU data-center operations. It spots overheating and deadline incidents, plans a fix with the Zoro-1 model, then runs safety checks and human approval before acting.<br>
<sub>Trillion Agent AI Hackathon 2026 · Track 1</sub><br>
<b><a href="https://my-hemo8s1z.gobrev.dev">Live demo</a></b> · <a href="https://my-hemo8s1z.gobrev.dev/?tour=1">2-min tour</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/seeun-jang/prism-ai-app"><img src="https://raw.githubusercontent.com/seeun-jang/prism-ai-app/main/assets/prism_banner.png" alt="PRISM AI" width="100%"></a>
<h3><a href="https://github.com/seeun-jang/prism-ai-app">PRISM AI</a></h3>
Multimodal research assistant with a FastAPI backend that analyzes competition posters and recommends relevant books and papers.<br>
<sub>Streamlit · FastAPI · Gemini</sub><br>
<b><a href="https://prism-ai-seeun.streamlit.app/">Live app</a></b> · <a href="https://github.com/seeun-jang/my-ai-api">API server</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/seeun-jang/streamlit-lab"><img src="https://raw.githubusercontent.com/seeun-jang/streamlit-lab/main/assets/glucobridge_banner.png" alt="GlucoBridge" width="100%"></a>
<h3><a href="https://github.com/seeun-jang/streamlit-lab">GlucoBridge</a></h3>
Bilingual (KO/EN) blood-glucose journal with condition-based statistics, AI explanations and printable reports for doctor visits.<br>
<sub>Streamlit · Gemini · Prototype</sub><br>
<b><a href="https://glucobridge-seeun.streamlit.app/">Live app</a></b>
</td>
</tr>
</table>

### Full-stack & interactive applications

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/seeun-jang/RE-ROLL"><img src="https://raw.githubusercontent.com/seeun-jang/seeun-jang/main/assets/reroll.jpg" alt="RE:ROLL" width="100%"></a>
<h3><a href="https://github.com/seeun-jang/RE-ROLL">RE:ROLL</a></h3>
Five-player online fantasy party game: win AI-powered mini-games, then roll the dice to turn the board around.<br>
<sub>JavaScript · Python · WebSocket · Gemini</sub><br>
<b><a href="https://reroll-party.onrender.com/party/">Play</a></b>
</td>
<td width="50%" valign="top">
<a href="https://github.com/seeun-jang/ThePolyMate"><img src="https://raw.githubusercontent.com/seeun-jang/seeun-jang/main/assets/polymate.jpg" alt="Poly-Mate" width="100%"></a>
<h3><a href="https://github.com/seeun-jang/ThePolyMate">Poly-Mate</a></h3>
Personal dashboard with Poly, a corgi companion, that keeps study plans, schedules, health and ideas in one place.<br>
<sub>React · Custom themes</sub><br>
<b><a href="https://seeun-jang.github.io/ThePolyMate/">Live app</a></b>
</td>
</tr>
</table>

## More Projects

| Project | What it is | Link |
|---|---|---|
| [Uni-Study](https://github.com/seeun-jang/uni-study) | AI study-routine dashboard for university students · 2026 Microsoft vibe-coding hackathon entry | [Live](https://seeun-jang.github.io/uni-study/) |
| [VERDICT COURT](https://github.com/seeun-jang/verdict-ai-arena) | Retro courtroom visual-novel debate game against AI | [Live](https://verdict-ai-arena-seeun.streamlit.app/) |
| [Who Is AI?](https://github.com/seeun-jang/Who-is-AI) | Real-time 5-player social deduction game with an AI impostor · tutoring program project | [Live](https://seeun-jang.github.io/Who-is-AI/) |
| [HazardScout-AI](https://github.com/seeun-jang/HazardScout-AI) | AI robot arm for inspecting hazardous environments · team project | |
| [Aoi Rin's Diary](https://github.com/seeun-jang/AoiRinGame) | Web visual novel with branching choices and multiple endings | [Play](https://seeun-jang.github.io/AoiRinGame/) |

<details>
<summary><b>Coursework &amp; smaller projects</b></summary>
<br>

- **Games & simulations**: [CROSS ROAD GAME](https://github.com/seeun-jang/CrossRoadGame) (C console) · [Java-Projects](https://github.com/seeun-jang/Java-Projects) · [TripCheck](https://github.com/seeun-jang/TripCheck) · [SpaceDrone-Simulator](https://github.com/seeun-jang/SpaceDrone-Simulator) · [Bomb Defusal](https://github.com/seeun-jang/Java_BombDefusal) · [PLC Lift Control](https://github.com/seeun-jang/PLCFinalTest) (C#)
- **Java**: [2026_Java1](https://github.com/seeun-jang/2026_Java1) · [2026_Java2](https://github.com/seeun-jang/2026_Java2) · [JavaTermProject](https://github.com/seeun-jang/JavaTermProject)
- **C & algorithms**: [Algorithm](https://github.com/seeun-jang/Algorithm) · [CodeUp](https://github.com/seeun-jang/CodeUp) · [pass](https://github.com/seeun-jang/pass)
- **Web**: [webproject](https://github.com/seeun-jang/webproject) · [Web2Projects](https://github.com/seeun-jang/Web2Projects)
- **Data & databases**: [DB_2026-2](https://github.com/seeun-jang/DB_2026-2) · [AI-Training-Data-Preprocessing](https://github.com/seeun-jang/AI-Training-Data-Preprocessing)
- **PLC & C#**: [UI](https://github.com/seeun-jang/UI) · [PLCFinalTest](https://github.com/seeun-jang/PLCFinalTest)

</details>
