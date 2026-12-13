---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods published on Sarkoa documentation.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Sarkoa Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sarkoa declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Sarkoa
provider_slug: sarkoa-com
scheme_count: 3
schemes:
- evidence: 'Pass the key as a Bearer token (CLI: SARKOA_API_TOKEN or sarkoa config set token ; MCP: Authorization: Bearer … in the agent config).'
  header: Authorization
  how_to_obtain: Create and revoke keys in the web app under Profile → API & Integrations.
  location: header
  name: API Key
  type: http-bearer
- evidence: Asset API keys also accept ?api_key=sk_... as a query parameter, for clients that cannot set a header.
  how_to_obtain: Create Asset API keys under API Routes in the web app.
  location: query
  name: API Key (query)
  type: apiKey
- evidence: The hosted MCP server also supports OAuth sign-in for configured compatible clients; use the authentication method offered by your connector.
  name: MCP OAuth
  type: oauth2
slug: sarkoa-com-authentication
source_filename: sarkoa-com-authentication.yml
source_heading: Authentication Profile
source_url: https://sarkoa.com/docs/authentication/
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sarkoa.com/docs/authentication/\nsources:\n- https://sarkoa.com/docs/authentication/\n- https://sarkoa.com/docs/authentication/\n- https://sarkoa.com/docs/quick-start/\n- https://sarkoa.com/docs/quick-start/\ndescription: Authentication methods published on Sarkoa documentation.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Pass the key as a Bearer token (CLI: SARKOA_API_TOKEN or sarkoa config set token ; MCP: Authorization: Bearer … in the agent config).'\n  location: header\n  header: Authorization\n  how_to_obtain: Create and revoke keys in the web app under Profile → API & Integrations.\n- type: apiKey\n  name: API Key (query)\n  evidence: Asset API keys also accept ?api_key=sk_... as a query parameter, for clients that cannot set a header.\n  location: query\n  how_to_obtain: Create Asset API keys under API Routes in the web app.\n- type: oauth2\n  name:\
  \ MCP OAuth\n  evidence: The hosted MCP server also supports OAuth sign-in for configured compatible clients; use the authentication method offered by your\n    connector.\nnote: No explicit OAuth flow URLs, token URLs, or scopes are provided in the documentation; those fields are left empty.\ndocs: https://sarkoa.com/docs/authentication/\n"
source_yaml_url: https://artifacts.apis.io/sarkoa-com/authentication/sarkoa-com-authentication.yml
summary_line: 3 schemes
tags:
- Geospatial
- Mapping
- GIS
- Data Sharing
- Drone Mapping
- QGIS Integration
- AI Integration
- Cloud GIS
---
