---
anonymous_access: false
api_key_in: []
api_specs:
- filename: typeship-dev-api-keys-api-openapi.yml
  format: yaml
  label: Typeship API Keys API
  slug: typeship-dev-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-api-keys-api-openapi.yml
- filename: typeship-dev-deliveries-api-openapi.yml
  format: yaml
  label: Typeship Deliveries API
  slug: typeship-dev-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-deliveries-api-openapi.yml
- filename: typeship-dev-drafts-api-openapi.yml
  format: yaml
  label: Typeship Drafts API
  slug: typeship-dev-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-drafts-api-openapi.yml
- filename: typeship-dev-files-api-openapi.yml
  format: yaml
  label: Typeship Files API
  slug: typeship-dev-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-files-api-openapi.yml
- filename: typeship-dev-generations-api-openapi.yml
  format: yaml
  label: Typeship Generations API
  slug: typeship-dev-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-generations-api-openapi.yml
- filename: typeship-dev-organization-api-openapi.yml
  format: yaml
  label: Typeship Organization API
  slug: typeship-dev-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-organization-api-openapi.yml
- filename: typeship-dev-packages-api-openapi.yml
  format: yaml
  label: Typeship Packages API
  slug: typeship-dev-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-packages-api-openapi.yml
- filename: typeship-dev-projects-api-openapi.yml
  format: yaml
  label: Typeship Projects API
  slug: typeship-dev-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-projects-api-openapi.yml
- filename: typeship-dev-releases-api-openapi.yml
  format: yaml
  label: Typeship Releases API
  slug: typeship-dev-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-releases-api-openapi.yml
- filename: typeship-dev-spec-revisions-api-openapi.yml
  format: yaml
  label: Typeship Spec Revisions API
  slug: typeship-dev-spec-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-spec-revisions-api-openapi.yml
- filename: typeship-dev-specs-api-openapi.yml
  format: yaml
  label: Typeship Specs API
  slug: typeship-dev-specs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-specs-api-openapi.yml
- filename: typeship-dev-targets-api-openapi.yml
  format: yaml
  label: Typeship Targets API
  slug: typeship-dev-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/typeship-dev/openapi/typeship-dev-targets-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Typeship Authentication
name_suffix: Authentication
oauth_flows: []
overview: Typeship declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Typeship
provider_slug: typeship-dev
scheme_count: 2
schemes:
- evidence: 'Every authenticated request carries the key as a bearer token: curl https://typeship.dev/api/v1/organization \ -H "Authorization: Bearer ak_..."'
  header: Authorization
  how_to_obtain: Create a key in the console (admin only) or via the Typeship CLI login flow.
  location: header
  name: Organization API key
  type: apiKey
- evidence: 'An OAuth access token from a sign-in through Typeship''s secured MCP server ( /mcp , or any OAuth client registered with Typeship''s authorization server) uses the same header: Authorization: Bearer <access_token> .'
  header: Authorization
  how_to_obtain: Members sign in via Typeship CLI or MCP, granting the requested scopes.
  location: header
  name: OAuth access token
  scopes:
  - user:org:read
  - typeship:read
  - typeship:generate
  - typeship:write
  type: oauth2
slug: typeship-dev-authentication
source_filename: typeship-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://typeship.dev/docs/typeship-api/authentication
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://typeship.dev/docs/typeship-api/authentication\nsources:\n- https://typeship.dev/docs/typeship-api/authentication\n- https://typeship.dev/docs/authentication\n- https://typeship.dev/docs/api/api_keys/listApiKeys\n- https://typeship.dev/docs/api/api_keys/getApiKey\nschemes:\n- type: apiKey\n  name: Organization API key\n  evidence: 'Every authenticated request carries the key as a bearer token: curl https://typeship.dev/api/v1/organization \\ -H \"Authorization:\n    Bearer ak_...\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the console (admin only) or via the Typeship CLI login flow.\n- type: oauth2\n  name: OAuth access token\n  evidence: 'An OAuth access token from a sign-in through Typeship''s secured MCP server ( /mcp , or any OAuth client registered with Typeship''s\n    authorization server) uses the same header: Authorization: Bearer\
  \ <access_token> .'\n  location: header\n  header: Authorization\n  scopes:\n  - user:org:read\n  - typeship:read\n  - typeship:generate\n  - typeship:write\n  how_to_obtain: Members sign in via Typeship CLI or MCP, granting the requested scopes.\ndocs: https://typeship.dev/docs/typeship-api/authentication\n"
source_yaml_url: https://artifacts.apis.io/typeship-dev/authentication/typeship-dev-authentication.yml
summary_line: 2 schemes
tags:
- Agent Experience
- API Generation
- SDK
- CLI
- MCP
---
