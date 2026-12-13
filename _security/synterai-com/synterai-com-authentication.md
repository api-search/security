---
anonymous_access: false
api_key_in: []
api_specs:
- filename: synterai-com-openapi-generated.yml
  format: yaml
  label: Synter API
  slug: synterai-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synterai-com/openapi/_ae-authored/synterai-com-openapi-generated.yml
auth_types: []
description: All API requests require authentication using an API key.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Synter Authentication
name_suffix: Authentication
oauth_flows: []
overview: Synter declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Synter
provider_slug: synterai-com
scheme_count: 2
schemes:
- evidence: All API requests require authentication using an API key
  header: Authorization
  how_to_obtain: Generate an API key from the Developer Portal (https://synterai.com/developer) and keep it in SYNTER_API_KEY or a secret store.
  location: header
  name: API Key
  type: apiKey
- evidence: 'Browser OAuth (the client sends Authorization: Bearer <OAuth access token>), or X‑Synter‑Key: syn_… for headless clients'
  header: Authorization
  how_to_obtain: Sign in via the browser on the hosted MCP endpoint to obtain an OAuth access token.
  location: header
  name: OAuth (Hosted MCP)
  type: oauth2
slug: synterai-com-authentication
source_filename: synterai-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.synterai.com/api/authentication
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.synterai.com/api/authentication\nsources:\n- https://docs.synterai.com/api/authentication\n- https://docs.synterai.com/api/authentication.md\n- https://docs.synterai.com/api/multi-tenant-auth\n- https://docs.synterai.com/api/multi-tenant-auth.md\ndescription: All API requests require authentication using an API key.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: All API requests require authentication using an API key\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API key from the Developer Portal (https://synterai.com/developer) and keep it in SYNTER_API_KEY or a secret store.\n- type: oauth2\n  name: OAuth (Hosted MCP)\n  evidence: 'Browser OAuth (the client sends Authorization: Bearer <OAuth access token>), or X‑Synter‑Key: syn_… for headless clients'\n  location: header\n  header: Authorization\n  how_to_obtain: Sign in via the\
  \ browser on the hosted MCP endpoint to obtain an OAuth access token.\ndocs: https://docs.synterai.com/api/authentication\nnote: 2 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/synterai-com/authentication/synterai-com-authentication.yml
summary_line: 2 schemes
tags:
- Advertising
- Artificial Intelligence
- Marketing
- Automation
- Platform
---
