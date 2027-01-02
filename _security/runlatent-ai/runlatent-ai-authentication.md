---
anonymous_access: false
api_key_in: []
api_specs:
- filename: runlatent-ai-openapi-generated.yml
  format: yaml
  label: Latent Scoring API
  slug: latent-scoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runlatent-ai/openapi/_ae-authored/runlatent-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Latent Authentication
name_suffix: Authentication
oauth_flows: []
overview: Latent declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Latent
provider_slug: runlatent-ai
scheme_count: 1
schemes:
- applies_to: Hosted scoring API (POST /score at https://app.runlatent.ai)
  env_var: LATENT_API_KEY
  failure: A 401 means the key is unknown, revoked, or expired.
  format: 'Authorization: Bearer <key>'
  header: Authorization
  in: header
  key_issuance: Shown once on the console's setup page after you first sign in; keys are set up with new customers on a call.
  key_lifetime: It lasts one year.
  name: bearerAuth
  scheme: bearer
  type: http
slug: runlatent-ai-authentication
source_filename: runlatent-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://runlatent.ai/docs/sdk
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://runlatent.ai/docs/sdk\nsources:\n- https://runlatent.ai/docs/sdk\n- https://runlatent.ai/docs/coding-agent.md\n- https://runlatent.ai/docs/quickstart.md\n- https://runlatent.ai/subprocessors\ndocs: https://runlatent.ai/docs/sdk\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer <key>'\n  env_var: LATENT_API_KEY\n  applies_to: Hosted scoring API (POST /score at https://app.runlatent.ai)\n  key_issuance: Shown once on the console's setup page after you first sign in; keys are set up with new customers on a call.\n  key_lifetime: It lasts one year.\n  failure: A 401 means the key is unknown, revoked, or expired.\nconsole_sign_in:\n  providers:\n  - GitHub\n  - Google\n  - email sign-in link (Resend)\n  note: Console (app.runlatent.ai) sign-in vendors per the subprocessors page; a session cookie lasts up to 30 days.\noauth: false\n"
source_yaml_url: https://artifacts.apis.io/runlatent-ai/authentication/runlatent-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- LLM
- Hallucination Detection
- Guardrails
- Observability
- Machine Learning
- Interpretability
---
