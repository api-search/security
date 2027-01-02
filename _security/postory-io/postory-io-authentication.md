---
anonymous_access: false
api_key_in: []
api_specs:
- filename: postory-io-account-api-openapi.yml
  format: yaml
  label: Postory Account API
  slug: postory-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postory-io/openapi/postory-io-account-api-openapi.yml
- filename: postory-io-accounts-api-openapi.yml
  format: yaml
  label: Postory Accounts API
  slug: postory-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postory-io/openapi/postory-io-accounts-api-openapi.yml
- filename: postory-io-archive-api-openapi.yml
  format: yaml
  label: Postory Archive API
  slug: postory-io-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postory-io/openapi/postory-io-archive-api-openapi.yml
- filename: postory-io-deliveries-api-openapi.yml
  format: yaml
  label: Postory Deliveries API
  slug: postory-io-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postory-io/openapi/postory-io-deliveries-api-openapi.yml
- filename: postory-io-drafts-api-openapi.yml
  format: yaml
  label: Postory Drafts API
  slug: postory-io-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postory-io/openapi/postory-io-drafts-api-openapi.yml
- filename: postory-io-elements-api-openapi.yml
  format: yaml
  label: Postory Elements API
  slug: postory-io-elements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postory-io/openapi/postory-io-elements-api-openapi.yml
- filename: postory-io-feeds-api-openapi.yml
  format: yaml
  label: Postory Feeds API
  slug: postory-io-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postory-io/openapi/postory-io-feeds-api-openapi.yml
- filename: postory-io-generation-api-openapi.yml
  format: yaml
  label: Postory Generation API
  slug: postory-io-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postory-io/openapi/postory-io-generation-api-openapi.yml
- filename: postory-io-images-api-openapi.yml
  format: yaml
  label: Postory Images API
  slug: postory-io-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postory-io/openapi/postory-io-images-api-openapi.yml
- filename: postory-io-imports-api-openapi.yml
  format: yaml
  label: Postory Imports API
  slug: postory-io-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postory-io/openapi/postory-io-imports-api-openapi.yml
- filename: postory-io-insights-api-openapi.yml
  format: yaml
  label: Postory Insights API
  slug: postory-io-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postory-io/openapi/postory-io-insights-api-openapi.yml
- filename: postory-io-instructions-api-openapi.yml
  format: yaml
  label: Postory Instructions API
  slug: postory-io-instructions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postory-io/openapi/postory-io-instructions-api-openapi.yml
- filename: postory-io-labels-api-openapi.yml
  format: yaml
  label: Postory Labels API
  slug: postory-io-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postory-io/openapi/postory-io-labels-api-openapi.yml
- filename: postory-io-media-api-openapi.yml
  format: yaml
  label: Postory Media API
  slug: postory-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postory-io/openapi/postory-io-media-api-openapi.yml
- filename: postory-io-posts-api-openapi.yml
  format: yaml
  label: Postory Posts API
  slug: postory-io-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postory-io/openapi/postory-io-posts-api-openapi.yml
- filename: postory-io-sets-api-openapi.yml
  format: yaml
  label: Postory Sets API
  slug: postory-io-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postory-io/openapi/postory-io-sets-api-openapi.yml
- filename: postory-io-skills-api-openapi.yml
  format: yaml
  label: Postory Skills API
  slug: postory-io-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postory-io/openapi/postory-io-skills-api-openapi.yml
- filename: postory-io-tool-connectors-api-openapi.yml
  format: yaml
  label: Postory Tool connectors API
  slug: postory-io-tool-connectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postory-io/openapi/postory-io-tool-connectors-api-openapi.yml
- filename: postory-io-videos-api-openapi.yml
  format: yaml
  label: Postory Videos API
  slug: postory-io-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postory-io/openapi/postory-io-videos-api-openapi.yml
- filename: postory-io-voices-api-openapi.yml
  format: yaml
  label: Postory Voices API
  slug: postory-io-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postory-io/openapi/postory-io-voices-api-openapi.yml
- filename: postory-io-webhooks-api-openapi.yml
  format: yaml
  label: Postory Webhooks API
  slug: postory-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postory-io/openapi/postory-io-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Postory Authentication
name_suffix: Authentication
oauth_flows: []
overview: Postory secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Postory
provider_slug: postory-io
scheme_count: 2
schemes:
- applies_to:
  - REST API
  - MCP server
  bearerFormat: pst_ API key
  header: 'Authorization: Bearer pst_…'
  key_management: Create and manage keys in Settings → API keys. A key is shown once. Revoking a key stops it at once and cancels the posts it scheduled. Rotating gives a new key; the old one works for 24 more hours.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/postory-io-openapi.yml
  - https://postory.io/docs/api/authentication
  type: http
- applies_to:
  - MCP server
  description: AI apps connect to https://postory.io/mcp with OAuth sign-in and a consent screen choosing postory:* scopes.
  name: mcpOAuth
  sources:
  - https://postory.io/features/mcp/agent.md
  type: oauth2
slug: postory-io-authentication
source_filename: postory-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://postory.io/docs/api/authentication\ndocs: https://postory.io/docs/api/authentication\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: pst_ API key\n  header: 'Authorization: Bearer pst_…'\n  sources:\n  - openapi/postory-io-openapi.yml\n  - https://postory.io/docs/api/authentication\n  key_management: Create and manage keys in Settings → API keys. A key is shown once. Revoking a key stops it at once and cancels the posts it scheduled. Rotating gives a new key; the old one works for 24 more hours.\n  applies_to:\n  - REST API\n  - MCP server\n- name: mcpOAuth\n  type: oauth2\n  description: AI apps connect to https://postory.io/mcp with OAuth sign-in and a consent screen choosing postory:* scopes.\n  sources:\n  - https://postory.io/features/mcp/agent.md\n  applies_to:\n  - MCP server\n"
source_yaml_url: https://artifacts.apis.io/postory-io/authentication/postory-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Social Media
- Scheduling
- Content Publishing
- Artificial Intelligence
- MCP
- Webhook
- Open Source
- Marketing
---
