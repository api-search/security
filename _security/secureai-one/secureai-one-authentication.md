---
anonymous_access: false
api_key_in: []
api_specs:
- filename: secureai-one-approvals-api-openapi.yml
  format: yaml
  label: Secure AI Approvals API
  slug: secureai-one-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-approvals-api-openapi.yml
- filename: secureai-one-audit-api-openapi.yml
  format: yaml
  label: Secure AI Audit API
  slug: secureai-one-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-audit-api-openapi.yml
- filename: secureai-one-feedback-api-openapi.yml
  format: yaml
  label: Secure AI Feedback API
  slug: secureai-one-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-feedback-api-openapi.yml
- filename: secureai-one-gateway-api-openapi.yml
  format: yaml
  label: Secure AI Gateway API
  slug: secureai-one-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-gateway-api-openapi.yml
- filename: secureai-one-inspect-api-openapi.yml
  format: yaml
  label: Secure AI Inspect API
  slug: secureai-one-inspect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-inspect-api-openapi.yml
- filename: secureai-one-policy-api-openapi.yml
  format: yaml
  label: Secure AI Policy API
  slug: secureai-one-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-policy-api-openapi.yml
- filename: secureai-one-proxy-api-openapi.yml
  format: yaml
  label: Secure AI Proxy API
  slug: secureai-one-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-proxy-api-openapi.yml
- filename: secureai-one-redact-api-openapi.yml
  format: yaml
  label: Secure AI Redact API
  slug: secureai-one-redact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-redact-api-openapi.yml
- filename: secureai-one-restore-api-openapi.yml
  format: yaml
  label: Secure AI Restore API
  slug: secureai-one-restore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-restore-api-openapi.yml
- filename: secureai-one-sealed-api-openapi.yml
  format: yaml
  label: Secure AI Sealed API
  slug: secureai-one-sealed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-sealed-api-openapi.yml
- filename: secureai-one-usage-api-openapi.yml
  format: yaml
  label: Secure AI Usage API
  slug: secureai-one-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-usage-api-openapi.yml
- filename: secureai-one-chat-completions-api-openapi.yml
  format: yaml
  label: Secure AI Chat Completions API
  slug: secureai-one-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/secureai-one/openapi/secureai-one-chat-completions-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Secure AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Secure AI secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Secure AI
provider_slug: secureai-one
scheme_count: 1
schemes:
- description: A key created in Settings → Developer. Shown once; what is stored is its SHA-256.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/secureai-one-openapi.json
  type: http
slug: secureai-one-authentication
source_filename: secureai-one-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/secureai-one-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: A key created in Settings → Developer. Shown once; what is stored is its SHA-256.\n  sources:\n  - openapi/secureai-one-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/secureai-one/authentication/secureai-one-authentication.yml
summary_line: http · 1 scheme
tags:
- Private Search
- Artificial Intelligence
- Privacy
- Encryption
- Search Engines
---
