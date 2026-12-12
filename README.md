# Codex Net Index

Codex Net Index is the **memory layer of Codex‑Net**.

It stores structured knowledge about:

- research threads
- repositories
- codex entries
- governance decisions
- AVOT assignments
- ontology definitions

This repository contains **no runtime logic**.  
It acts as the persistent knowledge graph for the Codex ecosystem.

## Structure

threads/ – Research and development threads  
repos/ – Profiles describing each repository  
codex/ – Canonical knowledge entries  
decisions/ – Governance decisions produced by the Council Engine  
relationships/ – Cross-links between threads, repos, and codex entries  
ontology/ – Domain definitions and signal taxonomy  
avot-links/ – Assignments linking AVOT roles to threads and repos

## Repository Identity and Evidence

Repository profiles and declared relationship records may use historical logical identifiers, such as `avot-engine-core`. Generated graph nodes may instead use repository names recorded in trace events, such as `sovereign-codex/AVOT-engine`.

These represent distinct evidence contexts. Similar names do not independently establish identity equivalence.

Preserve historical identifiers and treat unresolved mappings as requiring separately reviewed evidence.

Evidence: [declared relationships](https://github.com/sovereign-codex/Codex-net-index/blob/e28d50595bf3767fb3fe5a82d2ca050fa4f9da6f/relationships/repo_codex_links.yaml), [historical AVOT profile](https://github.com/sovereign-codex/Codex-net-index/blob/e28d50595bf3767fb3fe5a82d2ca050fa4f9da6f/repos/repo_avot_engine_core.yaml), [generated system graph](https://github.com/sovereign-codex/Codex-net-index/blob/e28d50595bf3767fb3fe5a82d2ca050fa4f9da6f/data/system-graph.json), and [graph ingestion logic](https://github.com/sovereign-codex/Codex-net-index/blob/e28d50595bf3767fb3fe5a82d2ca050fa4f9da6f/scripts/build_graph_ingestion.py#L158-L169).

Reviewed contribution: [Issue #2](https://github.com/sovereign-codex/Codex-net-index/issues/2).
