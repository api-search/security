---
anonymous_access: false
api_key_in: []
api_specs:
- filename: releasepad-io-openapi-generated.yml
  format: yaml
  label: ReleasePad Management API
  slug: releasepad-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/releasepad-io/openapi/_ae-authored/releasepad-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: ReleasePad Authentication
name_suffix: Authentication
oauth_flows: []
overview: ReleasePad declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: ReleasePad
provider_slug: releasepad-io
scheme_count: 3
schemes:
- applies_to: Management API (https://pro.releasepad.io/api/v2/manage)
  description: Every request is authenticated with an account API key sent as a Bearer token in the Authorization header. Keys are created by an account admin in the dashboard under My Account → Settings → API Keys. Keys do not expire; revoking is the only way to stop one. A key belongs to the account and can read and write every product.
  header: Authorization
  in: header
  name: apiKey (Bearer)
  scheme: bearer
  type: http
- applies_to: Public endpoints (/api/v2/products/{token}/...)
  description: The product's public token used by the widget; no API key required for public endpoints.
  in: path
  name: public token
  type: apiKey
- applies_to: https://pro.releasepad.io/mcp
  description: Remote MCP clients log in through a ReleasePad login page; full or read-only access; revocable under My Account → Connected Apps.
  metadata: https://pro.releasepad.io/.well-known/oauth-authorization-server
  name: MCP OAuth
  type: oauth2
slug: releasepad-io-authentication
source_filename: releasepad-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: ReleasePad authentication\ngenerated: '2026-12-18'\nmethod: searched\nsource: https://www.releasepad.io/api/\ndocs: https://www.releasepad.io/api/\nschemes:\n- name: apiKey (Bearer)\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to: Management API (https://pro.releasepad.io/api/v2/manage)\n  description: Every request is authenticated with an account API key sent as a Bearer token in the Authorization header. Keys are created by an account admin in the dashboard under My Account → Settings → API Keys. Keys do not expire; revoking is the only way to stop one. A key belongs to the account and can read and write every product.\n- name: public token\n  type: apiKey\n  in: path\n  applies_to: Public endpoints (/api/v2/products/{token}/...)\n  description: The product's public token used by the widget; no API key required for public endpoints.\n- name: MCP OAuth\n  type: oauth2\n  applies_to: https://pro.releasepad.io/mcp\n  description: Remote\
  \ MCP clients log in through a ReleasePad login page; full or read-only access; revocable under My Account → Connected Apps.\n  metadata: https://pro.releasepad.io/.well-known/oauth-authorization-server\nerrors:\n  '401': Missing, malformed or revoked API key.\n  '403': The account is on trial. Upgrade to a paid plan to use the Management API.\n"
source_yaml_url: https://artifacts.apis.io/releasepad-io/authentication/releasepad-io-authentication.yml
summary_line: 3 schemes
tags:
- Changelog
- Release Notes
- Product Updates
- Developer Tools
- Software-as-a-Service
- MCP
- Webhook
---
