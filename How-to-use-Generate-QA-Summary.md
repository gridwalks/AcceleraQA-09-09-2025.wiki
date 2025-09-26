# # # How to use Generate QA Summary
Open the RAG Configuration screen and locate the embedded SummaryRequestPanel, which provides document selection, mode controls, retrieval filters, an editable content area, and an output dashboard in one place.

Pick a source document from the dropdown; the panel downloads it through ragService, decodes the payload into text, and surfaces any extraction warnings so you know whether further cleanup is required.

Tune the summary request by choosing a Role, Focus lens, and Detail level, and (optionally) add query emphasis, tag filters, or section filters to steer retrieval toward the evidence you care about.

Review or edit the document text in the textarea—handy for quick tweaks before regenerating—and then press Generate summary. The button locks while the pipeline runs, and a status banner shows whether the system is retrieving context or ready for another run.

When the request returns, inspect the guarded output: the markdown-style summary, citation list with page/section anchors, latency and coverage metrics, guardrail verdicts, and step-by-step diagnostics. You can copy the summary to the clipboard or reset the state to start over.

# What happens under the hood

Clicking Generate summary calls requestSummary from useSummaryPipeline, which validates the document, normalizes mode/query/filter inputs, merges telemetry metadata, and invokes the summaryPipelineService client.

The service assembles the payload (including deterministic document IDs and chunking preferences), attaches the user's auth token and ID, and POSTs to the Netlify summary-pipeline function.

The Netlify handler normalizes the document, applies adaptive chunking, builds a lightweight search index, performs hybrid retrieval guided by the chosen role/lens, and then runs the orchestration passes to extract, abstract, and cite salient sentences.

Guardrails check citation density, empty output, and basic PII patterns before the result is persisted (with IDs, confidence, and guardrail metadata) and returned alongside diagnostics and latency stats.

The hook caches the summary, diagnostics, and metrics so the UI can render the dashboard and allow follow-up actions without re-querying the pipeline.

Interpreting results & next steps
Use the diagnostics list to trace each pipeline stage (ingest, preprocess, retrieve, orchestrate, guardrails, persist) if the output looks off, adjusting filters or mode parameters as needed.

Refer to the frontend integration guide for extension tips (reusing the hook elsewhere, handling automated refreshes, or troubleshooting garbled binaries, auth errors, and missing citations).