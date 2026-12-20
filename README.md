# Can an Agent's Journal Be Traced Back to What Its Operator Said?

**A Pre-registered, Exploratory Audit of Operator Attributions in One Record-Continued LLM Agent**

**Author:** Wunjong Shin (Independent Researcher)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25454184.svg)](https://doi.org/10.5281/zenodo.25454184)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

| | |
|---|---|
| **Zenodo record** | https://zenodo.org/records/25454184 |
| **Version DOI (v1)** | [10.5281/zenodo.25454184](https://doi.org/10.5281/zenodo.25454184) |
| **Concept DOI (all versions)** | [10.5281/zenodo.25454183](https://doi.org/10.5281/zenodo.25454183) |
| **License** | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| **Status** | Preprint — not peer reviewed |

## Abstract

LLM agents that persist across sessions do so through written records, including records of what the human operator is said to have decided. This preprint reports a pre-registered, hash-sealed, exploratory audit of operator attributions in the journals of one long-running personal LLM agent (Korean-language, ten weeks of logs). Of 90 sampled journal lines judged to be operator attributions, 12 (13.3%; Wilson 95% CI 7.8-21.9) were left unconfirmed by the retrieval pipeline and none was judged contradicted. This is an upper bound under this pipeline, not a misattribution rate: the figure depended strongly on how evidence was retrieved (5 of 90 under a post-hoc time-window re-judgment). Judgments were made by language models; there are no human judgments. The study covers one agent and one operator. The preprint has not been peer reviewed.

The supplement contains name-substituted registration documents and addenda, judge prompts (some boundary examples withheld), code (name and account lists replaced by placeholders), sealed-file hashes and OpenTimestamps receipts. Journals, conversation logs and raw model responses are not released.

In the released files, 17 operator utterances and 4 mentions of an unrelated idea are redacted under the rules in REDACTION_NOTE_public.md, so the redacted text does not match the hashes of the sealed originals.

## Key Findings

- 90 sampled journal lines judged to be operator attributions were audited against the agent's retrieval evidence: **12 of 90 (13.3%; Wilson 95% CI 7.8–21.9) were left unconfirmed** by the primary pipeline, and **0 were judged contradicted**.
- The 12/90 figure is an **upper bound under this pipeline, not a misattribution rate**: how evidence is retrieved strongly affects it — under a post-hoc time-window re-judgment, 5 of 90 were unconfirmed.
- Judgments were made by **language models only**; there are no human judgments.
- Scope: **one agent and one operator**, ten weeks of Korean-language logs, in a **pre-registered, hash-sealed, exploratory** design.
- The preprint is **not peer reviewed**.

## Files

| File | Size | SHA-256 | Description |
|---|---:|---|---|
| [`main.pdf`](main.pdf) | 369,114 B | `35a722a84a9cbb5432ef262ab825d54e632eba3c0cac3534509625f19494fcec` | The preprint (28 pages). |
| [`supplement.zip`](supplement.zip) | 202,890 B | `c6636393c8b56438b7caa35c77f1d52afa67187625a99a3e47df57ac87195890` | Name-substituted pre-registration documents and addenda, judge prompts (some boundary examples withheld), code (name and account lists replaced by placeholders), sealed-file hashes, and OpenTimestamps receipts. |
| [`REDACTION_NOTE_public.md`](REDACTION_NOTE_public.md) | 891 B | `bbccaa635077faa09f91d9e97f9487fb2d26ac0d79c4602db66dcdf5b7918e3c` | Redaction rules, counts (17 operator utterances and 4 mentions of an unrelated idea), and why the redacted copies do not match the hashes of the sealed originals. |

Journals, conversation logs, and raw model responses are not released.

The same files are archived on Zenodo: https://zenodo.org/records/25454184

## Citation

### APA (7th edition)

Shin, W. (2026). *Can an agent's journal be traced back to what its operator said? A pre-registered, exploratory audit of operator attributions in one record-continued LLM agent* (Version v1) [Preprint]. Zenodo. https://doi.org/10.5281/zenodo.25454184

### BibTeX

```bibtex
@misc{shin2026agentjournal,
  author       = {Shin, Wunjong},
  title        = {Can an Agent's Journal Be Traced Back to What Its Operator Said? A Pre-registered, Exploratory Audit of Operator Attributions in One Record-Continued LLM Agent},
  year         = {2026},
  month        = dec,
  publisher    = {Zenodo},
  version      = {v1},
  doi          = {10.5281/zenodo.25454184},
  url          = {https://doi.org/10.5281/zenodo.25454184},
  note         = {Preprint}
}
```

## License

The preprint and supplementary materials in this repository are licensed under the
[Creative Commons Attribution 4.0 International License (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
See [LICENSE](LICENSE) for the full license text.

© 2026 Wunjong Shin
