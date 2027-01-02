---
anonymous_access: false
api_key_in:
- cookie
- header
api_specs:
- filename: gixo-ai-account-api-openapi.yml
  format: yaml
  label: Gixo Account API
  slug: gixo-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-account-api-openapi.yml
- filename: gixo-ai-arc-api-openapi.yml
  format: yaml
  label: Gixo Arc API
  slug: gixo-ai-arc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-arc-api-openapi.yml
- filename: gixo-ai-business-api-openapi.yml
  format: yaml
  label: Gixo Business API
  slug: gixo-ai-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-business-api-openapi.yml
- filename: gixo-ai-folio-api-openapi.yml
  format: yaml
  label: Gixo Folio API
  slug: gixo-ai-folio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-folio-api-openapi.yml
- filename: gixo-ai-keystoneapi-api-openapi.yml
  format: yaml
  label: Gixo Keystone API
  slug: gixo-ai-keystoneapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-keystoneapi-api-openapi.yml
- filename: gixo-ai-lex-api-openapi.yml
  format: yaml
  label: Gixo Lex API
  slug: gixo-ai-lex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-lex-api-openapi.yml
- filename: gixo-ai-lumen-api-openapi.yml
  format: yaml
  label: Gixo Lumen API
  slug: gixo-ai-lumen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-lumen-api-openapi.yml
- filename: gixo-ai-platformcatalog-api-openapi.yml
  format: yaml
  label: Gixo Platform Catalog API
  slug: gixo-ai-platformcatalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-platformcatalog-api-openapi.yml
- filename: gixo-ai-platformcommerce-api-openapi.yml
  format: yaml
  label: Gixo Platform Commerce API
  slug: gixo-ai-platformcommerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-platformcommerce-api-openapi.yml
- filename: gixo-ai-platformcredentials-api-openapi.yml
  format: yaml
  label: Gixo Platform Credentials API
  slug: gixo-ai-platformcredentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-platformcredentials-api-openapi.yml
- filename: gixo-ai-platformevaluation-api-openapi.yml
  format: yaml
  label: Gixo Platform Evaluation API
  slug: gixo-ai-platformevaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-platformevaluation-api-openapi.yml
- filename: gixo-ai-platformnative-api-openapi.yml
  format: yaml
  label: Gixo Platform Native API
  slug: gixo-ai-platformnative-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-platformnative-api-openapi.yml
- filename: gixo-ai-platformsandbox-api-openapi.yml
  format: yaml
  label: Gixo Platform Sandbox API
  slug: gixo-ai-platformsandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-platformsandbox-api-openapi.yml
- filename: gixo-ai-prism-api-openapi.yml
  format: yaml
  label: Gixo Prism API
  slug: gixo-ai-prism-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-prism-api-openapi.yml
- filename: gixo-ai-quill-api-openapi.yml
  format: yaml
  label: Gixo Quill API
  slug: gixo-ai-quill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gixo-ai/openapi/gixo-ai-quill-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Gixo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gixo secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Gixo
provider_slug: gixo-ai
scheme_count: 3
schemes:
- bearerFormat: gixo_live_<prefix>_<secret>
  description: An Enterprise API key from Settings > Integrations. The X-Gixo-Api-Key header is accepted too.
  name: GixoApiKey
  scheme: bearer
  sources:
  - openapi/gixo-ai-enterprise-api-openapi.yml
  - openapi/gixo-ai-platform-api-openapi.yml
  type: http
- description: Your existing Gixo browser session. API keys cannot create purchases.
  in: cookie
  name: GixoSession
  parameter: .gixo.auth
  sources:
  - openapi/gixo-ai-platform-api-openapi.yml
  type: apiKey
- description: Obtain the request token from GET /api/platform/commerce/csrf in the same browser session.
  in: header
  name: GixoCsrf
  parameter: X-CSRF-TOKEN
  sources:
  - openapi/gixo-ai-platform-api-openapi.yml
  type: apiKey
slug: gixo-ai-authentication
source_filename: gixo-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://gixo.ai/docs/api\n- https://gixo.ai/platform/native-guide.html\n- https://gixo.ai/docs/mcp\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\n  - header\nschemes:\n- name: GixoApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: gixo_live_<prefix>_<secret>\n  description: An Enterprise API key from Settings > Integrations. The X-Gixo-Api-Key header is accepted too.\n  sources:\n  - openapi/gixo-ai-enterprise-api-openapi.yml\n  - openapi/gixo-ai-platform-api-openapi.yml\n- name: GixoSession\n  type: apiKey\n  in: cookie\n  parameter: .gixo.auth\n  description: Your existing Gixo browser session. API keys cannot create purchases.\n  sources:\n  - openapi/gixo-ai-platform-api-openapi.yml\n- name: GixoCsrf\n  type: apiKey\n  in: header\n  parameter: X-CSRF-TOKEN\n  description: Obtain the request token from GET /api/platform/commerce/csrf in the same browser session.\n  sources:\n  - openapi/gixo-ai-platform-api-openapi.yml\n\
  docs: https://gixo.ai/docs/api\nderived_from: openapi/gixo-ai-enterprise-api-openapi.yml, openapi/gixo-ai-platform-api-openapi.yml\nnotes_from_docs:\n- 'Enterprise keys: Authorization: Bearer gixo_live_<prefix>_<secret>, created under Settings > Integrations; Gixo stores a hash, not the key.'\n- 'Platform keys: gixo_platform_..., environments sandbox / evaluation (one day) / production (1 to 90 days); sending both Authorization and X-Gixo-Api-Key returns 401 AMBIGUOUS_CREDENTIAL.'\n- 'MCP: OAuth via Descope (https://api.descope.com/v1/apps/P2yXWEVRAEwWI9eoFudc9pBAO9S4) per https://gixo.ai/.well-known/oauth-protected-resource/mcp, or an Enterprise key with the mcp scope for unattended clients.'\n"
source_yaml_url: https://artifacts.apis.io/gixo-ai/authentication/gixo-ai-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Artificial Intelligence
- Presentations
- Proposals
- Content Generation
- Legal
- Charts
- MCP
- Project Management
- Documents
---
