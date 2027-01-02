---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes for CSFaaS API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CSFaaS Authentication
name_suffix: Authentication
oauth_flows: []
overview: CSFaaS declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: CSFaaS
provider_slug: csfaas-com
scheme_count: 2
schemes:
- evidence: 'A CSFaaS API key for REST / headless / CI use, created in Settings ▸ API & MCP: Authorization: Bearer csfaas_sk_<key_id>_<secret>.'
  header: Authorization
  how_to_obtain: Created in Settings → API & MCP
  location: header
  name: API key
  type: http-bearer
- evidence: 'A CSFaaS user session token (JWT). Browser callers must also send an X-Workspace-Id: <uuid> header.'
  header: Authorization
  how_to_obtain: Obtained via browser sign‑in (OAuth 2.1) for a user session
  location: header
  name: User session token
  type: http-bearer
slug: csfaas-com-authentication
source_filename: csfaas-com-authentication.yml
source_heading: Authentication Profile
source_url: https://api.csfaas.com/authentication/
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.csfaas.com/authentication/\nsources:\n- https://api.csfaas.com/authentication/\ndescription: Authentication schemes for CSFaaS API\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: 'A CSFaaS API key for REST / headless / CI use, created in Settings ▸ API & MCP: Authorization: Bearer csfaas_sk_<key_id>_<secret>.'\n  location: header\n  header: Authorization\n  how_to_obtain: Created in Settings → API & MCP\n- type: http-bearer\n  name: User session token\n  evidence: 'A CSFaaS user session token (JWT). Browser callers must also send an X-Workspace-Id: <uuid> header.'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtained via browser sign‑in (OAuth 2.1) for a user session\nnote: No OAuth2 flows, API keys, or other authentication types are documented beyond the two bearer token schemes.\ndocs: https://api.csfaas.com/authentication/\n"
source_yaml_url: https://artifacts.apis.io/csfaas-com/authentication/csfaas-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Governance
- Risk Management
- Compliance
- Cloud Platform
---
