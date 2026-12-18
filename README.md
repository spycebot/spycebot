<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img src="assets/banner-light.svg" width="100%" alt="Shannon Douglas Ware. Software Engineer, Applied AI, Data, Cloud. Bantry, West Cork, Ireland.">
</picture>

[![Website](https://img.shields.io/badge/Website-shannonware.com-18385a?style=for-the-badge)](https://shannonware.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Shannon_Ware-18385a?style=for-the-badge)](https://www.linkedin.com/in/shannon-ware-18a607288/)
[![Bluesky](https://img.shields.io/badge/Bluesky-@bearwaker-18385a?style=for-the-badge)](https://bsky.app/profile/bearwaker.bsky.social)
[![Open to work](https://img.shields.io/badge/Open_to_work-Ireland_%26_remote-7a5c0a?style=for-the-badge)](https://shannonware.com/contact)

</div>

## Hello 👋

I'm a software engineer in West Cork who takes web applications from first idea to production: data model, back end, interface, tests, deployment and monitoring.

- **I build with AI and check its work.** I direct AI coding agents using written specifications, automated tests, security audits and human approval before release.
- **I know what happens after launch.** I spent nearly seven years at Fujitsu Ireland in production support and service design, including on-site support for Primark.
- **I work across languages.** I'm a native English speaker and fluent in Japanese, with five years as a technical and legal translator.

## Skills

| Area | Tools | Where to see it |
|:--|:--|:--|
| **Back end** | ![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white) ![C#](https://img.shields.io/badge/C%23_.NET-512BD4) | [Card Catalog](https://github.com/spycebot/ai-dev-tools/tree/main/05-final-project), [Goats Path](https://github.com/spycebot/goats-path-woolen-mills), [PayrollSystem](https://github.com/spycebot/PayrollSystem) |
| **Front end** | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB) ![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white) | [shannonware.com](https://github.com/spycebot/commercial-shannonware), [Card Catalog](https://github.com/spycebot/ai-dev-tools/tree/main/05-final-project) |
| **Data** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?logo=sqlalchemy&logoColor=white) ![Prisma](https://img.shields.io/badge/Prisma-2D3748?logo=prisma&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) | [Salary model](https://github.com/spycebot/machine-learning-zoomcamp-projects), [NZ industry analysis](https://github.com/spycebot/nz-industry) |
| **Machine learning** | ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white) ![ONNX](https://img.shields.io/badge/ONNX-005CED?logo=onnx&logoColor=white) | [Salary model](https://github.com/spycebot/machine-learning-zoomcamp-projects), [ML coursework](https://github.com/spycebot/machine-learning-zoomcamp) |
| **Cloud and operations** | ![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E) ![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white) | [Card Catalog](https://github.com/spycebot/ai-dev-tools/tree/main/05-final-project) |
| **AI engineering** | ![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?logo=claude&logoColor=white) ![MCP](https://img.shields.io/badge/Model_Context_Protocol-1B1915) | [AI workflow](https://github.com/spycebot/ai-dev-tools/blob/main/05-final-project/docs/ai-workflow.md), [dr-claude-md](https://github.com/spycebot/dr-claude-md) |

## Featured projects

### 🗂️ [Card Catalog](https://github.com/spycebot/ai-dev-tools/tree/main/05-final-project)

A Kanban board built and operated like a production service, as my final project for the AI Dev Tools Zoomcamp.

- **Tested:** 111 back-end tests, including integration tests on real PostgreSQL, and 46 front-end tests
- **Released safely:** automatic staging deploys, manual approval for production, smoke tests and rollback
- **Monitored:** OpenTelemetry, Prometheus, Tempo, Loki and Grafana
- **Recovered:** an on-call agent took one real incident from alert to verified recovery in about four minutes

`React` `FastAPI` `PostgreSQL` `Docker` `AWS` `GitHub Actions` · **[Watch the demo](https://www.youtube.com/watch?v=xQFln_L_PuU)** (the hosted version was retired after the course)

<details>
<summary><b>How a release reaches production</b></summary>

```mermaid
flowchart LR
    A[Pull request] --> B[Lint, tests and<br/>security scans]
    B --> C[Deploy to staging]
    C --> D{Owner<br/>approves?}
    D -- Yes --> E[Production]
    E --> F[Smoke tests]
    F -- Fail --> G[Automatic rollback]
    F -- Pass --> H[Monitoring<br/>and alerts]
```

</details>

### 📈 [Developer salary prediction](https://github.com/spycebot/machine-learning-zoomcamp-projects)

Predicts developer pay in the UK and EU from three years of Stack Overflow survey data.

- Combined three differently structured surveys into one table of 73,606 responses
- Compared ridge regression, decision tree and random forest models against a baseline
- The chosen random forest scored almost the same on unseen test data as in validation (log RMSE 0.436 and 0.432), with a mean absolute error of about $21,600

`Python` `pandas` `scikit-learn` `Jupyter`

### 🖋️ [shannonware.com](https://github.com/spycebot/commercial-shannonware) and [digital-paper](https://github.com/spycebot/digital-paper)

My personal site, with a scroll-driven interface and its own Markdown publishing system. It is the first implementation of digital-paper, a design system I wrote covering principles, design tokens, components and accessibility.

`Next.js` `TypeScript` `Prisma` `PostgreSQL` `Google sign-in`

### 🔊 [terzo-audio](https://github.com/spycebot/terzo-audio)

Turns web pages or text into MP3 audio, as a command-line tool or an importable Python package. It runs three text-extraction methods and picks the best result, and tracks Google Cloud usage so it switches to a free engine before any charges apply.

`Python` `Google Cloud Text-to-Speech` `Beautiful Soup`

### 🔒 Private projects

**Safety equipment inspection platform, Swan Net Gundry.** Replaces paper records for life raft and life jacket inspections and gas bottle tracking. In daily use on tablets, with technician sign-in, an audit trail, nightly off-site backups and more than 250 automated tests. `FastAPI` `PostgreSQL` `AWS`

**Inspection sheet digitiser, Swan Net Gundry.** Uses an AI vision model to turn scanned paper inspection sheets into structured data, and flags uncertain or safety-critical values for a person to check. `Python` `Claude API`

**Information Arbitrage.** The code behind the live site: four speech engines, background jobs, custom image processing and nearly 200 automated tests. `Flask` `Redis` `OpenCV`

**Naive Mastermind.** Runs an AI agent that maintains its own website, with scripted updates, automatic rollback, health alerts and a documented threat model. `Linux` `Bash` `nginx`

## Live websites

<table>
  <tr>
    <td width="33%" valign="top"><a href="https://shannonware.com"><img src="assets/sites/shannonware.jpg" alt="shannonware.com home page, styled as aged graph paper"></a><br><b><a href="https://shannonware.com">Shannonware</a></b><br>Portfolio and articles</td>
    <td width="33%" valign="top"><a href="https://informationarbitrage.org"><img src="assets/sites/infoarb.jpg" alt="Information Arbitrage home page, with the heading: Information, in another form"></a><br><b><a href="https://informationarbitrage.org">Information Arbitrage</a></b><br>Turns text into audio and images into vintage print</td>
    <td width="33%" valign="top"><a href="https://naivemastermind.com"><img src="assets/sites/naive.jpg" alt="Naive Mastermind home page, introducing the AI agent Daneel"></a><br><b><a href="https://naivemastermind.com">Naive Mastermind</a></b><br>A knowledge base written by an AI agent</td>
  </tr>
  <tr>
    <td width="33%" valign="top"><a href="https://goatspathwoollenmills.com"><img src="assets/sites/goats.jpg" alt="Goats Path Woollen Mills home page, with cones of wool"></a><br><b><a href="https://goatspathwoollenmills.com">Goats Path Woollen Mills</a></b><br>Irish wool and Donegal tweed (<a href="https://github.com/spycebot/goats-path-woolen-mills">code</a>)</td>
    <td width="33%" valign="top"><a href="https://gerahiesconservation.org"><img src="assets/sites/gerahies.jpg" alt="Gerahies Conservation home page, with a view of the land and sea"></a><br><b><a href="https://gerahiesconservation.org">Gerahies Conservation</a></b><br>Protecting native woodland in West Cork</td>
    <td width="33%" valign="top"><a href="https://jammmusic.com"><img src="assets/sites/jamm.jpg" alt="Live Jam home page, with a search for music sessions"></a><br><b><a href="https://jammmusic.com">Live Jam</a></b><br>Prototype meeting place for musicians</td>
  </tr>
</table>

I also run [Terzo Technical](https://www.terzotechnical.com), my IT services practice.

## Experience

| Dates | Role | Highlights |
|:--|:--|:--|
| 2024 – now | **Principal**, Terzo Technical | Founded an IT services practice; builds and deploys Flask applications |
| 2024 – now | **Liferaft Service Technician**, SNG | Safety equipment servicing and AI-assisted business development |
| 2022 – 2024 | **Junior Service Architect**, Fujitsu Ireland | Oracle eBusiness service design; managed an Oracle eBusiness implementation project |
| 2017 – 2022 | **Technical Services Specialist**, Fujitsu Ireland | L2/L3 application support for Primark, root cause analysis, and Python tools that cut downtime costs |
| 2015 – 2017 | **Business Data Technician**, Moravia IT | Large-scale data validation for Apple Maps |
| 2010 – 2015 | **Japanese to English Translator**, contract | Patents, pharmaceutical, automotive and nuclear documents |

<details>
<summary><b>Earlier roles</b></summary>

- **2008 – 2010:** Siebel Test Contractor, GlaxoSmithKline Canada. Manual and automated testing, and translation of Japanese test scripts.
- **2007 – 2008:** Game Developer, Visual Sports Systems. Project management and interactive 3D games with Mono .NET.
- **2005 – 2006:** Customer Service Professional, Connexion by Boeing. Technical support in Japanese.

</details>

## Education and certifications

<table>
  <tr>
    <td valign="top" width="50%">
      <b>Certifications and courses</b>
      <ul>
        <li>AI Dev Tools Zoomcamp, DataTalks.Club (completed 2026)</li>
        <li>Machine Learning Zoomcamp, DataTalks.Club (in progress)</li>
        <li>Pearson IT Specialist: Python (2025)</li>
        <li>Certiport IT Specialist: Software Development (2025)</li>
        <li>ITIL 4 High Velocity IT (2023) and Foundation (2022)</li>
        <li>Microsoft Azure Data Fundamentals, DP-900 (2022)</li>
        <li>Microsoft Azure Fundamentals, AZ-900 (2020)</li>
      </ul>
    </td>
    <td valign="top" width="50%">
      <b>Education</b>
      <ul>
        <li>Software Developer, CENIT College, Ireland (2025)</li>
        <li>Graduate Certificate in Game Design, George Brown College, Toronto (2007)</li>
        <li>BA in Japanese Language and Literature, University of Massachusetts Amherst (1996)</li>
        <li>Monbushō Fellowship, University of Hokkaido, Japan (1991–92)</li>
      </ul>
    </td>
  </tr>
</table>

## Let's talk

I'm open to software, applied AI, data and cloud roles in Ireland or remote. **[Get in touch](https://shannonware.com/contact)** or message me on [LinkedIn](https://www.linkedin.com/in/shannon-ware-18a607288/). 日本語でもどうぞ。
