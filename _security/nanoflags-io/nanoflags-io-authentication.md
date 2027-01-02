---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nanoflags-io-audit-log-api-openapi.yml
  format: yaml
  label: NanoFlags Audit log API
  slug: nanoflags-io-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-audit-log-api-openapi.yml
- filename: nanoflags-io-changes-api-openapi.yml
  format: yaml
  label: NanoFlags Changes API
  slug: nanoflags-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-changes-api-openapi.yml
- filename: nanoflags-io-environments-api-openapi.yml
  format: yaml
  label: NanoFlags Environments API
  slug: nanoflags-io-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-environments-api-openapi.yml
- filename: nanoflags-io-flag-configurations-api-openapi.yml
  format: yaml
  label: NanoFlags Flag configurations API
  slug: nanoflags-io-flag-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-flag-configurations-api-openapi.yml
- filename: nanoflags-io-flags-api-openapi.yml
  format: yaml
  label: NanoFlags Flags API
  slug: nanoflags-io-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-flags-api-openapi.yml
- filename: nanoflags-io-imports-api-openapi.yml
  format: yaml
  label: NanoFlags Imports API
  slug: nanoflags-io-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-imports-api-openapi.yml
- filename: nanoflags-io-integrations-api-openapi.yml
  format: yaml
  label: NanoFlags Integrations API
  slug: nanoflags-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-integrations-api-openapi.yml
- filename: nanoflags-io-kill-switch-api-openapi.yml
  format: yaml
  label: NanoFlags Kill switch API
  slug: nanoflags-io-kill-switch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-kill-switch-api-openapi.yml
- filename: nanoflags-io-members-api-openapi.yml
  format: yaml
  label: NanoFlags Members API
  slug: nanoflags-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-members-api-openapi.yml
- filename: nanoflags-io-meta-api-openapi.yml
  format: yaml
  label: NanoFlags Meta API
  slug: nanoflags-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-meta-api-openapi.yml
- filename: nanoflags-io-projects-api-openapi.yml
  format: yaml
  label: NanoFlags Projects API
  slug: nanoflags-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-projects-api-openapi.yml
- filename: nanoflags-io-publishing-api-openapi.yml
  format: yaml
  label: NanoFlags Publishing API
  slug: nanoflags-io-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-publishing-api-openapi.yml
- filename: nanoflags-io-revisions-api-openapi.yml
  format: yaml
  label: NanoFlags Revisions API
  slug: nanoflags-io-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-revisions-api-openapi.yml
- filename: nanoflags-io-scenarios-api-openapi.yml
  format: yaml
  label: NanoFlags Scenarios API
  slug: nanoflags-io-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-scenarios-api-openapi.yml
- filename: nanoflags-io-scheduled-publishing-api-openapi.yml
  format: yaml
  label: NanoFlags Scheduled publishing API
  slug: nanoflags-io-scheduled-publishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-scheduled-publishing-api-openapi.yml
- filename: nanoflags-io-sdk-keys-api-openapi.yml
  format: yaml
  label: NanoFlags SDK keys API
  slug: nanoflags-io-sdk-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-sdk-keys-api-openapi.yml
- filename: nanoflags-io-segments-api-openapi.yml
  format: yaml
  label: NanoFlags Segments API
  slug: nanoflags-io-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-segments-api-openapi.yml
- filename: nanoflags-io-token-api-openapi.yml
  format: yaml
  label: NanoFlags Token API
  slug: nanoflags-io-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-token-api-openapi.yml
- filename: nanoflags-io-usage-insights-api-openapi.yml
  format: yaml
  label: NanoFlags Usage insights API
  slug: nanoflags-io-usage-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nanoflags-io/openapi/nanoflags-io-usage-insights-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: NanoFlags Authentication
name_suffix: Authentication
oauth_flows: []
overview: NanoFlags secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: NanoFlags
provider_slug: nanoflags-io
scheme_count: 3
schemes:
- bearerFormat: nf_api_<48 hex>
  description: 'API token. Scopes: `flags:read` (Read flags, flag configurations, drafts, revisions and scenarios.); `flags:write` (Create, edit and archive flags, edit drafts, restore revisions to a draft (implies flags:read).); `segments:read` (Read segments.); `segments:write` (Create, edit and delete segments (implies segments:read).); `changes:read` (Read changes and their approvals.); `changes:write` (Creat'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/nanoflags-io-openapi.yml
  type: http
- description: Authenticate with a key of one environment in the Authorization header.
  key_prefixes:
    admin: nf_adm_
    ci: nf_ci_
    client: nf_pub_
    server: nf_srv_
  name: edge-keys
  scheme: bearer
  sources:
  - https://nanoflags.io/docs/api
  surface: Edge HTTP API (https://edge.nanoflags.io)
  type: http
- authorization_server_metadata: https://mcp.nanoflags.io/.well-known/oauth-authorization-server
  description: Streamable HTTP with OAuth (dynamic client registration or client metadata documents); the connection is an AI-agent token.
  name: mcp-oauth
  resource_metadata: https://mcp.nanoflags.io/.well-known/oauth-protected-resource/mcp
  scopes:
  - nanoflags:agent
  sources:
  - https://nanoflags.io/docs/ai-agents
  surface: Hosted MCP server (https://mcp.nanoflags.io/mcp)
  type: oauth2
slug: nanoflags-io-authentication
source_filename: nanoflags-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/nanoflags-io-openapi.yml\n- https://nanoflags.io/docs/api-reference\n- https://nanoflags.io/docs/api\n- https://nanoflags.io/docs/ai-agents\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: nf_api_<48 hex>\n  description: 'API token. Scopes: `flags:read` (Read flags, flag configurations, drafts, revisions and scenarios.); `flags:write` (Create, edit and archive flags, edit drafts, restore revisions to a draft (implies flags:read).); `segments:read` (Read segments.); `segments:write` (Create, edit and delete segments (implies segments:read).); `changes:read` (Read changes and their approvals.); `changes:write` (Creat'\n  sources:\n  - openapi/nanoflags-io-openapi.yml\n- name: edge-keys\n  type: http\n  scheme: bearer\n  surface: Edge HTTP API (https://edge.nanoflags.io)\n  key_prefixes:\n    client: nf_pub_\n    server: nf_srv_\n    ci: nf_ci_\n\
  \    admin: nf_adm_\n  description: Authenticate with a key of one environment in the Authorization header.\n  sources:\n  - https://nanoflags.io/docs/api\n- name: mcp-oauth\n  type: oauth2\n  surface: Hosted MCP server (https://mcp.nanoflags.io/mcp)\n  scopes:\n  - nanoflags:agent\n  resource_metadata: https://mcp.nanoflags.io/.well-known/oauth-protected-resource/mcp\n  authorization_server_metadata: https://mcp.nanoflags.io/.well-known/oauth-authorization-server\n  description: Streamable HTTP with OAuth (dynamic client registration or client metadata documents); the connection is an AI-agent token.\n  sources:\n  - https://nanoflags.io/docs/ai-agents\ndocs: https://nanoflags.io/docs/security\nmfa:\n  supported: true\n  note: Two-step verification and single sign-on are enforced in the database for sessions (changelog 2026-11-30).\nsso:\n  saml: https://nanoflags.io/docs/sso\n  scim: https://nanoflags.io/docs/scim\n"
source_yaml_url: https://artifacts.apis.io/nanoflags-io/authentication/nanoflags-io-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- Feature Flags
- Release Management
- Developer Tools
- OpenFeature
- MCP
- Approvals
- Configuration
---
