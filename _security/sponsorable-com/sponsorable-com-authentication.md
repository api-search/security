---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sponsorable-com-openapi-generated.yml
  format: yaml
  label: Sponsorable API
  slug: sponsorable-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sponsorable-com/openapi/_ae-authored/sponsorable-com-openapi-generated.yml
auth_types: []
description: Authentication schemes for Sponsorable MCP Server
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Sponsorable Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sponsorable declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Sponsorable
provider_slug: sponsorable-com
scheme_count: 3
schemes:
- evidence: OAuth 2.1 —used automatically by Claude, ChatGPT, and other interactive clients.
  name: OAuth 2.1
  type: oauth2
- evidence: API key (Bearer) —for scripts and headless agents. Keys are managed at Settings → API Keys and can be deleted at any time.
  header: Authorization
  how_to_obtain: Create an API key in your account settings and use it as a Bearer token.
  location: header
  name: API key (Bearer)
  type: http-bearer
- evidence: Anonymous —no credentials, no account. Requests without an Authorization header get the anonymous tier.
  how_to_obtain: No credentials required; simply omit the Authorization header.
  name: Anonymous
  type: other
slug: sponsorable-com-authentication
source_filename: sponsorable-com-authentication.yml
source_heading: Authentication Profile
source_url: https://sponsorable.com/docs/mcp
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sponsorable.com/docs/mcp\nsources:\n- https://sponsorable.com/docs/mcp\ndescription: Authentication schemes for Sponsorable MCP Server\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: OAuth 2.1 —used automatically by Claude, ChatGPT, and other interactive clients.\n- type: http-bearer\n  name: API key (Bearer)\n  evidence: API key (Bearer) —for scripts and headless agents. Keys are managed at Settings → API Keys and can be deleted at any time.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in your account settings and use it as a Bearer token.\n- type: other\n  name: Anonymous\n  evidence: Anonymous —no credentials, no account. Requests without an Authorization header get the anonymous tier.\n  how_to_obtain: No credentials required; simply omit the Authorization header.\ndocs: https://sponsorable.com/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/sponsorable-com/authentication/sponsorable-com-authentication.yml
summary_line: 3 schemes
tags:
- Podcasts
- Sponsorship
- Marketing
- Database
---
