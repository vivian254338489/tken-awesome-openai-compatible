# Awesome OpenAI-Compatible Stack

A curated, practical list of OpenAI-compatible gateways, local Web UIs, routing recipes, fallback examples, client config kits, and cost tools.

The goal is simple: keep your app on a familiar OpenAI-style API surface while you test different model routes, UI shells, clients, and deployment patterns.

## Fast Start

Need an OpenAI-compatible endpoint for testing?

```text
https://www.tken.shop/v1
```

Start here:

https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=fast_start_endpoint

Browse the agent tooling landing page:

https://vivian254338489.github.io/openai-compatible-agent-tooling-landing/

Disclosure: this list is maintained by TKEN-related tooling contributors and includes TKEN projects. Most resources are designed to stay useful with other compatible providers after you verify their docs and terms.

## Decision Shortcuts

| If you are trying to... | Use this first | Then test an endpoint |
| --- | --- | --- |
| Switch an app to a new OpenAI-compatible `base_url` | [OpenAI-Compatible API Conformance Kit](https://github.com/vivian254338489/openai-compatible-api-conformance-kit) | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=decision_switch_endpoint |
| Compare a provider switch before changing code | [OpenAI-Compatible Provider Switch Checklist](https://github.com/vivian254338489/openai-compatible-provider-switch-checklist) | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=decision_provider_switch |
| Add CI checks to a provider migration PR | [OpenAI-Compatible Provider Migration CI Kit](https://github.com/vivian254338489/openai-compatible-provider-migration-ci-kit) | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=decision_provider_migration_ci |
| Rotate API keys before switching a gateway route | [OpenAI-Compatible API Key Rotation Kit](https://github.com/vivian254338489/openai-compatible-api-key-rotation-kit) | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=decision_api_key_rotation |
| Catch prompt regressions before a route change ships | [OpenAI-Compatible Prompt Regression CI Kit](https://github.com/vivian254338489/openai-compatible-prompt-regression-ci-kit) | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=decision_prompt_regression_ci |
| Reconcile usage logs with balance or invoice rows | [OpenAI-Compatible Billing Reconciliation Kit](https://github.com/vivian254338489/openai-compatible-billing-reconciliation-kit) | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=decision_billing_reconciliation |
| Attribute LLM cost by user, feature, route, model, retry, and tool call | [LLM Cost Attribution Recipes](https://github.com/vivian254338489/llm-cost-attribution-recipes) | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=decision_cost_attribution |
| Put budget guardrails around a compatible gateway | [OpenAI-Compatible Cost Guardrail Kit](https://github.com/vivian254338489/openai-compatible-cost-guardrail-kit) | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=decision_cost_guardrail |
| Compare gateway routes before an agent rollout | [OpenAI-Compatible Gateway Eval Harness](https://github.com/vivian254338489/openai-compatible-gateway-eval-harness) | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=decision_gateway_eval |
| Estimate route cost before production | [LLM Gateway Usage Observability Starter](https://github.com/vivian254338489/llm-gateway-usage-observability-starter) | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=decision_usage_observability |
| Drill fallback, rollback, and support notes before production traffic depends on a route | [OpenAI-Compatible SLA Incident Drill Kit](https://github.com/vivian254338489/openai-compatible-sla-incident-drill-kit) | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=decision_sla_incident_drill |
| Debug MCP or agent tool calls | [FastMCP OpenAI-Compatible Tool Router Kit](https://github.com/vivian254338489/fastmcp-openai-compatible-tool-router-kit) | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=decision_mcp_tools |
| Share logs safely while debugging a gateway | [OpenAI-Compatible Log Redaction Kit](https://github.com/vivian254338489/openai-compatible-log-redaction-kit) | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=decision_log_redaction |

## GitHub Search Intent Map

Use this as a quick landing map when you arrive from GitHub search, topics, or a shared repo link.

| Search intent | Best first repo | Why it fits | Track the path |
| --- | --- | --- | --- |
| `openai-compatible endpoint tester` | [OpenAI-Compatible Endpoint Tester](https://github.com/vivian254338489/openai-compatible-endpoint-tester) | Checks `base_url`, `/v1/models`, and chat completions before app wiring. | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=search_endpoint_tester |
| `openai compatible sdk smoke tests` | [OpenAI-Compatible SDK Smoke Tests](https://github.com/vivian254338489/openai-compatible-sdk-smoke-tests) | Covers SDK-level chat, model list, embeddings, and streaming smoke checks. | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=search_sdk_smoke_tests |
| `llm gateway fallback proxy` | [AI Model Fallback Proxy](https://github.com/vivian254338489/ai-model-fallback-proxy) | Keeps retry and failover examples outside core application logic. | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=search_fallback_proxy |
| `mcp openai compatible server` | [OpenAI-Compatible MCP Server](https://github.com/vivian254338489/openai-compatible-mcp-server) | Gives agent tools endpoint info, model checks, chat probes, and compatibility reports. | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=search_mcp_server |
| `openai compatible web ui` | [OpenWebUI TokenFlow Starter](https://github.com/vivian254338489/openwebui-tokenflow-starter) | Starts with Docker Compose and sanitized config for a gateway-backed Web UI. | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=search_webui_gateway |
| `ai api cost calculator` | [AI API Cost Calculator](https://vivian254338489.github.io/tken-ai-api-cost-calculator/) | Opens an editable cost-estimation path before committing a route policy. | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=search_cost_calculator |
| `llm cost attribution` | [LLM Cost Attribution Recipes](https://github.com/vivian254338489/llm-cost-attribution-recipes) | Maps gateway spend by team, user, feature, route, model, retry, cache miss, and tool call. | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=search_cost_attribution |
| `json mode structured output validator` | [OpenAI-Compatible JSON Mode Validator](https://github.com/vivian254338489/openai-compatible-json-mode-validator) | Tests JSON mode and schema-shaped output expectations before production usage. | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=search_json_validator |
| `continue cursor openai base url` | [Continue OpenAI-Compatible Config Wizard](https://github.com/vivian254338489/continue-openai-compatible-config-wizard) | Generates local assistant config examples for compatible endpoint routing. | https://www.tken.shop/?utm_source=github&utm_medium=awesome_readme&utm_campaign=customer_acquisition&utm_content=search_continue_config |

## Pick By What You Need

| Need | Start here |
| --- | --- |
| Browse agent, MCP, and OpenAI-compatible tooling by workflow | [OpenAI-Compatible Agent Tooling Landing](https://vivian254338489.github.io/openai-compatible-agent-tooling-landing/) |
| Generate MCP client configs for a compatible gateway | [MCP OpenAI Gateway Starter](https://github.com/vivian254338489/mcp-openai-gateway-starter) |
| Plan FastMCP tool routing to a compatible gateway | [FastMCP OpenAI-Compatible Tool Router Kit](https://github.com/vivian254338489/fastmcp-openai-compatible-tool-router-kit) |
| Check OpenAPI specs before exposing them as MCP tools | [OpenAPI MCP Contract Check Kit](https://github.com/vivian254338489/openapi-mcp-contract-check-kit) |
| Package a Claude Desktop MCPB extension | [Claude Desktop MCPB Starter](https://github.com/vivian254338489/claude-desktop-mcpb-starter) |
| One local stack with gateway + Web UIs | [TKEN One-Click AI Stack](https://github.com/vivian254338489/tken-one-click-ai-stack) |
| Connect Open WebUI to a unified gateway | [OpenWebUI TokenFlow Starter](https://github.com/vivian254338489/openwebui-tokenflow-starter) |
| Compare a provider switch before changing `base_url` | [OpenAI-Compatible Provider Switch Checklist](https://github.com/vivian254338489/openai-compatible-provider-switch-checklist) |
| Add provider migration checks to CI | [OpenAI-Compatible Provider Migration CI Kit](https://github.com/vivian254338489/openai-compatible-provider-migration-ci-kit) |
| Check API key rotation and env hygiene before cutover | [OpenAI-Compatible API Key Rotation Kit](https://github.com/vivian254338489/openai-compatible-api-key-rotation-kit) |
| Catch prompt and output regressions in CI | [OpenAI-Compatible Prompt Regression CI Kit](https://github.com/vivian254338489/openai-compatible-prompt-regression-ci-kit) |
| Produce an OpenAI-compatible API conformance report | [OpenAI-Compatible API Conformance Kit](https://github.com/vivian254338489/openai-compatible-api-conformance-kit) |
| Compare gateway routes with offline eval cases | [OpenAI-Compatible Gateway Eval Harness](https://github.com/vivian254338489/openai-compatible-gateway-eval-harness) |
| Test whether a custom endpoint works | [OpenAI-Compatible Endpoint Tester](https://github.com/vivian254338489/openai-compatible-endpoint-tester) |
| Copy-paste routing recipes | [OpenAI-Compatible Routing Cookbook](https://github.com/vivian254338489/openai-compatible-routing-cookbook) |
| Compare editable cost/latency assumptions | [Model Router Bench Lite](https://github.com/vivian254338489/model-router-bench-lite) |
| Edit model pricing metadata and budget-routing notes | [AI Gateway Pricing Metadata Kit](https://github.com/vivian254338489/ai-gateway-pricing-metadata-kit) |
| Diff LiteLLM-style pricing and metadata snapshots | [LiteLLM Pricing Metadata Diff](https://github.com/vivian254338489/litellm-pricing-metadata-diff) |
| Reconcile usage logs against ledger rows | [OpenAI-Compatible Billing Reconciliation Kit](https://github.com/vivian254338489/openai-compatible-billing-reconciliation-kit) |
| Attribute LLM spend by user, team, feature, route, model, retry, and tool call | [LLM Cost Attribution Recipes](https://github.com/vivian254338489/llm-cost-attribution-recipes) |
| Put cost guardrails around gateway usage logs | [OpenAI-Compatible Cost Guardrail Kit](https://github.com/vivian254338489/openai-compatible-cost-guardrail-kit) |
| Analyze gateway usage, costs, latency, and errors offline | [LLM Gateway Usage Observability Starter](https://github.com/vivian254338489/llm-gateway-usage-observability-starter) |
| Run an SLA incident drill for fallback, rollback, and support readiness | [OpenAI-Compatible SLA Incident Drill Kit](https://github.com/vivian254338489/openai-compatible-sla-incident-drill-kit) |
| Redact compatible request logs before sharing bug reports | [OpenAI-Compatible Log Redaction Kit](https://github.com/vivian254338489/openai-compatible-log-redaction-kit) |
| Test a live cost calculator | [AI API Cost Calculator](https://vivian254338489.github.io/tken-ai-api-cost-calculator/) |
| Add fallback between providers/models | [AI Model Fallback Proxy](https://github.com/vivian254338489/ai-model-fallback-proxy) |
| Configure LiteLLM routing and fallback | [TKEN LiteLLM Router Config Pack](https://github.com/vivian254338489/tken-litellm-router-config-pack) |
| Build a FastAPI compatible gateway | [TKEN FastAPI AI Gateway Starter](https://github.com/vivian254338489/tken-fastapi-ai-gateway-starter) |
| Connect LangChain to a custom endpoint | [OpenAI-Compatible LangChain Starter](https://github.com/vivian254338489/openai-compatible-langchain-starter) |
| Configure Cursor or Windsurf base URLs | [TKEN Cursor/Windsurf Base URL Guide](https://github.com/vivian254338489/tken-cursor-windsurf-base-url-guide) |
| Validate Claude Desktop MCP config before restart | [Claude Desktop MCP Config Doctor](https://github.com/vivian254338489/claude-desktop-mcp-config-doctor) |
| Give agents an MCP endpoint diagnostic tool | [OpenAI-Compatible MCP Server](https://github.com/vivian254338489/openai-compatible-mcp-server) |
| Convert MCP schemas into OpenAI-style tool fixtures | [MCP To OpenAI Tool Schema Lab](https://github.com/vivian254338489/mcp-to-openai-tool-schema-lab) |
| Estimate MCP/OpenAI tool schema budget before routing | [MCP Tool Schema Budget Kit](https://github.com/vivian254338489/mcp-tool-schema-budget-kit) |
| Replay OpenAI-compatible tool-call transcripts offline | [OpenAI-Compatible Tool Call Replay Lab](https://github.com/vivian254338489/openai-compatible-tool-call-replay-lab) |
| Copy agent skills/rules for compatible endpoints | [Agent Skills OpenAI-Compatible Pack](https://github.com/vivian254338489/agent-skills-openai-compatible-pack) |
| Store local agent memory and context notes | [OpenAI-Compatible Agent Memory Kit](https://github.com/vivian254338489/openai-compatible-agent-memory-kit) |
| Move portable memory between agent tools | [Agent Memory Portability Kit](https://github.com/vivian254338489/agent-memory-portability-kit) |
| Plan safe browser-use/operator workflows | [Browser-Use OpenAI-Compatible Operator Kit](https://github.com/vivian254338489/browser-use-openai-compatible-operator-kit) |
| Generate Open WebUI provider setup files | [OpenWebUI OpenAI-Compatible Setup Wizard](https://github.com/vivian254338489/openwebui-openai-compatible-setup-wizard) |
| Connect Open WebUI to compatible gateways | [Open WebUI Gateway Recipes](https://github.com/vivian254338489/open-webui-gateway-recipes) |
| Decide which model route fits a task | [OpenAI-Compatible Model Route Decider](https://github.com/vivian254338489/openai-compatible-model-route-decider) |
| Generate LiteLLM provider/fallback configs | [LiteLLM OpenAI-Compatible Config Wizard](https://github.com/vivian254338489/litellm-openai-compatible-config-wizard) |
| Reproduce LiteLLM fallback and rate-limit behavior | [LiteLLM Fallback Rate Limit Lab](https://github.com/vivian254338489/litellm-fallback-rate-limit-lab) |
| Generate Continue/VS Code assistant configs | [Continue OpenAI-Compatible Config Wizard](https://github.com/vivian254338489/continue-openai-compatible-config-wizard) |
| Prepare Cursor-style provider setup notes | [Cursor OpenAI-Compatible Config Wizard](https://github.com/vivian254338489/cursor-openai-compatible-config-wizard) |
| Route coding tasks across Cursor and Continue configs | [Cursor Continue OpenAI Router Kit](https://github.com/vivian254338489/cursor-continue-openai-router-kit) |
| Prepare Claude Desktop MCP endpoint config | [Claude Desktop MCP OpenAI-Compatible Bridge Kit](https://github.com/vivian254338489/claude-desktop-mcp-openai-compatible-bridge-kit) |
| Prepare MCP directory submission materials | [MCP Server Directory Submission Kit](https://github.com/vivian254338489/mcp-server-directory-submission-kit) |
| Test embeddings and RAG setup | [OpenAI-Compatible Embeddings Starter](https://github.com/vivian254338489/openai-compatible-embeddings-starter) |
| Test streaming and tool-call behavior | [OpenAI-Compatible Streaming Tool Calls](https://github.com/vivian254338489/openai-compatible-streaming-tool-calls) |
| Run a compatibility smoke-test matrix | [OpenAI-Compatible SDK Smoke Tests](https://github.com/vivian254338489/openai-compatible-sdk-smoke-tests) |
| Validate JSON mode and structured outputs | [OpenAI-Compatible JSON Mode Validator](https://github.com/vivian254338489/openai-compatible-json-mode-validator) |
| Cook JSON mode and schema-shaped outputs | [JSON Mode Structured Output Cookbook](https://github.com/vivian254338489/json-mode-structured-output-cookbook) |
| Compare structured-output behavior across providers | [Structured Output Compat Matrix](https://github.com/vivian254338489/structured-output-compat-matrix) |
| Add 429 retry, backoff, and fallback handling | [OpenAI-Compatible Rate Limit Retry Kit](https://github.com/vivian254338489/openai-compatible-rate-limit-retry-kit) |
| Connect Open WebUI | [TKEN Open WebUI Pipelines](https://github.com/vivian254338489/tken-openwebui-pipelines) |
| Configure VS Code / Continue | [TKEN VS Code Continue Config Pack](https://github.com/vivian254338489/tken-vscode-continue-config-pack) |
| Use DeepSeek/Qwen-style models from compatible clients | [DeepSeek/Qwen OpenAI-Compatible Guide](https://github.com/vivian254338489/deepseek-qwen-openai-compatible-guide) |

## Route Map

Use this list as a workflow map, not only a catalog:

| Workflow | Useful sequence |
| --- | --- |
| Validate a new `base_url` | Provider switch checklist -> provider migration CI kit -> API key rotation kit -> prompt regression CI kit -> API conformance kit -> endpoint tester -> SDK smoke tests -> JSON mode validator -> streaming/tool-call checks |
| Debug agent tool calls | OpenAPI MCP contract check kit -> FastMCP tool router kit -> MCP tool schema lab -> MCP tool schema budget kit -> tool-call replay lab -> streaming/tool-call checks -> API conformance kit |
| Move an app from one provider route to several | Routing cookbook -> model route decider -> fallback proxy -> rate-limit retry kit |
| Set up a local operator or assistant | Agent skills pack -> agent memory kit -> memory portability kit -> MCP server -> Claude Desktop MCP bridge kit |
| Add a Web UI to a gateway | OpenWebUI TokenFlow starter -> Open WebUI setup wizard -> TKEN Open WebUI Pipelines -> provider pack -> one-click AI stack |
| Estimate before routing production traffic | Cost calculator -> pricing metadata kit -> billing reconciliation kit -> cost guardrail kit -> LiteLLM pricing metadata diff -> usage observability starter -> SLA incident drill kit -> log redaction kit -> model router bench lite -> health monitor -> status page template |
| Compare gateway routes before an agent rollout | Gateway eval harness -> API conformance kit -> tool-call replay lab -> usage observability starter -> log redaction kit |
| Prepare a public or internal integration guide | Cursor/Continue/LiteLLM config wizard -> screenshots/QA docs -> publish checklist |

Each route should still be tested against the provider docs, terms, pricing, rate limits, and feature support you actually plan to use.

## Core Stack

- [TKEN One-Click AI Stack](https://github.com/vivian254338489/tken-one-click-ai-stack) - gateway, ChatGPT-style UI, Claude-style UI, Codex/OpenClaw kits, Docker/Railway/Render/Vercel support.
- [ChatGPT Web UI TKEN Starter](https://github.com/vivian254338489/chatgpt-web-ui-tken-starter) - standalone ChatGPT-style Web UI starter.
- [TKEN AI Gateway Starter](https://github.com/vivian254338489/tken-ai-gateway-starter) - minimal OpenAI-compatible gateway starter.
- [AI Model Fallback Proxy](https://github.com/vivian254338489/ai-model-fallback-proxy) - provider-neutral fallback proxy example.

## Routing And Migration

- [OpenAI-Compatible Routing Cookbook](https://github.com/vivian254338489/openai-compatible-routing-cookbook) - task routing, fallback, custom base URLs, SDK migration, security checks.
- [TKEN OpenAI-Compatible Examples](https://github.com/vivian254338489/tken-openai-compatible-examples) - Node.js, Python, and cURL examples.
- [OpenAI-Compatible Provider Switch Checklist](https://github.com/vivian254338489/openai-compatible-provider-switch-checklist) - offline migration checklist for base URL changes, SDK env vars, model aliases, route support, and rollback.
- [OpenAI-Compatible Provider Migration CI Kit](https://github.com/vivian254338489/openai-compatible-provider-migration-ci-kit) - CI-friendly provider migration checks for routes, capabilities, model aliases, and rollback readiness.
- [OpenAI-Compatible API Key Rotation Kit](https://github.com/vivian254338489/openai-compatible-api-key-rotation-kit) - offline API key rotation, env hygiene, smoke-test, rollback, and revoke readiness checks.
- [OpenAI-Compatible Prompt Regression CI Kit](https://github.com/vivian254338489/openai-compatible-prompt-regression-ci-kit) - offline prompt regression CI checks for output shape, keywords, route capabilities, and model alias drift.
- [OpenAI-Compatible API Conformance Kit](https://github.com/vivian254338489/openai-compatible-api-conformance-kit) - offline-first smoke-test matrix for custom `base_url`, model compatibility, streaming, JSON, embeddings, tools, and error behavior.
- [OpenAI-Compatible Gateway Eval Harness](https://github.com/vivian254338489/openai-compatible-gateway-eval-harness) - offline eval-case and route-fixture comparison for compatible gateways before app or agent rollout.
- [OpenAI-Compatible Embeddings Starter](https://github.com/vivian254338489/openai-compatible-embeddings-starter) - embeddings, vector search, and RAG starter examples.
- [OpenAI-Compatible Streaming Tool Calls](https://github.com/vivian254338489/openai-compatible-streaming-tool-calls) - streaming SSE, tool calls, JSON mode, and custom base URL checks.
- [OpenAI-Compatible SDK Smoke Tests](https://github.com/vivian254338489/openai-compatible-sdk-smoke-tests) - model list, chat, embeddings, and streaming smoke-test matrix.
- [OpenAI-Compatible Model Route Decider](https://github.com/vivian254338489/openai-compatible-model-route-decider) - offline route recommendations by task, budget preference, latency preference, JSON, vision, and tool-call needs.
- [Model Router Bench Lite](https://github.com/vivian254338489/model-router-bench-lite) - editable estimator for routing tradeoffs. Not a benchmark.
- [TKEN LLM Routing Recipes](https://github.com/vivian254338489/tken-llm-routing-recipes) - route simple work to low-cost routes and harder work to premium routes.
- [TKEN Free Model Fallback Recipes](https://github.com/vivian254338489/tken-free-model-fallback-recipes) - fallback and premium escalation patterns.

## Client And Tool Config

- [TKEN VS Code Continue Config Pack](https://github.com/vivian254338489/tken-vscode-continue-config-pack) - Continue/VS Code-style config examples.
- [Continue OpenAI-Compatible Config Wizard](https://github.com/vivian254338489/continue-openai-compatible-config-wizard) - offline Continue/VS Code-style config JSON, embeddings notes, env examples, and smoke tests.
- [Cursor OpenAI-Compatible Config Wizard](https://github.com/vivian254338489/cursor-openai-compatible-config-wizard) - offline Cursor-style provider setup notes, model aliases, env examples, and smoke tests.
- [Cursor Continue OpenAI Router Kit](https://github.com/vivian254338489/cursor-continue-openai-router-kit) - offline config generator and routing policy fixtures for Cursor/Continue-style coding model routes through compatible gateways.
- [Claude Desktop MCP OpenAI-Compatible Bridge Kit](https://github.com/vivian254338489/claude-desktop-mcp-openai-compatible-bridge-kit) - local MCP config snippets, endpoint readiness notes, smoke tests, and safety checklist.
- [Claude Desktop MCPB Starter](https://github.com/vivian254338489/claude-desktop-mcpb-starter) - validated MCPB extension starter with gateway notes, smoke-test commands, and release asset packaging.
- [Claude Desktop MCP Config Doctor](https://github.com/vivian254338489/claude-desktop-mcp-config-doctor) - offline validator and templates for `claude_desktop_config.json`, MCP command paths, env placeholders, and Windows/macOS setup notes.
- [MCP OpenAI Gateway Starter](https://github.com/vivian254338489/mcp-openai-gateway-starter) - MCP workspace for Claude Desktop, Cursor, Continue, compatible gateway profiles, and smoke-test plans.
- [FastMCP OpenAI-Compatible Tool Router Kit](https://github.com/vivian254338489/fastmcp-openai-compatible-tool-router-kit) - offline allowlist, tag, priority, and route-profile examples for planning FastMCP-style tools through compatible gateways.
- [OpenAPI MCP Contract Check Kit](https://github.com/vivian254338489/openapi-mcp-contract-check-kit) - offline static checks for OpenAPI operations before exposing selected endpoints as agent tools.
- [MCP Server Directory Submission Kit](https://github.com/vivian254338489/mcp-server-directory-submission-kit) - transparent directory listing drafts, awesome-list PR bodies, disclosure wording, and submission checklists.
- [OpenAI-Compatible MCP Server](https://github.com/vivian254338489/openai-compatible-mcp-server) - MCP tools for endpoint info, model-list checks, chat probes, embeddings probes, and compatibility reports.
- [MCP To OpenAI Tool Schema Lab](https://github.com/vivian254338489/mcp-to-openai-tool-schema-lab) - schema playground for converting and validating MCP tool schemas as OpenAI-style function/tool fixtures.
- [MCP Tool Schema Budget Kit](https://github.com/vivian254338489/mcp-tool-schema-budget-kit) - offline schema size and approximate token budget reports for MCP and OpenAI-compatible tool bundles.
- [OpenAI-Compatible Tool Call Replay Lab](https://github.com/vivian254338489/openai-compatible-tool-call-replay-lab) - offline replay and validation for tool-call transcripts before comparing gateway behavior.
- [Agent Skills OpenAI-Compatible Pack](https://github.com/vivian254338489/agent-skills-openai-compatible-pack) - Codex skills, Claude skill notes, Cursor rules, Gemini instructions, and prompts for compatible `base_url` workflows.
- [OpenAI-Compatible Agent Memory Kit](https://github.com/vivian254338489/openai-compatible-agent-memory-kit) - local-first JSONL/Markdown memory for endpoint notes, model routes, prompt preferences, and context engineering.
- [Agent Memory Portability Kit](https://github.com/vivian254338489/agent-memory-portability-kit) - tiny portable JSONL, Markdown, and MCP memory examples for Claude, Cursor, Open WebUI, and custom agent tools.
- [Browser-Use OpenAI-Compatible Operator Kit](https://github.com/vivian254338489/browser-use-openai-compatible-operator-kit) - offline browser operator planning templates with safety checks for OpenAI-compatible agent workflows.
- [OpenAI-Compatible LangChain Starter](https://github.com/vivian254338489/openai-compatible-langchain-starter) - LangChain JS/Python custom OpenAI-compatible base URL examples.
- [TKEN Codex Client Kit](https://github.com/vivian254338489/tken-codex-client-kit) - Codex-style client config kit.
- [TKEN OpenClaw Client Kit](https://github.com/vivian254338489/tken-openclaw-client-kit) - OpenClaw-style provider config kit.
- [TKEN Cursor/Windsurf Base URL Guide](https://github.com/vivian254338489/tken-cursor-windsurf-base-url-guide) - custom API base URL examples.
- [TKEN AI SDK Provider Template](https://github.com/vivian254338489/tken-ai-sdk-provider-template) - JavaScript provider template.

## Open WebUI, LiteLLM, And Gateways

- [LiteLLM](https://docs.litellm.ai/) - proxy and SDK for using many LLM providers through OpenAI-style request and response formats, with routing, retry, fallback, and spend controls.
- [LiteLLM OpenAI-Compatible Config Wizard](https://github.com/vivian254338489/litellm-openai-compatible-config-wizard) - offline LiteLLM-style provider YAML, fallback notes, env examples, and smoke tests.
- [LiteLLM Fallback Rate Limit Lab](https://github.com/vivian254338489/litellm-fallback-rate-limit-lab) - local lab for 429, timeout, server error, retry, and fallback route behavior before production rollout.
- [LiteLLM Pricing Metadata Diff](https://github.com/vivian254338489/litellm-pricing-metadata-diff) - offline diff CLI for model price, context window, and capability metadata snapshots. Example values must be verified against current provider docs.
- [LLM Gateway Usage Observability Starter](https://github.com/vivian254338489/llm-gateway-usage-observability-starter) - offline usage summaries, route counts, estimated cost rows, latency/error buckets, and redaction checklist for compatible gateway logs.
- [OpenAI-Compatible Log Redaction Kit](https://github.com/vivian254338489/openai-compatible-log-redaction-kit) - offline request/response log redaction, finding reports, and safe GitHub issue snippets for compatible gateway debugging.
- [Open WebUI OpenAI-Compatible Connections](https://docs.openwebui.com/getting-started/quick-start/connect-a-provider/starting-with-openai-compatible) - setup guide for connecting Open WebUI to compatible cloud providers, local servers, and gateway URLs.
- [OpenWebUI TokenFlow Starter](https://github.com/vivian254338489/openwebui-tokenflow-starter) - Docker Compose starter, sanitized config generator, and smoke-test checklist for connecting Open WebUI to a unified compatible gateway.
- [Open WebUI Gateway Recipes](https://github.com/vivian254338489/open-webui-gateway-recipes) - provider-neutral Open WebUI recipes for compatible gateway base URLs, safe environment examples, and troubleshooting.
- [Vercel AI Gateway OpenAI-Compatible API](https://vercel.com/docs/ai-gateway/openai-compat) - OpenAI-compatible gateway endpoint for using existing OpenAI SDK clients with Vercel AI Gateway.
- [Helicone AI Gateway](https://docs.helicone.ai/gateway/overview) - OpenAI-compatible gateway with observability, routing, and fallback workflows.
- [ai-panel](https://github.com/ai-dashboad/ai-panel) - MIT-licensed self-hosted AI API gateway in Go and React, with OpenAI and Anthropic compatibility, key-pool failover, rate limits, and prepaid usage billing.
- [LangChain ChatOpenAI custom base URL](https://docs.langchain.com/oss/javascript/integrations/chat/openai) - JavaScript ChatOpenAI configuration for compatible providers and proxies that use custom API base URLs.
- [vLLM OpenAI-Compatible Server](https://docs.vllm.ai/en/latest/serving/openai_compatible_server.html) - local or hosted model server exposing OpenAI-compatible completions and chat APIs.
- [TKEN Open WebUI Pipelines](https://github.com/vivian254338489/tken-openwebui-pipelines) - Open WebUI Pipelines connector.
- [OpenWebUI OpenAI-Compatible Setup Wizard](https://github.com/vivian254338489/openwebui-openai-compatible-setup-wizard) - offline provider setup checklist, `.env` examples, and smoke tests for Open WebUI users.
- [TKEN Open WebUI Provider Pack](https://github.com/vivian254338489/tken-openwebui-provider-pack) - Open WebUI-style provider settings.
- [TKEN LiteLLM Router Config Pack](https://github.com/vivian254338489/tken-litellm-router-config-pack) - LiteLLM-style low-cost default and premium fallback configs.
- [TKEN Cloudflare Worker AI Proxy](https://github.com/vivian254338489/tken-cloudflare-worker-ai-proxy) - edge proxy template.
- [TKEN FastAPI AI Gateway Starter](https://github.com/vivian254338489/tken-fastapi-ai-gateway-starter) - FastAPI compatible gateway starter.
- [TKEN Express AI Gateway Starter](https://github.com/vivian254338489/tken-express-ai-gateway-starter) - Express gateway starter.

## Cost, Monitoring, And Troubleshooting

- [AI API Cost Calculator](https://github.com/vivian254338489/tken-ai-api-cost-calculator) - static calculator, live demo included.
- [AI Gateway Pricing Metadata Kit](https://github.com/vivian254338489/ai-gateway-pricing-metadata-kit) - editable model metadata, example pricing table, and budget-routing notes for compatible gateways.
- [OpenAI-Compatible Billing Reconciliation Kit](https://github.com/vivian254338489/openai-compatible-billing-reconciliation-kit) - offline usage-log and billing-ledger reconciliation for compatible gateways and balance-based API accounts.
- [LLM Cost Attribution Recipes](https://github.com/vivian254338489/llm-cost-attribution-recipes) - offline cost attribution by user, workspace, team, feature, route, model, retry, cache miss, and tool call.
- [OpenAI-Compatible Cost Guardrail Kit](https://github.com/vivian254338489/openai-compatible-cost-guardrail-kit) - offline budget policy checks for compatible gateway usage logs before costs surprise a team.
- [OpenAI-Compatible SLA Incident Drill Kit](https://github.com/vivian254338489/openai-compatible-sla-incident-drill-kit) - offline SLA drill checks for latency, streaming, fallback, rollback, and support/status-page readiness.
- [OpenAI-Compatible Endpoint Tester](https://github.com/vivian254338489/openai-compatible-endpoint-tester) - CLI checks for `base_url`, `/v1/models`, and `/v1/chat/completions`.
- [OpenAI-Compatible JSON Mode Validator](https://github.com/vivian254338489/openai-compatible-json-mode-validator) - JSON mode, structured output, and schema validation compatibility checks.
- [JSON Mode Structured Output Cookbook](https://github.com/vivian254338489/json-mode-structured-output-cookbook) - provider-neutral recipes for valid JSON parsing, schema validation, and narrow repair prompts across compatible gateways.
- [Structured Output Compat Matrix](https://github.com/vivian254338489/structured-output-compat-matrix) - offline compatibility matrix for strict JSON Schema, response schema, JSON mode, and structured-output observations across compatible providers.
- [OpenAI-Compatible Rate Limit Retry Kit](https://github.com/vivian254338489/openai-compatible-rate-limit-retry-kit) - 429, timeout, backoff, jitter, and fallback `base_url` examples.
- [TKEN API Cost Calculator](https://github.com/vivian254338489/tken-api-cost-calculator) - compare premium-only usage against routed usage.
- [TKEN API Health Monitor](https://github.com/vivian254338489/tken-api-health-monitor) - CLI and local status page.
- [TKEN AI API Status Page Template](https://github.com/vivian254338489/tken-ai-api-status-page-template) - status page template.
- [TKEN AI API Troubleshooting Guide](https://github.com/vivian254338489/tken-ai-api-troubleshooting-guide) - base URL, auth, CORS, gateway, and model routing errors.

## Guides

- [DeepSeek/Qwen OpenAI-Compatible Guide](https://github.com/vivian254338489/deepseek-qwen-openai-compatible-guide) - using DeepSeek/Qwen-style model routes from compatible clients.
- [TKEN Chinese Model API Guide](https://github.com/vivian254338489/tken-chinese-model-api-guide) - Chinese model routes with one API base URL.
- [TKEN ChatGPT Gateway 3-Minute Guide](https://github.com/vivian254338489/tken-chatgpt-gateway-3-minute-guide) - quick gateway setup.
- [TKEN GPT vs Claude Routing Guide](https://github.com/vivian254338489/tken-gpt-vs-claude-routing-guide) - route tasks by model strengths.
- [TKEN Cheapest AI API 2026](https://github.com/vivian254338489/tken-cheapest-ai-api-2026) - route-based AI API cost guide. Verify current pricing before relying on public claims.

## Launch And Content Assets

- [OpenAI-Compatible Agent Tooling Landing](https://github.com/vivian254338489/openai-compatible-agent-tooling-landing) - GitHub Pages landing page for agent, MCP, Cursor, Continue, Open WebUI, LiteLLM, and TKEN evaluation paths.
- [TKEN Reddit Launch Pack](https://github.com/vivian254338489/tken-reddit-launch-pack) - soft-launch drafts.
- [TKEN AI API Video Script Pack](https://github.com/vivian254338489/tken-ai-api-video-script-pack) - short-form video scripts.
- [TKEN AI API SEO Landing Kit](https://github.com/vivian254338489/tken-ai-api-seo-landing-kit) - static SEO landing pages.

## Safety Notes

- OpenAI-compatible does not mean every provider supports the same models, streaming format, tool calls, JSON mode, rate limits, billing, or data policy.
- Keep provider base URLs, keys, and model names in environment variables.
- Test non-streaming chat before streaming/tool calls.
- Track routing decisions and fallback reasons.
- Verify current provider docs, pricing, and terms before production use.

## Contributing

Useful additions:

- provider-neutral setup notes
- reproducible examples
- troubleshooting guides
- security checklists
- migration recipes

Avoid:

- unsupported benchmark claims
- fake "official partner" language
- hardcoded API keys
- spammy directory stuffing

Before suggesting a resource, read [CONTRIBUTING.md](CONTRIBUTING.md) and use the issue templates for resource suggestions or link/claim fixes.

See [CURATION.md](CURATION.md) for inclusion standards, TKEN affiliation handling, review checks, removal rules, and public movement gates.

## Disclosure

This list is maintained by TKEN-related tooling contributors. It is not affiliated with OpenAI, Anthropic, ChatGPT, Claude, Codex, OpenClaw, Railway, Vercel, Docker, Reddit, YouTube, TikTok, DeepSeek, Qwen, Open WebUI, Continue, or LiteLLM.
