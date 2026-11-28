---
name: design-data-queries
description: Use before implementing, changing, or reviewing query and data-retrieval capabilities across databases, services, SDKs, or files, especially indirect relationships, batch lookups, tenant-scoped records, full-list filtering, or repeated dependency reads. Applies without a reported performance problem. Not for general in-memory algorithms or a whole-system performance audit.
---

# Design Data Queries

## Purpose

Understand the data relationships and actual query path before choosing an implementation. Do not substitute fetching everything and matching locally for discovering how the records are related. Algorithmic cost is a general engineering responsibility; this skill develops the query-specific method, not the entire complexity policy.

## Before Implementation or Review

1. **Establish the contract.** Identify the requested result, known input keys, tenant/auth boundary, ordering, pagination, missing-record behavior, and partial-result semantics. Read the owning model and a comparable query path under applicable project rules.
2. **Trace the relationships.** Follow stored association keys and intermediate entities from the inputs to the desired records. Confirm cardinality, key uniqueness scope, and lifecycle/deletion rules; do not invent a direct foreign key or silently collapse one-to-many results into a map.
3. **Follow the real query path.** Inspect the relevant caller, service/storage adapter, DAO or external API. Verify which filters reach the data source and where tenant/auth scope is enforced. A field on a model or a generic database API does not prove that the current adapter supports filtering by it. Expand only the path needed for this task.
4. **Choose the smallest valid access path.** Prefer existing key/relationship filters and batch capabilities. Deduplicate lookup keys when semantics permit, preserve required completeness checks, and reuse fetched objects if they already satisfy the contract. Extend missing filtering in its owning layer rather than adding caller-side full scans, duplicate converters, caches, or denormalized fields. Obtain approval for changes beyond the authorized boundaries.
5. **Account for the work.** Distinguish request size `K`, relevant related records `R`, and unrelated historical population `N`. Count external calls, records scanned/read/returned, local conversion/matching, and auxiliary memory separately. A single call is not automatically constant cost; pagination that eventually fetches everything is still full retrieval. Use known lower-layer behavior, and mark unknown costs rather than guessing.
6. **Verify semantics and scope.** Check that filtering, batching, and object reuse preserve tenant/auth checks, ordering, pagination/count meaning, duplicate/missing IDs, and failure behavior. Verify query construction with the narrowest useful check. Inspect indexes and execution plans when needed for database cost claims; source-level reasoning does not establish measured latency or throughput.

## Example: Indirect Association

Suppose `Execution` stores `TriggerID`, while tenant-scoped `Workflow` stores `WorkflowID`, `TriggerID`, and permission resources. For a batch of execution IDs:

- Validate the requested executions; collect their TriggerIDs.
- Query the relevant tenant's workflows by those TriggerIDs using the established adapter path.
- Check the actual relationship cardinality and required association completeness, then authorize using the fetched workflow data.

Do not fetch every workflow to discover this relationship, add a direct WorkflowID to Execution without need, or introduce an extra Trigger fetch merely because TriggerID is the association key. A filtered query can reduce returned data without proving the database avoids scanning `N` records.

## Boundaries and Common Mistakes

- **Full retrieval is not always wrong.** Full exports, bounded small tables, or an API with no filtering may justify it. Establish the requirement or limitation; do not impose speculative indexes or redesigns.
- **A map is not query pushdown.** It can improve local matching while leaving full remote retrieval intact. Repeated indexed lookups are not necessarily better than a bounded local pass.
- **Batching is not permission to change behavior.** Empty key lists must not accidentally remove a filter; grouping must not weaken authorization, change result pagination, or hide missing records.
- **Parallelism is not reduced work.** Concurrent repeated reads may reduce elapsed time while preserving or increasing downstream load.
- **Review attribution matters.** Distinguish a new complexity regression from a pre-existing full-scan limitation. Neither dismiss the limitation as harmless nor automatically make unrelated legacy work a blocker.

## Delivery and Evaluation

Briefly identify the verified relationship/access path, material cost dependencies, preserved semantics, and unresolved evidence. No mandatory report for trivial edits, and no claim of a speedup without measurement.

Use `evals/evals.json` for implementation, review, write-cost contrast, and legitimate full-read counterexamples. General algorithms and external write amplification remain covered by the global complexity principle, not by expanding this skill into a general performance audit.
