# Memory Poisoning in Multi-Agent LLM Systems

memory poisoning in multi-agent llm systems: systematic review papers
private, please don't share.

folders
1_included: the 49 included papers, named by their reference number in the paper.
2_excluded_at_full_text: papers read in full and excluded, by reason code.
index.xlsx: every record found (2,291), with link, decision and reason. filter the decision column.

reason codes
e1 not about llm agents
e2 no stored and reused memory
e3 model or training data poisoning
e4 retrieval poisoning without agents
e5 memory privacy only
e6 only one llm agent
e7 no original experiments
e8 outside date or language
e9 duplicate

search (november 2026, title and abstract, years 2023 to 2026)
three term blocks joined by and:
a: agent, agents, agentic, "multi-agent"
b: memory, memories, "knowledge base", "shared state", "retrieval-augmented", rag, "chat history", "chat histories"
c: poison*, inject*, contamina*, infect*, propagat*, worm*, "self-replicating", "self-propagating"

arxiv (arxiv.org advanced search, computer science incl. cross-lists, submitted 2023-01-01 to 2026-12-31)
row 1: agent OR agents OR agentic OR "multi-agent"
row 2: memory OR memories OR "knowledge base" OR "shared state" OR "retrieval-augmented" OR RAG OR "chat history" OR "chat histories"
row 3: poison* OR inject* OR contamina* OR infect* OR propagat* OR worm* OR "self-replicating" OR "self-propagating"
run once with all rows on abstract, once on title, merge. we got 700.

ieee xplore (command search, publication year 2023 to 2026). we got 201.
("Abstract":agent OR "Document Title":agent OR "Abstract":agents OR "Document Title":agents OR "Abstract":agentic OR "Document Title":agentic OR "Abstract":multi-agent OR "Document Title":multi-agent) AND ("Abstract":memory OR "Document Title":memory OR "Abstract":memories OR "Document Title":memories OR "Abstract":"knowledge base" OR "Document Title":"knowledge base" OR "Abstract":"shared state" OR "Document Title":"shared state" OR "Abstract":retrieval-augmented OR "Document Title":retrieval-augmented OR "Abstract":RAG OR "Document Title":RAG OR "Abstract":"chat history" OR "Document Title":"chat history" OR "Abstract":"chat histories" OR "Document Title":"chat histories") AND ("Abstract":poison* OR "Document Title":poison* OR "Abstract":inject* OR "Document Title":inject* OR "Abstract":contamina* OR "Document Title":contamina* OR "Abstract":infect* OR "Document Title":infect* OR "Abstract":propagat* OR "Document Title":propagat* OR "Abstract":worm* OR "Document Title":worm* OR "Abstract":self-replicating OR "Document Title":self-replicating OR "Abstract":self-propagating OR "Document Title":self-propagating)

acm digital library (advanced search, acm full-text collection + acm guide, 2023-01-01 to 2026-12-31). we got 139.
(Title:(agent OR agents OR agentic OR multi-agent) OR Abstract:(agent OR agents OR agentic OR multi-agent)) AND (Title:(memory OR memories OR "knowledge base" OR "shared state" OR retrieval-augmented OR RAG OR "chat history" OR "chat histories") OR Abstract:(memory OR memories OR "knowledge base" OR "shared state" OR retrieval-augmented OR RAG OR "chat history" OR "chat histories")) AND (Title:(poison* OR inject* OR contamina* OR infect* OR propagat* OR worm* OR self-replicating OR self-propagating) OR Abstract:(poison* OR inject* OR contamina* OR infect* OR propagat* OR worm* OR self-replicating OR self-propagating))

semantic scholar (api paper/search/bulk, year=2023-2026). we got 1,782.
(agent | agents | agentic | "multi-agent") + (memory | memories | "knowledge base" | "shared state" | "retrieval-augmented" | RAG | "chat history" | "chat histories") + (poison* | inject* | contamina* | infect* | propagat* | worm* | "self-replicating" | "self-propagating")
then we dropped records whose field of study was listed but not computer science (455).

after that
972 duplicates removed, 1,395 screened, 49 included (39 from databases, 10 from citation searching).
counts can shift a little if you rerun today, since new papers keep getting added.
