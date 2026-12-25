---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mador-ai-openapi-generated.yml
  format: yaml
  label: Mador Data API
  slug: mador-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mador-ai/openapi/_ae-authored/mador-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Mador Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mador declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Mador
provider_slug: mador-ai
scheme_count: 2
schemes:
- alternate_transport: query parameter key=mdr_YOUR_KEY, documented only for Google Sheets IMPORTDATA ("IMPORTDATA cannot send headers, so here the key sits in the address")
  description: 'Keys are created in the customer area on the «API and data» page (Growth, Agency and Partner Program accounts). "Copy it straight away: Mador shows it once and only keeps a fingerprint, so it cannot show it to you again." One key per place is recommended so a single key can be revoked.'
  header: 'Authorization: Bearer mdr_YOUR_KEY'
  key_prefix: mdr_
  name: bearer
  scheme: bearer
  surface: Data API (https://mador.ai/api/v1)
  type: http
- authorization_servers:
  - https://mador.ai
  bearer_methods:
  - header
  description: 'Assistants add the connector by URL; "Mador opens: sign in with your email (you get a link and a 6-digit code) and press Connect." (https://mador.ai/en/mcp). Protected-resource metadata probed 2026-12-24, HTTP 200.'
  name: oauth2
  scopes:
  - mador:read
  source: https://mador.ai/.well-known/oauth-protected-resource
  surface: MCP connector (https://mador.ai/api/mcp)
  type: oauth2
slug: mador-ai-authentication
source_filename: mador-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://mador.ai/en/data/api\ndocs: https://mador.ai/en/data/api\nname: Mador authentication\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  surface: Data API (https://mador.ai/api/v1)\n  key_prefix: mdr_\n  header: 'Authorization: Bearer mdr_YOUR_KEY'\n  description: 'Keys are created in the customer area on the «API and data» page (Growth, Agency and Partner Program accounts). \"Copy it straight away: Mador shows it once and only keeps a fingerprint, so it cannot show it to you again.\" One key per place is recommended so a single key can be revoked.'\n  alternate_transport: 'query parameter key=mdr_YOUR_KEY, documented only for Google Sheets IMPORTDATA (\"IMPORTDATA cannot send headers, so here the key sits in the address\")'\n- name: oauth2\n  type: oauth2\n  surface: MCP connector (https://mador.ai/api/mcp)\n  source: https://mador.ai/.well-known/oauth-protected-resource\n  authorization_servers:\n  - https://mador.ai\n\
  \  scopes:\n  - mador:read\n  bearer_methods: [header]\n  description: 'Assistants add the connector by URL; \"Mador opens: sign in with your email (you get a link and a 6-digit code) and press Connect.\" (https://mador.ai/en/mcp). Protected-resource metadata probed 2026-12-24, HTTP 200.'\n"
source_yaml_url: https://artifacts.apis.io/mador-ai/authentication/mador-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Visibility
- Generative Engine Optimization
- Local Business
- Marketing
- AI Agents
- MCP
- WordPress
---
