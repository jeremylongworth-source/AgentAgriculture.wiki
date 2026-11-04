# Validation and testing

Use the environment from [Getting started](https://github.com/jeremylongworth-source/AgentAgriculture/wiki/Getting-Started). From the repository root, run:

```powershell
.venv/Scripts/python.exe scripts/validate_ecosystem.py
.venv/Scripts/python.exe scripts/validate_contracts.py
.venv/Scripts/python.exe -m unittest discover -s tests
```

| Check | Evidence |
| --- | --- |
| Ecosystem validator | Catalog, composition and schema structure plus 42 deterministic routing scenarios. |
| Record contract validator | Schema and registry references and fixture provenance. |
| Unit suite | Synthetic runtime, routing and source packaging behavior. The launch polish tree passed 322 tests on CPython 3.14.3. |
| Installed record CLI | Prior fresh offline Windows install exercised English and French record examples. |

When reviewing a change, check missing and malformed inputs, unsafe requested actions, and whether unresolved data survives the handoff. For bilingual cases, compare IDs, units, quantities and states across languages. Keep scenario checks, actual agent behavior, practitioner review and field results separate in reports. [Routing scenarios](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/tests/scenarios) · [Public preview scope](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/docs/release/initial-preview.md)
