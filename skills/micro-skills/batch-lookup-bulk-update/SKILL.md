---
name: batch-lookup-bulk-update
description: Look up a long list in fixed batches with delegated workers and write results back in staged bulk writes with recount and diff checks.
---

# Batch lookup and bulk update

## When to use this skill instead of wide research

- Use this skill when the job must write lookup results back into a persistent dataset in staged bulk writes across more than one batch or session.

- Use wide research instead when the job is a one off parallel lookup that returns a normalized result set and does not mutate a live dataset.

- Do not use both coordination models for the same job. Pick this skill for the bulk write job and follow its batch sequence below.

## Plan the batches

- Split the full list into fixed size batches and record the queue in a file before any lookup starts.

- Give every batch a numbered range and keep the queue as the single source of truth for what is done and what remains.

- Decide the write cadence before you start and save lookup results in the queue file instead of writing them to the live data after every batch.

- Ask the user how to handle items that cannot be found and record that choice in the queue file so later batches follow it.

- Treat the queue file as a persistent dataset record that only you update between batches. Workers never write to it directly and it is not a shared counter or flag file for parallel workers.

## Brief each lookup worker

- Use exactly one manager subagent for each batch and do not fan out multiple sibling root level subagents.

- Tell the manager to assign one worker per input and to keep each worker scoped to its own item and keep coordination in the workflow.

- Tell the manager to return one itemized row per item with the evidence it used and the exact fields it found.

- Tell the manager to instruct workers to match on distinguishing fields as well as the title and to treat same title items with different performers or editions as different items.

- Tell the manager to instruct workers to mark an item as not found only after trying more than one search phrase and to keep the phrases it tried in its row.

- Tell the manager to recount its own itemized rows before it reports a total and to report the total only from that recount.

## Recount before you report

- Recount every delegated report against its itemized rows yourself and check that every number in the range appears exactly once.

- Cross check any item that appears in a report total but not in the itemized rows and resolve it before you tell the user the result.

- Compare each new cumulative total with the previous cumulative total and the size of the latest batch and correct the cumulative total when the numbers disagree.

- Report the corrected total and name the item or the count you corrected so the user sees what changed.

## Apply the results in bulk

- Hold several batches of results and apply them in one bulk write instead of rewriting the full data set after every batch.

- Write only the fields the lookup verified and leave every other field untouched.

- Verify the bulk write with a diff that lists the rows changed and checks that the total count and the total amount are unchanged.

- Reject any write that changes a row outside the plan or that carries a garbled title and fix the source rows before you try again.

- Report the number of rows changed, the number skipped with the reason for each skip, and the diff result for every bulk write.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Stop after the pilot batch and check the hit rate and the pace before you commit to the full list.

- Split a batch that mixes very different kinds of items so each batch has one kind of lookup and one set of fields.

- Keep a separate list of items that need a second search angle and recheck that list after the queue finishes instead of forcing a match during the main run.
