---
anonymous_access: false
api_key_in: []
api_specs:
- filename: boltclaw-ai-agents-api-openapi.yml
  format: yaml
  label: Bolt Claw Agents API
  slug: boltclaw-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-agents-api-openapi.yml
- filename: boltclaw-ai-api-keys-api-openapi.yml
  format: yaml
  label: Bolt Claw API keys API
  slug: boltclaw-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-api-keys-api-openapi.yml
- filename: boltclaw-ai-automations-api-openapi.yml
  format: yaml
  label: Bolt Claw Automations API
  slug: boltclaw-ai-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-automations-api-openapi.yml
- filename: boltclaw-ai-conversations-api-openapi.yml
  format: yaml
  label: Bolt Claw Conversations API
  slug: boltclaw-ai-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-conversations-api-openapi.yml
- filename: boltclaw-ai-inbox-api-openapi.yml
  format: yaml
  label: Bolt Claw Inbox API
  slug: boltclaw-ai-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-inbox-api-openapi.yml
- filename: boltclaw-ai-leads-api-openapi.yml
  format: yaml
  label: Bolt Claw Leads API
  slug: boltclaw-ai-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-leads-api-openapi.yml
- filename: boltclaw-ai-links-api-openapi.yml
  format: yaml
  label: Bolt Claw Links API
  slug: boltclaw-ai-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-links-api-openapi.yml
- filename: boltclaw-ai-logs-api-openapi.yml
  format: yaml
  label: Bolt Claw Logs API
  slug: boltclaw-ai-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-logs-api-openapi.yml
- filename: boltclaw-ai-media-api-openapi.yml
  format: yaml
  label: Bolt Claw Media API
  slug: boltclaw-ai-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-media-api-openapi.yml
- filename: boltclaw-ai-meta-api-openapi.yml
  format: yaml
  label: Bolt Claw Meta API
  slug: boltclaw-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-meta-api-openapi.yml
- filename: boltclaw-ai-pages-api-openapi.yml
  format: yaml
  label: Bolt Claw Pages API
  slug: boltclaw-ai-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-pages-api-openapi.yml
- filename: boltclaw-ai-posts-api-openapi.yml
  format: yaml
  label: Bolt Claw Posts API
  slug: boltclaw-ai-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-posts-api-openapi.yml
- filename: boltclaw-ai-referrals-api-openapi.yml
  format: yaml
  label: Bolt Claw Referrals API
  slug: boltclaw-ai-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-referrals-api-openapi.yml
- filename: boltclaw-ai-social-accounts-api-openapi.yml
  format: yaml
  label: Bolt Claw Social accounts API
  slug: boltclaw-ai-social-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-social-accounts-api-openapi.yml
- filename: boltclaw-ai-usage-api-openapi.yml
  format: yaml
  label: Bolt Claw Usage API
  slug: boltclaw-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-usage-api-openapi.yml
- filename: boltclaw-ai-webhooks-api-openapi.yml
  format: yaml
  label: Bolt Claw Webhooks API
  slug: boltclaw-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Bolt Claw Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bolt Claw secures its APIs with http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Bolt Claw
provider_slug: boltclaw-ai
scheme_count: 3
schemes:
- description: '`Authorization: Bearer bc_live_...`: `bc_live_` and 43 letters and digits. A key belongs to

    one workspace and carries scopes. Only a hash is stored, so a lost key can only be replaced.

    A malformed, unknown or revoked key is `401 UNAUTHORIZED`, and the answer never says which.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/boltclaw-ai-openapi.yml
  type: http
- authorization_endpoint: https://mcp.boltclaw.ai/authorize
  description: OAuth sign-in for the hosted MCP server; the server mints a scoped key that never passes through the conversation.
  metadata: https://mcp.boltclaw.ai/.well-known/oauth-authorization-server
  name: mcp-oauth
  registration_endpoint: https://mcp.boltclaw.ai/register
  sources:
  - https://boltclaw.ai/docs/mcp
  - https://mcp.boltclaw.ai/.well-known/oauth-authorization-server
  token_endpoint: https://mcp.boltclaw.ai/token
  type: oauth2
- description: boltclaw login drives a device sign-in (startDeviceAuthorization / pollDeviceAuthorization) and stores the key locally.
  name: cli-device-authorization
  sources:
  - https://unpkg.com/@boltclaw/cli@1.1.0/README.md
  type: device-authorization
slug: boltclaw-ai-authentication
source_filename: boltclaw-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://boltclaw.ai/docs/authentication; openapi/boltclaw-ai-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: '`Authorization: Bearer bc_live_...`: `bc_live_` and 43 letters and digits. A key belongs to\n\n    one workspace and carries scopes. Only a hash is stored, so a lost key can only be replaced.\n\n    A malformed, unknown or revoked key is `401 UNAUTHORIZED`, and the answer never says which.'\n  sources:\n  - openapi/boltclaw-ai-openapi.yml\n- name: mcp-oauth\n  type: oauth2\n  description: OAuth sign-in for the hosted MCP server; the server mints a scoped key that never passes through the conversation.\n  authorization_endpoint: https://mcp.boltclaw.ai/authorize\n  token_endpoint: https://mcp.boltclaw.ai/token\n  registration_endpoint: https://mcp.boltclaw.ai/register\n  metadata: https://mcp.boltclaw.ai/.well-known/oauth-authorization-server\n  sources:\n\
  \  - https://boltclaw.ai/docs/mcp\n  - https://mcp.boltclaw.ai/.well-known/oauth-authorization-server\n- name: cli-device-authorization\n  type: device-authorization\n  description: boltclaw login drives a device sign-in (startDeviceAuthorization / pollDeviceAuthorization) and stores the key locally.\n  sources:\n  - https://unpkg.com/@boltclaw/cli@1.1.0/README.md\ndocs: https://boltclaw.ai/docs/authentication\nkey_format:\n  prefix: bc_live_\n  length: bc_live_ and 43 letters and digits\n  test_keys: false\n"
source_yaml_url: https://artifacts.apis.io/boltclaw-ai/authentication/boltclaw-ai-authentication.yml
summary_line: http · 3 schemes
tags:
- Social Media
- Social Media Scheduling
- Link-in-bio
- Referral Programs
- Affiliate Marketing
- Marketing Automation
- MCP
- Company
---
