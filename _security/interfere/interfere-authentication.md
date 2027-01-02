---
anonymous_access: false
api_key_in: []
api_specs:
- filename: interfere-api-openapi.json
  format: json
  label: Interfere API API
  slug: interfere-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interfere/openapi/_original/interfere-api-openapi.json
auth_types: []
description: Authentication schemes for Interfere public API
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Interfere Authentication
name_suffix: Authentication
oauth_flows: []
overview: Interfere declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Interfere
provider_slug: interfere
scheme_count: 4
schemes:
- evidence: Send it as a bearer token or in the `x-api-key` header
  header: x-api-key
  how_to_obtain: Create a workspace API key with the appropriate scopes and provide the secret in the `x-api-key` header.
  location: header
  name: Workspace secret via x-api-key header
  type: apiKey
- evidence: Browser telemetry authenticates with the release token in the `x-interfere-release-token` header.
  header: x-interfere-release-token
  how_to_obtain: Create a release via the Release operations endpoint; the response returns a release token which is then sent in this header.
  location: header
  name: Release token header
  type: apiKey
- evidence: Some operations still list a public-key scheme, `x-interfere-public-key`, for older integrations.
  header: x-interfere-public-key
  how_to_obtain: Interfere no longer issues public keys; this scheme is retained only for backward compatibility.
  location: header
  name: Public key header (deprecated)
  type: apiKey
- evidence: 'To create a key from a script, install the CLI and sign in: `interfere auth login --scheme oauth-production`'
  how_to_obtain: Run the CLI command `interfere auth login --scheme oauth-production` to authenticate via OAuth. No token or authorize URLs are documented on the pages.
  name: CLI OAuth login
  type: oauth2
slug: interfere-authentication
source_filename: interfere-authentication.yml
source_heading: Authentication Profile
source_url: https://interfere.com/docs/integrations/api-keys.md
source_yaml: "generated: '2026-12-17'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://interfere.com/docs/integrations/api-keys.md\nsources:\n- https://interfere.com/docs/integrations/api-keys.md\n- https://interfere.com/docs/api-reference/authentication.md\n- https://interfere.com/docs/integrations/api-keys\n- https://interfere.com/docs/api-reference/authentication\ndescription: Authentication schemes for Interfere public API\nschemes:\n- type: apiKey\n  name: Workspace secret via x-api-key header\n  evidence: Send it as a bearer token or in the `x-api-key` header\n  location: header\n  header: x-api-key\n  how_to_obtain: Create a workspace API key with the appropriate scopes and provide the secret in the `x-api-key` header.\n- type: apiKey\n  name: Release token header\n  evidence: Browser telemetry authenticates with the release token in the `x-interfere-release-token` header.\n  location: header\n  header: x-interfere-release-token\n  how_to_obtain: Create\
  \ a release via the Release operations endpoint; the response returns a release token which is then sent in this header.\n- type: apiKey\n  name: Public key header (deprecated)\n  evidence: Some operations still list a public-key scheme, `x-interfere-public-key`, for older integrations.\n  location: header\n  header: x-interfere-public-key\n  how_to_obtain: Interfere no longer issues public keys; this scheme is retained only for backward compatibility.\n- type: oauth2\n  name: CLI OAuth login\n  evidence: 'To create a key from a script, install the CLI and sign in: `interfere auth login --scheme oauth-production`'\n  how_to_obtain: Run the CLI command `interfere auth login --scheme oauth-production` to authenticate via OAuth. No token or authorize URLs are\n    documented on the pages.\ndocs: https://interfere.com/docs/integrations/api-keys.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/interfere/authentication/interfere-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Observability
- DevOps
- Monitoring
- Incident Response
---
