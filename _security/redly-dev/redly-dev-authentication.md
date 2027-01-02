---
anonymous_access: false
api_key_in: []
api_specs:
- filename: redly-dev-account-api-openapi.yml
  format: yaml
  label: Redly Account API
  slug: redly-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redly-dev/openapi/redly-dev-account-api-openapi.yml
- filename: redly-dev-agent-sign-up-api-openapi.yml
  format: yaml
  label: Redly Agent sign-up API
  slug: redly-dev-agent-sign-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redly-dev/openapi/redly-dev-agent-sign-up-api-openapi.yml
- filename: redly-dev-events-api-openapi.yml
  format: yaml
  label: Redly Events API
  slug: redly-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redly-dev/openapi/redly-dev-events-api-openapi.yml
- filename: redly-dev-monitors-api-openapi.yml
  format: yaml
  label: Redly Monitors API
  slug: redly-dev-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redly-dev/openapi/redly-dev-monitors-api-openapi.yml
- filename: redly-dev-seo-api-openapi.yml
  format: yaml
  label: Redly Seo API
  slug: redly-dev-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redly-dev/openapi/redly-dev-seo-api-openapi.yml
- filename: redly-dev-social-api-openapi.yml
  format: yaml
  label: Redly Social API
  slug: redly-dev-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redly-dev/openapi/redly-dev-social-api-openapi.yml
- filename: redly-dev-webhooks-api-openapi.yml
  format: yaml
  label: Redly Webhooks API
  slug: redly-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/redly-dev/openapi/redly-dev-webhooks-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Redly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Redly declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Redly
provider_slug: redly-dev
scheme_count: 2
schemes:
- evidence: Calls to `/v1` operations carry an API key in the `Authorization` header.
  header: Authorization
  how_to_obtain: Create keys in the console on the API keys page; the key is shown once after creation.
  location: header
  name: Bearer
  type: http-bearer
- evidence: 'The answer is a device authorization response (RFC 8628): `device_code`, `user_code`, `verification_uri_complete`, `expires_in` and `interval`.'
  how_to_obtain: POST to `https://redly.dev/api/auth/agent-sign-up` with a JSON body containing the agent name, then poll `https://redly.dev/api/auth/agent-sign-up/keys` with the `device_code`.
  name: Device Authorization
  type: oauth2
slug: redly-dev-authentication
source_filename: redly-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://redly.dev/docs/authentication.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://redly.dev/docs/authentication.md\nsources:\n- https://redly.dev/docs/authentication.md\n- https://redly.dev/docs/agent-sign-up/keys.md\n- https://redly.dev/docs/authentication\n- https://redly.dev/docs/mcp.md\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Calls to `/v1` operations carry an API key in the `Authorization` header.\n  location: header\n  header: Authorization\n  how_to_obtain: Create keys in the console on the API keys page; the key is shown once after creation.\n- type: oauth2\n  name: Device Authorization\n  evidence: 'The answer is a device authorization response (RFC 8628): `device_code`, `user_code`, `verification_uri_complete`, `expires_in` and `interval`.'\n  how_to_obtain: POST to `https://redly.dev/api/auth/agent-sign-up` with a JSON body containing the agent name, then poll `https://redly.dev/api/auth/agent-sign-up/keys`\
  \ with the `device_code`.\ndocs: https://redly.dev/docs/authentication.md\nkey_prefixes:\n  live: redly_live_\n  test: redly_test_\nkey_restrictions:\n- name: Budget\n  evidence: the most that key may ever spend, whatever the code or the agent asks for\n- name: Products\n  evidence: Only some of the products. The account can always be read.\n- name: Read only\n  evidence: Searches and lookups, but nothing that sends, buys, changes or deletes.\n- name: Daily limit\n  evidence: The most the key may spend from midnight to midnight UTC.\nmcp_auth:\n  method: OAuth sign-in via protected resource metadata, or Bearer API key\n  evidence: 'The MCP server also answers a 401 with WWW-Authenticate: Bearer resource_metadata=\"https://redly.dev/.well-known/oauth-protected-resource/mcp\"'\n  docs: https://redly.dev/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/redly-dev/authentication/redly-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Social Media
- Social Data
- Market Data
- Web Traffic
- App Analytics
- E-Commerce
- MCP
---
