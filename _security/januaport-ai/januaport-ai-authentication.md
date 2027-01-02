---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: JanuaPort Authentication
name_suffix: Authentication
oauth_flows: []
overview: JanuaPort declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: JanuaPort
provider_slug: januaport-ai
scheme_count: 3
schemes:
- applies_to: https://docs-mcp.januaport.ai/mcp
  description: 'Docs MCP: ohne Anmeldung, liefert nur die Anleitung (probed 200 anonymous).'
  name: none
  type: none
- applies_to: '{your-host}/mcp, /mcp/v/{slug}, /admin/mcp'
  description: Personal tokens, team tokens (from a team token pool) and admin tokens; admin tokens are created on the host with `/jnpt admin-token create --label <zweck> --expires 720h`.
  name: bearer-token
  scheme: bearer
  type: http
- applies_to: '{your-host}/mcp'
  description: Sign-in with the company account via an OIDC provider (verified with Microsoft Entra ID), with OAuth protected-resource discovery at /.well-known/oauth-protected-resource/mcp.
  name: oidc-sso
  type: openIdConnect
slug: januaport-ai-authentication
source_filename: januaport-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://januaport.ai/einrichtung.txt\ndocs: https://januaport.ai/docs/ki-clients\nschemes:\n- name: none\n  type: none\n  applies_to: https://docs-mcp.januaport.ai/mcp\n  description: 'Docs MCP: ohne Anmeldung, liefert nur die Anleitung (probed 200 anonymous).'\n- name: bearer-token\n  type: http\n  scheme: bearer\n  applies_to: '{your-host}/mcp, /mcp/v/{slug}, /admin/mcp'\n  description: Personal tokens, team tokens (from a team token pool) and admin tokens; admin tokens are created on the host with `/jnpt admin-token create --label <zweck> --expires 720h`.\n- name: oidc-sso\n  type: openIdConnect\n  applies_to: '{your-host}/mcp'\n  description: Sign-in with the company account via an OIDC provider (verified with Microsoft Entra ID), with OAuth protected-resource discovery at /.well-known/oauth-protected-resource/mcp.\n"
source_yaml_url: https://artifacts.apis.io/januaport-ai/authentication/januaport-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- MCP
- MCP Gateway
- AI Agents
- Automation
- Self-Hosted
- Governance
- Germany
---
