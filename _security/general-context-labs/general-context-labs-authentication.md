---
anonymous_access: false
api_key_in: []
api_specs:
- filename: general-context-labs-openapi-generated.yml
  format: yaml
  label: General Context Platform Collect API
  slug: general-context-platform-collect
  spec_type: OpenAPI
  url: https://artifacts.apis.io/general-context-labs/openapi/_ae-authored/general-context-labs-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: General Context Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: General Context Labs declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: General Context Labs
provider_slug: general-context-labs
scheme_count: 2
schemes:
- description: API keys are created in the console under the workspace's API keys page. "Keys start with `gck_` and are shown once, so keep yours in your secret manager."
  env_var: GENERALCONTEXT_API_KEY
  evidence: https://generalcontextlabs.com/docs/quickstart.md
  format: 'Authorization: Bearer $GENERALCONTEXT_API_KEY'
  header: Authorization
  in: header
  key_prefix: gck_
  name: bearer
  scheme: bearer
  type: http
- description: 'The OpenTelemetry Collector example sends the key as `headers: { x-api-key: "gck_..." }` to the OTLP traces endpoint.'
  evidence: https://generalcontextlabs.com/docs/opentelemetry.md
  header: x-api-key
  in: header
  name: x-api-key
  type: apiKey
slug: general-context-labs-authentication
source_filename: general-context-labs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://generalcontextlabs.com/docs/quickstart.md\ndocs: https://generalcontextlabs.com/docs/quickstart.md\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer $GENERALCONTEXT_API_KEY'\n  key_prefix: gck_\n  env_var: GENERALCONTEXT_API_KEY\n  description: API keys are created in the console under the workspace's API keys page. \"Keys start with `gck_` and are shown once, so keep yours in your secret manager.\"\n  evidence: https://generalcontextlabs.com/docs/quickstart.md\n- name: x-api-key\n  type: apiKey\n  in: header\n  header: x-api-key\n  description: 'The OpenTelemetry Collector example sends the key as `headers: { x-api-key: \"gck_...\" }` to the OTLP traces endpoint.'\n  evidence: https://generalcontextlabs.com/docs/opentelemetry.md\nkey_permissions:\n- name: Run the benchmark\n  description: '`benchmark pull` \"needs a key that can run the\
  \ benchmark: on **API keys**, create one with **Run the benchmark** checked. Keys that only send traffic are refused, so a leaked production key cannot read your tasks.\"'\n  evidence: https://generalcontextlabs.com/docs/cli.md\nkey_management:\n  storage: API keys are stored only as hashes and can be revoked at once.\n  evidence: https://generalcontextlabs.com/docs/security.md\noauth: false\nnote: No OAuth, OpenID Connect or mutual TLS is documented. Keys are per workspace; the console login is out of scope for the API.\n"
source_yaml_url: https://artifacts.apis.io/general-context-labs/authentication/general-context-labs-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- AI Evaluation
- Benchmarks
- Datasets
- Machine Learning
- Y Combinator
---
