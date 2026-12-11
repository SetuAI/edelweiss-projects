# Multi-Department SLM Platform

One shared small language model (SLM) serves Finance, Compliance, HR and Sales. Each department has its own documents, its own rules and its own access control.

## Architecture

![Edelweiss Multi-Department SLM Platform architecture](edelweiss_slm_architecture.svg)

[Open the full-size diagram](edelweiss_slm_architecture.svg)

## Documents in this folder

| File | What it covers |
|---|---|
| [project.md](project.md) | The big picture and all 24 components: what each one does, why we need it, and which tools to use |
| [prereads.md](prereads.md) | Curated videos, blogs, docs and papers for every component, with a suggested reading order |
| [user_journey.md](user_journey.md) | Four example user journeys that follow a question through every stage, including blocked and unclear questions |
| [edelweiss_slm_architecture.svg](edelweiss_slm_architecture.svg) | End-to-end architecture diagram |

## The three ideas to remember

1. **One model, many departments.** Departments differ by documents, instructions and access, not by model.
2. **Access control at every layer.** No single check is trusted alone.
3. **Never guess.** If the system isn't sure, it clarifies, shows sources, passes the question to a human, or refuses.
