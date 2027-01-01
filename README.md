<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/asb-logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/brand/asb-logo.svg">
    <img alt="AgenticScienceBuilder" src="assets/brand/asb-logo.svg" width="320">
  </picture>
</p>

<h1 align="center">ASB Skills: Agentic AI and LLM systems</h1>

<p align="center"><em>Evidence-grounded skills and tool records for agentic AI and large-language-model systems for science: tool-using agents, evaluation and orchestration.</em></p>

<p align="center">
  <img src="https://img.shields.io/badge/skills-668-00284b" alt="668 skills">
  <img src="https://img.shields.io/badge/tools-215-00284b" alt="215 tools">
  <img src="https://img.shields.io/badge/workflows-2-00284b" alt="2 workflows">
  <img src="https://img.shields.io/badge/papers-29-00284b" alt="29 source papers">
  <img src="https://img.shields.io/badge/content-CC--BY--4.0-04919a" alt="content CC-BY-4.0">
  <img src="https://img.shields.io/badge/code-Apache--2.0-04919a" alt="code Apache-2.0">
  <img src="https://img.shields.io/badge/status-released-04919a" alt="status released">
</p>

---

## TL;DR

This repository holds the agentic-ai skill collection of AgenticScienceBuilder (ASB): 668 skills over 215 software tools and 2 composite workflows, distilled from 29 method papers and their code repositories. Each skill is a `SKILL.md` file that an agent can load. It names its source paper; 235 of the 668 also quote it or its repository README. The collection installs as a Claude Code plugin, and a script that needs only the Python standard library searches it offline.

## Collections

| Path | Title | Skills | Tools | Released | DOI |
|---|---|---|---|---|---|
| `collections/agentic-ai/v1` | ASB Agentic AI Skill Collection v1 | 668 | 215 | 2026-11-15 | [10.5281/zenodo.24255476](https://doi.org/10.5281/zenodo.24255476) |

## Status

Collection `v1`, built from corpus cut `576c19e25af0`, is released on `main` at tag `agentic-ai-v1.1.1` and archived on Zenodo under the version DOI [10.5281/zenodo.24255476](https://doi.org/10.5281/zenodo.24255476).

| Item | State |
|---|---|
| Release gate | `receipts/576c19e25af0/gate_report.json` reports `pass`: 15 of 16 checks pass and 1 is not applicable (`cut_manifest`). [`receipts/576c19e25af0/VERIFY.md`](receipts/576c19e25af0/VERIFY.md) gives the command that re-verifies it. |
| Plugin manifests | `claude plugin validate` passes for `.claude-plugin/marketplace.json` and for `collections/agentic-ai/v1` |
| Collection IRI | `https://w3id.org/holobiomicslab/asb-skill/collection/agentic-ai/v1` |
| IRI resolution (2026-11-14) | Registered at w3id.org. It redirects (HTTP 302) to the collection landing page in the asb-skill-collections registry (HTTP 200), which names this repository and the Zenodo record. |
| DOI | [10.5281/zenodo.24255476](https://doi.org/10.5281/zenodo.24255476) (this version). The Zenodo deposit metadata is in [`.zenodo.json`](.zenodo.json). |
| Concept DOI | [10.5281/zenodo.24093109](https://doi.org/10.5281/zenodo.24093109) (all versions) |

## What is inside

| Item | Count | Path under `collections/agentic-ai/v1/` |
|---|--:|---|
| Leaf skills (`SKILL.md`) | 668 | `leaves/<slug>/SKILL.md` |
| Skill router | 1 | `skills/_router/` |
| Composite workflows | 2 | `workflows/<slug>/` |
| Workflow router | 1 | `workflows/_workflow_router/` |
| Software-tool records | 215 | `tools/` |
| Source papers | 29 | `corpus.yaml` |
| Indexes | 4 | `skills_index.json`, `tools_index.json`, `workflows/workflows_index.json`, `kb_bundle.json` |
| Offline search script | 1 | `bin/search_skills.py` |

The build and gate receipts are in `receipts/576c19e25af0/` at the repository root.

Composite workflows chain leaf skills into a typed pipeline:

| Workflow | Use when | Stages |
|---|---|--:|
| `domain-rag-citation-evaluation` | a fixed set of agricultural policy questions must be decomposed, grounded in local and web evidence, answered with deterministic source citations, and scored from human answer and citation annotations | 6 |
| `objective-aligned-t5-few-shot` | a T5 encoder-decoder model must be adapted on task-related commonsense sentences, fine-tuned from a small ATOMIC2020 sample with an aligned masked template, and evaluated against a supervised few-shot baseline | 5 |

## Licence tiers

Each skill carries a `license_tier` that answers one question: what may you do with the underlying tool?
The tiers are defined in the registry's [licence-tier policy](https://github.com/HolobiomicsLab/asb-skill-collections/blob/main/governance/LICENSE_TIERS.md).
The tier is advice about the tool. It does not change the licence of this collection's content.

| Tier | Skills |
|---|--:|
| `open` | 147 |
| `noncommercial` | 111 |
| `restricted` | 0 |
| `unknown` | 410 |

## Install

Claude Code, from the directory that holds your clone of this repository:

```bash
claude plugin marketplace add ./asb-skills-agentic-ai
claude plugin install agentic-ai@asb-skills-agentic-ai
```

Other agents: every skill is one Markdown file with YAML front matter. Point the agent at `collections/agentic-ai/v1/leaves/`, or let it call the search script below.

### Only a few skills

Each leaf directory holds a single `SKILL.md`, which does not refer to other files of the collection. Copy the leaves you need, from the directory that holds your clone. Claude Code reads the skills of a project from `<project>/.claude/skills/`:

```bash
mkdir -p <project>/.claude/skills
cp -R asb-skills-agentic-ai/collections/agentic-ai/v1/leaves/agent-response-generation <project>/.claude/skills/
```

The search script below prints the slug of each match.

## Query without installing

Release `agentic-ai-v1.1.1` is also served by the read-only ASB MCP service, together with the nine other collections. The service needs no key and installs nothing:

```bash
claude mcp add --transport http asb https://holobiomicslab.cnrs.fr/asb/mcp.php
```

As surveyed on 2027-01-01, the service serves 668 of the 668 records of this release: 59 can be read in full, and 609 are described with a link to their released file in this repository, pinned to commit `c6453aa6a16c`. A readable text is no proof of scientific validity: check each step against the cited paper.

For example, the tool `search_skills` called with

```json
{"goal": "model evaluation", "domain": "agentic-ai", "limit": 3}
```

returned 5 records on that date. The [guide of the service](https://github.com/HolobiomicsLab/asb-skill-collections/blob/main/docs/remote-service.md) describes its five tools, its limits and what the three states of a record mean. To browse by hand, open the [page of this collection](https://holobiomicslab.cnrs.fr/asb/collections/agentic-ai/).

## Search offline

The search script needs only the Python standard library.

```bash
cd asb-skills-agentic-ai
python3 collections/agentic-ai/v1/bin/search_skills.py --query "tool-using agent evaluation" -k 3
python3 collections/agentic-ai/v1/bin/search_skills.py --target workflows --query "tool-using agent evaluation" -k 2
```

Each result prints its rank and slug, then its description, tools, licence tier and the path of the file to read. The ranked slugs:

```text
1. agent-response-generation
2. tool-hallucination-suppression
3. agent-inference-latency-analysis

1. domain-rag-citation-evaluation
```

## How it was built

The AgenticScienceBuilder pipeline read each paper and its code repository, wrote the skills, and passed the collection through a strict release gate. `receipts/576c19e25af0/source.json` names the pipeline commit `da8abd15`, the collections-tooling commit `b8c22a6bc` and the corpus commit `9f15448`.

The gate checks that every included paper has an allowed access type, caps the length and similarity of verbatim quotes, scans quote spans for personal data and dual-use content, requires provenance and a licence tag on every skill, resolves each composite workflow to real leaves, and binds the receipt to the hashes of the collection files.

All 29 included papers are open access according to `corpus.yaml` (`access.is_oa`). 4 of the 29 are arXiv preprints.

Each leaf names its source paper in `provenance.source_papers` (668 of 668 leaves). 235 of the 668 quote it, or its repository README, in their `## Evidence` section. In the other 433, the gate parsed no quote span (`gate_report.json`, `strip_verbatim_similarity`, `coverage.files_without_spans`). In 425 of them the section is empty or its quotes are withheld because they could not be anchored in the source. In 8 the section holds a quote in a form the gate parser does not read.

## Related repositories

- [ASB skill collections](https://github.com/HolobiomicsLab/asb-skill-collections): the registry of every domain, the shared tooling, the governance documents, the contribution loop and the earlier metabolomics v2 tree. The current metabolomics collection (v3) is in the `asb-skills-metabolomics` repository.
- AgenticScienceBuilder: the pipeline that generated this collection. Repository follows.
- [`indicium-adapters-agentic-ai`](https://github.com/HolobiomicsLab/indicium-adapters-agentic-ai): the Indicium domain adapter for the same domain.

## Citation

Cite the collection with [`CITATION.cff`](CITATION.cff). Cite also the source paper of each skill you use: its DOI is in `provenance.source_papers` in the skill's front matter. The collection's version DOI is [10.5281/zenodo.24255476](https://doi.org/10.5281/zenodo.24255476); its concept DOI, which covers all versions, is [10.5281/zenodo.24093109](https://doi.org/10.5281/zenodo.24093109).

## Licence

Code (the search script and other scripts): Apache-2.0, see [`LICENSE`](LICENSE). Collection content (`SKILL.md` files, tool records, indexes, metadata): CC-BY-4.0, see [`LICENSING.md`](LICENSING.md). Short verbatim quotes from source papers are reproduced for attribution under quotation right. A rights holder can ask for removal through an issue.
