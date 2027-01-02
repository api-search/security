---
anonymous_access: false
api_key_in: []
api_specs:
- filename: askpull-app-openapi-generated.yml
  format: yaml
  label: AskPull API
  slug: askpull-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/askpull-app/openapi/_ae-authored/askpull-app-openapi-generated.yml
auth_types: []
description: API key authentication using the Authorization header with a Bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: AskPull Authentication
name_suffix: Authentication
oauth_flows: []
overview: AskPull declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AskPull
provider_slug: askpull-app
scheme_count: 1
schemes:
- evidence: Send your key in the Authorization header of every request. Keys start with ap_ .
  header: Authorization
  location: header
  name: API Key
  type: apiKey
slug: askpull-app-authentication
source_filename: askpull-app-authentication.yml
source_heading: Authentication Profile
source_url: https://askpull.app/en/docs/authentication
source_yaml: "generated: '2026-12-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://askpull.app/en/docs/authentication\nsources:\n- https://askpull.app/en/docs/authentication\n- https://askpull.app/docs/authentication\n- https://askpull.app/en/docs/authentication.md\n- https://askpull.app/docs/authentication.md\ndescription: API key authentication using the Authorization header with a Bearer token.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Send your key in the Authorization header of every request. Keys start with ap_ .\n  location: header\n  header: Authorization\nnote: No OAuth2, http-bearer, http-basic, jwt, hmac, mtls, or other schemes are documented.\ndocs: https://askpull.app/en/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/askpull-app/authentication/askpull-app-authentication.yml
summary_line: 1 scheme
tags:
- AI Answers
- Citations
- API
- Multi‑Platform
- Search
- Data API
---
