---
anonymous_access: false
api_key_in: []
api_specs:
- filename: matlack-io-account-api-openapi.yml
  format: yaml
  label: Matlack Account API
  slug: matlack-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-account-api-openapi.yml
- filename: matlack-io-customers-api-openapi.yml
  format: yaml
  label: Matlack Customers API
  slug: matlack-io-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-customers-api-openapi.yml
- filename: matlack-io-envelopes-api-openapi.yml
  format: yaml
  label: Matlack Envelopes API
  slug: matlack-io-envelopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-envelopes-api-openapi.yml
- filename: matlack-io-me-api-openapi.yml
  format: yaml
  label: Matlack Me API
  slug: matlack-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-me-api-openapi.yml
- filename: matlack-io-openapi-json-api-openapi.yml
  format: yaml
  label: Matlack Openapi.json API
  slug: matlack-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-openapi-json-api-openapi.yml
- filename: matlack-io-proposals-api-openapi.yml
  format: yaml
  label: Matlack Proposals API
  slug: matlack-io-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-proposals-api-openapi.yml
- filename: matlack-io-templates-api-openapi.yml
  format: yaml
  label: Matlack Templates API
  slug: matlack-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-templates-api-openapi.yml
- filename: matlack-io-uploads-api-openapi.yml
  format: yaml
  label: Matlack Uploads API
  slug: matlack-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-uploads-api-openapi.yml
- filename: matlack-io-usage-api-openapi.yml
  format: yaml
  label: Matlack Usage API
  slug: matlack-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-usage-api-openapi.yml
- filename: matlack-io-webhook-deliveries-api-openapi.yml
  format: yaml
  label: Matlack Webhook Deliveries API
  slug: matlack-io-webhook-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-webhook-deliveries-api-openapi.yml
- filename: matlack-io-webhooks-api-openapi.yml
  format: yaml
  label: Matlack Webhooks API
  slug: matlack-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matlack-io/openapi/matlack-io-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Matlack Authentication
name_suffix: Authentication
oauth_flows: []
overview: Matlack secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Matlack
provider_slug: matlack-io
scheme_count: 3
schemes:
- description: An API key from Settings, Organization, API keys.
  details: Every sender with a verified email creates their own read or write keys in Settings, API keys; a key reaches only that sender’s own documents and proposals, expires within a year, and a sender can have up to five live keys and five test keys.
  headers:
  - 'Authorization: Bearer <key>'
  - 'Matlack-Customer: <customer id> (embedding agreement only)'
  key_prefixes:
    live: sdk_
    test: sdk_test_
  name: apiKey
  scheme: bearer
  sources:
  - openapi/matlack-io-openapi.yml
  type: http
- applies_to: https://matlack.io/api/mcp
  authorization_servers:
  - https://matlack.io/api/auth
  description: A client that supports OAuth sends you to Matlack to sign in and approve it. Access tokens last 10 minutes, and a connection lapses after 30 days without use.
  dpop: true
  name: mcpOAuth
  scopes:
  - matlack.read
  - matlack.draft
  sources:
  - https://matlack.io/.well-known/oauth-protected-resource
  - https://matlack.io/developers/authentication
  type: oauth2
- applies_to: https://matlack.io/api/mcp
  description: 'Other clients use a personal connector key: keep it in the client’s credential store, and revoke or replace it in Settings.'
  name: mcpConnectorKey
  scheme: bearer
  sources:
  - https://matlack.io/developers/authentication
  type: http
slug: matlack-io-authentication
source_filename: matlack-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/matlack-io-openapi.yml\n- https://matlack.io/api\n- https://matlack.io/developers/authentication\n- https://matlack.io/developers/embed-proposals\ndocs: https://matlack.io/developers/authentication\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: An API key from Settings, Organization, API keys.\n  sources:\n  - openapi/matlack-io-openapi.yml\n  details: Every sender with a verified email creates their own read or write keys in Settings, API keys; a key reaches only\n    that sender’s own documents and proposals, expires within a year, and a sender can have up to five live keys and five\n    test keys.\n  key_prefixes:\n    live: sdk_\n    test: sdk_test_\n  headers:\n  - 'Authorization: Bearer <key>'\n  - 'Matlack-Customer: <customer id> (embedding agreement only)'\n- name: mcpOAuth\n  type: oauth2\n  applies_to: https://matlack.io/api/mcp\n  authorization_servers:\n\
  \  - https://matlack.io/api/auth\n  scopes:\n  - matlack.read\n  - matlack.draft\n  dpop: true\n  description: A client that supports OAuth sends you to Matlack to sign in and approve it. Access tokens last 10 minutes,\n    and a connection lapses after 30 days without use.\n  sources:\n  - https://matlack.io/.well-known/oauth-protected-resource\n  - https://matlack.io/developers/authentication\n- name: mcpConnectorKey\n  type: http\n  scheme: bearer\n  applies_to: https://matlack.io/api/mcp\n  description: 'Other clients use a personal connector key: keep it in the client’s credential store, and revoke or replace\n    it in Settings.'\n  sources:\n  - https://matlack.io/developers/authentication\n"
source_yaml_url: https://artifacts.apis.io/matlack-io/authentication/matlack-io-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- E-Signature
- Proposals
- Quotes
- PDF
- Documents
- MCP
- Webhook
---
