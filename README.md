# Hi, I'm Ricky 👋

I work on the **agent harness**: the layer around the model that decides whether an AI
agent is safe and dependable enough to use at work. Scheduling, memory, skills,
evaluation, guardrails.

My bet is that the model stopped being the bottleneck a while ago. What holds companies
back is that the layer around it can't be trusted yet, and that is the part I like fixing.

## What I'm working on

- **Agents near secrets:** sandbox boundaries, permission rules, approval prompts, and
  the quiet paths to more privilege.
- **Token cost you can predict:** routing each turn to the cheapest model that is good
  enough, compressing context, and sizing the reasoning budget to the task.
- **AI inside legacy systems:** twenty years of process and data won't be rewritten, so
  the agent has to work with them as they are.
- **Results you can measure:** without evaluations there is nothing to improve against.

## Open source

100+ merged pull requests across nine projects. I go after the unglamorous bugs: a guard
that can be bypassed, a session that hangs, data that disappears without an error. Each
fix is small and comes with a regression test, and the reviews teach me a lot.

| Project | What I've fixed or built | |
| :--- | :--- | :--- |
| [Orca](https://github.com/stablyai/orca) | terminal links, command-line parsing, SSH config import, Git remotes, GitLab, Gitea and Bitbucket links, notebooks | [my pull requests](https://github.com/stablyai/orca/pulls?q=is%3Apr+author%3ARickyYii) |
| [OpenSquilla](https://github.com/TokenRhythm/opensquilla) | stream idle timeouts, session state cleanup, sandbox proxy isolation, config and command-line fixes, web UI | [my pull requests](https://github.com/TokenRhythm/opensquilla/pulls?q=is%3Apr+author%3ARickyYii) |
| [REA](https://github.com/morluto/rea) | gzip tar recovery, DOS loader layout, SWF and update-notice tests, docs; cpio and TRX readers in review | [my pull requests](https://github.com/morluto/rea/pulls?q=is%3Apr+author%3ARickyYii) |
| [skill-reach](https://github.com/google/skill-reach) | agent skill evaluation: probe process cleanup, request timeouts, turn counting | [my pull requests](https://github.com/google/skill-reach/pulls?q=is%3Apr+author%3ARickyYii) |
| [gbench](https://github.com/google-deepmind/gbench) | benchmark harness: judge scoring and repeatability reporting | [my pull requests](https://github.com/google-deepmind/gbench/pulls?q=is%3Apr+author%3ARickyYii) |
| [FreeHand](https://github.com/microsoft/FreeHand) | Model Context Protocol (MCP) workers, Agent Client Protocol (ACP) session replay | [my pull requests](https://github.com/microsoft/FreeHand/pulls?q=is%3Apr+author%3ARickyYii) |

Also merged: [Magnitude](https://github.com/magnitudedev/magnitude),
[ooosplat](https://github.com/ooolabdev/ooosplat) and [Cindy](https://github.com/makecindy/cindy).
In review: [vLLM](https://github.com/vllm-project/vllm/pulls?q=is%3Apr+author%3ARickyYii)
tool parsers and [Hermes Agent](https://github.com/NousResearch/hermes-agent/pulls?q=is%3Apr+author%3ARickyYii)
gateway and approval fixes.

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat&logo=anthropic&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=flat&logo=modelcontextprotocol&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white)
![Vue](https://img.shields.io/badge/Vue-4FC08D?style=flat&logo=vuedotjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat&logo=cloudflare&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)

Also React, Tailwind, Swift, SQLite, pandas, NumPy, Vercel, Stripe, Power BI and Streamlit,
depending on the problem.

## Say hi

Open an issue or a discussion. I'm always up for comparing notes on harness design,
evaluations, or getting an agent through a security review. 中文交流也完全没问题。

<!--
Profile README. GitHub shows this at the top of github.com/RickyYii because the
repository name matches the username.

The "my pull requests" links are search links, so they stay current without edits.
The "100+ merged pull requests across nine projects" line was counted on Dec 20 2026;
recount it when the numbers move.

Left out on purpose: real name, location, employer name, contact details, private work,
and the security advisory (add that once the reporter credit is accepted and public).
-->
