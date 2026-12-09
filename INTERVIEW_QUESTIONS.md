# AI Engineer Interview Questions: GraphRAG & Professional Networking (LinkedIn-Style)

> **Focus:** Progressive questions from **Basic → Intermediate → Advanced** testing Knowledge Graphs (`Neo4j` / `Cypher`), Hybrid RAG, and Semantic Layers using a LinkedIn-style network.

---

## Level 1: Basic (Fundamentals & Intuition)
1. **Vector DB vs. Knowledge Graph:** Why does a flat Vector DB fail when asked *"Who can introduce me to a Senior ML Engineer at Acme Corp?"* while `Neo4j` answers it deterministically?
2. **Nodes, Edges & Properties:** How would you model `Person`, `Company`, `Skill`, and `Post` in `Neo4j`? Which attributes belong on **nodes** vs. **relationships** (e.g., `role`, `start_year` on `[:WORKED_AT]`)?
3. **Basic `Cypher`:** Write a `MATCH ... WHERE ... RETURN` query to find all 1st-degree connections who currently work at `"Acme Corp"` and have the skill `"Python"`.

---

## Level 2: Intermediate (Multi-Hop, Hybrid RAG & Performance)
4. **2nd/3rd-Degree Warm Intros:** Write a `Cypher` query using variable-length paths (`*1..3`) to find the shortest warm-intro path to a target person, excluding people you already know.
5. **Hybrid RAG + GraphRAG:** When a user searches *"Find engineers who wrote about RAG latency and can refer me to Acme Corp"*, how do you combine **Dense + BM25 + RRF** (for posts/bios) with **`Neo4j` traversal** (for referral paths)?
6. **Indexing & Latency:** Your `Cypher` query slows down as the graph grows to 1M+ users. What `Neo4j` indexes/constraints do you add, and how do you avoid Cartesian products in `MATCH`?

---

## Level 3: Advanced (Architecture, Text-to-Cypher & Guardrails)
7. **Text-to-Cypher Hallucinations:** If an LLM generates `Cypher` from natural language, how do you prevent invalid relationship types, direction errors, or destructive writes (`DELETE`/`DETACH`)? *(Hint: Schema injection, read-only transactions, `EXPLAIN` dry-runs, and Verified Query templates).*
8. **Entity Resolution & Deduplication:** Two profiles list `"Acme"`, `"Acme Corp"`, and `"Acme Corporation"`. How do you resolve entities before writing to `Neo4j` so the graph doesn't fragment?
9. **Semantic Layer + GraphRAG Routing:** How do you build a router that decides whether a user's question goes to **Hybrid RAG** (unstructured posts), **Neo4j** (multi-hop paths), or **DuckDB + Semantic Model YAML** (structured outreach metrics like response rate)?
10. **Evaluation:** How do you evaluate a GraphRAG pipeline end-to-end (Cypher syntax validity, path correctness, faithfulness of the final answer, and latency/token cost)?
