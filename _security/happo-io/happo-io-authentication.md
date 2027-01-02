---
anonymous_access: false
api_key_in: []
api_specs:
- filename: happo-io-billing-api-openapi.yml
  format: yaml
  label: Happo Billing API
  slug: happo-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-billing-api-openapi.yml
- filename: happo-io-comparisons-api-openapi.yml
  format: yaml
  label: Happo Comparisons API
  slug: happo-io-comparisons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-comparisons-api-openapi.yml
- filename: happo-io-components-api-openapi.yml
  format: yaml
  label: Happo Components API
  slug: happo-io-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-components-api-openapi.yml
- filename: happo-io-diff-counts-api-openapi.yml
  format: yaml
  label: Happo Diff Counts API
  slug: happo-io-diff-counts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-diff-counts-api-openapi.yml
- filename: happo-io-flake-api-openapi.yml
  format: yaml
  label: Happo Flake API
  slug: happo-io-flake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-flake-api-openapi.yml
- filename: happo-io-ignored-diffs-api-openapi.yml
  format: yaml
  label: Happo Ignored Diffs API
  slug: happo-io-ignored-diffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-ignored-diffs-api-openapi.yml
- filename: happo-io-jobs-api-openapi.yml
  format: yaml
  label: Happo Jobs API
  slug: happo-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-jobs-api-openapi.yml
- filename: happo-io-projects-api-openapi.yml
  format: yaml
  label: Happo Projects API
  slug: happo-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-projects-api-openapi.yml
- filename: happo-io-reports-api-openapi.yml
  format: yaml
  label: Happo Reports API
  slug: happo-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-reports-api-openapi.yml
- filename: happo-io-skip-api-openapi.yml
  format: yaml
  label: Happo Skip API
  slug: happo-io-skip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-skip-api-openapi.yml
- filename: happo-io-subscriptions-api-openapi.yml
  format: yaml
  label: Happo Subscriptions API
  slug: happo-io-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-subscriptions-api-openapi.yml
auth_types:
- http
- oauth2
- openIdConnect
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Happo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Happo secures its APIs with http, oauth2, and openIdConnect across 4 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Happo
provider_slug: happo-io
scheme_count: 4
schemes:
- description: 'Base64-encoded apiKey:apiSecret passed as an Authorization: Basic header.'
  name: basicAuth
  scheme: basic
  sources:
  - openapi/happo-io-openapi.yml
  type: http
- bearerFormat: JWT
  description: 'JWT token generated from apiKey and apiSecret, passed as an Authorization: Bearer header.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/happo-io-openapi.yml
  type: http
- applies_to: https://happo.io/api/mcp
  authorization_server: https://happo.io
  description: The MCP server uses OAuth 2.1 (Streamable HTTP transport); clients discover the OAuth endpoints through /.well-known/oauth-protected-resource.
  name: mcpOAuth
  sources:
  - https://docs.happo.io/docs/mcp.md
  - https://happo.io/.well-known/oauth-protected-resource
  type: oauth2
- description: 'A GitHub Actions job with the id-token: write permission, in a repository connected to the Happo account, needs no key or secret (CLI).'
  name: githubActionsOIDC
  sources:
  - https://docs.happo.io/docs/cli.md
  type: openIdConnect
slug: happo-io-authentication
source_filename: happo-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.happo.io/docs/api.md\nsummary:\n  types:\n  - http\n  - oauth2\n  - openIdConnect\nschemes:\n- name: basicAuth\n  type: http\n  scheme: basic\n  description: 'Base64-encoded apiKey:apiSecret passed as an Authorization: Basic header.'\n  sources:\n  - openapi/happo-io-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: 'JWT token generated from apiKey and apiSecret, passed as an Authorization: Bearer header.'\n  sources:\n  - openapi/happo-io-openapi.yml\n- name: mcpOAuth\n  type: oauth2\n  description: The MCP server uses OAuth 2.1 (Streamable HTTP transport); clients discover the OAuth endpoints through\n    /.well-known/oauth-protected-resource.\n  applies_to: https://happo.io/api/mcp\n  authorization_server: https://happo.io\n  sources:\n  - https://docs.happo.io/docs/mcp.md\n  - https://happo.io/.well-known/oauth-protected-resource\n- name: githubActionsOIDC\n\
  \  type: openIdConnect\n  description: 'A GitHub Actions job with the id-token: write permission, in a repository connected to the Happo\n    account, needs no key or secret (CLI).'\n  sources:\n  - https://docs.happo.io/docs/cli.md\ndocs: https://docs.happo.io/docs/api.md\ntoken_management: https://happo.io/api-tokens\nnotes: 'JWT: payload { key: <API key> } signed with the API secret, kid header = API key. Browser sign-in (npx happo\n  login) saves an API key lasting 30 days.'\ndocs_also:\n- https://docs.happo.io/docs/cli.md\n- https://docs.happo.io/docs/mcp.md\n"
source_yaml_url: https://artifacts.apis.io/happo-io/authentication/happo-io-authentication.yml
summary_line: http/oauth2/openIdConnect · 4 schemes
tags:
- Company
- Visual Regression Testing
- Accessibility Testing
- Testing
- Screenshots
- Continuous Integration
- MCP
- Developer Tools
---
