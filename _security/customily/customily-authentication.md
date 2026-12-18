---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: customily-authentication-api-openapi.yml
  format: yaml
  label: Customily Authentication API
  slug: customily-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customily/openapi/customily-authentication-api-openapi.yml
- filename: customily-images-api-openapi.yml
  format: yaml
  label: Customily Images API
  slug: customily-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customily/openapi/customily-images-api-openapi.yml
- filename: customily-team-api-openapi.yml
  format: yaml
  label: Customily Team API
  slug: customily-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customily/openapi/customily-team-api-openapi.yml
- filename: customily-templates-api-openapi.yml
  format: yaml
  label: Customily Templates API
  slug: customily-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customily/openapi/customily-templates-api-openapi.yml
- filename: customily-vector-api-openapi.yml
  format: yaml
  label: Customily Vector API
  slug: customily-vector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/customily/openapi/customily-vector-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Customily Authentication
name_suffix: Authentication
oauth_flows: []
overview: Customily secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Customily
provider_slug: customily
scheme_count: 2
schemes:
- bearerFormat: JWT
  description: JWT Authorization header using the Bearer scheme. Token obtained from POST https://app.customily.com/api/token (application/x-www-form-urlencoded, grant_type=password&username=...&password=...). Response carries access_token, token_type Bearer and expires_in 2592000 (seconds, as published).
  name: Bearer
  required_for:
  - /api/Team (team management requires a JWT token)
  scheme: bearer
  sources:
  - openapi/customily-openapi.yml
  - https://github.com/Customily/Documentation/blob/main/AUTHENTICATION.md
  token_endpoint: https://app.customily.com/api/token
  token_lifetime_seconds: 2592000
  type: http
- accepted_on:
  - /api/Product/...
  - image upload endpoints
  description: Account API key generated under Account → Integrations ("Generate new API Key"). Acts as the account owner; regenerating the key revokes the previous one immediately. Accepted on template (/api/Product/...) and image upload endpoints; no call to /api/token is needed.
  in: header
  name: ApiKey
  parameter: x-api-key
  rotation: Regenerating the key in Account → Integrations revokes the previous one immediately.
  sources:
  - openapi/customily-openapi.yml
  - https://github.com/Customily/Documentation/blob/main/AUTHENTICATION.md
  type: apiKey
slug: customily-authentication
source_filename: customily-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: searched\nsource: https://github.com/Customily/Documentation/blob/main/AUTHENTICATION.md\ndocs: https://github.com/Customily/Documentation/blob/main/AUTHENTICATION.md\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  note: Two schemes. An account API key in the x-api-key header (recommended for integrations), or a JWT bearer token obtained\n    by exchanging username and password at POST /api/token (grant_type=password). Not recorded as OAuth 2.0 -- the spec declares\n    no oauth2 securityScheme and the docs publish no scopes.\nplan_requirement: Our standard $49/month plan does not support API integrations . You'll need to upgrade to an API-compatible\n  plan to use this integration.\nschemes:\n- name: Bearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: JWT Authorization header using the Bearer scheme. Token obtained from POST https://app.customily.com/api/token\n    (application/x-www-form-urlencoded,\
  \ grant_type=password&username=...&password=...). Response carries access_token, token_type\n    Bearer and expires_in 2592000 (seconds, as published).\n  token_endpoint: https://app.customily.com/api/token\n  token_lifetime_seconds: 2592000\n  required_for:\n  - /api/Team (team management requires a JWT token)\n  sources:\n  - openapi/customily-openapi.yml\n  - https://github.com/Customily/Documentation/blob/main/AUTHENTICATION.md\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Account API key generated under Account → Integrations (\"Generate new API Key\"). Acts as the account owner;\n    regenerating the key revokes the previous one immediately. Accepted on template (/api/Product/...) and image upload endpoints;\n    no call to /api/token is needed.\n  accepted_on:\n  - /api/Product/...\n  - image upload endpoints\n  rotation: Regenerating the key in Account → Integrations revokes the previous one immediately.\n  sources:\n  - openapi/customily-openapi.yml\n\
  \  - https://github.com/Customily/Documentation/blob/main/AUTHENTICATION.md\ndocs_also:\n- https://help.customily.com/articles/4638273057-customily-api-authentication\n- https://help.customily.com/articles/8574175414-how-to-generate-an-api-key\n"
source_yaml_url: https://artifacts.apis.io/customily/authentication/customily-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- E-Commerce
- Product Personalization
- Print On Demand
- Shopify
- Customization
- Product Customizer
- Canvas Rendering
---
