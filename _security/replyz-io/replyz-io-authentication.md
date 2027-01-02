---
anonymous_access: false
api_key_in: []
api_specs:
- filename: replyz-io-account-api-openapi.yml
  format: yaml
  label: Replyz Account API
  slug: replyz-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-account-api-openapi.yml
- filename: replyz-io-events-api-openapi.yml
  format: yaml
  label: Replyz Events API
  slug: replyz-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-events-api-openapi.yml
- filename: replyz-io-extraction-api-openapi.yml
  format: yaml
  label: Replyz Extraction API
  slug: replyz-io-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-extraction-api-openapi.yml
- filename: replyz-io-health-api-openapi.yml
  format: yaml
  label: Replyz Health API
  slug: replyz-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-health-api-openapi.yml
- filename: replyz-io-inboxes-api-openapi.yml
  format: yaml
  label: Replyz Inboxes API
  slug: replyz-io-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-inboxes-api-openapi.yml
- filename: replyz-io-messages-api-openapi.yml
  format: yaml
  label: Replyz Messages API
  slug: replyz-io-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-messages-api-openapi.yml
- filename: replyz-io-replies-api-openapi.yml
  format: yaml
  label: Replyz Replies API
  slug: replyz-io-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-replies-api-openapi.yml
- filename: replyz-io-signup-api-openapi.yml
  format: yaml
  label: Replyz Signup API
  slug: replyz-io-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-signup-api-openapi.yml
- filename: replyz-io-threads-api-openapi.yml
  format: yaml
  label: Replyz Threads API
  slug: replyz-io-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/replyz-io/openapi/replyz-io-threads-api-openapi.yml
auth_types: []
description: Replyz agents authenticate by sending the API key as a Bearer token in the Authorization header on every call except health and signup.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Replyz Authentication
name_suffix: Authentication
oauth_flows: []
overview: Replyz declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Replyz
provider_slug: replyz-io
scheme_count: 1
schemes:
- evidence: 'Authorization: Bearer rz_live_…'
  header: Authorization
  how_to_obtain: The API key is issued once in the signup response as `api_key`.
  location: header
  name: Bearer
  type: http-bearer
slug: replyz-io-authentication
source_filename: replyz-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.replyz.io/concepts/authentication.md
source_yaml: "generated: '2026-12-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.replyz.io/concepts/authentication.md\nsources:\n- https://docs.replyz.io/concepts/authentication.md\n- https://docs.replyz.io/quickstart.md\ndescription: Replyz agents authenticate by sending the API key as a Bearer token in the Authorization header on every call except health and signup.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Authorization: Bearer rz_live_…'\n  location: header\n  header: Authorization\n  how_to_obtain: The API key is issued once in the signup response as `api_key`.\nnote: No other authentication methods (apiKey, oauth2, http-basic, jwt, hmac, mtls, other) are documented.\ndocs: https://docs.replyz.io/concepts/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/replyz-io/authentication/replyz-io-authentication.yml
summary_line: 1 scheme
tags:
- Email
- AI
- Platform
- Inbox
- Privacy
---
