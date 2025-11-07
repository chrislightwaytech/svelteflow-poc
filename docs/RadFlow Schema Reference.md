🧩 RadFlow Schema Reference (for AI Tools)

RadFlow is RadMedia’s workflow definition language for describing omnichannel communication workflows and linking them to reusable Instant App Functions (mini self-service apps such as payments or document uploads).

It consists of two JSON schemas: 1. Workflow Definition Schema (radflow-workflow.json) — defines orchestration logic. 2. Function Metadata Schema (radflow-function.json) — defines reusable Instant App Functions referenced inside workflows.

⸻

1. RadFlow Workflow Definition Schema (radflow-workflow.json)

Purpose

Represents an executable customer-communication workflow.
Each workflow is a directed graph of steps connected by branches.
Steps may send messages, wait for outcomes from Instant App Functions, branch on results, or end.

Top-Level Fields

Field Type Description
workflow_id string Unique ID for the workflow.
version string Schema or workflow version.
name string Human-readable name.
description string Optional details for documentation.
metadata object Creator, timestamps, tags, etc.
initial_step string ID of the first step.
steps array<Step> Ordered list of workflow steps.

⸻

Step Object

Each step represents one node in the workflow graph.

Field Type Description
id string Unique step identifier.
name string Optional display name.
type enum "send_message", "wait", "branch", "notify_agent", "end".
channel enum "whatsapp", "sms", "email", "voice", "dynamic". "dynamic" uses user/business/smart preference logic.
fallback object Describes fallback channel logic.
message string Message body or template.
function_id string ID of the Instant App Function this step triggers.
timeout object Duration and actions on timeout.
next string ID of next step if linear flow.
branches array<Branch> Conditional next steps based on app outcomes.
schedule object Delay or repeat parameters.
conditions array<string> Optional expressions controlling step entry.

⸻

Fallback Object

Defines how alternate channels are attempted.

Field Type Description
decision "optimistic" or "pessimistic" When to trigger fallback (on confirmed failure only, or also on unconfirmed success).
order array Ordered list of fallback channels.
preference_source "user", "business", "smart" Determines priority logic.

⸻

Timeout Object

Field Type Description
duration_days integer How long to wait before timeout.
on_timeout array<Branch> Branches evaluated on timeout, using latest app macro status.

⸻

Branch Object

Represents an edge between steps, triggered by a specific app outcome.

Field Type Description
when enum "delivered", "engaged", "resolved", "failed", "escalated".
substatus string Optional fine-grained qualifier (e.g. "major" escalation).
next string ID of next step to execute.
message_override string Optional alternate message for this branch.

⸻

Typical Step Flow

[send_message: payment_reminder]
↓
[wait: payment_app]
├── when=resolved → [end: success]
├── when=failed → [notify_agent]
└── on_timeout (day 30) → [follow_up]

⸻

2. Instant App Function Metadata Schema (radflow-function.json)

Purpose

Defines reusable Instant App Functions that handle end-user interactions inside the Instant App (e.g., “make payment,” “upload document”).
Workflows reference these via function_id.

Each function describes:
• its input parameters,
• possible lifecycle statuses (macro outcomes),
• transitions, and
• analytics fields.

Top-Level Fields

Field Type Description
function_id string Unique ID for lookup.
version string Version tag.
name string Display name.
category enum "payment", "document_upload", "survey", "acknowledgement", "custom".
owned_by string Owner or team name.
ui_context enum "instant_app" (for now).
description string Functional summary.
params array<Param> Input parameters available to workflows.
events array<Event> Lifecycle statuses emitted by the app.
transitions array<Transition> Allowed state changes.
analytics object Reporting fields and success criteria.

⸻

Param Object

Field Type Description
name string Parameter key.
type string Data type (string, number, boolean, etc.).
required boolean Required flag.
default any Default value.
description string Explanation of use.

⸻

Event Object

Field Type Description
status enum "new", "pending", "delivered", "engaged", "resolved", "failed", "escalated".
description string Description of this state.
substatuses array<string> Optional finer statuses.
payload_schema object JSON schema of event payload (e.g., payment result).

⸻

Transition Object

Field Type Description
from string Starting status.
to string Destination status.
trigger string Event or condition causing the transition.

⸻

Analytics Object

Field Type Description
success_criteria string Which status indicates success (usually resolved).
failure_criteria string Which status indicates failure.
escalation_criteria string Which status indicates escalation.
reporting_fields array<string> Additional fields captured for metrics.

⸻

3. Relationship Between the Two Schemas

Workflow Schema Function Schema Relationship
function_id in a step function_id in registry Step references the reusable function definition.
branches[].when events[].status Workflow branches correspond to function macro outcomes.
timeout.on_timeout status/substatus Timeout handling uses last known function status.
analytics — Enables unified success/failure metrics across functions.

⸻

4. Example Integration Flow
   1. Registry: Define payment_collect_v1 function with statuses delivered, engaged, resolved, failed, escalated.
   2. Workflow: Create a step:

{
"id": "send_payment",
"type": "send_message",
"channel": "whatsapp",
"message": "Please complete your payment via this link.",
"function_id": "payment_collect_v1",
"branches": [
{ "when": "resolved", "next": "end_success" },
{ "when": "failed", "next": "notify_agent" }
],
"timeout": {
"duration_days": 30,
"on_timeout": [
{ "when": "engaged", "next": "followup_stuck" },
{ "when": "delivered", "next": "followup_reminder" }
]
}
}

    3.	Runtime: The Instant App emits an event (status: resolved), and the workflow engine advances along that branch.

⸻

5. Implementation Notes for AI Tools
   • Always treat the Function Registry as the source of truth for possible when values and payload structure.
   • Never model in-app micro-steps inside the workflow; only macro outcomes matter.
   • Workflow JSON should remain engine-agnostic so it can compile to AWS Step Functions, Trigger.dev, or other backends.
   • Data travels with the workflow context, no explicit set_vars step required.
   • Timeout branching evaluates both elapsed time and latest app status.

⸻

Example File Layout

schemas/
radflow-workflow.json
radflow-function.json
docs/
radflow-schema.md ← this file
examples/
payment_workflow.json
document_upload.json

⸻

This document gives coding assistants enough structure and terminology to:
• generate or validate RadFlow workflow JSON files,
• autocomplete valid statuses, step types, and parameters,
• compile or translate RadFlow into backend workflow code (e.g. Step Functions, Trigger.dev),
• or produce visual editors with correct node/edge semantics.
