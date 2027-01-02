---
anonymous_access: false
api_key_in: []
api_specs:
- filename: identityforge-io-auth-api-openapi.yml
  format: yaml
  label: Identity Forge Auth API
  slug: identityforge-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-auth-api-openapi.yml
- filename: identityforge-io-brand-projects-api-openapi.yml
  format: yaml
  label: Identity Forge Brand Projects API
  slug: identityforge-io-brand-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-brand-projects-api-openapi.yml
- filename: identityforge-io-collections-api-openapi.yml
  format: yaml
  label: Identity Forge Collections API
  slug: identityforge-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-collections-api-openapi.yml
- filename: identityforge-io-design-kits-api-openapi.yml
  format: yaml
  label: Identity Forge Design Kits API
  slug: identityforge-io-design-kits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-design-kits-api-openapi.yml
- filename: identityforge-io-discovery-api-openapi.yml
  format: yaml
  label: Identity Forge Discovery API
  slug: identityforge-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-discovery-api-openapi.yml
- filename: identityforge-io-naming-api-openapi.yml
  format: yaml
  label: Identity Forge Naming API
  slug: identityforge-io-naming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-naming-api-openapi.yml
- filename: identityforge-io-versioning-api-openapi.yml
  format: yaml
  label: Identity Forge Versioning API
  slug: identityforge-io-versioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-versioning-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Identity Forge Authentication
name_suffix: Authentication
oauth_flows: []
overview: Identity Forge secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Identity Forge
provider_slug: identityforge-io
scheme_count: 1
schemes:
- description: API key from identityforge.io/account. Pass as Bearer token in Authorization header. Free kits need no key.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/identityforge-io-openapi.yml
  type: http
slug: identityforge-io-authentication
source_filename: identityforge-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: openapi/identityforge-io-openapi.yml + https://identityforge.io/api/v1 (auth block)\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: API key from identityforge.io/account. Pass as Bearer token in Authorization header. Free kits need no key.\n  sources:\n  - openapi/identityforge-io-openapi.yml\ndocs: https://identityforge.io/api/v1/llms.txt\nkey_prefix: ifk_\nanonymous_access: Free kits, kit discovery, collection list/detail records and public naming recipes need no key.\nkey_issuance: API key from identityforge.io/account, or npx --yes identityforge@latest login (browser PKCE loopback) for the CLI/MCP.\nscopes:\n- kits:read\n- kits:write\n- naming:read\n- naming:write\n"
source_yaml_url: https://artifacts.apis.io/identityforge-io/authentication/identityforge-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Design Systems
- Design Tokens
- Branding
- AI Agents
- MCP
- Developer Tools
- Domain Names
---
