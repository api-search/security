---
anonymous_access: false
api_key_in: []
api_specs:
- filename: xmemo-dev-openapi-generated.yml
  format: yaml
  label: XMemo API
  slug: xmemo-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xmemo-dev/openapi/_ae-authored/xmemo-dev-openapi-generated.yml
auth_types: []
description: Authentication methods for XMemo APIs
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: XMemo Authentication
name_suffix: Authentication
oauth_flows: []
overview: XMemo declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: XMemo
provider_slug: xmemo-dev
scheme_count: 3
schemes:
- evidence: 'REST data plane — X-API-Key: <your-assigned-api-key> (Authorization: Bearer <token> is also accepted by the server).'
  header: X-API-Key
  location: header
  name: X-API-Key
  type: apiKey
- evidence: 'MCP — OAuth where the client supports it, otherwise Authorization: Bearer ${XMEMO_KEY}.'
  header: Authorization
  location: header
  name: Authorization
  type: http-bearer
- evidence: MCP authentication OAuth clients only need the hosted server URL.
  name: OAuth2
  type: oauth2
slug: xmemo-dev-authentication
source_filename: xmemo-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.xmemo.dev/docs/api/authentication
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.xmemo.dev/docs/api/authentication\nsources:\n- https://docs.xmemo.dev/docs/api/authentication\n- https://docs.xmemo.dev/docs/api/authentication\n- https://docs.xmemo.dev/docs/skills/authentication\n- https://docs.xmemo.dev/docs/security/authentication\ndescription: Authentication methods for XMemo APIs\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: 'REST data plane — X-API-Key: <your-assigned-api-key> (Authorization: Bearer <token> is also accepted by the server).'\n  location: header\n  header: X-API-Key\n- type: http-bearer\n  name: Authorization\n  evidence: 'MCP — OAuth where the client supports it, otherwise Authorization: Bearer ${XMEMO_KEY}.'\n  location: header\n  header: Authorization\n- type: oauth2\n  name: OAuth2\n  evidence: MCP authentication OAuth clients only need the hosted server URL.\ndocs: https://docs.xmemo.dev/docs/api/authentication\n"
source_yaml_url: https://artifacts.apis.io/xmemo-dev/authentication/xmemo-dev-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Memory
- Artificial Intelligence
- Agents
- MCP
---
