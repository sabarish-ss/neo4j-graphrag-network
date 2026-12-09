# AI Engineer Interview Q&A: GraphRAG & Professional Networking (LinkedIn-Style)

> **Focus:** Progressive **Question & Answer** pairs from **Basic → Intermediate → Advanced** across every subtopic of Knowledge Graphs (`Neo4j` / `Cypher`), Hybrid RAG, and Semantic Layers using a LinkedIn-style network (`Person`, `Company`, `Skill`, `Post`).

---

## Level 1: Basic (Fundamentals & Intuition)

### 1A. Vector DB vs. Knowledge Graph
**Q1. Why does a flat Vector DB fail when asked: *"Who can introduce me to a Senior ML Engineer at Acme Corp?"***  
**A:** Vector DBs embed isolated text chunks (bios, resumes) and return top-k semantic matches. They cannot traverse multi-hop edges (`Me -> KNOWS -> Mutual -> WORKS_AT -> Acme Corp`), so the mutual connection and target engineer rarely land together in `top_k` with a verified path. `Neo4j` stores relationships as first-class pointers and traverses them deterministically.

**Q2. When should you still prefer a Vector DB over `Neo4j`?**  
**A:** When the query is purely semantic and single-hop over unstructured text—e.g., *"Find posts discussing RAG latency tricks."* Vectors excel at fuzzy meaning; graphs excel at structural paths and constraints.

**Q3. What is "index-free adjacency" in `Neo4j`, and why does it matter for LinkedIn-style queries?**  
**A:** Each node directly holds pointers to its adjacent relationships in memory/disk, rather than doing a global table join (`JOIN` index scan). That makes 2-hop or 3-hop friend-of-a-friend traversal $O(k)$ in local degree instead of $O(N)$ across the whole user table.

---

### 1B. Nodes, Edges & Properties
**Q4. How do you model `Person`, `Company`, `Skill`, and `Post` in `Neo4j`?**  
**A:**
- **Nodes:** `(:Person {id, name, headline})`, `(:Company {id, name, industry})`, `(:Skill {name})`, `(:Post {id, text, created_at})`.
- **Relationships:** `(:Person)-[:KNOWS {since}]->(:Person)`, `(:Person)-[:WORKED_AT {role, start_year, end_year}]->(:Company)`, `(:Person)-[:HAS_SKILL {endorsed_count}]->(:Skill)`, `(:Person)-[:AUTHORED]->(:Post)`.

**Q5. When should something be a Node vs. a Property on a node/edge?**  
**A:** Make it a **Node** if you will traverse or group by it across many entities (e.g., `Skill`, `Company`, `Location`). Keep it a **Property** if it is descriptive metadata specific to one node or edge (e.g., `headline`, `start_year`, `endorsed_count`).

**Q6. Why put `role` and `start_year` on the `[:WORKED_AT]` relationship instead of on `Person`?**  
**A:** A person works at multiple companies over time. Storing `role`, `start_year`, and `end_year` on `[:WORKED_AT]` lets you query *"Who worked at Acme Corp as a Staff Engineer in 2024?"* without duplicating `Person` nodes.

---

### 1C. Basic `Cypher`
**Q7. Write a `Cypher` query to find all 1st-degree connections who currently work at `"Acme Corp"` and have `"Python"`.**  
**A:**
```cypher
MATCH (me:Person {name: "Sabarish"})-[:KNOWS]->(p:Person)
MATCH (p)-[w:WORKED_AT]->(c:Company {name: "Acme Corp"})
MATCH (p)-[:HAS_SKILL]->(s:Skill {name: "Python"})
WHERE w.end_year IS NULL
RETURN p.name AS connection, w.role AS current_role
```

**Q8. What is the difference between `MATCH` and `OPTIONAL MATCH` in `Cypher`?**  
**A:** `MATCH` acts like an SQL `INNER JOIN`—if any pattern fails, the entire row is dropped. `OPTIONAL MATCH` acts like a `LEFT JOIN`—it returns `null` for missing optional branches (e.g., returning a connection even if they haven't listed endorsements).

**Q9. Why should `KNOWS` queries often ignore direction `-[:KNOWS]-` vs. `-[:KNOWS]->`?**  
**A:** In `Neo4j`, every stored edge has a direction, but friendships/connections are symmetric. Using undirected syntax `(a)-[:KNOWS]-(b)` matches the connection regardless of who sent the invite.

---

## Level 2: Intermediate (Multi-Hop, Hybrid RAG & Performance)

### 2A. 2nd/3rd-Degree Warm Intros
**Q10. Write a `Cypher` query to find 2nd-degree warm-intro paths to someone at `"Acme Corp"`, excluding people you already know.**  
**A:**
```cypher
MATCH (me:Person {name: "Sabarish"})-[:KNOWS]-(mutual:Person)-[:KNOWS]-(target:Person)
MATCH (target)-[w:WORKED_AT]->(c:Company {name: "Acme Corp"})
WHERE w.end_year IS NULL
  AND me <> target
  AND NOT (me)-[:KNOWS]-(target)
RETURN mutual.name AS intro_via, target.name AS target_person, w.role AS role
LIMIT 20
```

**Q11. How do you find the shortest 1-to-3 hop referral path using `shortestPath()`?**  
**A:**
```cypher
MATCH (me:Person {name: "Sabarish"}), (target:Person {name: "Anita"})
MATCH path = shortestPath((me)-[:KNOWS*1..3]-(target))
RETURN [n IN nodes(path) | n.name] AS intro_chain, length(path) AS hops
```
*(Always bound depth like `*1..3` so traversal doesn't explode across dense hub nodes.)*

**Q12. What happens if you run an unbounded `-[:KNOWS*]-` query on a real social graph?**  
**A:** Combinatorial explosion ("supernode" problem): a single influencer with 30,000 connections causes exponential path expansion, spiking latency and memory. Always cap hops (`*1..3`), filter early, and `LIMIT` results.

---

### 2B. Hybrid RAG + GraphRAG
**Q13. How do you answer: *"Find engineers who wrote about RAG latency and can refer me to Acme Corp"*?**  
**A:** Split into two coordinated stages:
1. **Hybrid RAG (Unstructured Posts):** Run `Dense` (semantic) + `BM25` (exact terms like `"RAG"`, `"P99"`) merged via **Reciprocal Rank Fusion (`RRF`)** + Cross-Encoder Reranker (`Top-50 -> Top-5`) to get matching `Post` IDs and `author_id`s.
2. **Graph Traversal (`Neo4j`):** Pass those `author_id`s into `Cypher` to filter for `[:WORKED_AT]->(:Company {name: "Acme Corp"})` and compute the `[:KNOWS*1..2]` intro path from `me`.

**Q14. Why use `RRF` (Reciprocal Rank Fusion) instead of averaging raw Dense and BM25 scores?**  
**A:** Cosine similarity (`0..1`) and BM25 (`0..∞`) are on incompatible scales. `RRF` fuses purely by rank position ($\sum \frac{1}{k + \text{rank}_i}$, typically $k=60$), making it scale-invariant and tuning-free.

**Q15. Should you run Vector Search first or Graph Traversal first?**  
**A:** Run whichever filter is **more selective** first. If `"Acme Corp"` has only 200 engineers, filter in `Neo4j` first and run vector search only over their posts; if the topic is super rare across 10M users, run Hybrid RAG first and check paths on the top 50 authors.

---

### 2C. Indexing & Latency
**Q16. Your `Cypher` query slows down at 1M+ users. What indexes and constraints do you add?**  
**A:**
- **Uniqueness Constraints** (automatically create backed B-tree indexes): `CREATE CONSTRAINT person_id IF NOT EXISTS FOR (p:Person) REQUIRE p.id IS UNIQUE;`
- **Property Indexes** on frequent lookup keys: `Person(name)`, `Company(name)`, `Skill(name)`.
- **Vector Index** in `Neo4j` if storing `Post` embeddings directly inside the graph.

**Q17. How do you spot and fix a Cartesian product in `Cypher`?**  
**A:** Two disconnected `MATCH` clauses—e.g. `MATCH (a:Person) MATCH (b:Company)` with no shared relationship—multiply every `Person` by every `Company`. Run `PROFILE` or `EXPLAIN` to spot `CartesianProduct` operators and connect patterns with relationships or `WITH` + `WHERE`.

**Q18. How do you avoid redundant work when querying a user's extended network?**  
**A:** Use `WITH DISTINCT` between hops so duplicate paths to the same intermediate `mutual` node are collapsed before expanding the next hop.

---

## Level 3: Advanced (Architecture, Text-to-Cypher & Guardrails)

### 3A. Text-to-Cypher Hallucinations & Safety
**Q19. An LLM generates `Cypher` from user questions. How do you stop schema hallucinations (wrong labels/directions)?**  
**A:**
1. **Schema Injection:** Pass the exact node labels, relationship types, and directions (`(:Person)-[:WORKED_AT]->(:Company)`) in the prompt.
2. **Few-Shot Verified Queries (`VQR`):** Provide 3–5 canonical `Cypher` templates for common intents (warm intro, shared alumni, skill match).
3. **`EXPLAIN` Dry-Run Gate:** Run `EXPLAIN <cypher>` before execution; if `Neo4j` throws a syntax or unknown-label warning, auto-repair once with the error message.

**Q20. How do you prevent an LLM-generated `Cypher` query from deleting or mutating data?**  
**A:** Execute LLM-generated queries strictly inside a **read-only transaction** (`session.execute_read(...)`) using a **read-only Neo4j role**, and reject any query containing write keywords (`CREATE`, `MERGE`, `DELETE`, `DETACH`, `SET`, `REMOVE`) at the parser/regex gate.

---

### 3B. Entity Resolution & Deduplication
**Q21. Profiles list `"Acme"`, `"Acme Corp"`, and `"Acme Corporation"`. How do you prevent graph fragmentation?**  
**A:** Build an **Entity Resolution pipeline** before `MERGE`:
1. Normalize strings (lowercase, strip legal suffixes like `Corp`, `Inc`, `Ltd`).
2. Match against a canonical alias table or embedding similarity + fuzzy match (`Jaro-Winkler`).
3. Upsert with `MERGE (c:Company {canonical_id: $id})` and store raw variants in `c.aliases`—never `MERGE` on raw unnormalized `name`.

**Q22. How do you handle `MERGE` race conditions when ingesting profiles concurrently?**  
**A:** Always pair `MERGE` with a `UNIQUE` constraint on the lookup key (`canonical_id`) and keep `MERGE` scoped to just the identifying key (`MERGE (p:Person {id: $id}) SET p.name = $name`), rather than `MERGE` on multiple mutable properties.

---

### 3C. Semantic Layer + GraphRAG Routing
**Q23. How do you route between Hybrid RAG, `Neo4j`, and `DuckDB` + `semantic_model.yaml`?**  
**A:** Use a lightweight **Intent Router** (structured-output LLM or classifier) that maps the query to one or more tools:
- **Path / Relationship questions** (*"Who can refer me to..."*) → **`Neo4j` Cypher**.
- **Unstructured Content** (*"What did engineers post about..."*) → **Hybrid RAG (`Dense + BM25 + RRF`)**.
- **Aggregations & Metrics** (*"What is my referral reply rate by company size?"*) → **`DuckDB` + `semantic_model.yaml` (`VQR`)**.

**Q24. Why use a `semantic_model.yaml` over raw Text-to-SQL on `DuckDB`?**  
**A:** Raw Text-to-SQL invents joins, miscalculates metrics (e.g., `reply_rate`), and leaks columns. A `semantic_model.yaml` pins exact table joins, metric formulas, and **Verified Queries (`VQR`)**, guaranteeing consistent numbers.

---

### 3D. End-to-End Evaluation
**Q25. How do you evaluate a GraphRAG pipeline end-to-end?**  
**A:** Measure four layers on a golden dataset:
1. **Query Validity:** % of generated `Cypher` queries that pass `EXPLAIN` and execute without error.
2. **Retrieval / Path Precision:** Does the returned `intro_chain` or `top_5` posts match the ground-truth subgraph?
3. **Answer Faithfulness:** LLM-as-judge check that the final answer only cites people, roles, and posts actually returned by `Neo4j`/RAG (zero hallucinated connections).
4. **Cost & Latency:** Track P50/P99 latency and token spend per query, enforcing `LIMIT` and hop caps.
