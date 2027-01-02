---
anonymous_access: false
api_key_in: []
api_specs:
- filename: leadshark-io-openapi-generated.yml
  format: yaml
  label: LeadShark API
  slug: leadshark-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadshark-io/openapi/_ae-authored/leadshark-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: LeadShark Authentication
name_suffix: Authentication
oauth_flows: []
overview: LeadShark declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: LeadShark
provider_slug: leadshark-io
scheme_count: 3
schemes:
- applies_to: LeadShark REST API (https://apex.leadshark.io) and the MCP server when OAuth sign-in cannot complete
  header: x-api-key
  in: header
  name: apiKey
  obtain: Log in to your LeadShark account (any paid plan); Go to Settings > API Access; Click Create API key, give it a name, and copy it (it's shown once)
  plans:
  - Pro
  - Pro+
  - Apex
  type: apiKey
- applies_to: Team keys acting for several managed accounts with per-account permissions (Read, Posts, Automations, Engagement, Outreach, Settings)
  companion_header: X-Act-As
  header: x-api-key
  in: header
  name: teamKey
  type: apiKey
- applies_to: Hosted Apex MCP server https://apex.leadshark.io/mcp (Claude.ai, ChatGPT, Grok, Cursor connectors)
  authorization_server: https://apex.leadshark.io
  bearer_methods:
  - header
  metadata:
  - https://apex.leadshark.io/.well-known/oauth-authorization-server
  - https://apex.leadshark.io/.well-known/oauth-protected-resource
  name: oauth2
  scopes:
  - mcp:read
  - mcp:write
  type: oauth2
slug: leadshark-io-authentication
source_filename: leadshark-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.leadshark.io/docs/api\n- https://www.leadshark.io/docs/mcp\n- https://apex.leadshark.io/.well-known/oauth-protected-resource\ndocs: https://www.leadshark.io/docs/api\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: x-api-key\n  applies_to: LeadShark REST API (https://apex.leadshark.io) and the MCP server when OAuth sign-in cannot complete\n  obtain: Log in to your LeadShark account (any paid plan); Go to Settings > API Access; Click Create API key, give it a name, and copy it (it's\n    shown once)\n  plans:\n  - Pro\n  - Pro+\n  - Apex\n- name: teamKey\n  type: apiKey\n  in: header\n  header: x-api-key\n  companion_header: X-Act-As\n  applies_to: Team keys acting for several managed accounts with per-account permissions (Read, Posts, Automations, Engagement, Outreach, Settings)\n- name: oauth2\n  type: oauth2\n  applies_to: Hosted Apex MCP server https://apex.leadshark.io/mcp (Claude.ai, ChatGPT,\
  \ Grok, Cursor connectors)\n  authorization_server: https://apex.leadshark.io\n  metadata:\n  - https://apex.leadshark.io/.well-known/oauth-authorization-server\n  - https://apex.leadshark.io/.well-known/oauth-protected-resource\n  scopes:\n  - mcp:read\n  - mcp:write\n  bearer_methods:\n  - header\nsummary:\n  primary: x-api-key header\n  agent: OAuth 2.0 for the MCP connector\n  test_mode: none documented\n"
source_yaml_url: https://artifacts.apis.io/leadshark-io/authentication/leadshark-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- LinkedIn
- Lead Generation
- Social Media Automation
- MCP
- Marketing Automation
- Webhook
---
