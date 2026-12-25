---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Lucidic AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lucidic AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Lucidic AI
provider_slug: lucidic-ai
scheme_count: 1
schemes:
- env_var: LUCIDIC_API_KEY
  evidence: 'lucidicai/api/client.py: headers["Authorization"] = f"Api-Key {self.config.api_key}"'
  format: Api-Key <key>
  in: header
  name: Authorization
  scopes_note: 'A 403 is raised as InsufficientScopeError: "Usually a missing capability scope: required_scope names the missing resource:verb when the backend reports it." Agent-bound keys exist ("an agent-bound key can''t create new agents"). No scope list is published.'
  type: apiKey
slug: lucidic-ai-authentication
source_filename: lucidic-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://github.com/Lucidic-AI/Lucidic-Python/blob/main/lucidicai/api/client.py\ndocs: https://github.com/Lucidic-AI/Lucidic-Python#readme\nschemes:\n- type: apiKey\n  in: header\n  name: Authorization\n  format: Api-Key <key>\n  evidence: 'lucidicai/api/client.py: headers[\"Authorization\"] = f\"Api-Key {self.config.api_key}\"'\n  env_var: LUCIDIC_API_KEY\n  scopes_note: 'A 403 is raised as InsufficientScopeError: \"Usually a missing capability scope: required_scope names the missing resource:verb when the backend reports it.\" Agent-bound keys exist (\"an agent-bound key can''t create new agents\"). No scope list is published.'\nwebhook_signing:\n  env_var: LUCIDIC_WEBHOOK_SECRET\n  note: Eval-run webhooks are signed; the SDK receiver answers 401 for a \"bad or stale signature (keep the clock NTP-synced)\". The secret is \"comma-separated while rotating\".\nnote: The docs at docs.lucidic.ai are login-gated (302 to /login);\
  \ this profile is read from the official open-source Python SDK.\n"
source_yaml_url: https://artifacts.apis.io/lucidic-ai/authentication/lucidic-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- Model Training
- Post-Training
- Agent Evaluation
- Machine Learning
---
