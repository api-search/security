---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Knowlify Authentication
name_suffix: Authentication
oauth_flows: []
overview: Knowlify declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Knowlify
provider_slug: knowlify
scheme_count: 3
schemes:
- applies_to: Training routes and Marketing video routes (/v1/*)
  format: 'X-API-Key: kn_YOUR_KEY_HERE'
  header: X-API-Key
  in: header
  issuance: Generate the key in the dashboard's Developer tab and use the API base URL shown for your environment.
  key_prefix: kn_
  name: ApiKeyAuth
  requires: API access requires the account's API entitlement.
  scope_model:
  - Personal keys can access the owner's personal videos, not organization-linked videos.
  - Organization keys can access videos linked to that organization, subject to current membership.
  - Broader access available to the key creator in the app does not widen the key's scope.
  type: apiKey
- bearerFormat: JWT
  name: SessionBearer
  note: First-party clients can use Authorization Bearer <jwt> with their authenticated session; not for external integrations.
  scheme: bearer
  type: http
- applies_to: MCP connector (https://knowlify-mcp-production.up.railway.app/mcp)
  name: McpOAuth
  note: The MCP connection uses separate OAuth tokens (sign-in and approval, PKCE per the testing page) and keeps the API key on Knowlify servers. No scope list is published.
  source: https://docs.knowlify.com/api-reference/mcp.md
  type: oauth2
slug: knowlify-authentication
source_filename: knowlify-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: searched\nsource: https://docs.knowlify.com/api-reference/authentication.md\ndocs: https://docs.knowlify.com/api-reference/authentication\nname: Knowlify authentication\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  header: X-API-Key\n  format: 'X-API-Key: kn_YOUR_KEY_HERE'\n  key_prefix: kn_\n  issuance: Generate the key in the dashboard's Developer tab and use the API base URL shown for your environment.\n  requires: API access requires the account's API entitlement.\n  scope_model:\n  - Personal keys can access the owner's personal videos, not organization-linked videos.\n  - Organization keys can access videos linked to that organization, subject to current membership.\n  - Broader access available to the key creator in the app does not widen the key's scope.\n  applies_to: Training routes and Marketing video routes (/v1/*)\n- name: SessionBearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  note: First-party clients\
  \ can use Authorization Bearer <jwt> with their authenticated session; not for external integrations.\n- name: McpOAuth\n  type: oauth2\n  applies_to: MCP connector (https://knowlify-mcp-production.up.railway.app/mcp)\n  note: The MCP connection uses separate OAuth tokens (sign-in and approval, PKCE per the testing page) and keeps the API key on Knowlify servers. No scope list is published.\n  source: https://docs.knowlify.com/api-reference/mcp.md\nfailures:\n  '401': Missing or invalid credentials return 401.\n  '403': Inaccessible resources or missing entitlement can return 403.\n  '400': For creation, org_id supplied that does not match the key's scope returns 400.\n"
source_yaml_url: https://artifacts.apis.io/knowlify/authentication/knowlify-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Advertising
- Video
- Artificial Intelligence
- Marketing
- Meta Ads
- Video Generation
- MCP
---
