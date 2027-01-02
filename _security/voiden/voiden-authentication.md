---
anonymous_access: false
api_key_in: []
api_specs:
- filename: voiden-openapi-generated.yml
  format: yaml
  label: Voiden API
  slug: voiden-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/voiden/openapi/_ae-authored/voiden-openapi-generated.yml
auth_types: []
description: Authentication methods documented for Voiden
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Voiden Authentication
name_suffix: Authentication
oauth_flows: []
overview: Voiden declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Voiden
provider_slug: voiden
scheme_count: 2
schemes:
- evidence: Basic Authorization is a simple authentication scheme where the client sends username and password directly in the API request. The credentials are encoded (but not encrypted) using Base64 encoding.
  header: Authorization
  how_to_obtain: Provide username and password fields in a Basic Authorization Block (/auth-basic).
  location: header
  name: Basic Authorization
  type: http-basic
- evidence: 'authorization: Bearer demo-token-123'
  header: Authorization
  how_to_obtain: Create an OAuth2 Authorization Block that supplies the bearer token (e.g., via config inheritance).
  location: header
  name: Bearer Token (OAuth2)
  type: http-bearer
slug: voiden-authentication
source_filename: voiden-authentication.yml
source_heading: Authentication Profile
source_url: https://voiden.md/blog/what-is-oauth-2-0
source_yaml: "generated: '2026-12-13'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://voiden.md/blog/what-is-oauth-2-0\nsources:\n- https://voiden.md/blog/what-is-oauth-2-0\n- https://docs.voiden.md/docs/core-features-section/voiden-blocks/advanced-authorization/basic-auth-block/\n- https://voiden.md/blog/config-inheritance-set-auth-once\n- https://docs.voiden.md/docs/getting-started-section/intro/\ndescription: Authentication methods documented for Voiden\nschemes:\n- type: http-basic\n  name: Basic Authorization\n  evidence: Basic Authorization is a simple authentication scheme where the client sends username and password directly in the API request. The\n    credentials are encoded (but not encrypted) using Base64 encoding.\n  location: header\n  header: Authorization\n  how_to_obtain: Provide username and password fields in a Basic Authorization Block (/auth-basic).\n- type: http-bearer\n  name: Bearer Token (OAuth2)\n  evidence: 'authorization: Bearer\
  \ demo-token-123'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an OAuth2 Authorization Block that supplies the bearer token (e.g., via config inheritance).\ndocs: https://voiden.md/blog/what-is-oauth-2-0\n"
source_yaml_url: https://artifacts.apis.io/voiden/authentication/voiden-authentication.yml
summary_line: 2 schemes
tags:
- API Design
- API Testing
- API Documentation
- Developer Tools
- Git-Native
- Markdown
---
