# Neo4j GraphRAG & Semantic Layer (Professional Networking / LinkedIn-Style)

file :: neo4j-graphrag-pharma\README.md

> **Goal:** Hands-on project demonstrating why Knowledge Graphs (`Neo4j` + `Cypher`) solve multi-hop professional networking & referral-path queries where flat Vector DBs fail, and how `Neo4j` pairs with Hybrid RAG and a local Semantic Layer.

---

## 1. Why Knowledge Graphs (`Neo4j`) Over Flat Vector DBs
- **The Problem:** Chunked vector search retrieves isolated profile bios by semantic similarity. It breaks on **multi-hop networking & referral queries** where the answer depends on relationship paths:
  `You -> KNOWS -> Mutual -> WORKS_AT -> TargetCompany` + `HAS_SKILL`
- **Why `Neo4j` Wins:** Connections and variable-length paths (`*1..3`) are first-class citizens. Finding warm 2nd/3rd-degree intro paths or shared alumni is deterministic, auditable, and fast—no hoping that all profile chunks land in `top_k`.

---

## 2. Whiteboard `Cypher` (Multi-Hop Query)
```cypher
MATCH (me:Person {name: "Sabarish"})-[:KNOWS]->(mutual:Person)-[:KNOWS]->(target:Person)
MATCH (target)-[:WORKS_AT]->(c:Company {name: "Acme Corp"})
OPTIONAL MATCH (target)-[:HAS_SKILL]->(s:Skill {name: "GraphRAG"})
WHERE NOT (me)-[:KNOWS]->(target)
RETURN mutual.name AS warm_intro_via,
       target.name AS target_contact,
       c.name AS company,
       s.name AS shared_skill
```

---

## 3. GraphRAG + Semantic Layer Architecture
- **Unstructured Profiles & Posts (Hybrid RAG):** Structure-aware chunking + `Dense` + `BM25` + `RRF` + Cross-Encoder Reranker (`Top-50 -> Top-5`).
- **Connection & Referral Traversal (`Neo4j`):** Multi-hop `Cypher` queries for deterministic warm-intro paths, shared companies, and skill graphs.
- **Structured Outreach Analytics (Local Semantic Layer):** `DuckDB` (or `SQLite`) + a `semantic_model.yaml` + Verified Queries (`VQR`) to prevent SQL join hallucinations on response-rate / referral tables.

---

## 4. Project Build Checklist
1. [ ] Define minimal networking graph schema (`Person`, `Company`, `Skill`, `KNOWS`, `WORKS_AT`, `HAS_SKILL`).
2. [ ] Seed sample profiles & connections in `Neo4j` (**Neo4j Aura Free** or local `neo4j` Docker).
3. [ ] Write Python `neo4j` driver query + Hybrid RAG router.
4. [ ] Add `Cypher` whiteboard drills & evals.
