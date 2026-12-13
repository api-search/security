---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sendmycall-com-coverage-api-openapi.yml
  format: yaml
  label: SendMyCall Coverage API
  slug: sendmycall-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmycall-com/openapi/sendmycall-com-coverage-api-openapi.yml
- filename: sendmycall-com-rates-api-openapi.yml
  format: yaml
  label: SendMyCall Rates API
  slug: sendmycall-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmycall-com/openapi/sendmycall-com-rates-api-openapi.yml
- filename: sendmycall-com-sendmycall-public-api-api-openapi.yml
  format: yaml
  label: SendMyCall SendMyCall Public API
  slug: sendmycall-com-sendmycall-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendmycall-com/openapi/sendmycall-com-sendmycall-public-api-api-openapi.yml
auth_types: []
description: Authentication schemes as published on the page
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SendMyCall Authentication
name_suffix: Authentication
oauth_flows: []
overview: SendMyCall declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SendMyCall
provider_slug: sendmycall-com
scheme_count: 1
schemes:
- evidence: An account holder can let an AI assistant read their own account through https://sendmycall.com/api/mcp/account, by OAuth 2.1 with PKCE.
  name: OAuth 2.1 with PKCE
  scopes:
  - account:read
  - account:words
  type: oauth2
slug: sendmycall-com-authentication
source_filename: sendmycall-com-authentication.yml
source_heading: Authentication Profile
source_url: https://sendmycall.com/auth.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sendmycall.com/auth.md\nsources:\n- https://sendmycall.com/auth.md\ndescription: Authentication schemes as published on the page\nschemes:\n- type: oauth2\n  name: OAuth 2.1 with PKCE\n  evidence: An account holder can let an AI assistant read their own account through https://sendmycall.com/api/mcp/account, by OAuth 2.1 with\n    PKCE.\n  scopes:\n  - account:read\n  - account:words\ndocs: https://sendmycall.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/sendmycall-com/authentication/sendmycall-com-authentication.yml
summary_line: 1 scheme
tags:
- Telecommunications
- Virtual Phone Numbers
- Cloud PBX
- Business Communications
- Software-as-a-Service
---
