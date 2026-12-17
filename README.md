# Bas Cancrinus

**Tech Lead, Software Services & Application Platform @ [netgo](https://www.netgo.de)** · Berlin · [LinkedIn](https://www.linkedin.com/in/basca)

I build the platforms on which AI agents and development teams ship software: Kubernetes underneath, golden paths for people and coding agents on top, and controls that decide what an agent may do. At netgo I set the technical direction for 7 teams, without line authority, and still write code myself. 20+ years in business-critical software.

## What I learned from running AI agents

Before production, every agent has to answer three questions: who did what (audit), is it good enough (evaluation), and what does one result cost (budget)? That is the subject of my talk at [CLC 26](https://clc-conference.eu/veranstaltung-89568-0-drei-saeulen-fuer-ki-agenten-in-produktion-audit-evaluation-budget.html). Five lessons from my own agents:

- **Prompts ask, code enforces.** A code review agent can be told to stay within the diff. I also discard every finding outside the diff in code, because a prompt is not a guarantee.
- **Grade what the user receives.** One of my agents passed its tests, then shortened a table in its answer because one sentence in its instructions was ambiguous. Now the user gets the same file that the grader checks.
- **Approve the agent, not only its name.** Access to company systems is tied to the approved definition of an agent. Change the agent and it loses access until someone approves it again.
- **Release agents like software.** Validate, test, smoke-test a canary, then release. Two releases once overlapped, and the canary test of one checked the version of the other. Now a release has to finish before the next one starts.
- **Set the limits before the first run.** Hard caps on turns, web calls, tokens and concurrency stop a loop before it becomes a bill. And measure the cost per delivered result, not per agent, because retries and subagents count too.

## What I do at netgo

- **Platform strategy and architecture:** I created the strategy, reference architecture and roadmaps of the netgo Application Platform (nAP), a managed Kubernetes platform for applications, AI and workflows, on-premise or in German data centres. Rhesis AI runs its SaaS product on it ([case study, in German](https://www.netgo.de/referenzen/rhesis-ai-netgo-application-platform)).
- **AI agents:** I set the rules an agent has to meet before it goes live: an isolated sandbox, its own access grant, automated tests, a trace of every run and a budget. I also built the release pipeline, which another team uses for its agents too.
- **AI-assisted software delivery:** I co-authored the golden path for coding agents, from ticket to merge. Code written by agents meets the same definition of done as handwritten code: acceptance criteria covered, tests passing, agent review, then human review.
- **Enabling domain experts:** I wrote the runbook and starter template with which people without a development background ship their own internal web apps. The platform team keeps deployment, secrets and single sign-on.

The code for this work is in private company repositories.

## Talks

| When | Talk | Where |
|---|---|---|
| Nov 2026 | Three pillars for AI agents in production: audit, evaluation, budget | CLC 26 and netgo × Okta summit |
| Sep 2026 | The next platform evolution: when your IDP learns to lead agents | CCX 2026, Heidelberg |

Both talks were in German.

## Awards

I co-pitched netgo to [2nd place (2025)](https://www.netgo.de/presse/netgo-ist-cloud-native-rockstar) and [3rd place (2026)](https://www.netgo.de/presse/netgo-als-cloud-native-rockstar-ausgezeichnet) in the Cloud Native Rockstar Awards (Provider Award).

## Tools I work with

- **Platform:** Kubernetes, Helm, ArgoCD, GitLab CI, Harbor, Keycloak, OpenBao
- **AI:** vLLM, MCP, OpenTelemetry, Claude Code, Spec Kit
- **Languages:** Python, TypeScript, Java
