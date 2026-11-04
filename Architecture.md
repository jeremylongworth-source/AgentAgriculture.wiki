# Architecture

The source separates task instructions from executable checks so that each workflow can be understood and reviewed independently.

| Layer | Responsibility |
| --- | --- |
| [Atomic skills](https://github.com/jeremylongworth-source/AgentAgriculture/wiki/Skill-Catalog) | Define a focused task, its inputs, outputs and review boundaries. |
| [Workflow compositions](https://github.com/jeremylongworth-source/AgentAgriculture/wiki/Workflow-Guide) | Order skills and identify the evidence and handoff required for the job. |
| [Structured router](https://github.com/jeremylongworth-source/AgentAgriculture/wiki/Routing-and-States) | Select a supported path from declared context or explain why routing stopped. |
| [Workflow helper](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/scripts/run_farm_workflow.py) | Run deterministic checks and produce local draft results from synthetic inputs. |
| [Record engine](https://github.com/jeremylongworth-source/AgentAgriculture/wiki/Records-to-Review) | Process checked local record inputs through separate capture, reconciliation, verification and packaging steps. |

The router reads context. A composition supplies instructions. The helper or record CLI performs checks. A person reviews unresolved evidence and decides how to use the result. Access to files, accounts and storage depends on the host and tools.

The ecosystem context, routing and helper result schemas are separate from the record contracts. The catalog digest covers manifests, skills and schemas so a route can identify the instructions it was based on. Stable IDs and state codes carry across English and French while human-facing messages are localized. [Ecosystem contracts](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/docs/architecture/ecosystem-contracts.md) · [Host responsibilities](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/docs/workflows/host-responsibilities.md)
