---
anonymous_access: false
api_key_in: []
api_specs:
- filename: primerfp-com-openapi-generated.yml
  format: yaml
  label: PrimeRFP API
  slug: primerfp-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/primerfp-com/openapi/_ae-authored/primerfp-com-openapi-generated.yml
auth_types: []
description: Authentication schemes for PrimeRFP Scout MCP
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PrimeRFP Authentication
name_suffix: Authentication
oauth_flows: []
overview: PrimeRFP declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PrimeRFP
provider_slug: primerfp-com
scheme_count: 2
schemes:
- evidence: Scout MCP uses OAuth 2.0 Client Credentials as its primary authentication method, with a legacy API-key header also supported for backwards compatibility.
  flows:
  - client_credentials
  how_to_obtain: Obtain an API key (prfp_…) from Scout account settings and use it as the client_secret in a POST to the token endpoint.
  name: OAuth 2.0 Client Credentials
  scopes:
  - mcp
  token_url: https://mcp.primerfp.com/oauth/token
  type: oauth2
- evidence: The X-PrimeRFP-Key header is fully supported for backwards compatibility.
  header: X-PrimeRFP-Key
  how_to_obtain: Create a new API key in Scout account settings (Account Settings → API Keys) and use the key (starts with prfp_) in the X-PrimeRFP-Key header.
  location: header
  name: Legacy API Key header
  type: apiKey
slug: primerfp-com-authentication
source_filename: primerfp-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.primerfp.com/mcp/authentication/
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.primerfp.com/mcp/authentication/\nsources:\n- https://docs.primerfp.com/mcp/authentication/\n- https://docs.primerfp.com/mcp/getting-started/\ndescription: Authentication schemes for PrimeRFP Scout MCP\nschemes:\n- type: oauth2\n  name: OAuth 2.0 Client Credentials\n  evidence: Scout MCP uses OAuth 2.0 Client Credentials as its primary authentication method, with a legacy API-key header also supported for\n    backwards compatibility.\n  flows:\n  - client_credentials\n  token_url: https://mcp.primerfp.com/oauth/token\n  scopes:\n  - mcp\n  how_to_obtain: Obtain an API key (prfp_…) from Scout account settings and use it as the client_secret in a POST to the token endpoint.\n- type: apiKey\n  name: Legacy API Key header\n  evidence: The X-PrimeRFP-Key header is fully supported for backwards compatibility.\n  location: header\n  header: X-PrimeRFP-Key\n  how_to_obtain:\
  \ Create a new API key in Scout account settings (Account Settings → API Keys) and use the key (starts with prfp_) in the X-PrimeRFP-Key\n    header.\ndocs: https://docs.primerfp.com/mcp/authentication/\n"
source_yaml_url: https://artifacts.apis.io/primerfp-com/authentication/primerfp-com-authentication.yml
summary_line: 2 schemes
tags:
- Federal
- Intelligence
- Market Research
- Software-as-a-Service
- Analytics
---
