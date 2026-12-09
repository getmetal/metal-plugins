# Workflow Agents

Use this reference when choosing an Agent step, writing exact agent tool instructions, or checking which tools and skills are native to a workflow-enabled agent. Agent, model, and connection selector values come from `list_workflow_building_options`; this reference covers the behavior those values cannot express.

## Agent Step Defaults

- The built-in Workflow Agent is the default general-purpose agent for steps that need tools, retrieval, files, source-backed reasoning, or artifact creation. Agent selector values are org-specific; query `list_workflow_building_options` kind `agents` for valid names and descriptions, and preserve exact inspected names in existing definitions.
- Specialized agents fit provider-specific or internal workflow roles.
- An agent step with an `outputSchema` emits validated structured output at `results.structured`; the schema is enforced at run time. `structured-output.md` covers the contract.

## Standard Agent Tools

Standard agents receive these platform-defined baseline tools in addition to their own native tools. They are not enumerated in the building catalog:

| Tool or group | Building use |
| --- | --- |
| `search_memories` | Search durable memories for this user or workflow |
| `wait` | Delay execution briefly |
| `group:vfs` | Read and write virtual files available to the agent runtime |
| `group:todo` | Track multi-step agent work inside the run |
| `group:sandbox` | Run code and stage files in the run's sandbox |

## Workflow Agent

Default reach: general workflow work that needs tools, retrieval, files, source-backed reasoning, or artifact creation.

Native tools include `halt_workflow`, `create_output`, `get_document`, `get_document_page`, `download_file`, `platform_ls`, `search_folders`, `resolve_folder_path`, `create_folder`, `move_data_entity`, `set_deal_folder`, `save_artifact_to_folder`, `ingest_email_attachment`, user and record tools (`group:users`, `group:records`), sandbox tools (`group:sandbox`), and the list tools below. Through `find_capabilities` and `call_tool` it can also reach a few read-only workflow and prompt tools: `get_workflow`, `get_workflow_step`, `get_workflow_run`, `get_workflow_run_step`, `list_workflow_runs`, `get_prompt`, and `list_prompts`. It reaches `save_email_as_pdf` the same way: the tool saves an email's text as a PDF document in a folder, and a tool step can call it directly, passing the email trigger's `input`, `subject` and `from` as `body`, `subject` and `sender`. It uses `find_capabilities` to discover loadable skills.

`get_document` reads a page range with `page_start` and `page_end`, sizes each result to fit the agent's context, and ends each result with the exact call that continues the read. `get_document_page` renders one PDF page as an image, for charts, scanned tables, and layout that the extracted text loses. A step prompt can name a page and require either tool.

The `platform` connection is appended automatically for Agent steps unless disabled by saved configuration. Resource references in the step input do not infer strict-mode filters.

### Halting A Run

Use `halt_workflow` only when the step prompt states a halt condition and that condition holds. The Workflow Agent cannot invent a halt condition, and the call requires a non-empty user-facing `reason`.

`HALTED` is terminal. The runner persists the reason as `haltReason`, skips remaining steps and normal output finalization, and sends no completion email or chat notification on the halt path.

## Sandbox Artifact Tools

Sandbox-enabled agents can use:

| Tool | Building use |
| --- | --- |
| `sandbox_exec` | Run scripts or shell commands in the sandbox |
| `sandbox_upload_artifact` | Upload a workflow input file or prior-step artifact into the sandbox by filename |
| `sandbox_upload_data_entity` | Upload a platform data entity into the sandbox by ID |
| `sandbox_download` | Register a sandbox file as a workflow artifact |

Files created in the sandbox must pass through `sandbox_download` to persist beyond the step. User-visible deliverables must then pass through `create_output` using the exact artifact ID returned by `sandbox_download`.

`save_artifact_to_folder` reuses an existing entity only for the same artifact and filename, including seeded artifacts on a rerun from a step. A same-named file from another artifact is a conflict; choose a different filename. A full new run produces a new artifact, so confirm a dated or versioned filename when repeated outputs must coexist. The filename becomes the display name and, where supported, the connected provider's filename.

`sandbox_upload_artifact` handles workflow input files and artifacts from prior steps. `sandbox_upload_data_entity` handles data entity IDs from workflow input, search results, list entries, or another workflow-available source; it accepts an exact absolute `sandbox_path` destination (used verbatim) in addition to the heuristic `path` directory argument. Sandbox upload uses these two tools; there is no `mount_file` or `mount_data_entity`.

## List Tools

The built-in Workflow Agent has four list read tools plus one narrow write:

| Tool | Building use |
| --- | --- |
| `browse_lists` | Find resource lists with optional filters |
| `get_list` | Get a list by ID, including column schema and metadata |
| `browse_list_entries` | Read list entries with optional filters and sorts |
| `export_list_entries` | Export matching list entries to a session artifact as JSON or CSV |
| `update_list_entry` | Set column values on an existing list entry |

`export_list_entries` fits complete list contents. `browse_list_entries` fits previews or targeted entry inspection.

`update_list_entry` can change existing list entries from an Agent step. Build an explicit human-review gate for proposed record changes, and include list and connected CRM effects in the user's confirmation before starting the run. Read `get_list` for column mappings; mapped cells can change linked records as well as the list. List-structure changes require tools selected from the current building catalog rather than assuming they are native agent tools.

## Loadable Skills

Workflow agents load skills when the prompt calls for procedural guidance, such as file-format helpers, financial-model builders, list and dashboard guides, or document-extraction skills. Name the skill in the prompt. The loadable set is the platform's builtin skills plus the org skill-library skills that the run's user can access. `list_skills` and `get_skill` show the library. `list_workflow_building_options` has no `skills` catalog kind.

Connection-provided skills can appear when a connection is mounted. For example, the platform connection can provide document-finding and search-troubleshooting guidance.

## Agent Step Config Fields

The agent step `config` accepts `agent`, `input`, `model`, `reasoningEffort`, `contextVariables`, `usableConnections`, and `disableAutoPlatformConnection` (`agent` and `input` are required). Agent model overrides must have `workflowAgentStepEligible` in the `models` catalog. Select `reasoningEffort` from that model's `supportedReasoningEfforts`; the step needs an effective model before reasoning effort can be set. A same-type update can set `reasoningEffort` without restating a saved model.

`update_workflow_step` merges: an omitted field keeps its current value, so an `input`-only update preserves `usableConnections` and the rest; clear a field with an explicit `null` (or `[]` for lists). The compact `get_workflow` projection includes Agent and Completion `reasoningEffort` plus safe scalar tuning fields. Use `get_workflow_step` for complete safe prompts, context variables, connection options, skills, resolvers, or a full type-changing replacement; secret fields and secret-like string values remain redacted. These fields are unavailable on the MCP authoring surface and reject as `unknown_field`: `skills`, `maxTurns`, `agentTimeoutSeconds`, `projectTimeoutSeconds`, `tokenBudget`, `compactionThreshold`, `compactionCeiling`, and `contextWindowTokens`. Use the visual builder or ask Metal about unsupported configuration; a merge update preserves stored values that the MCP cannot author.

`data-analysis-orchestrator.md` covers the Data Analysis Orchestrator agent's delegation contract and file attachments.
