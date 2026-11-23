# Memory Poisoning in Multi-Agent LLM Systems

Full-text papers for our systematic review.

> **Private. Please don't share.**

## What's here

| Path | Contents |
|---|---|
| `1_included/` | The **49 included papers**, named by their reference number in the paper, e.g. `[02] MAPLE-Guard (R0758).pdf` |
| `2_excluded_at_full_text/` | **182 papers** read in full and excluded, one folder per reason code |
| `index.xlsx` | **Every record found (2,291)** with its link, decision and reason. Filter the decision column. |

## Exclusion reason codes

| Code | Reason | Excluded at full text |
|---|---|---|
| `e1` | Not about LLM agents | 14 |
| `e2` | No stored and reused memory | 22 |
| `e3` | Model or training-data poisoning | – |
| `e4` | Retrieval poisoning without agents | 8 |
| `e5` | Memory privacy only | 3 |
| `e6` | Only one LLM agent | 122 |
| `e7` | No original experiments | 13 |
| `e8` | Outside date range or language | – |
| `e9` | Duplicate | – |

## How the search worked

- **When:** November 2026
- **Where:** title and abstract
- **Years:** 2023 to 2026

Every query joins three term blocks with **AND**:

| Block | Terms |
|---|---|
| **A: agents** | agent, agents, agentic, "multi-agent" |
| **B: memory** | memory, memories, "knowledge base", "shared state", "retrieval-augmented", RAG, "chat history", "chat histories" |
| **C: poisoning** | poison\*, inject\*, contamina\*, infect\*, propagat\*, worm\*, "self-replicating", "self-propagating" |

### Results per database

| Database | Records |
|---|---|
| arXiv | 700 |
| IEEE Xplore | 201 |
| ACM Digital Library | 139 |
| Semantic Scholar | 1,782 |

### From search to included papers

| Step | Count |
|---|---|
| Duplicates removed | 972 |
| Records screened | 1,395 |
| **Included** | **49** (39 from databases + 10 from citation searching) |

Counts can shift a little if you rerun the searches today, since new papers keep getting added.

## Exact search strings

<details>
<summary><b>arXiv</b> (arxiv.org advanced search)</summary>

Computer science including cross-lists, submitted 2023-01-01 to 2026-12-31. Run once with all rows on **abstract**, once on **title**, then merge.

```
Row 1: agent OR agents OR agentic OR "multi-agent"
Row 2: memory OR memories OR "knowledge base" OR "shared state" OR "retrieval-augmented" OR RAG OR "chat history" OR "chat histories"
Row 3: poison* OR inject* OR contamina* OR infect* OR propagat* OR worm* OR "self-replicating" OR "self-propagating"
```
</details>

<details>
<summary><b>IEEE Xplore</b> (command search)</summary>

Publication year 2023 to 2026.

```
("Abstract":agent OR "Document Title":agent OR "Abstract":agents OR "Document Title":agents OR "Abstract":agentic OR "Document Title":agentic OR "Abstract":multi-agent OR "Document Title":multi-agent)
AND
("Abstract":memory OR "Document Title":memory OR "Abstract":memories OR "Document Title":memories OR "Abstract":"knowledge base" OR "Document Title":"knowledge base" OR "Abstract":"shared state" OR "Document Title":"shared state" OR "Abstract":retrieval-augmented OR "Document Title":retrieval-augmented OR "Abstract":RAG OR "Document Title":RAG OR "Abstract":"chat history" OR "Document Title":"chat history" OR "Abstract":"chat histories" OR "Document Title":"chat histories")
AND
("Abstract":poison* OR "Document Title":poison* OR "Abstract":inject* OR "Document Title":inject* OR "Abstract":contamina* OR "Document Title":contamina* OR "Abstract":infect* OR "Document Title":infect* OR "Abstract":propagat* OR "Document Title":propagat* OR "Abstract":worm* OR "Document Title":worm* OR "Abstract":self-replicating OR "Document Title":self-replicating OR "Abstract":self-propagating OR "Document Title":self-propagating)
```
</details>

<details>
<summary><b>ACM Digital Library</b> (advanced search)</summary>

ACM Full-Text Collection + ACM Guide, 2023-01-01 to 2026-12-31.

```
(Title:(agent OR agents OR agentic OR multi-agent) OR Abstract:(agent OR agents OR agentic OR multi-agent))
AND
(Title:(memory OR memories OR "knowledge base" OR "shared state" OR retrieval-augmented OR RAG OR "chat history" OR "chat histories") OR Abstract:(memory OR memories OR "knowledge base" OR "shared state" OR retrieval-augmented OR RAG OR "chat history" OR "chat histories"))
AND
(Title:(poison* OR inject* OR contamina* OR infect* OR propagat* OR worm* OR self-replicating OR self-propagating) OR Abstract:(poison* OR inject* OR contamina* OR infect* OR propagat* OR worm* OR self-replicating OR self-propagating))
```
</details>

<details>
<summary><b>Semantic Scholar</b> (API <code>paper/search/bulk</code>)</summary>

`year=2023-2026`. Afterwards we dropped records whose field of study was listed but wasn't computer science (455 records).

```
(agent | agents | agentic | "multi-agent") + (memory | memories | "knowledge base" | "shared state" | "retrieval-augmented" | RAG | "chat history" | "chat histories") + (poison* | inject* | contamina* | infect* | propagat* | worm* | "self-replicating" | "self-propagating")
```
</details>
