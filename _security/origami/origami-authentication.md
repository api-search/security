---
anonymous_access: false
api_key_in: []
api_specs:
- filename: origami-account-api-openapi.yml
  format: yaml
  label: Origami Account API
  slug: origami-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-account-api-openapi.yml
- filename: origami-agents-api-openapi.yml
  format: yaml
  label: Origami Agents API
  slug: origami-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-agents-api-openapi.yml
- filename: origami-batches-api-openapi.yml
  format: yaml
  label: Origami Batches API
  slug: origami-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-batches-api-openapi.yml
- filename: origami-campaigns-api-openapi.yml
  format: yaml
  label: Origami Campaigns API
  slug: origami-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-campaigns-api-openapi.yml
- filename: origami-contacts-api-openapi.yml
  format: yaml
  label: Origami Contacts API
  slug: origami-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-contacts-api-openapi.yml
- filename: origami-content-api-openapi.yml
  format: yaml
  label: Origami Content API
  slug: origami-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-content-api-openapi.yml
- filename: origami-credits-api-openapi.yml
  format: yaml
  label: Origami Credits API
  slug: origami-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-credits-api-openapi.yml
- filename: origami-jobs-api-openapi.yml
  format: yaml
  label: Origami Jobs API
  slug: origami-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-jobs-api-openapi.yml
- filename: origami-leads-api-openapi.yml
  format: yaml
  label: Origami Leads API
  slug: origami-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-leads-api-openapi.yml
- filename: origami-projects-api-openapi.yml
  format: yaml
  label: Origami Projects API
  slug: origami-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-projects-api-openapi.yml
- filename: origami-rows-api-openapi.yml
  format: yaml
  label: Origami Rows API
  slug: origami-rows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-rows-api-openapi.yml
- filename: origami-runs-api-openapi.yml
  format: yaml
  label: Origami Runs API
  slug: origami-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-runs-api-openapi.yml
- filename: origami-scheduled-agents-api-openapi.yml
  format: yaml
  label: Origami Scheduled agents API
  slug: origami-scheduled-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-scheduled-agents-api-openapi.yml
- filename: origami-send-api-openapi.yml
  format: yaml
  label: Origami Send API
  slug: origami-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-send-api-openapi.yml
- filename: origami-senders-api-openapi.yml
  format: yaml
  label: Origami Senders API
  slug: origami-senders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-senders-api-openapi.yml
- filename: origami-sequences-api-openapi.yml
  format: yaml
  label: Origami Sequences API
  slug: origami-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-sequences-api-openapi.yml
- filename: origami-tables-api-openapi.yml
  format: yaml
  label: Origami Tables API
  slug: origami-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-tables-api-openapi.yml
- filename: origami-workspace-api-openapi.yml
  format: yaml
  label: Origami Workspace API
  slug: origami-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/origami/openapi/origami-workspace-api-openapi.yml
auth_types: []
description: Origami API uses API keys passed as Bearer tokens in the Authorization header.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Origami Authentication
name_suffix: Authentication
oauth_flows: []
overview: Origami declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Origami
provider_slug: origami
scheme_count: 2
schemes:
- access_levels:
  - Full API (v1, v2, v3)
  - Autopilot
  - Budget
  evidence: 'Pass the key in the `Authorization` header as a Bearer token:'
  format: og_live_...
  header: Authorization
  how_to_obtain: Create an API key in the Origami app under Settings → Developers → Create API key.
  key_prefix: og_live_
  location: header
  management_operations:
  - account.keys.list
  - account.keys.create
  - account.keys.revoke
  name: Bearer
  roles:
  - member (default for new keys)
  - admin
  type: http-bearer
  workspace_scoping: Origami-Client-Workspace header (legacy x-origami-project); keys may be bound to one client workspace (v3 only)
- evidence: Claude and ChatGPT connect by signing in to Origami. Every other app connects with an API key.
  location: MCP connector
  name: MCP sign-in
  note: OAuth applies to the hosted MCP server at https://origami.chat/mcp; origami.chat serves /.well-known/oauth-protected-resource. The REST API uses API keys only.
  source: https://docs.origami.chat/origami-mcp.md
  type: oauth2
slug: origami-authentication
source_filename: origami-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.origami.chat/authentication.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.origami.chat/authentication.md\nsources:\n- https://docs.origami.chat/authentication.md\n- https://docs.origami.chat/v3/reference/account-senders-connect.md\n- https://docs.origami.chat/v3/reference/account-keys-list.md\n- https://docs.origami.chat/v3/reference/account-keys-create.md\ndescription: Origami API uses API keys passed as Bearer tokens in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Pass the key in the `Authorization` header as a Bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the Origami app under Settings → Developers → Create API key.\n  key_prefix: og_live_\n  format: og_live_...\n  roles:\n  - member (default for new keys)\n  - admin\n  access_levels:\n  - Full API (v1, v2, v3)\n  - Autopilot\n  - Budget\n  workspace_scoping: Origami-Client-Workspace header (legacy\
  \ x-origami-project); keys may be bound to one client workspace (v3 only)\n  management_operations:\n  - account.keys.list\n  - account.keys.create\n  - account.keys.revoke\n- type: oauth2\n  name: MCP sign-in\n  location: MCP connector\n  evidence: Claude and ChatGPT connect by signing in to Origami. Every other app connects with an API key.\n  source: https://docs.origami.chat/origami-mcp.md\n  note: OAuth applies to the hosted MCP server at https://origami.chat/mcp; origami.chat serves /.well-known/oauth-protected-resource. The REST\n    API uses API keys only.\nnote: 'REST API: API keys as Bearer tokens. OAuth sign-in is used only for MCP connectors (Claude, ChatGPT).'\ndocs: https://docs.origami.chat/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/origami/authentication/origami-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Sales Intelligence
- Lead Generation
- Outbound Sales
- Data Enrichment
- AI Agents
- Sales Engagement
- MCP
- Webhook
---
