---
anonymous_access: false
api_key_in: []
api_specs:
- filename: roveapi-com-openapi-generated.yml
  format: yaml
  label: Rove API
  slug: roveapi-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roveapi-com/openapi/_ae-authored/roveapi-com-openapi-generated.yml
auth_types: []
description: Authentication methods for Rove API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Rove Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rove declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Rove
provider_slug: roveapi-com
scheme_count: 2
schemes:
- evidence: For REST or SDKs, sign in and create an API key in API keys, then set ROVE_API_KEY in your environment.
  header: Authorization
  how_to_obtain: Create an API key in the Rove dashboard under API keys.
  location: header
  name: API Key
  type: apiKey
- evidence: 'Connect with OAuth – Apps that connect to remote MCP servers by URL can connect to Rove''s hosted server with no API key: Add Rove as a connector with the URL https://api.roveapi.com/mcp . Your app opens Rove''s sign-in page. Enter your email and sign in with the magic link, opening it in the same browser window.'
  how_to_obtain: Use the OAuth sign‑in flow via the Rove sign‑in page (email magic link).
  name: OAuth
  type: oauth2
slug: roveapi-com-authentication
source_filename: roveapi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://roveapi.com/docs/quickstart
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://roveapi.com/docs/quickstart\nsources:\n- https://roveapi.com/docs/quickstart\n- https://roveapi.com/docs/mcp\ndescription: Authentication methods for Rove API\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: For REST or SDKs, sign in and create an API key in API keys, then set ROVE_API_KEY in your environment.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the Rove dashboard under API keys.\n- type: oauth2\n  name: OAuth\n  evidence: 'Connect with OAuth – Apps that connect to remote MCP servers by URL can connect to Rove''s hosted server with no API key: Add Rove\n    as a connector with the URL https://api.roveapi.com/mcp . Your app opens Rove''s sign-in page. Enter your email and sign in with the magic\n    link, opening it in the same browser window.'\n  how_to_obtain: Use the OAuth sign‑in flow via the Rove sign‑in page (email\
  \ magic link).\ndocs: https://roveapi.com/docs/quickstart\n"
source_yaml_url: https://artifacts.apis.io/roveapi-com/authentication/roveapi-com-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Automation
- Browser
- Supervised
- Platform
---
