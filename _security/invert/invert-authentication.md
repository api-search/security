---
anonymous_access: false
api_key_in: []
api_specs:
- filename: invert-openapi-generated.yml
  format: yaml
  label: Invert API
  slug: invert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invert/openapi/_ae-authored/invert-openapi-generated.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Invert Authentication
name_suffix: Authentication
oauth_flows: []
overview: Invert declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Invert
provider_slug: invert
scheme_count: 2
schemes:
- evidence: Tokens for Invert's external API are issued through Auth0.
  flows:
  - client_credentials
  how_to_obtain: CLIENT_ID and CLIENT_SECRET will be shared with you separately.
  name: Auth0
  token_url: https://invert.eu.auth0.com/oauth/token
  type: oauth2
- evidence: 'Include the token in the `Authorization` header of every request:'
  header: Authorization
  location: header
  name: Bearer token
  type: http-bearer
slug: invert-authentication
source_filename: invert-authentication.yml
source_heading: Authentication Profile
source_url: https://invertbio.com/docs/authentication.md
source_yaml: "generated: '2026-12-17'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://invertbio.com/docs/authentication.md\nsources:\n- https://invertbio.com/docs/authentication.md\n- https://invertbio.com/docs/api/authentication\ndescription: Authentication\nschemes:\n- type: oauth2\n  name: Auth0\n  evidence: Tokens for Invert's external API are issued through Auth0.\n  flows:\n  - client_credentials\n  token_url: https://invert.eu.auth0.com/oauth/token\n  how_to_obtain: CLIENT_ID and CLIENT_SECRET will be shared with you separately.\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Include the token in the `Authorization` header of every request:'\n  location: header\n  header: Authorization\ndocs: https://invertbio.com/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/invert/authentication/invert-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Bioprocess
- Artificial Intelligence
- Data Platform
- Enterprise
---
