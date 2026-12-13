---
anonymous_access: false
api_key_in: []
api_specs:
- filename: preuve-ai-agency-api-openapi.yml
  format: yaml
  label: Preuve AI Agency API
  slug: preuve-ai-agency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preuve-ai/openapi/preuve-ai-agency-api-openapi.yml
- filename: preuve-ai-analyses-api-openapi.yml
  format: yaml
  label: Preuve AI Analyses API
  slug: preuve-ai-analyses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preuve-ai/openapi/preuve-ai-analyses-api-openapi.yml
- filename: preuve-ai-batches-api-openapi.yml
  format: yaml
  label: Preuve AI Batches API
  slug: preuve-ai-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preuve-ai/openapi/preuve-ai-batches-api-openapi.yml
- filename: preuve-ai-discovery-api-openapi.yml
  format: yaml
  label: Preuve AI Discovery API
  slug: preuve-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preuve-ai/openapi/preuve-ai-discovery-api-openapi.yml
- filename: preuve-ai-tools-api-openapi.yml
  format: yaml
  label: Preuve AI Tools API
  slug: preuve-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/preuve-ai/openapi/preuve-ai-tools-api-openapi.yml
auth_types: []
description: Authentication for Preuve AI API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Preuve AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Preuve AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Preuve AI
provider_slug: preuve-ai
scheme_count: 2
schemes:
- evidence: One API key, sent as a bearer token.
  header: Authorization
  how_to_obtain: Create a key at Account → API Keys or Dashboard → API keys; the key value (prv_…) is shown once and used as a bearer token.
  location: header
  name: Authorization
  scopes:
  - analysis:write
  - analysis:read
  - batch:write
  - batch:read
  - export:read
  - agency:write
  - agency:read
  type: http-bearer
- evidence: Integrations built before this form existed can keep sending the key in an `x-preuve-key` header; it works the same.
  header: x-preuve-key
  how_to_obtain: Create a key at Account → API Keys or Dashboard → API keys; the key value (prv_…) is shown once and sent in the x-preuve-key header.
  location: header
  name: x-preuve-key
  scopes:
  - analysis:write
  - analysis:read
  - batch:write
  - batch:read
  - export:read
  - agency:write
  - agency:read
  type: apiKey
slug: preuve-ai-authentication
source_filename: preuve-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.preuve.ai/authentication.md
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.preuve.ai/authentication.md\nsources:\n- https://docs.preuve.ai/authentication.md\n- https://docs.preuve.ai/quickstart.md\ndescription: Authentication for Preuve AI API\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: One API key, sent as a bearer token.\n  location: header\n  header: Authorization\n  scopes:\n  - analysis:write\n  - analysis:read\n  - batch:write\n  - batch:read\n  - export:read\n  - agency:write\n  - agency:read\n  how_to_obtain: Create a key at Account → API Keys or Dashboard → API keys; the key value (prv_…) is shown once and used as a bearer token.\n- type: apiKey\n  name: x-preuve-key\n  evidence: Integrations built before this form existed can keep sending the key in an `x-preuve-key` header; it works the same.\n  location: header\n  header: x-preuve-key\n  scopes:\n  - analysis:write\n  - analysis:read\n  - batch:write\n  -\
  \ batch:read\n  - export:read\n  - agency:write\n  - agency:read\n  how_to_obtain: Create a key at Account → API Keys or Dashboard → API keys; the key value (prv_…) is shown once and sent in the x-preuve-key\n    header.\ndocs: https://docs.preuve.ai/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/preuve-ai/authentication/preuve-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Startups
- Validation
- Market Research
- Software-as-a-Service
---
