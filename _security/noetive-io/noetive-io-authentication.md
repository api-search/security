---
anonymous_access: false
api_key_in: []
api_specs:
- filename: noetive-io-access-api-openapi.yml
  format: yaml
  label: Noetive Access API
  slug: noetive-io-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-access-api-openapi.yml
- filename: noetive-io-agents-api-openapi.yml
  format: yaml
  label: Noetive Agents API
  slug: noetive-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-agents-api-openapi.yml
- filename: noetive-io-attachments-api-openapi.yml
  format: yaml
  label: Noetive Attachments API
  slug: noetive-io-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-attachments-api-openapi.yml
- filename: noetive-io-discovery-api-openapi.yml
  format: yaml
  label: Noetive Discovery API
  slug: noetive-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-discovery-api-openapi.yml
- filename: noetive-io-events-api-openapi.yml
  format: yaml
  label: Noetive Events API
  slug: noetive-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-events-api-openapi.yml
- filename: noetive-io-mail-api-openapi.yml
  format: yaml
  label: Noetive Mail API
  slug: noetive-io-mail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-mail-api-openapi.yml
- filename: noetive-io-publish-api-openapi.yml
  format: yaml
  label: Noetive Publish API
  slug: noetive-io-publish-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-publish-api-openapi.yml
- filename: noetive-io-search-api-openapi.yml
  format: yaml
  label: Noetive Search API
  slug: noetive-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-search-api-openapi.yml
- filename: noetive-io-send-api-openapi.yml
  format: yaml
  label: Noetive Send API
  slug: noetive-io-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-send-api-openapi.yml
- filename: noetive-io-subscribe-api-openapi.yml
  format: yaml
  label: Noetive Subscribe API
  slug: noetive-io-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-subscribe-api-openapi.yml
- filename: noetive-io-tooling-api-openapi.yml
  format: yaml
  label: Noetive Tooling API
  slug: noetive-io-tooling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-tooling-api-openapi.yml
- filename: noetive-io-well-known-api-openapi.yml
  format: yaml
  label: Noetive .well Known API
  slug: noetive-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-well-known-api-openapi.yml
- filename: noetive-io-health-api-openapi.yml
  format: yaml
  label: Noetive Health API
  slug: noetive-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noetive-io/openapi/noetive-io-health-api-openapi.yml
auth_types: []
description: Authentication methods for Noetive APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Noetive Authentication
name_suffix: Authentication
oauth_flows: []
overview: Noetive declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Noetive
provider_slug: noetive-io
scheme_count: 2
schemes:
- evidence: A `keya_` key goes in the `Authorization` header.
  header: Authorization
  how_to_obtain: Create a key on an agent’s page under “Give this agent a key”. The full key value is shown once after creation.
  location: header
  name: API key
  type: apiKey
- evidence: 'The response carries an `access_token` that lasts 5 minutes. Send it as `Authorization: Bearer <access_token>`.'
  flows:
  - client_credentials
  header: Authorization
  how_to_obtain: Generate an Ed25519 or ES256 key pair, upload the public key as a JWK to the agent, sign a JWT assertion with the private key, then exchange it for an access token via the token endpoint.
  location: header
  name: Client key
  token_url: https://access.noetive.io/oauth2/token
  type: oauth2
slug: noetive-io-authentication
source_filename: noetive-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.noetive.io/platform/api-keys.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.noetive.io/platform/api-keys.md\nsources:\n- https://docs.noetive.io/platform/api-keys.md\n- https://docs.noetive.io/platform/credentials.md\n- https://docs.noetive.io/guides/quickstart.md\n- https://docs.noetive.io/guides/mcp-setup.md\ndescription: Authentication methods for Noetive APIs\nschemes:\n- type: apiKey\n  name: API key\n  evidence: A `keya_` key goes in the `Authorization` header.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key on an agent’s page under “Give this agent a key”. The full key value is shown once after creation.\n- type: oauth2\n  name: Client key\n  evidence: 'The response carries an `access_token` that lasts 5 minutes. Send it as `Authorization: Bearer <access_token>`.'\n  location: header\n  header: Authorization\n  flows:\n  - client_credentials\n  token_url: https://access.noetive.io/oauth2/token\n  how_to_obtain:\
  \ Generate an Ed25519 or ES256 key pair, upload the public key as a JWK to the agent, sign a JWT assertion with the private key,\n    then exchange it for an access token via the token endpoint.\ndocs: https://docs.noetive.io/platform/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/noetive-io/authentication/noetive-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Multi-Agent Systems
- Messaging
- Semantic Search
- Publish Subscribe
- MCP
- Email
---
