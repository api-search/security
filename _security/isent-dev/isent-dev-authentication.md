---
anonymous_access: false
api_key_in: []
api_specs:
- filename: isent-dev-openapi-generated.yml
  format: yaml
  label: Isent API
  slug: isent-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/isent-dev/openapi/_ae-authored/isent-dev-openapi-generated.yml
auth_types: []
description: Authentication uses API keys sent as a Bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Isent Authentication
name_suffix: Authentication
oauth_flows: []
overview: Isent declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Isent
provider_slug: isent-dev
scheme_count: 1
schemes:
- evidence: 'Send the key in the `Authorization` header on every request:'
  header: Authorization
  how_to_obtain: Create and manage keys via the dashboard or the API keys endpoints.
  location: header
  name: Bearer
  type: apiKey
slug: isent-dev-authentication
source_filename: isent-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.isent.dev/authentication.md
source_yaml: "generated: '2026-12-12'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.isent.dev/authentication.md\nsources:\n- https://docs.isent.dev/authentication.md\n- https://docs.isent.dev/api-reference/groups/api-keys.md\n- https://docs.isent.dev/api-reference/api-keys/api-keys/list-api-keys.md\n- https://docs.isent.dev/api-reference/api-keys/api-keys/create-an-api-key.md\ndescription: Authentication uses API keys sent as a Bearer token.\nschemes:\n- type: apiKey\n  name: Bearer\n  evidence: 'Send the key in the `Authorization` header on every request:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create and manage keys via the dashboard or the API keys endpoints.\nnote: No OAuth2, http-bearer, http-basic, jwt, hmac, mtls, or other schemes are documented.\ndocs: https://docs.isent.dev/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/isent-dev/authentication/isent-dev-authentication.yml
summary_line: 1 scheme
tags:
- Email
- Transactional
- Marketing
- Developers
---
