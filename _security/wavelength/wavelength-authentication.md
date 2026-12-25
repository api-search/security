---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wavelength-openapi-generated.yml
  format: yaml
  label: Wavelength External API
  slug: wavelength-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelength/openapi/_ae-authored/wavelength-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Wavelength Authentication
name_suffix: Authentication
oauth_flows: []
overview: Wavelength declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Wavelength
provider_slug: wavelength
scheme_count: 2
schemes:
- applies_to: Wavelength External API (https://api.wavelength.cx)
  description: 'Org API key sent as the raw value of the Authorization header. The interactions docs state: "Do **not** add a `Bearer` prefix; the full header value is validated as" the key. Keys are created in the app under "Manage Integrations", then "Manage API Keys", where names and expiration are shown and keys can be deleted.'
  id: apiKey
  in: header
  key_expiration: documented (keys carry an expiration; an expired key is rejected)
  missing_or_invalid_status: inconsistent across pages - Interactions API documents 400 for missing/invalid auth, the Users API and Accounts search document 401 Unauthorized.
  name: Authorization
  type: apiKey
- applies_to: Wavelength MCP Server (https://mcp.wavelength.cx/mcp)
  description: Per the MCP docs, an unauthenticated request returns 401 with a WWW-Authenticate header pointing at the protected-resource document, which starts the standard OAuth 2.1 flow. Dynamic client registration is supported. No scope list is published.
  flavor: OAuth 2.1 (browser sign-in) with dynamic client registration
  id: mcpOAuth
  protected_resource_metadata: https://mcp.wavelength.cx/.well-known/oauth-protected-resource
  type: oauth2
slug: wavelength-authentication
source_filename: wavelength-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.askassembly.app/usage/developer/accountsAPI\ndocs: https://docs.askassembly.app/usage/developer/accountsAPI\nname: Wavelength authentication\nschemes:\n- id: apiKey\n  type: apiKey\n  in: header\n  name: Authorization\n  applies_to: Wavelength External API (https://api.wavelength.cx)\n  description: 'Org API key sent as the raw value of the Authorization header. The interactions docs state: \"Do **not** add\n    a `Bearer` prefix; the full header value is validated as\" the key. Keys are created in the app under \"Manage Integrations\",\n    then \"Manage API Keys\", where names and expiration are shown and keys can be deleted.'\n  key_expiration: documented (keys carry an expiration; an expired key is rejected)\n  missing_or_invalid_status: inconsistent across pages - Interactions API documents 400 for missing/invalid auth, the Users\n    API and Accounts search document 401 Unauthorized.\n- id: mcpOAuth\n  type:\
  \ oauth2\n  flavor: OAuth 2.1 (browser sign-in) with dynamic client registration\n  applies_to: Wavelength MCP Server (https://mcp.wavelength.cx/mcp)\n  protected_resource_metadata: https://mcp.wavelength.cx/.well-known/oauth-protected-resource\n  description: Per the MCP docs, an unauthenticated request returns 401 with a WWW-Authenticate header pointing at the protected-resource\n    document, which starts the standard OAuth 2.1 flow. Dynamic client registration is supported. No scope list is published.\ndocs_pages:\n- https://docs.askassembly.app/usage/developer/interactionsAPI\n- https://docs.askassembly.app/usage/developer/usersAPI\n- https://docs.askassembly.app/usage/developer/mcp\n"
source_yaml_url: https://artifacts.apis.io/wavelength/authentication/wavelength-authentication.yml
summary_line: 2 schemes
tags:
- Company
- CRM
- Customer Success
- Artificial Intelligence
- Revenue Intelligence
- Post-Sales
- AI Agents
- Customer Data
---
