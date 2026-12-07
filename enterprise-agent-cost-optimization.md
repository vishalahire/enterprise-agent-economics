# Cost engineering for enterprise AI agents

*Working draft · 7 December 2026*

## Executive summary

For enterprise agents, the most useful cost metric is **fully loaded cost per successful business outcome**. A cheaper model call can make an agent more expensive if it increases retries, escalations, tool calls, or human rework. Measure model calls, tool executions, downstream operations, and verified completion together.

The first pilot should target a bounded custom workflow with measurable quality, such as a supply-chain case-fill investigation. Start by replacing predictable model-mediated steps with typed orchestration, reducing the evidence passed to the model, and exposing only relevant tools. Next, test task-level model routing and cache reuse. Evaluate self-hosting against comparable managed inference only after measuring production-shaped throughput and demand. In parallel, institute business-unit showback across custom agents and managed platforms using the usage detail each surface exposes.

Unilever’s public role descriptions show how a CPG peer is defining ownership for agent spend, while General Mills, P&G, PepsiCo and Nestlé illustrate how to tie the economics to a workflow or shared platform. The sector examples below distinguish operating-model plans, deployment disclosures and business outcomes. [Unilever FinOps role][unilever-finops]

A pilot should earn production funding by passing separate quality, risk, and economic gates. Include evaluation and telemetry before comparing options, and reconcile low-code consumption against a production-shaped run rather than extrapolating from maker-seat or demo pricing.

## 1. What industry examples tell us

| Evidence | Observed practice | Enterprise implication |
| --- | --- | --- |
| Uber’s GenAI Gateway, production engineering write-up | Central access to external and internal models through a shared gateway. | Meter model usage and apply common access policy at one boundary. Keep outcome and workflow telemetry in the application. [Uber Engineering][uber] |
| Anthropic’s multi-agent research system, production engineering write-up | Anthropic reported agents using about 4× the tokens of chat interactions and its multi-agent systems about 15×, based on its own usage data. | Give parallel research branches a shared budget. Reserve multi-agent execution for work where independent evidence gathering materially improves results. [Anthropic Engineering][research] |
| Anthropic tool search and programmatic tool calling, vendor documentation and benchmarks | Search exposes a small relevant subset of the catalog. Programmatic tool calling can filter intermediate results outside model context. Anthropic reports 24% fewer input tokens on two agentic search benchmarks with dynamic filtering. | Evaluate deferred tool discovery and deterministic composition separately. The benchmark describes an input-token change under a specific configuration. [Tool search][toolsearch] · [Programmatic calls][programmatic] |
| RouteLLM, research benchmark and implementation | A learned router selects between two model tiers. The authors report up to 85% savings at 95% of GPT-4 performance on benchmarks such as MT-Bench. | Recalibrate on internal workflows and inspect tool selection, grounding, and tails. Use the result to justify an experiment rather than a savings forecast. [RouteLLM][routellm] |
| Intercom Fin, commercial pricing | The vendor markets an outcome-priced agent. | Define exactly what counts as a billable or successful outcome, including the handling of handoffs, reopened tickets, and repeat contacts. A vendor price is a commercial example and does not reveal inference cost. [Intercom pricing][intercom] |
| OpenAI customer-support cookbook, implementation example | Compare model tiers against evals, separate stable prompt prefixes from live data, and move QA or tagging off the synchronous path. | Use as a practical experiment template. Moving work off the critical path reduces user latency, and batching or sampling that work can also reduce cost. [OpenAI Cookbook][cookbook] |

AWS and Accenture also report combined deployment results, including an 85% decline in monthly token cost at an unnamed enterprise that introduced tiering, caching and batch processing together. The case identifies neither a CPG client nor the contribution of each change. Use it as a cross-industry example of a bundled intervention. [AWS and Accenture][aws-accenture]

These sources describe different workloads, billing models, and denominators. Public quantitative claims are useful for designing experiments. The pilot must establish its own baseline and comparable outcome definitions.

### Gartner’s forecasts and the decision to fund a pilot

| Gartner publication | Finding | How to use it |
| --- | --- | --- |
| July 2024 GenAI forecast | Gartner forecast that at least 30% of GenAI projects would be abandoned after proof of concept by the end of 2025. It cited poor data quality, inadequate risk controls, rising costs, and unclear business value. | This is a historical forecast. The cited release does not establish the realized 2025 abandonment rate. Test data readiness and measurable value before committing to rollout. [Gartner 2024][gartner-genai] |
| June 2025 agentic AI forecast | Gartner forecast cancellation of over 40% of agentic AI projects by the end of 2027, citing rising costs, unclear value, and inadequate risk controls. | This forecast covers a different population and period. It provides no estimate of the share attributable to cost alone. Model the cost of increased autonomy and broader deployment. [Gartner 2025][gartner-agentic] |
| Gartner’s 2026 reliability guidance | Gartner emphasizes reliability and accountability as preconditions for greater autonomy. | Start with an observable, bounded decision and explicit human ownership. Increase autonomy only after production evidence supports it. [Gartner 2026][gartner-reliability] |

**Use a baseline, a ceiling and a stop decision.** Compare against the current human or rules-based process and a simpler AI workflow. Define a successful outcome and agree with Finance on which time savings can be realized, which represent capacity released, and which downstream benefits can be verified. Before expanding a POC, require representative data, a cost per accepted outcome within an agreed ceiling at normal and peak volumes, a quality floor by task tier, and tested controls for permissions, approval and recovery. If quality is acceptable but economics miss the ceiling, narrow the eligible workload or redesign the expensive step. If the resulting workflow still cannot justify its run cost and fixed investment, stop. Treat missing cost or quality evidence as a reason to extend a bounded experiment with a specific decision date.

## 2. CPG and FMCG evidence

The clearest public evidence on **how a CPG company intends to manage agent spend** comes from Unilever's November 2026 role descriptions. Other disclosures document platforms, workflows and business outcomes. The sources reviewed supply no comparable CPG benchmarks for inference cost per successful run, savings from caching or routing, or the economics of serving open-weight models.

| Company and evidence | What the source discloses | What another CPG enterprise can apply |
| --- | --- | --- |
| **Unilever · official hiring disclosures** | The Agentic FinOps role calls for budgeting, forecasting, showback and chargeback, cost allocation, and unit costs by run, task or outcome across GPU, tokens, SaaS and other providers. The Agent Catalogue role pairs token and model optimization with reuse and governance of agents and skills. These are stated responsibilities. The postings provide no rollout status or achieved savings. [FinOps role][unilever-finops] · [Catalogue role][unilever-catalogue] | Give finance and platform engineering distinct owners for spend allocation and technical efficiency. Register the business owner, approved model tier, budget, and reusable tools for each workflow. |
| **PepsiCo · company announcement** | Its April 2026 Google Cloud announcement describes a multiyear collaboration using Gemini Enterprise Agent Platform across operations and the value chain. It describes intended cost efficiency and workforce productivity without quantifying agent execution cost. [PepsiCo announcement][pepsico] | Put managed-platform charges and custom-agent spend in the same business-unit view. Keep the billing units each platform provides and compare equivalent business outcomes. |
| **Procter & Gamble · investor-day company disclosure** | P&G describes an AI Factory that centralizes development, testing and scaling around shared data, reusable technology and built-in security. It gives an example of how to organize delivery at scale. [P&G AI Factory][pg-factory] | Reuse centrally maintained tools, evaluation data and deployment patterns. Track duplication avoided and adoption separately from the per-run cost of serving an agent. |
| **General Mills · Palantir customer impact study** | The End-to-End Logistics Flow system uses network constraints, capacity and costs to identify actions on orders. Palantir reports that human reviewers accept over 70% of recommendations and cites about $40,000 per day in logistics savings. These are provider-reported supply-chain outcomes. [Palantir impact study][gmi-elf] | Track cost per accepted investigation or recommendation alongside acceptance, actual execution, and verified logistics value. Keep the cost of running the system and the value of its recommendations in separate entries. |
| **Nestlé USA · company account** | Nestlé describes NesGPT for employee productivity and a separate product-ideation tool that combines inputs from more than 20 brands with market trends. [Nestlé USA][nestle-genai] | Give shared assistants and specialized workflows different success measures. For ideation, measure cost per concept advanced for review and include analyst effort. Reuse approved brand inputs where version and permissions permit. |
| **Vxceed · AWS case study of a CPG solution provider** | Vxceed uses Lambda and Step Functions to coordinate Amazon Bedrock agent workflows that turn outlet-level signals into field insights. The published impact measures concern retail execution and commercial outcomes. [AWS case study][vxceed] | Aggregate and deduplicate routine store/SKU signals before inference. Send an exception or a territory-level evidence packet for synthesis. Measure downstream reads and cost per accepted field intervention. |

### How to apply this in CPG

| Workflow | First cost experiment | Unit to track |
| --- | --- | --- |
| Case-fill and shortage investigation | Compute deltas once per planning snapshot, group related exceptions across SKUs and locations, and use a reasoning model when evidence conflicts or the cause is unclear. Compare with the current graph on the same cases. | Cost per accepted investigation, evidence fidelity, and analyst rework |
| Retail execution and promotions | Ingest store/SKU observations in bulk. Apply rules for common out-of-stock and display exceptions. Synthesize one field brief per territory or material event, with freshness tied to the feed and promotion window. | Cost per confirmed actionable exception, duplicate recommendations, and freshness |
| Product and brand knowledge | Use a compact model for grounded routine Q&A and approved, versioned documents for retrieval. Test exact caching for repeated queries scoped by brand, market, and permissions. Escalate when requirements or evidence differ across markets. | Cost per correctly resolved query, citation fidelity, and stale-answer rate |

**Budget for seasonality.** Forecast spend by brand, market and workflow using normal and peak volumes. In a promotion-heavy week, both exception volume and the share of cases that need deeper reasoning may rise. Replay a peak week before committing serving capacity. Attribute reserved capacity, managed-platform entitlements and variable tool costs separately so a quiet-month average does not obscure peak costs or unused commitments.

## 3. Build the cost model around the run

Use two views to answer different questions. **Marginal run cost** guides engineering decisions and includes usage-driven model, tool, retrieval, data, and compute costs. **Fully loaded cost** adds allocated licenses, shared infrastructure, reserved capacity, and operating costs. Maintain an additional business view including human review or rework where material. Avoid adding estimated GPU cost a second time when the managed inference charge already contains it.

For a cohort and time window:

```text
Cost per successful outcome =
  (all attempts + paid tools/data + incremental compute + allocated shared cost)
  / distinct outcomes that meet the success definition
```

Use monetary amounts in the numerator. Include spend from retries, cancelled runs, child agents, and failed attempts. Count one successful outcome per business task, even if multiple runs contributed. Define acceptance up front. For an RCA investigation, a successful outcome might require a correct KPI discrepancy, grounded drivers, and auditable evidence. Report cost per attempted run alongside this metric so changes in task mix and evaluation coverage remain visible.

| What to measure | Why |
| --- | --- |
| Model calls per run, uncached input, cache-read input, cache-write input, output, and reasoning usage when available | Explains replay, cache benefit, and expensive generation. Preserve provider-native categories and normalize without double counting nested fields. |
| Tool calls per run, upstream operations per tool, rows or bytes returned, tool-result tokens reinserted, retries | Identifies where an MCP call hides expensive fan-out, serialization, or repeated input tokens. |
| p50 and p95 cost and latency by intent and complexity, plus timeout and budget-stop rate | Averages can hide runaway runs and regressions on hard cases. |
| Verified task success, citation or evidence fidelity, escalation, reopen/rework | Tests whether savings survive downstream business costs. |
| Effective price per model and service tier, fixed spend, allocation coverage, and invoice variance | Separates architecture improvements from discounts and identifies unallocated spend. |

**Instrumentation design.** Carry a business task ID and run correlation ID across the orchestrator, model gateway, MCP client/server, and delegated agents. Emit step and attempt IDs, workflow and prompt versions, route, environment, owner/cost center, model revision, provider usage, provider request ID, cost estimate, and completion status. Persist rates with effective dates and store billed costs separately from estimates. Use stable execution IDs when resuming a graph and deduplicate telemetry exports without collapsing genuinely billed retries. Keep run-level IDs in traces or the usage ledger rather than high-cardinality metric tags. Capture usage counters and identifiers by default and apply access and retention policies to any captured content. OpenTelemetry’s GenAI conventions provide a starting point for token fields. [OpenTelemetry attributes][otel]

### Hidden costs to budget from the first pilot

| Cost pool | What to count | How to control and allocate it |
| --- | --- | --- |
| Evaluation dataset and human review | Gold-set construction, labeling, adjudication, refresh, expert review, and unfavorable outcomes investigated. | Allocate setup to the project and recurring review to the workflow. Budget for difficult examples and risk-sensitive segments. |
| Offline regression, shadow traffic and judges | Candidate and baseline replays, repeats, model-judge tokens, tools invoked by replay, evaluation platform fees and CI compute. Price shadow runs separately. | Gate on deterministic checks first. Use paired comparisons, change-triggered suites, and a broader scheduled regression set. Calibrate judges against human labels and version judge prompts and models. [OpenAI eval guidance][eval-guide] |
| Online quality monitoring | Judge calls on sampled traffic, escalated human audits, delayed feedback joins and post-release incident analysis. | Sample across intent and risk. Score only relevant observations when possible. Record sample coverage and keep judge consumption separately visible even if it uses the same provider invoice. [Langfuse judge guidance][judge] |
| Observability and tracing | Billed spans or events, logs and metrics, collector/export compute, storage and retention, payload volume and redaction. Confirm what each tool bills and what it includes. | Keep a lightweight unsampled usage ledger for billing and aggregate outcomes. Sample rich traces separately by risk, failures and spend. Budget for retained errors, duplicate exports and storage. Restrict prompt and tool payload capture. [Datadog pricing][dd-price] · [Langfuse pricing][lf-price] |
| Data, integrations and ongoing operations | Embedding refresh, indexed copies, warehouse scans, MCP connectors or premium API calls, identity integration, egress, support, release reviews and on-call. | Tag dependencies and maintain a recurring support budget. Distinguish production, nonproduction and shared services. Count costs once and reconcile estimates to invoices. |

**Forecast from volumes.** Offline agent executions scale with test cases × variants × repetitions × releases. Judge calls scale with evaluated runs × judge criteria × judging repetitions, plus any judge tool use. Trace spend depends on billable event volume and retention as defined by the vendor. For illustration, 100,000 production runs at $0.04 cost $4,000. An offline suite with 500 cases, two variants, two repeats and four monthly releases adds 8,000 runs. At $0.04 per replay plus $0.01 for judging each replay, that is $400. Judging 10% of live runs at two $0.01 checks adds $200. If tracing costs $300 and reviews take 20 hours at $50/hour, the monthly total is $5,900 before other shared costs. At 90,000 verified outcomes, that is about $0.066 per outcome versus $0.044 using live run cost alone. These inputs are hypothetical, and review labor belongs in whichever business cost view the team uses consistently.

## 4. Reduce work at the agent and MCP boundaries

### Eliminate avoidable model turns

- Use ordinary code for intent paths that already have a reliable signal, SQL for KPI math, typed validation and joins in the service layer, and a model for interpreting ambiguous evidence or composing an explanation.
- Where the plan is known, execute independent reads in bounded parallel and assemble one compact evidence packet for synthesis. Parallelism reduces waiting. It reduces spend only if it also avoids model turns, duplicate reads, replay, or paid operations.
- Keep a typed state with the objective, time window, entity identifiers, findings, evidence references, and open questions. Use compact state plus a bounded recent window on subsequent turns. Retain the evidence outside the prompt so later steps can reopen it when needed.
- Cap iterations, output length, retries, fan-out, and model reasoning effort where supported. Use schema checks and deterministic verification before adding a critic model. When the run exhausts its budget, return a grounded partial result or route to an explicit escalation path.

### Treat MCP discovery, execution, and downstream work separately

MCP supplies standard discovery and invocation primitives. A host can paginate discovery, validate tool outputs, and choose which definitions enter model context. Exposing an API through MCP still leaves the orchestration and cost policy to the application and platform. [MCP tools specification][mcp]

| Cost surface | Design choice | Check |
| --- | --- | --- |
| Large tool catalog | Filter registry entries by authorization and task domain, then load a small stable tool bundle or search descriptions on demand. Cache catalog metadata by configuration/version and refresh on changes, with authorization still enforced on calls. | Compare schema tokens, correct tool recall, and extra discovery calls. |
| Tool-by-tool reasoning | Put a stable sequence behind a typed composite tool or deterministic graph node. Bulk look up IDs when the source supports it. Use server-side filtering, aggregation, pagination, and output projections. | Measure client calls and downstream operations separately. A wrapper may reduce client calls while leaving backend fan-out unchanged. |
| Large responses | Return typed summaries, units, data freshness, evidence IDs, and continuation tokens. Fetch supporting detail on explicit demand. Keep enough provenance to verify calculations and citations. | Compare tool-result tokens, evidence recall, and cost of follow-up requests. |
| Duplicate reads and actions | Coalesce identical in-flight reads, apply scoped caches where freshness allows, and enforce per-source concurrency. For writes, use preconditions and idempotency keys where supported and handle ambiguous completion explicitly. | Track deduplicated reads, stale hits, timeout recovery, and write correctness. |
| Agents used as tools or workers | Propagate run and parent IDs, deadline, budget and cancellation through agreed application contracts. Use a fixed response schema and return compact results with references. | Attribute delegated retries, avoid recursive fan-out, and count costs once at the chargeable operation. |

Anthropic illustrates another option for less predictable multi-tool flows. Its Google Drive-to-Salesforce example moved intermediate document content through a code environment and reduced illustrative context usage from 150,000 to about 2,000 tokens. Benchmark this against typed orchestration, and account for sandbox compute and tool access controls if using generated code to compose calls. [Code execution with MCP][mcp-execution]

Use the existing API directly inside a custom agent when the integration already fits the workflow and reuse is local. Put shared, discoverable capabilities behind MCP when they serve multiple authorized hosts. The same implementation can support both entry points. Treat cost and execution metadata as registry or runtime policy, alongside the versioned input/output contract.

### Route by task and risk

| Task | First test | Escalation signal |
| --- | --- | --- |
| Intent with explicit route, KPI arithmetic, constraints, policy predicates | Rules, SQL, or application code | Missing or ambiguous input |
| Intent classification, entity extraction, document tagging | Compact classifier, embedding router, or small model with schema validation | Low calibrated confidence, unknown intent, failed validation |
| Simple, cited explanation over compact evidence | Small or medium model with a bounded output | Missing citations, contradictory sources, complex multi-step intent |
| Root-cause synthesis and ambiguous policy decisions | Strong reasoning model with an explicit evidence budget | Missing essential data or a decision requiring human judgment |
| Scheduled enrichment, replay evaluations, QA sampling | Asynchronous queue and eligible batch tier | Interactive freshness requirement or unsupported batch operation |

A **router** chooses a path before execution. A **cascade** pays for an initial answer, evaluates it, and escalates some traffic. Model the expected full path. For an illustrative cascade with a $0.02 initial model, $0.005 validation, and an additional $0.10 on escalation, mean spend is $0.025 + $0.10 × escalation rate. It is below a $0.10 direct strong-model baseline only when fewer than 75% escalate, assuming equal downstream costs and quality. Compare p95 latency and false acceptance as well. Prefer explicit routing signals over a separate model decision on each step. If a task is repetitive and well labeled, consider distillation or fine-tuning only after estimating training, evaluation, refresh, and serving costs.

### Match each cache to the resource it saves

| Cache | Reuses | Boundary to enforce |
| --- | --- | --- |
| Provider prompt prefix or self-hosted KV cache | Prefill compute and, on eligible API SKUs, billed input cost. Generation still runs. | Put stable instructions and schemas before volatile context. Measure realized cache reads and account for writes, storage, TTL, model, and serving tier. [OpenAI prompt caching][openai-cache] · [Google Cloud context caching][vertex-cache] |
| Exact tool/query or retrieval cache | Backend operations, query scans, or retrieval latency | Key on canonical parameters, authorization scope, data/policy version, and freshness. Apply reliable invalidation for live facts. |
| Exact response cache | The covered model and tool execution | Require equivalent inputs, permissions, source versions, and valid freshness. Version the response contract. |
| Semantic answer cache | Execution for semantically equivalent requests | Begin with versioned, read-only FAQs. Test near-miss intents and cross-user scope leakage. Skip ambiguous or volatile decisions and actions. |

Compact context structurally before applying lossy compression. Remove duplicated history, unused fields, verbose tool errors, and irrelevant chunks. Test top-k or evidence token budgets against recall on difficult tasks. Preserve identifiers, units, negation, amounts, and citations. Consider LLMLingua for remaining long descriptive content and measure its compute overhead, faithfulness, and impact on prefix reuse. [LLMLingua][lingua]

## 5. Managed inference, provisioned throughput, and open weights

| Option | Best initial fit | Compare |
| --- | --- | --- |
| Managed on demand | Bursty or uncertain use, premium reasoning, rapid model changes | Effective prices including cache and reasoning, limits, p95 latency, and availability by region. |
| Managed batch | Evaluation, indexing, enrichment, or scheduled documents | Eligibility, turnaround, expiration or retry behavior, end-to-end cost and freshness. |
| Managed provisioned capacity | Stable base load with a need for predictable throughput | Commitment utilization, effectively unused capacity, overflow rates and failure behavior. |
| Managed open weights or self-hosted open weights | Workloads where a validated small model can meet the task and data or economics justify it | License terms, effective GPU occupancy, accelerator availability, operations, quality, and hot spare needs. |

Measure serving throughput with the actual prompt/output length distribution and required concurrency. Prefill and decode have different profiles. Replay cold starts, cache misses, region or replica failure, and peak load. Track time to first token, per-token generation latency, and end-to-end p95. Test continuous batching, prefix reuse and quantization against task-level evals. On a Kubernetes deployment with manual scaling, idle capacity and headroom materially affect the decision. A managed open-weight endpoint can establish a model-quality baseline before taking on inference operations. [vLLM][vllm] · [Google Cloud pricing][vertex-price]

**Illustrative break-even.** If a comparable managed route costs $0.025 per attempt and a self-hosted route costs $0.005 per attempt plus $12,000 per month, break-even is 600,000 monthly attempts, assuming equal quality and latency. If managed success is 95% and self-hosted success is 90%, the break-even moves to about 642,254 attempts before extra review or escalation. The example assumes flat fixed cost over that range. Real capacity costs rise in steps, and both options must be compared at the same SLO and risk tolerance.

### Managed low-code and no-code builders

Evaluate a visual builder as a delivery and operating model. Its faster authoring and reusable connectors can reduce implementation effort. Production cost depends on the published agent’s billing path, entitlement, integrations, and the operational controls the platform exposes.

| Platform | Public billing surfaces to check | Pilot test |
| --- | --- | --- |
| **Microsoft Copilot Studio** | Copilot Credits, prepaid capacity or pay-as-you-go, and user/channel entitlements. Features such as orchestration and agent flows can have different meters. | Run employee-facing and external scenarios under the intended licenses and channels. Reconcile credit activity and separately check Power Platform capacity, connectors and downstream services. [Pricing][copilot-price] · [Billing rates][copilot-meter] |
| **Salesforce Agentforce** | Depending on the commercial option, Flex Credits, conversations, or per-user licensing. Check action consumption and Data Library or Data Cloud usage under the agreement. | Execute the same service case with simple and multi-action paths. Compare the Digital Wallet consumption with the number of verified resolutions. [Pricing][salesforce-price] · [Data Library billing][salesforce-data] |
| **Google Gemini Enterprise and Agent Platform** | Gemini Enterprise subscription or pay-as-you-go editions and associated entitlements. Agent Platform also publishes resource pricing for its developer-side services. These are distinct billing surfaces. | Build the same bounded workflow for the target edition, then check which model, runtime, data, or tool charges appear on its actual billing export. [Gemini Enterprise entitlements][google-licenses] · [Agent Platform pricing][vertex-platform] |
| **Amazon Bedrock Flows** | A visual workflow builder with node transitions and charges from invoked resources, including model inference and other AWS services where used. | Measure transitions, inference, Lambda, knowledge-base dependencies, and retries for each case. Compare with a thin custom orchestrator using the same models and data. [Flows docs][bedrock-flows] · [Pricing][bedrock-price] |

Across platforms, test setup and ongoing admin effort, deployment between environments, identity propagation, custom connector and MCP support, the ability to route models and bound loops, and visibility into run-level cost and quality. Verify export and retention for audit and incident review, plus the effort to move prompts, tools, test data and state if the workflow outgrows the platform. Compare three-year TCO at equivalent outcome quality and service levels using contracted rates, minimum commitments, overage and realistic entitlements. Carry pilot credits or bundled seats as explicit scenarios. Price platform consumption and model inference separately only where the contract bills both.

## 6. An enterprise FinOps operating model

Use a federated model. Central platform engineering provides a governed model catalog, metering conventions, and reusable policy enforcement. Product teams own unit cost and quality. FinOps and finance reconcile spend, define allocation rules, and decide when to adopt chargeback. Procurement owns volume terms and capacity commitments in consultation with workload owners. The FinOps Foundation includes model APIs, SaaS, cloud services, and GPUs in its AI scope and recommends connecting cost to unit economics. [FinOps for AI][finops] · [Unit economics][unit]

| Surface | Usage and cost source | Allocation approach |
| --- | --- | --- |
| Custom agents | Application traces, provider usage, model gateway logs, vendor invoices | Direct by workload, owner, environment and model. Shared platform tagged separately and allocated by observable usage. |
| MCP and data services | Tool spans, upstream API/compute logs, warehouse scan/slot usage, cache/egress | Direct where possible. Allocate shared cost by documented drivers such as compute time or bytes scanned where causal. |
| Managed enterprise agents such as Glean or a managed agent platform | Contract and invoice, vendor admin exports, available adoption and workflow metrics | Seats, credits, outcomes, or agreed usage driver according to contract. Report no token field where the platform supplies none. Label estimates, shared costs, unused entitlements, and unallocated amounts explicitly. |
| Self-hosted inference | GPU reservation and utilization telemetry, cloud bill, operational overhead | Separate idle/committed capacity and shared GPU costs from marginal attributed use. Avoid counting the same spend in both pools. |

**Cadence and controls.** Require owner, budget, environment, complexity-tier SLO, and outcome definition at onboarding. Start with showback as teams build attribution confidence. Give each run ceilings for estimated spend, turns, tokens, tool fan-out, concurrency, and deadline. Reserve some budget before launching parallel work and reconcile to actual usage after completion. Use alerts for abnormal spend per successful outcome, p95 cost, retries, and cache misses. Use separate controls for daily quotas and monthly forecasts, with graceful service tiers for optional work. Review weekly with product and engineering, and reconcile monthly with invoices before considering chargeback. Use FOCUS-compatible billing fields where applicable, joined to an agent usage ledger for step and outcome details. [FinOps AI overview][finops-overview]

Forecast by workflow volume × observed route mix × cost per route, then add independent fixed and shared costs. Track sensitivity to traffic growth, quality-driven escalation, lower-than-expected cache reuse, and provider price changes. Evaluate incremental engineering effort against expected savings and capacity avoided. For managed products, include license utilization and overlap with equivalent capabilities across platforms.

## 7. Worked example and pilot

Use a representative case-fill investigation over a 12-week window. Route a known report intent directly to a typed workflow. Query the warehouse for bounded KPI deltas and dimension contributions, and retrieve a small set of permission-filtered incident passages from hybrid search. Run the reads concurrently only where independent. Validate dates, totals and evidence IDs in code. If structured signals and incident evidence conflict or several drivers overlap, send one compact packet to a stronger reasoning model. Use a smaller model for routine, grounded wording when the evidence is straightforward. Store reusable aggregates with dataset-version and permission boundaries. Keep source records available via evidence IDs. Include a promotion or supply-disruption week in the replay so the pilot measures clustered exceptions and elevated escalation rates.

| Phase | Change | Decision |
| --- | --- | --- |
| Days 1–15 | Instrument the existing graph, tools and models. Baseline evaluation, telemetry and human review costs. Replay representative easy, typical, and hard cases and capture live cost and outcome sampling. Add a trace breakdown for repeated schemas, tool output and retries. | Establish baseline unit cost, attribution coverage, p95 latency and hard-case quality. |
| Days 16–35 | Run separate ablations for deterministic orchestration, output projection, stable prefixes, and small-model routing. Use identical replay cases and comparable cache conditions. | Keep improvements where measured signal exceeds cost and quality variance. Check combined changes for duplicate savings. |
| Days 36–60 | Shadow or canary the best combination. Add business-unit showback and review invoice reconciliation. Run a separate API-versus-serving comparison if the base load supports it. | Expand only if expected spend and p95 cost improve, quality stays within agreed limits per complexity tier, and permissions and citations remain correct. |

Suggested pilot gates for discussion are a 20% reduction in cost per accepted investigation, no more than a one-percentage-point reduction in task acceptance on a sufficiently sized paired evaluation, and no regression in the p95 latency SLO. Measure correctness of case-fill math, key-driver recall, evidence attribution, and escalations separately. Include frequent, rare, and ambiguous events and report sample sizes and uncertainty by tier. Treat these numbers as proposed thresholds and publish measured outcomes only after the pilot.

A useful first dashboard shows estimated and billed spend, cost per verified investigation, input/output/cache tokens, model calls, tool calls, downstream data operations, route mix, escalation and p95 latency. In a GCP environment, a practical starting point is runtime traces in Datadog and a BigQuery usage ledger joined to billing exports and evaluation results. The same ledger can ingest contract-level aggregates for managed platforms.

## 8. GitHub repository shortlist

| Repository | What to inspect | First experiment |
| --- | --- | --- |
| [lm-sys/RouteLLM][routellm] | Learned strong/weak model routing and evaluation | Replay internal labeled tasks and compare route thresholds with rules and a strong-only baseline. |
| [microsoft/LLMLingua][lingua] | Prompt compression and long-context variants | Compress retrieved narrative only and score retention of facts, numbers and supporting citations. |
| [BerriAI/litellm][litellm] | Model gateway, provider adapters, spend accounting | Meter two providers through a pilot gateway and reconcile cache/reasoning fields, retries and prices to bills. |
| [langfuse/langfuse][langfuse] | Tracing, usage accounting and eval integration | Join one graph trace to gold-set outcome and assess what complements existing APM. |
| [zilliztech/GPTCache][gptcache] | Semantic cache components and similarity matching | Test exact versus semantic hits on stable FAQs and measure harmful false hits. |
| [vllm-project/vllm][vllm] | Continuous batching, prefix caching and inference serving | Load-test a validated small model with realistic concurrency and compare cost per accepted task. |
| [LMCache/LMCache][lmcache] | KV reuse patterns across serving engines | Evaluate repeated-prefix workloads only after establishing the engine’s native cache baseline. |

This shortlist is based on documented features. The draft includes no repository execution results, measured pilot savings, or enterprise contract estimates.

## 9. How to make the research more exhaustive

1. **Define coverage before searching.** Cross employee assistants, tool-using workflows, operational recommendations, support and multi-agent systems with custom managed inference, self-hosted open weights, and low-code/no-code. Cover inference, tools/data, quality assurance, telemetry, labor, licensing and risk. Mark cells without evidence as open questions.
2. **Build a dated evidence register.** Record source, publication date, workload, deployment status, geography/edition, pricing unit, quality metric, baseline, traffic volume, and what the cited cost includes. Prioritize original analyst publications, official pricing/docs, engineering write-ups, and customer disclosures. Label forecasts, case studies, benchmark results, vendor claims, and measured enterprise results explicitly. Record search queries and inclusion decisions so the scan can be repeated.
3. **Validate evidence through triangulation.** Pair rate cards with a contract or billing export where available, and pair vendor cases with customer disclosures when possible. Record gaps instead of inferring peer practices. For CPG, prioritize structured interviews with platform owners, Finance, and use-case teams to establish what public reports omit about actual costs, peak usage, deployment gates and canceled pilots.
4. **Run a common workload benchmark.** Replay a grounded assistant task and a tool-heavy case-fill task on a managed builder and a custom implementation, with an open-weight route where feasible. Fix the evaluation set, permissions, business success criteria and latency targets. Test warm/cold cache, normal/peak volume, failure/retry and evaluation/tracing coverage. Record plan/version, repetitions, sample sizes, cost per attempt and per accepted outcome, and uncertainty. Check actual billing against telemetry.
5. **Publish reproducible artifacts as the evidence becomes available.** Maintain a source matrix, a rate and unit dictionary, test fixtures safe for public use, a scenario cost calculator, and a decision log that records changes to claims or recommendations. Recheck dynamic pricing on publication and at each sourcing decision. The current draft is a sourced desk review. The interviews, marketplace/contract comparisons, and workload benchmarks are future work.

### Independent evidence for the benchmark design

| Research | Design implication | Limit |
| --- | --- | --- |
| *AI Agents That Matter* evaluates accuracy jointly with cost and warns about overfitting and weak holdouts. | Give each workflow a simple baseline and plot the cost–quality frontier across budget levels. Freeze a held-out cohort before tuning routing, prompts or caches. | Report findings by workflow. Results from the paper’s benchmark tasks cannot establish enterprise savings. [Kapoor et al.][agents-matter] |
| *τ-bench* checks the final environment state and measures whether the same task passes every time across repeated trials. | Repeat a representative subset of identical tasks for each candidate. Score final answer or resulting workflow state, and track all-trial success alongside mean success. | Use business-specific acceptance checks. Simulated retail and airline conversations cannot establish production reliability for a CPG workflow. [Yao et al.][tau-bench] |
| *CostBench* studies cost-aware tool-use planning when costs and environmental conditions can change. | Add an expensive upstream operation, a timeout, and an early budget limit to the replay. Measure whether the agent finds a cheaper valid path or returns an appropriate partial result. | Use the benchmark’s design ideas and measure actual warehouse, connector and inference charges in the enterprise pilot. [Liu et al.][costbench] |

### Pilot comparison and decision rules

Use four arms where feasible: current human or rules process, a fixed typed workflow with one synthesis call, a custom tool-using agent, and a managed builder. Hold evidence permissions and outcome definitions constant. Test an open-weight endpoint as a model substitution within the custom arm to separate hosting and model effects from workflow changes. If a platform cannot expose sufficient data to match a condition or allocate a charge, record the difference and bound its impact.

1. **Freeze the cohort and scoring.** Start with a development set and a held-out set split by incident or planning window so related SKU exceptions cannot leak across the split. Include a peak period, missing data, conflicting evidence, and cases requiring escalation. Predefine correct KPI math, acceptable evidence and safe abstention. Have reviewers adjudicate ambiguous cases without seeing which arm produced them where feasible.
2. **Control execution.** Replay the same cases for each eligible arm. Keep model and prompt versions, tool data snapshots, cache state, concurrency and integration settings in the run manifest. Keep cold and warm results separate. Repeat a stratified subset for reliability, and test upstream latency or failure deliberately. Count abstentions, budget stops, and human handoffs in the attempted-run denominator and report them individually.
3. **Report uncertainty and trade-offs.** Show cohort counts, paired differences with confidence intervals, cost per verified success, p95 cost and latency, and repeated-run reliability. Resample at the incident level when cases share a cause. Choose the lowest-cost candidate that clears prespecified quality, risk and SLO thresholds. If uncertainty spans a threshold, collect targeted evidence before deciding. Mark a configuration as dominated if another option costs less and achieves better quality under the same constraints.
4. **Verify savings against billing.** Use a comparable control or reprice baseline consumption at current rates and production mix to distinguish usage improvements from rate changes, credits or demand shifts. Reconcile invoice-period billed spend and effective cost after allocating commitments, then compare fixed and variable cost separately. A decline in estimated usage under a prepaid commitment may free capacity before it lowers cash spend. Record realized invoice savings, avoided future spend, and released operating capacity separately. [FOCUS effective cost][focus-effective]

For reproducibility, capture one row per attempted run with cohort, arm, trial, completion status, accepted outcome, provider or platform meter, tool and data operations, evaluation and telemetry charges, and evidence references. Capture rate date, source and allocation rule in a separate billing table. The published report contains a protocol. It has no experiment measurements, private rate cards or practitioner interview results.


[uber]: https://www.uber.com/jm/en/blog/genai-gateway/
[research]: https://www.anthropic.com/research/multi-agent-research-system
[toolsearch]: https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool
[programmatic]: https://platform.claude.com/docs/en/agents-and-tools/tool-use/programmatic-tool-calling
[routellm]: https://github.com/lm-sys/RouteLLM
[intercom]: https://www.intercom.com/pricing
[cookbook]: https://developers.openai.com/cookbook/examples/agent_optimization/optimizing_agents_for_cost_and_quality
[otel]: https://github.com/open-telemetry/semantic-conventions/blob/main/docs/registry/attributes/gen-ai.md
[mcp-execution]: https://www.anthropic.com/research/code-execution-with-mcp
[mcp]: https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/server/tools.mdx
[openai-cache]: https://developers.openai.com/api/docs/guides/prompt-caching
[vertex-cache]: https://cloud.google.com/blog/products/ai-machine-learning/vertex-ai-context-caching
[vertex-price]: https://cloud.google.com/gemini-enterprise-agent-platform/generative-ai/pricing
[finops]: https://www.finops.org/framework/technology-categories/ai/
[finops-overview]: https://www.finops.org/wg/finops-for-ai-overview/
[unit]: https://www.finops.org/framework/capabilities/unit-economics/
[litellm]: https://github.com/BerriAI/litellm
[langfuse]: https://github.com/langfuse/langfuse
[gptcache]: https://github.com/zilliztech/GPTCache
[vllm]: https://github.com/vllm-project/vllm
[lmcache]: https://github.com/LMCache/LMCache
[lingua]: https://github.com/microsoft/LLMLingua
[unilever-finops]: https://careers.unilever.com/en/job/bengaluru/senior-manager-agentic-finops/34155/103850574144
[unilever-catalogue]: https://careers.unilever.com/en/job/bengaluru/solution-architect-agent-catalogue/34155/103820727856
[pepsico]: https://www.pepsico.com/en/newsroom/press-releases/2026/pepsico-deepens-ai-capabilties-with-google-cloud
[pg-factory]: https://origprod-cus-us.pg.com/blogs/investor-day-changing-how-pg-operates/
[gmi-elf]: https://www.palantir.com/assets/xrfr7uokpv1b/1aLBn65y83vdytjpXJKZcO/16989b788b34cb677f6d763d56a72349/Building_an_Intelligent_AI-Driven_Supply_Chain_at_General_Mills_-_AIPCon_March_-24_Impact_Study.pdf
[nestle-genai]: https://www.nestleusa.com/stories/unlocking-new-opportunities-gen-ai
[vxceed]: https://aws.amazon.com/solutions/case-studies/vxceed-bedrock-ai/
[aws-accenture]: https://aws.amazon.com/blogs/machine-learning/optimize-ai-economics-on-amazon-bedrock-with-accentures-sequenced-approach/

[gartner-genai]: https://www.gartner.com/en/newsroom/press-releases/2024-07-29-gartner-predicts-30-percent-of-generative-ai-projects-will-be-abandoned-after-proof-of-concept-by-end-of-2025
[gartner-agentic]: https://www.gartner.com/en/newsroom/press-releases/2025-06-25-gartner-predicts-over-40-percent-of-agentic-ai-projects-will-be-canceled-by-end-of-2027
[gartner-reliability]: https://www.gartner.com/en/articles/ai-agent-reality-check
[eval-guide]: https://developers.openai.com/api/docs/guides/evaluation-best-practices
[judge]: https://langfuse.com/docs/evaluation/evaluation-methods/llm-as-a-judge
[dd-price]: https://www.datadoghq.com/pricing/
[lf-price]: https://langfuse.com/pricing
[copilot-price]: https://www.microsoft.com/en-us/copilot/pricing/copilot-studio
[copilot-meter]: https://learn.microsoft.com/en-us/microsoft-copilot-studio/requirements-messages-management
[salesforce-price]: https://www.salesforce.com/agentforce/pricing/
[salesforce-data]: https://help.salesforce.com/s/articleView?id=ai.data_library_billing.htm&language=en_US&type=5
[google-licenses]: https://docs.cloud.google.com/gemini/enterprise/docs/licenses
[vertex-platform]: https://cloud.google.com/products/gemini-enterprise-agent-platform/pricing
[bedrock-flows]: https://docs.aws.amazon.com/bedrock/latest/userguide/flows.html
[bedrock-price]: https://aws.amazon.com/bedrock/pricing/
[agents-matter]: https://mlanthology.org/tmlr/2025/kapoor2025tmlr-ai/
[tau-bench]: https://arxiv.org/abs/2406.12045
[costbench]: https://aclanthology.org/2026.acl-long.584/
[focus-effective]: https://focus.finops.org/docs/specification/v1-4/columns/cost-and-usage/effective-cost/
