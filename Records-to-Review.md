# Records to Review

Use this composition to reconcile selected purchase and receiving records for one enterprise and period. The record engine is version `0.1.0a3`. Start with the [English example](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/examples/records-to-review/en.md) or [French example](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/examples/records-to-review/fr.md) and the [current source CLI guide](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/docs/workflows/local-pipeline.md). The examples retain historical executable wording. For this preview, use `python -X utf8 scripts/reconcile.py` in the prepared environment with the documented arguments.

| Step | What to preserve |
| --- | --- |
| Capture and map | Selected originals, checked transcription if needed, source identity, explicit units and currency or accounting basis. |
| Reconcile | Matched rows, exceptions and unresolved quantities or amounts. Keep unknown values distinct from zero. |
| Review corrections | Original rows and the separate reviewed correction with source references. |
| Verify and package | The verified run and a minimal local adviser copy. Carry incompleteness into the handoff. |

The envelope is up to two UTF-8 CSVs, 16 MiB per source, 32 MiB and 10,000 logical records combined. Quantity arithmetic uses literal kilograms. Use invented records for issue reports and keep originals and outputs in appropriate local storage. [Composition and skill order](https://github.com/jeremylongworth-source/AgentAgriculture/blob/main/skillsets/records-to-review/README.md)
