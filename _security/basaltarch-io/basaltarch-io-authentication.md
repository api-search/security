---
anonymous_access: false
api_key_in: []
api_specs:
- filename: basaltarch-io-generate-api-openapi.yml
  format: yaml
  label: Basalt Generate API
  slug: basaltarch-io-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-generate-api-openapi.yml
- filename: basaltarch-io-generate-from-repo-api-openapi.yml
  format: yaml
  label: Basalt Generate From Repo API
  slug: basaltarch-io-generate-from-repo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-generate-from-repo-api-openapi.yml
- filename: basaltarch-io-github-api-openapi.yml
  format: yaml
  label: Basalt GitHub API
  slug: basaltarch-io-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-github-api-openapi.yml
- filename: basaltarch-io-health-api-openapi.yml
  format: yaml
  label: Basalt Health API
  slug: basaltarch-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-health-api-openapi.yml
- filename: basaltarch-io-public-api-openapi.yml
  format: yaml
  label: Basalt Public API
  slug: basaltarch-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-public-api-openapi.yml
- filename: basaltarch-io-redeem-api-openapi.yml
  format: yaml
  label: Basalt Redeem API
  slug: basaltarch-io-redeem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-redeem-api-openapi.yml
- filename: basaltarch-io-refine-api-openapi.yml
  format: yaml
  label: Basalt Refine API
  slug: basaltarch-io-refine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-refine-api-openapi.yml
- filename: basaltarch-io-validate-api-openapi.yml
  format: yaml
  label: Basalt Validate API
  slug: basaltarch-io-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-validate-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Basalt Authentication
name_suffix: Authentication
oauth_flows: []
overview: Basalt secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Basalt
provider_slug: basaltarch-io
scheme_count: 2
schemes:
- applies_to: REST backend at https://api.basaltarch.io (every operation except health and the public shared-diagram read)
  name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/basaltarch-io-openapi.yml
  type: http
- applies_to: MCP connector at https://api.basaltarch.io/mcp
  authorization_servers:
  - https://rschzwqbljbjyvvyqjcz.supabase.co/auth/v1
  bearer_methods_supported:
  - header
  description: The first time an app connects you sign in with Google and approve the app on Basalt's consent screen; "No API keys, no passwords. Apps go through Basalt's own Google sign-in and never see your credentials." The assistant receives an access token for your Basalt account only.
  name: MCP OAuth
  protected_resource_metadata: https://api.basaltarch.io/.well-known/oauth-protected-resource
  sources:
  - https://basaltarch.io/connectors
  - https://basaltarch.io/privacy
  - https://api.basaltarch.io/.well-known/oauth-protected-resource
  type: oauth2
slug: basaltarch-io-authentication
source_filename: basaltarch-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://basaltarch.io/connectors\ndocs: https://basaltarch.io/connectors\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  applies_to: REST backend at https://api.basaltarch.io (every operation except health and the public shared-diagram read)\n  sources:\n  - openapi/basaltarch-io-openapi.yml\n- name: MCP OAuth\n  type: oauth2\n  applies_to: MCP connector at https://api.basaltarch.io/mcp\n  description: 'The first time an app connects you sign in with Google and approve the app on Basalt''s consent screen; \"No API keys, no passwords. Apps go through Basalt''s own Google sign-in and never see your credentials.\" The assistant receives an access token for your Basalt account only.'\n  protected_resource_metadata: https://api.basaltarch.io/.well-known/oauth-protected-resource\n  authorization_servers:\n  - https://rschzwqbljbjyvvyqjcz.supabase.co/auth/v1\n  bearer_methods_supported:\n\
  \  - header\n  sources:\n  - https://basaltarch.io/connectors\n  - https://basaltarch.io/privacy\n  - https://api.basaltarch.io/.well-known/oauth-protected-resource\napi_keys: false\nnote: Basalt publishes no API keys; access is through a signed-in Basalt account (Supabase auth, Google sign-in). Revoking a connected app under Connected apps on https://basaltarch.io/connectors ends its access immediately.\n"
source_yaml_url: https://artifacts.apis.io/basaltarch-io/authentication/basaltarch-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Artificial Intelligence
- System Architecture
- Compliance
- Diagramming
- Industrial Control
---
