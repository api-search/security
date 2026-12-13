---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vulnify-io-email-api-openapi.yml
  format: yaml
  label: Vulnify Email API
  slug: vulnify-io-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vulnify-io/openapi/vulnify-io-email-api-openapi.yml
- filename: vulnify-io-machine-api-api-openapi.yml
  format: yaml
  label: Vulnify Machine API
  slug: vulnify-io-machine-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vulnify-io/openapi/vulnify-io-machine-api-api-openapi.yml
- filename: vulnify-io-oauth-api-openapi.yml
  format: yaml
  label: Vulnify OAuth API
  slug: vulnify-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vulnify-io/openapi/vulnify-io-oauth-api-openapi.yml
- filename: vulnify-io-public-api-openapi.yml
  format: yaml
  label: Vulnify Public API
  slug: vulnify-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vulnify-io/openapi/vulnify-io-public-api-openapi.yml
auth_types: []
description: Authentication schemes for Vulnify API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Vulnify Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vulnify declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Vulnify
provider_slug: vulnify-io
scheme_count: 2
schemes:
- evidence: 'Agents authenticate to https://api.vulnify.io with an API key. Send it as Authorization: Bearer or as X-API-Key .'
  header: X-API-Key
  how_to_obtain: Create the key in the app (app.vulnify.io) on the API keys page and store it as VULNIFY_API_KEY.
  location: header
  name: X-API-Key
  type: apiKey
- evidence: 'Both SDKs set: Authorization : Bearer <api key> "> You can send the same secret as X-API-Key when you call the API without an SDK.'
  header: Authorization
  how_to_obtain: Create the key in the app (app.vulnify.io) on the API keys page and store it as VULNIFY_API_KEY.
  location: header
  name: Authorization
  type: apiKey
slug: vulnify-io-authentication
source_filename: vulnify-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.vulnify.io/api-keys/
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.vulnify.io/api-keys/\nsources:\n- https://docs.vulnify.io/api-keys/\n- https://docs.vulnify.io/api/authentication/\ndescription: Authentication schemes for Vulnify API\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: 'Agents authenticate to https://api.vulnify.io with an API key. Send it as Authorization: Bearer or as X-API-Key .'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create the key in the app (app.vulnify.io) on the API keys page and store it as VULNIFY_API_KEY.\n- type: apiKey\n  name: Authorization\n  evidence: 'Both SDKs set: Authorization : Bearer <api key> \"> You can send the same secret as X-API-Key when you call the API without an SDK.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create the key in the app (app.vulnify.io) on the API keys page and store it as VULNIFY_API_KEY.\nnote: No OAuth2 flows are documented\
  \ for Vulnify.\ndocs: https://docs.vulnify.io/api-keys/\n"
source_yaml_url: https://artifacts.apis.io/vulnify-io/authentication/vulnify-io-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Security
- Authorization
- Runtime
- Platform
---
