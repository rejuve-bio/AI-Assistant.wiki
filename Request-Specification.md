Annotation Requests
## Annotation Requests

Annotation requests convert natural-language questions into a structured format suitable for querying and visualizing the knowledge graph.

Most entity-centric biological questions are first normalized into the following structure:
```json
{
  "requests": {
    "nodes": [],
    "predicates": []
  }
}
```

Execution Variants:
General database queries (e.g. counts or statistics) are converted to Cypher and return only the final answer, without exposing the JSON structure.

RAG queries are vectorized and handled by the retrieval pipeline.

Hypothesis generation queries are routed to the hypothesis generation backend.

Galaxy-related queries are sent directly to the Galaxy server.

Only the relevant execution path is used for each query.
