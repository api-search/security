---
anonymous_access: false
api_key_in: []
api_specs:
- filename: gushwork-openapi-generated.yml
  format: yaml
  label: Gushwork API
  slug: gushwork-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gushwork/openapi/_ae-authored/gushwork-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Gushwork Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gushwork declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Gushwork
provider_slug: gushwork
scheme_count: 4
schemes:
- also_accepted: x-portkey-api-key (Portkey SDK header, read as x-llm-api-key)
  applies_to: Gateway relay routes (/v1/*)
  description: API key. Required. x-llm-token, its old name, is still accepted. A bad, expired or revoked key, or a key of an archived workspace, gets 401 unauthorized.
  header: x-llm-api-key
  in: header
  key_prefix: llmgw_live_
  legacy_header: x-llm-token
  name: Caller API key
  type: apiKey
- applies_to: Admin API (/admin/*) and the MCP server (/mcp)
  description: Created by a workspace admin in the console; plaintext returned once; works in that workspace only and holds the scopes chosen when it was made. Caller keys are rejected on admin routes, and admin keys on relay routes (401).
  header: x-llm-api-key
  in: header
  key_prefix: llmgw_admin_ (dev llmgw_admin_dev_)
  name: Admin API key
  scoped: true
  scopes_ref: scopes/gushwork-scopes.yml
  type: apiKey
- applies_to: Admin API, signed by the console
  description: Signed per call by the admin UI; exp is 60 s after signing.
  format: rla1.<base64url(JSON { email, role, workspace, exp })>.<base64url(HMAC-SHA256)>
  header: x-llm-api-key
  in: header
  name: UI user assertion
  type: apiKey
- applies_to: Admin API (break-glass)
  description: Deploy-time secret with admin role in every workspace.
  header: x-llm-api-key
  in: header
  name: ADMIN_TOKEN
  type: apiKey
slug: gushwork-authentication
source_filename: gushwork-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: searched\nsource:\n- https://relay-docs.gushwork.org/reference/headers-and-status-codes/\n- https://relay-docs.gushwork.org/admin-api/credentials-and-roles/\ndocs: https://relay-docs.gushwork.org/admin-api/credentials-and-roles/\nschemes:\n- name: Caller API key\n  type: apiKey\n  in: header\n  header: x-llm-api-key\n  applies_to: Gateway relay routes (/v1/*)\n  key_prefix: llmgw_live_\n  legacy_header: x-llm-token\n  also_accepted: x-portkey-api-key (Portkey SDK header, read as x-llm-api-key)\n  description: API key. Required. x-llm-token, its old name, is still accepted. A bad, expired or revoked key, or\n    a key of an archived workspace, gets 401 unauthorized.\n- name: Admin API key\n  type: apiKey\n  in: header\n  header: x-llm-api-key\n  applies_to: Admin API (/admin/*) and the MCP server (/mcp)\n  key_prefix: llmgw_admin_ (dev llmgw_admin_dev_)\n  scoped: true\n  scopes_ref: scopes/gushwork-scopes.yml\n  description: Created by a workspace\
  \ admin in the console; plaintext returned once; works in that workspace only\n    and holds the scopes chosen when it was made. Caller keys are rejected on admin routes, and admin keys on relay\n    routes (401).\n- name: UI user assertion\n  type: apiKey\n  in: header\n  header: x-llm-api-key\n  applies_to: Admin API, signed by the console\n  format: rla1.<base64url(JSON { email, role, workspace, exp })>.<base64url(HMAC-SHA256)>\n  description: Signed per call by the admin UI; exp is 60 s after signing.\n- name: ADMIN_TOKEN\n  type: apiKey\n  in: header\n  header: x-llm-api-key\n  applies_to: Admin API (break-glass)\n  description: Deploy-time secret with admin role in every workspace.\noauth:\n  supported: false\n  evidence: There is no OAuth sign-in, so a client that can only connect through OAuth, such as a claude.ai connector,\n    cannot use the server. (MCP server guide)\nnote: Applies to Relay, the LLM gateway at ai.gushwork.org documented at relay-docs.gushwork.org.\n"
source_yaml_url: https://artifacts.apis.io/gushwork/authentication/gushwork-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Lead Generation
- Marketing
- Sales Automation
- Invoicing
- Accounts Receivable
- Small Business
---
