---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Workflow86 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Workflow86 declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Workflow86
provider_slug: workflow86
scheme_count: 2
schemes:
- evidence: README "Create an API Key from the [Organization page](https://app.workflow86.com/organization) of workflow86.com"; src/server.ts sets "x-api-key" from W86_API_KEY.
  in: header
  name: ApiKeyAuth
  obtain: Create an API Key from the Organization page (https://app.workflow86.com/organization) of workflow86.com
  parameter: x-api-key
  scope: organization
  type: apiKey
- applies_to: inbound workflow webhook triggers (POST https://api.workflow86.com/hooks/<name>)
  evidence: integrations page shows "Webhook endpoint Ready POST https://api.workflow86.com/hooks/customer-intake Bearer token"
  name: WebhookBearer
  scheme: bearer
  type: http
slug: workflow86-authentication
source_filename: workflow86-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n  - https://github.com/workflow86oss/mcp-server/blob/HEAD/README.md\n  - https://github.com/workflow86oss/mcp-server/blob/HEAD/src/server.ts\n  - https://www.workflow86.com/integrations\nsummary: The Workflow86 public API at https://api.workflow86.com authenticates with an organization API key sent in the x-api-key header; inbound workflow webhooks use a per-endpoint bearer token.\nschemes:\n  - name: ApiKeyAuth\n    type: apiKey\n    in: header\n    parameter: x-api-key\n    obtain: Create an API Key from the Organization page (https://app.workflow86.com/organization) of workflow86.com\n    scope: organization\n    evidence: README \"Create an API Key from the [Organization page](https://app.workflow86.com/organization) of workflow86.com\"; src/server.ts sets \"x-api-key\" from W86_API_KEY.\n  - name: WebhookBearer\n    type: http\n    scheme: bearer\n    applies_to: inbound workflow webhook triggers (POST https://api.workflow86.com/hooks/<name>)\n\
  \    evidence: integrations page shows \"Webhook endpoint Ready POST https://api.workflow86.com/hooks/customer-intake Bearer token\"\ndocs: https://github.com/workflow86oss/mcp-server\n"
source_yaml_url: https://artifacts.apis.io/workflow86/authentication/workflow86-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Workflow Automation
- AI Agents
- Business Process Automation
- No-Code
- Human-in-the-loop
- MCP
- Approvals
---
