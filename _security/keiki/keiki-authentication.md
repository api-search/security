---
anonymous_access: false
api_key_in: []
api_specs:
- filename: keiki-anthropic-compatibility-api-openapi.yml
  format: yaml
  label: Keiki Anthropic compatibility API
  slug: keiki-anthropic-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keiki/openapi/keiki-anthropic-compatibility-api-openapi.yml
- filename: keiki-developer-api-openapi.yml
  format: yaml
  label: Keiki Developer API
  slug: keiki-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keiki/openapi/keiki-developer-api-openapi.yml
- filename: keiki-messaging-api-openapi.yml
  format: yaml
  label: Keiki Messaging API
  slug: keiki-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keiki/openapi/keiki-messaging-api-openapi.yml
- filename: keiki-openai-compatibility-api-openapi.yml
  format: yaml
  label: Keiki OpenAI compatibility API
  slug: keiki-openai-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keiki/openapi/keiki-openai-compatibility-api-openapi.yml
- filename: keiki-partner-deployments-api-openapi.yml
  format: yaml
  label: Keiki Partner deployments API
  slug: keiki-partner-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keiki/openapi/keiki-partner-deployments-api-openapi.yml
- filename: keiki-skills-api-openapi.yml
  format: yaml
  label: Keiki Skills API
  slug: keiki-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keiki/openapi/keiki-skills-api-openapi.yml
auth_types: []
description: Keiki authentication methods
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Keiki Authentication
name_suffix: Authentication
oauth_flows: []
overview: Keiki declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Keiki
provider_slug: keiki
scheme_count: 2
schemes:
- evidence: 'Run your HTTP server first, then start the shared tunnel supervisor with the agent''s API key and the port your server listens on:'
  header: Authorization
  how_to_obtain: Obtain the key via `POST /api/v1/developer/agents/:agentId/harness/signing-secret` which returns a `whsec_...` value, or from the dashboard as an API key.
  location: header
  name: KEIKI_API_KEY
  type: apiKey
- evidence: Only if the user wants the MCP client itself to answer messages, [connect over OAuth](https://onkeiki.com/docs/external-harness.md#connect-over-oauth) at `https://onkeiki.com/api/v1/harness/mcp`.
  how_to_obtain: Sign in via the browser, approve the connection, and receive an access token.
  name: Keiki OAuth
  type: oauth2
slug: keiki-authentication
source_filename: keiki-authentication.yml
source_heading: Authentication Profile
source_url: https://onkeiki.com/docs/external-harness.md#connect-over-oauth
source_yaml: "generated: '2026-12-18'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://onkeiki.com/docs/external-harness.md#connect-over-oauth\nsources:\n- https://onkeiki.com/docs/external-harness.md#connect-over-oauth\n- https://onkeiki.com/setup.md\n- https://onkeiki.com/docs/channels\n- https://onkeiki.com/docs/imessage-apps\ndescription: Keiki authentication methods\nschemes:\n- type: apiKey\n  name: KEIKI_API_KEY\n  evidence: 'Run your HTTP server first, then start the shared tunnel supervisor with the agent''s API key and the port your server listens on:'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain the key via `POST /api/v1/developer/agents/:agentId/harness/signing-secret` which returns a `whsec_...` value, or from\n    the dashboard as an API key.\n- type: oauth2\n  name: Keiki OAuth\n  evidence: Only if the user wants the MCP client itself to answer messages, [connect over OAuth](https://onkeiki.com/docs/external-harness.md#connect-over-oauth)\n\
  \    at `https://onkeiki.com/api/v1/harness/mcp`.\n  how_to_obtain: Sign in via the browser, approve the connection, and receive an access token.\ndocs: https://onkeiki.com/docs/external-harness.md#connect-over-oauth\n"
source_yaml_url: https://artifacts.apis.io/keiki/authentication/keiki-authentication.yml
summary_line: 2 schemes
tags:
- Messaging
- Agents
- Automation
- Payments
- iOS
---
