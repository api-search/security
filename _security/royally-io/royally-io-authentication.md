---
anonymous_access: false
api_key_in: []
api_specs:
- filename: royally-io-openapi-generated.yml
  format: yaml
  label: Royally API
  slug: royally-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/royally-io/openapi/_ae-authored/royally-io-openapi-generated.yml
auth_types: []
description: API tokens are sent in the Authorization header as a bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Royally Authentication
name_suffix: Authentication
oauth_flows: []
overview: Royally declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Royally
provider_slug: royally-io
scheme_count: 1
schemes:
- evidence: 'The agent sends it with each request as a bearer token, in the form "Authorization: Bearer" followed by the token.'
  header: Authorization
  how_to_obtain: Create a token in Settings → API tokens, copy the token shown once, and give it to the AI agent.
  location: header
  name: API token
  type: http-bearer
slug: royally-io-authentication
source_filename: royally-io-authentication.yml
source_heading: Authentication Profile
source_url: https://royally.io/docs/getting-started/api-tokens
source_yaml: "generated: '2026-12-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://royally.io/docs/getting-started/api-tokens\nsources:\n- https://royally.io/docs/getting-started/api-tokens\n- https://royally.io/docs/developers/api-tokens\n- https://royally.io/docs/getting-started/overview\n- https://royally.io/docs/getting-started/create-your-account\ndescription: API tokens are sent in the Authorization header as a bearer token.\nschemes:\n- type: http-bearer\n  name: API token\n  evidence: 'The agent sends it with each request as a bearer token, in the form \"Authorization: Bearer\" followed by the token.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a token in Settings → API tokens, copy the token shown once, and give it to the AI agent.\ndocs: https://royally.io/docs/getting-started/api-tokens\n"
source_yaml_url: https://artifacts.apis.io/royally-io/authentication/royally-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Managed Cloud Platform
- WordPress
- Hosting
- CDN
- Automation
---
