# Getting Started

## Load the skills manually

1. Choose a job from the [Workflow Guide](https://github.com/jeremylongworth-source/AgentAgriculture/wiki/Workflow-Guide).
2. Open its composition guide and read the listed skill files in order.
3. Give your agent the selected instructions and required references, plus the
   inputs specified by the guide. Keep source identifiers and unknown values
   visible in the output.

## Run the crop example

From the repository root, use PowerShell on Windows x64 with CPython 3.14.3.
The dependency command uses a package index unless you supply matching offline
wheels.

```powershell
python -m venv .venv
.venv/Scripts/python.exe -m pip install --require-hashes -r requirements-validation.lock
.venv/Scripts/python.exe -X utf8 scripts/run_farm_workflow.py --context tests/fixtures/ecosystem/context/crop-en.json --input examples/ecosystem/crop-en.json
```

This example uses invented observations. For record reconciliation, follow the
[English walkthrough](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/examples/records-to-review/en.md) or
[French walkthrough](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/examples/records-to-review/fr.md) with the
[current CLI instructions](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/docs/workflows/local-pipeline.md).
