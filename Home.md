<img width="100%" alt="AgentMesh Logo" src="https://github.com/user-attachments/assets/846be770-20a0-4adb-b7ce-ea4b5b612960" />

# AgentMesh

**One request, many minds — orchestrated.**<br>
*AI-assisted task orchestration with transparent, cost-aware agent workflows.*

---

## Project Description

AgentMesh is an AI Agent Orchestration Platform that coordinates multiple specialized AI agents and multiple LLM providers to solve complex tasks. Instead of sending every request to a single general-purpose model, a central **Orchestrator** works out which capabilities a request actually needs, activates only the relevant agents, and controls how they collaborate — **sequentially**, in **parallel**, or **conditionally** — before combining their validated outputs into one final result.

### Vision Statement

> **For** developers and teams **who** need help with complex, multi-step tasks,
> **AgentMesh** is an AI orchestration platform
> **that** breaks a single request into specialized tasks and assigns each one to the right AI agent and model.
> **Unlike** single-model chat assistants that handle everything with one general model and hide their reasoning,
> **our platform** runs agents in parallel, validates every output, and shows the full execution history — while keeping costs under control.

### Why this matters

A single general-purpose model is often **too expensive** for simple steps and **not specialized enough** for hard ones. Its answers are also hard to check, because the reasoning behind them is hidden. AgentMesh splits the work so that every step is handled by the right agent and the right model, and every output can be validated.

### Target users

Designed for **developers, students, and small teams** who want to automate multi-step work such as planning, coding, security review, testing, and documentation.

### Scope note

AgentMesh is a **task orchestration and decision-support tool**. Agent outputs are validated against schemas, but final decisions stay with the user.

### Expected benefits

**Lower cost** per request, **faster** results through parallel execution, and **full transparency** into which agent did what.

---

## Team Members

<table>
<tr>
<td align="center" valign="top" width="200">
<img src="https://github.com/USERNAME.png" width="120" height="120" alt="photo" /><br>
<b>[ Advisor Name ]</b><br>
<sub>email@pace.edu</sub><br>
<i>Faculty Advisor</i>
</td>
<td align="center" valign="top" width="200">
<img src="https://github.com/USERNAME.png" width="120" height="120" alt="photo" /><br>
<b>[ Name ]</b><br>
<sub>email@pace.edu</sub><br>
<i>Orchestrator / Backend Lead</i>
</td>
<td align="center" valign="top" width="200">
<img src="https://github.com/USERNAME.png" width="120" height="120" alt="photo" /><br>
<b>[ Name ]</b><br>
<sub>email@pace.edu</sub><br>
<i>Agent Registry &amp; Workflow Engine</i>
</td>
<td align="center" valign="top" width="200">
<img src="https://github.com/USERNAME.png" width="120" height="120" alt="photo" /><br>
<b>[ Name ]</b><br>
<sub>email@pace.edu</sub><br>
<i>LLM Provider Integration</i>
</td>
</tr>
<tr>
<td align="center" valign="top" width="200">
<img src="https://github.com/USERNAME.png" width="120" height="120" alt="photo" /><br>
<b>[ Name ]</b><br>
<sub>email@pace.edu</sub><br>
<i>Frontend / Workflow Visualization</i>
</td>
<td align="center" valign="top" width="200">
<img src="https://github.com/USERNAME.png" width="120" height="120" alt="photo" /><br>
<b>[ Name ]</b><br>
<sub>email@pace.edu</sub><br>
<i>Database &amp; Infrastructure (DevOps)</i>
</td>
<td align="center" valign="top" width="200">
<img src="https://github.com/USERNAME.png" width="120" height="120" alt="photo" /><br>
<b>[ Name ]</b><br>
<sub>email@pace.edu</sub><br>
<i>QA / Testing Lead</i>
</td>
<td align="center" valign="top" width="200">
<img src="https://github.com/USERNAME.png" width="120" height="120" alt="photo" /><br>
<b>[ Name ]</b><br>
<sub>email@pace.edu</sub><br>
<i>Documentation &amp; Scrum Master</i>
</td>
</tr>
</table>

---

## Project Design

### High-level architecture (Sprint 0)

AgentMesh follows a layered pipeline:

- **Frontend (Web UI):** React + Next.js
  - Request input, live workflow visualization, and execution history viewer.
- **API Gateway:** JWT / OAuth
  - Handles authentication and routes requests to the Orchestrator.
- **Orchestrator:** Python (FastAPI)
  - Interprets the request, identifies required capabilities, and builds the execution plan.
- **Agent Registry & Workflow Engine:**
  - Selects agents (Planning, Research, Coding, Security, Database, Testing, Data Analysis, Documentation, Review).
  - Runs tasks in parallel, in sequence, or conditionally.
- **LLM Provider Layer:** OpenAI, Anthropic, Google Gemini, xAI, DeepSeek, Mistral
  - Picks the right model per task by cost and capability, with provider fallbacks.
- **Data & Infrastructure:** PostgreSQL + MongoDB + Redis + Docker
  - Stores workflows and execution history, queues and caches tasks, and logs metrics.

### Core workflow

1. **Interpret:** User submits a natural-language request.
2. **Plan:** Orchestrator identifies the required capabilities and builds a task plan.
3. **Assign:** Agents are selected from the Agent Registry, each with a model that fits its task.
4. **Execute:** Independent tasks run in parallel; dependent tasks run in sequence.
5. **Validate:** Each output is checked against its expected JSON schema.
6. **Deliver:** Results are combined into one answer, with the full execution history shown.

**Example — "Build a secure login API"**

```mermaid
flowchart LR
    A[Planning] --> B[Coding]
    A --> C[Security]
    B --> D{Vulnerabilities found?}
    C --> D
    D -- Yes --> E[Fix] --> F[Testing]
    D -- No --> F
    F --> G[Review] --> H([Final Result])
```

### MVP (Sprint 1+ direction)

- Orchestrator with request interpretation
- Agent Registry with core agents
- Parallel and sequential task execution
- Schema validation of agent outputs
- Multi-provider LLM layer with fallbacks
- Workflow visualization dashboard

---

## Languages and Tools

### Languages

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="50" alt="Python" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="50" alt="JavaScript" />

### Frontend

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/react/react-original.svg" width="50" alt="React" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nextjs/nextjs-original.svg" width="50" alt="Next.js" />

### Backend

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-original.svg" width="50" alt="FastAPI" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nodejs/nodejs-original.svg" width="50" alt="Node.js" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/express/express-original.svg" width="50" alt="Express" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nestjs/nestjs-original.svg" width="50" alt="NestJS" />

### AI / LLM Providers

![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge) ![Anthropic](https://img.shields.io/badge/Anthropic-191919?style=for-the-badge&logo=anthropic&logoColor=white) ![Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white) ![xAI](https://img.shields.io/badge/xAI-000000?style=for-the-badge) ![DeepSeek](https://img.shields.io/badge/DeepSeek-4D6BFE?style=for-the-badge) ![Mistral](https://img.shields.io/badge/Mistral-FA520F?style=for-the-badge)

### Database & Cache

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" width="50" alt="PostgreSQL" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/mongodb/mongodb-original.svg" width="50" alt="MongoDB" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/redis/redis-original.svg" width="50" alt="Redis" />

### Tools

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/docker/docker-original.svg" width="50" alt="Docker" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/github/github-original.svg" width="50" alt="GitHub" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jira/jira-original.svg" width="50" alt="Jira" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/vscode/vscode-original.svg" width="50" alt="VS Code" />

### Testing

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/jest/jest-plain.svg" width="50" alt="Jest" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pytest/pytest-original.svg" width="50" alt="Pytest" />

---

# CS691 - Fall 2026 Deliverables

## Presentations (Sprint Reviews)

### Sprint 0

0. [Watch Sprint 0 Presentation Video](#) | [Download mp4 File](#)

0a. [View Sprint 0 Presentation Slides as PDF](#)

0b. [Download Sprint 0 Presentation Slides as PowerPoint](#)

---

## Sprint Burndown Charts and Completed Tasks

### Sprint 0

1. [Sprint 0 Burndown Chart](#) | [Sprint 0 Completed Tasks](#)

---

## Retrospectives

### Sprint 0

1. [Watch Sprint 0 Retrospective](#) | [Download mp4 File](#)

---

## Team Working Agreement

- [Team Working Agreement as PDF](#) | [Team Working Agreement as Word Document](#)

---

## Diagrams

- [Architecture Diagram](#)
- [Sequence Diagram](#)
- [Context Diagram](#)

---

## Source Code

- [Frontend Source Code](#)
- [Backend Source Code](#)