---
anonymous_access: false
api_key_in: []
api_specs:
- filename: usedby-ai-changes-api-openapi.yml
  format: yaml
  label: usedby.ai Changes API
  slug: usedby-ai-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedby-ai/openapi/usedby-ai-changes-api-openapi.yml
- filename: usedby-ai-companies-api-openapi.yml
  format: yaml
  label: usedby.ai Companies API
  slug: usedby-ai-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedby-ai/openapi/usedby-ai-companies-api-openapi.yml
- filename: usedby-ai-compare-api-openapi.yml
  format: yaml
  label: usedby.ai Compare API
  slug: usedby-ai-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedby-ai/openapi/usedby-ai-compare-api-openapi.yml
- filename: usedby-ai-peers-api-openapi.yml
  format: yaml
  label: usedby.ai Peers API
  slug: usedby-ai-peers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedby-ai/openapi/usedby-ai-peers-api-openapi.yml
- filename: usedby-ai-shortlist-api-openapi.yml
  format: yaml
  label: usedby.ai Shortlist API
  slug: usedby-ai-shortlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedby-ai/openapi/usedby-ai-shortlist-api-openapi.yml
- filename: usedby-ai-tools-api-openapi.yml
  format: yaml
  label: usedby.ai Tools API
  slug: usedby-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedby-ai/openapi/usedby-ai-tools-api-openapi.yml
- filename: usedby-ai-usedby-api-api-openapi.yml
  format: yaml
  label: usedby.ai Usedby API
  slug: usedby-ai-usedby-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedby-ai/openapi/usedby-ai-usedby-api-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: usedby.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: usedby.ai secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: usedby.ai
provider_slug: usedby-ai
scheme_count: 1
schemes:
- description: Optional operator-issued key. api:read permits identified requests; only explicit data:bulk permits pagination beyond 200 rows (up to 10000). Regional edge quotas still apply.
  name: AgentBearer
  scheme: bearer
  sources:
  - openapi/usedby-ai-openapi.json
  type: http
slug: usedby-ai-authentication
source_filename: usedby-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/usedby-ai-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: AgentBearer\n  type: http\n  scheme: bearer\n  description: Optional operator-issued key. api:read permits identified requests; only explicit\n    data:bulk permits pagination beyond 200 rows (up to 10000). Regional edge quotas still apply.\n  sources:\n  - openapi/usedby-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/usedby-ai/authentication/usedby-ai-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Data Platform
- Software-as-a-Service
- Analytics
---
