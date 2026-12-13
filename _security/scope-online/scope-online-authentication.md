---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scope-online-action-api-openapi.yml
  format: yaml
  label: Scope Action API
  slug: scope-online-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scope-online/openapi/scope-online-action-api-openapi.yml
- filename: scope-online-openapi-json-api-openapi.yml
  format: yaml
  label: Scope Openapi.json API
  slug: scope-online-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scope-online/openapi/scope-online-openapi-json-api-openapi.yml
- filename: scope-online-read-api-openapi.yml
  format: yaml
  label: Scope Read API
  slug: scope-online-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scope-online/openapi/scope-online-read-api-openapi.yml
- filename: scope-online-scope-api-api-openapi.yml
  format: yaml
  label: Scope Scope API
  slug: scope-online-scope-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scope-online/openapi/scope-online-scope-api-api-openapi.yml
auth_types: []
description: Authentication schemes for Scope API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Scope Authentication
name_suffix: Authentication
oauth_flows: []
overview: Scope declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Scope
provider_slug: scope-online
scheme_count: 2
schemes:
- evidence: 'API key Send Authorization: Bearer sk_scope_… .'
  header: Authorization
  how_to_obtain: Create a key in Settings → API keys
  location: header
  name: API Key
  type: http-bearer
- authorize_url: https://scope.online/oauth
  evidence: OAuth issuer Copy https://scope.online/oauth
  how_to_obtain: Create a key in Settings → API keys
  name: OAuth
  scopes:
  - read
  - scan:run
  - prompts:write
  - business:create
  - business:write
  type: oauth2
slug: scope-online-authentication
source_filename: scope-online-authentication.yml
source_heading: Authentication Profile
source_url: https://scope.online/docs/auth
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://scope.online/docs/auth\nsources:\n- https://scope.online/docs/auth\n- https://scope.online/docs/quickstart\ndescription: Authentication schemes for Scope API\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'API key Send Authorization: Bearer sk_scope_… .'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in Settings → API keys\n- type: oauth2\n  name: OAuth\n  evidence: OAuth issuer Copy https://scope.online/oauth\n  authorize_url: https://scope.online/oauth\n  scopes:\n  - read\n  - scan:run\n  - prompts:write\n  - business:create\n  - business:write\n  how_to_obtain: Create a key in Settings → API keys\ndocs: https://scope.online/docs/auth\n"
source_yaml_url: https://artifacts.apis.io/scope-online/authentication/scope-online-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Marketing
- Automation
- SEO
- Visibility
- Company
---
