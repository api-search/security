---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mentions-dev-account-api-openapi.yml
  format: yaml
  label: Mentions.dev Account API
  slug: mentions-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-account-api-openapi.yml
- filename: mentions-dev-agent-sign-up-api-openapi.yml
  format: yaml
  label: Mentions.dev Agent sign-up API
  slug: mentions-dev-agent-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-agent-sign-up-api-openapi.yml
- filename: mentions-dev-analytics-api-openapi.yml
  format: yaml
  label: Mentions.dev Analytics API
  slug: mentions-dev-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-analytics-api-openapi.yml
- filename: mentions-dev-answers-api-openapi.yml
  format: yaml
  label: Mentions.dev Answers API
  slug: mentions-dev-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-answers-api-openapi.yml
- filename: mentions-dev-brands-api-openapi.yml
  format: yaml
  label: Mentions.dev Brands API
  slug: mentions-dev-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-brands-api-openapi.yml
- filename: mentions-dev-events-api-openapi.yml
  format: yaml
  label: Mentions.dev Events API
  slug: mentions-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-events-api-openapi.yml
- filename: mentions-dev-mentions-api-openapi.yml
  format: yaml
  label: Mentions.dev Mentions API
  slug: mentions-dev-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-mentions-api-openapi.yml
- filename: mentions-dev-monitors-api-openapi.yml
  format: yaml
  label: Mentions.dev Monitors API
  slug: mentions-dev-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-monitors-api-openapi.yml
- filename: mentions-dev-reviews-api-openapi.yml
  format: yaml
  label: Mentions.dev Reviews API
  slug: mentions-dev-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-reviews-api-openapi.yml
- filename: mentions-dev-rules-api-openapi.yml
  format: yaml
  label: Mentions.dev Rules API
  slug: mentions-dev-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-rules-api-openapi.yml
- filename: mentions-dev-search-api-openapi.yml
  format: yaml
  label: Mentions.dev Search API
  slug: mentions-dev-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-search-api-openapi.yml
- filename: mentions-dev-social-api-openapi.yml
  format: yaml
  label: Mentions.dev Social API
  slug: mentions-dev-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-social-api-openapi.yml
- filename: mentions-dev-views-api-openapi.yml
  format: yaml
  label: Mentions.dev Views API
  slug: mentions-dev-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-views-api-openapi.yml
- filename: mentions-dev-webhooks-api-openapi.yml
  format: yaml
  label: Mentions.dev Webhooks API
  slug: mentions-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mentions-dev/openapi/mentions-dev-webhooks-api-openapi.yml
auth_types: []
description: Authentication methods for Mentions.dev
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Mentions.dev Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mentions.dev declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Mentions.dev
provider_slug: mentions-dev
scheme_count: 2
schemes:
- evidence: Calls to `/v1` operations carry an API key in the `Authorization` header.
  header: Authorization
  location: header
  name: API Key
  type: http-bearer
- evidence: 'The agent sends its name, up to 32 characters, to `POST https://mentions.dev/api/auth/agent-sign-up` as JSON. The answer is a device authorization response (RFC 8628): `device_code`, `user_code`, `verification_uri_complete`, `expires_in` and `interval`.'
  flows:
  - device_code
  name: Agent device authorization
  token_url: https://mentions.dev/api/auth/agent-sign-up/keys
  type: oauth2
slug: mentions-dev-authentication
source_filename: mentions-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://mentions.dev/docs/authentication.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://mentions.dev/docs/authentication.md\nsources:\n- https://mentions.dev/docs/authentication.md\n- https://mentions.dev/docs/agent-sign-up/keys.md\n- https://mentions.dev/docs/authentication\ndescription: Authentication methods for Mentions.dev\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: Calls to `/v1` operations carry an API key in the `Authorization` header.\n  location: header\n  header: Authorization\n- type: oauth2\n  name: Agent device authorization\n  evidence: 'The agent sends its name, up to 32 characters, to `POST https://mentions.dev/api/auth/agent-sign-up` as JSON. The answer is a device\n    authorization response (RFC 8628): `device_code`, `user_code`, `verification_uri_complete`, `expires_in` and `interval`.'\n  flows:\n  - device_code\n  token_url: https://mentions.dev/api/auth/agent-sign-up/keys\ndocs: https://mentions.dev/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/mentions-dev/authentication/mentions-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Brand Monitoring
- AI Visibility
- Answer Engine Optimization
- Social Listening
- Reviews
- Search
- MCP
- AI Agents
---
