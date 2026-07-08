---
type: listing
tags: [meta, reading-status]
created: 2026-07-05
updated: 2026-07-05
---

# Reading Status

Live listing via the **Dataview** community plugin.

- **Sources/lectures** carry `status: to-read → skimmed → digested`. The LLM sets `to-read` on ingest; you advance it as you read.
- **Concept/entity nodes** get `flagged-updated: true` whenever an ingest creates them or updates their content. Clear the flag once you've reviewed the node.

## ⚠️ Flagged nodes — new or updated since last review

```dataview
TABLE type, updated AS "Last updated"
FROM "wiki/concepts" OR "wiki/entities"
WHERE flagged-updated = true
SORT updated DESC
```

## 🔬 Projects

```dataview
TABLE status, updated AS "Last updated"
FROM "wiki/projects"
SORT status ASC, updated DESC
```

## 📥 To read

```dataview
TABLE created AS "Ingested"
FROM "wiki/sources" OR "wiki/courses"
WHERE status = "to-read"
SORT created DESC
```

## 👀 Skimmed

```dataview
TABLE updated AS "Last updated"
FROM "wiki/sources" OR "wiki/courses"
WHERE status = "skimmed"
SORT updated DESC
```

## ✅ Digested

```dataview
TABLE updated AS "Last updated"
FROM "wiki/sources" OR "wiki/courses"
WHERE status = "digested"
SORT updated DESC
```

## ❓ Missing status

```dataview
LIST
FROM "wiki/sources" OR "wiki/courses"
WHERE !status
```
