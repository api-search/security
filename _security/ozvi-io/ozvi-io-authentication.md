---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ozvi-io-account-api-openapi.yml
  format: yaml
  label: Ozvi Account API
  slug: ozvi-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-account-api-openapi.yml
- filename: ozvi-io-board-api-openapi.yml
  format: yaml
  label: Ozvi Board API
  slug: ozvi-io-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-board-api-openapi.yml
- filename: ozvi-io-changelog-api-openapi.yml
  format: yaml
  label: Ozvi Changelog API
  slug: ozvi-io-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-changelog-api-openapi.yml
- filename: ozvi-io-comments-api-openapi.yml
  format: yaml
  label: Ozvi Comments API
  slug: ozvi-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-comments-api-openapi.yml
- filename: ozvi-io-integrations-api-openapi.yml
  format: yaml
  label: Ozvi Integrations API
  slug: ozvi-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-integrations-api-openapi.yml
- filename: ozvi-io-items-api-openapi.yml
  format: yaml
  label: Ozvi Items API
  slug: ozvi-io-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-items-api-openapi.yml
- filename: ozvi-io-people-api-openapi.yml
  format: yaml
  label: Ozvi People API
  slug: ozvi-io-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-people-api-openapi.yml
- filename: ozvi-io-votes-api-openapi.yml
  format: yaml
  label: Ozvi Votes API
  slug: ozvi-io-votes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozvi-io/openapi/ozvi-io-votes-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Ozvi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ozvi secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Ozvi
provider_slug: ozvi-io
scheme_count: 2
schemes:
- description: Personal access token of this project (ozvi_pat_<slug>_…), created in Ozvi → My API tokens. Its scope (read < write < triage) is capped by the owner's current role. OAuth tokens are issued for MCP only and are refused here.
  name: bearer
  note: A token acts as the person who created it, with the smaller of the token's scope and that person's current role. Tokens never work across boards. Requests from browsers are not supported (no CORS).
  scheme: bearer
  sources:
  - openapi/ozvi-io-openapi.yml
  token_prefix: ozvi_pat_<board>_
  type: http
- applies_to: MCP server only (/<board>/mcp)
  client_id_metadata_document_supported: true
  description: Apps with connectors (Claude.ai, ChatGPT and others) sign in through OAuth; OAuth tokens are bound to the MCP resource (RFC 8707) and are refused by the REST API with token_audience.
  flows:
    authorizationCode:
      authorizationUrl: https://ozvi.io/feedback/oauth/authorize
      pkce: S256
      tokenUrl: https://ozvi.io/feedback/oauth/token
  name: mcp-oauth
  registration_endpoint: https://ozvi.io/feedback/oauth/register
  scopes:
  - read
  - write
  - triage
  sources:
  - https://ozvi.io/.well-known/oauth-authorization-server/feedback
  - https://ozvi.io/.well-known/oauth-protected-resource/feedback/mcp
  type: oauth2
slug: ozvi-io-authentication
source_filename: ozvi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://ozvi.io/docs/api\n- https://ozvi.io/docs/mcp\n- openapi/ozvi-io-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: Personal access token of this project (ozvi_pat_<slug>_…), created in Ozvi → My API tokens. Its scope\n    (read < write < triage) is capped by the owner's current role. OAuth tokens are issued for MCP only and are\n    refused here.\n  sources:\n  - openapi/ozvi-io-openapi.yml\n  token_prefix: ozvi_pat_<board>_\n  note: A token acts as the person who created it, with the smaller of the token's scope and that person's current\n    role. Tokens never work across boards. Requests from browsers are not supported (no CORS).\n- name: mcp-oauth\n  type: oauth2\n  applies_to: MCP server only (/<board>/mcp)\n  description: Apps with connectors (Claude.ai, ChatGPT and others) sign in through OAuth; OAuth tokens are bound\n    to the\
  \ MCP resource (RFC 8707) and are refused by the REST API with token_audience.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://ozvi.io/feedback/oauth/authorize\n      tokenUrl: https://ozvi.io/feedback/oauth/token\n      pkce: S256\n  registration_endpoint: https://ozvi.io/feedback/oauth/register\n  client_id_metadata_document_supported: true\n  scopes:\n  - read\n  - write\n  - triage\n  sources:\n  - https://ozvi.io/.well-known/oauth-authorization-server/feedback\n  - https://ozvi.io/.well-known/oauth-protected-resource/feedback/mcp\ndocs: https://ozvi.io/docs/api\n"
source_yaml_url: https://artifacts.apis.io/ozvi-io/authentication/ozvi-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Customer Feedback
- Bug Reporting
- Feature Requests
- Product Roadmap
- Changelog
- MCP
- Webhook
- Self-Hosted
---
