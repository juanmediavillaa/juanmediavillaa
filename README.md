<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <img alt="Juan Mediavilla: machine learning, probabilistic models and AI agents that check their own work" src="assets/header-light.svg" width="100%">
</picture>

I'm a machine learning graduate based in London (MSc Machine Learning at UCL, BSc Data Science and Artificial Intelligence at Leiden). Most of what I build sits where probabilistic modelling meets AI agents. I use agents to do research at a pace I couldn't manage on my own, and I spend most of my effort making sure I can trust what they produce.

The line in the banner is a Hawkes process, where each event makes the next one more likely for a while. My MSc dissertation used models like it to ask when prediction-market prices reprice, comparing small interpretable point processes with LSTM, GRU and Transformer models on 543,961 price changes collected by a data pipeline I built and still run. That same data now feeds a research setup where teams of agents test trading and forecasting ideas end to end. Most of the green squares on this page come from those pipelines, which commit as they work, lately more than 500 times a day in private repositories.

### How my research agents work

```mermaid
flowchart LR
    A[Idea] --> B[Plan written down<br/>before any data is opened]
    B --> C[Builder agents<br/>run the test]
    C --> D[Verifier agent<br/>reproduces it with its own code]
    C --> E[Inverter agent<br/>looks for how it could be wrong]
    D --> F{Holds up?}
    E --> F
    F -- no --> G[Logged as a failure,<br/>idea kept for the next version]
    F -- yes --> H[Sealed data<br/>read exactly once]
    H --> I[Decision]
```

Nothing counts until an agent that didn't do the work has checked it, and the decisions that matter, like opening sealed data or anything involving real money, stay with me.

### Public work

| Project | What it is |
|---|---|
| [**agent-research-protocol**](https://github.com/juanmediavillaa/agent-research-protocol) | The method behind the diagram: practices, agent roles and scripts you can drop into a project, with a measured record of which parts actually caught anything. |
| [**default-fail**](https://github.com/juanmediavillaa/default-fail) | Its predecessor. Evidence-bound gates for unattended agent work in git, including the times the gates were found broken. |
| [**trader-practice**](https://github.com/juanmediavillaa/trader-practice) | A browser app for mental maths, trading interviews and ML interviews: 14 technique lessons, 210 trader-style and 262 machine-learning questions with worked solutions. [Try it](https://juanmediavillaa.github.io/trader-practice/). |
| [**fund-terminal**](https://github.com/juanmediavillaa/fund-terminal) | A web terminal for running a small investment fund on NAV-based unit accounting, built with Flask and React and published with fully synthetic data. |
| [**Omina**](https://omina.uk) | A weekly forecasting tournament where people's forecasts are scored against an AI forecaster. Built by directing coding agents, with 3,519 automated tests behind it. |

### Tools I reach for

![Python](https://img.shields.io/badge/Python-1f2328?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-1f2328?style=flat-square&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1f2328?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-1f2328?style=flat-square&logo=pandas&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude%20Code-1f2328?style=flat-square&logo=anthropic&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-1f2328?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-1f2328?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1f2328?style=flat-square&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-1f2328?style=flat-square&logo=linux&logoColor=white)

### A year of commits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/juanmediavillaa/juanmediavillaa/output/github-snake-dark.svg">
  <img alt="Contribution graph being eaten by a snake" src="https://raw.githubusercontent.com/juanmediavillaa/juanmediavillaa/output/github-snake.svg" width="100%">
</picture>

[juanmediavilla.com](https://juanmediavilla.com) · [LinkedIn](https://www.linkedin.com/in/juanmediavilla)
