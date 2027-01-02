---
anonymous_access: false
api_key_in: []
api_specs:
- filename: corsair-openapi-generated.yml
  format: yaml
  label: Corsair API
  slug: corsair-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corsair/openapi/_ae-authored/corsair-openapi-generated.yml
auth_types: []
description: Authentication methods supported by Corsair as documented.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Corsair Authentication
name_suffix: Authentication
oauth_flows: []
overview: Corsair declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Corsair
provider_slug: corsair
scheme_count: 2
schemes:
- evidence: API key authentication is the simplest auth type in Corsair. You provide a static credential, such as an API key, personal access token, or bot token, and Corsair stores it encrypted in your database, then injects it into every request automatically.
  how_to_obtain: Store your key once with the CLI using `pnpm corsair setup --plugin=linear api_key=your-api-key` or via the SDK as shown in the documentation.
  name: API Key
  type: apiKey
- evidence: OAuth 2.0 lets users authorize your application to act on their behalf. Corsair handles the entire flow through Hub ...
  how_to_obtain: Register an OAuth app with the service to get a `client_id` and `client_secret`, then store those credentials with the CLI using `pnpm corsair setup --plugin=gmail client_id=your-client-id client_secret=your-client-secret` and start the flow with `pnpm corsair auth --plugin=gmail`.
  name: OAuth 2.0
  type: oauth2
slug: corsair-authentication
source_filename: corsair-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.corsair.dev/concepts/api-key.md
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.corsair.dev/concepts/api-key.md\nsources:\n- https://docs.corsair.dev/concepts/api-key.md\n- https://docs.corsair.dev/concepts/oauth.md\n- https://docs.corsair.dev/concepts/oauth-process.md\n- https://docs.corsair.dev/management/connect.md\ndescription: Authentication methods supported by Corsair as documented.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: API key authentication is the simplest auth type in Corsair. You provide a static credential, such as an API key, personal access\n    token, or bot token, and Corsair stores it encrypted in your database, then injects it into every request automatically.\n  how_to_obtain: Store your key once with the CLI using `pnpm corsair setup --plugin=linear api_key=your-api-key` or via the SDK as shown in the\n    documentation.\n- type: oauth2\n  name: OAuth 2.0\n  evidence: OAuth 2.0 lets users authorize your application\
  \ to act on their behalf. Corsair handles the entire flow through Hub ...\n  how_to_obtain: Register an OAuth app with the service to get a `client_id` and `client_secret`, then store those credentials with the CLI using\n    `pnpm corsair setup --plugin=gmail client_id=your-client-id client_secret=your-client-secret` and start the flow with `pnpm corsair auth --plugin=gmail`.\ndocs: https://docs.corsair.dev/concepts/api-key.md\n"
source_yaml_url: https://artifacts.apis.io/corsair/authentication/corsair-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Integration
- Platform
- MCP
---
