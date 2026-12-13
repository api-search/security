---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sortance-account-api-openapi.yml
  format: yaml
  label: Sortance Account API
  slug: sortance-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sortance/openapi/sortance-account-api-openapi.yml
- filename: sortance-address-rules-api-openapi.yml
  format: yaml
  label: Sortance Address rules API
  slug: sortance-address-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sortance/openapi/sortance-address-rules-api-openapi.yml
- filename: sortance-bulk-api-openapi.yml
  format: yaml
  label: Sortance Bulk API
  slug: sortance-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sortance/openapi/sortance-bulk-api-openapi.yml
- filename: sortance-domain-rules-api-openapi.yml
  format: yaml
  label: Sortance Domain rules API
  slug: sortance-domain-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sortance/openapi/sortance-domain-rules-api-openapi.yml
- filename: sortance-feedback-api-openapi.yml
  format: yaml
  label: Sortance Feedback API
  slug: sortance-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sortance/openapi/sortance-feedback-api-openapi.yml
- filename: sortance-health-api-openapi.yml
  format: yaml
  label: Sortance Health API
  slug: sortance-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sortance/openapi/sortance-health-api-openapi.yml
- filename: sortance-identity-router-api-openapi.yml
  format: yaml
  label: Sortance Identity router API
  slug: sortance-identity-router-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sortance/openapi/sortance-identity-router-api-openapi.yml
- filename: sortance-verification-api-openapi.yml
  format: yaml
  label: Sortance Verification API
  slug: sortance-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sortance/openapi/sortance-verification-api-openapi.yml
auth_types: []
description: Authentication methods for Sortance MCP server
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Sortance Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sortance declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Sortance
provider_slug: sortance
scheme_count: 2
schemes:
- evidence: 'Auth: either sign in with OAuth (Claude, ChatGPT and other apps that add connectors by URL; see below ), or send the same Authorization: Bearer sk_live_... header as the REST API.'
  header: Authorization
  how_to_obtain: Copy the plaintext API key displayed after signing in; the key is prefixed with sk_live_…
  location: header
  name: Authorization
  type: apiKey
- evidence: 'Auth: either sign in with OAuth (Claude, ChatGPT and other apps that add connectors by URL; see below ), or send the same Authorization: Bearer sk_live_... header as the REST API.'
  flows:
  - authorization_code
  how_to_obtain: Sign in via the connector app (Claude, ChatGPT, etc.), choose the organisation, and grant Full or Read‑only access.
  name: OAuth
  scopes:
  - mcp
  - mcp:read
  type: oauth2
slug: sortance-authentication
source_filename: sortance-authentication.yml
source_heading: Authentication Profile
source_url: https://sortance.com/docs/mcp
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sortance.com/docs/mcp\nsources:\n- https://sortance.com/docs/mcp\n- https://sortance.com/docs/quickstart\ndescription: Authentication methods for Sortance MCP server\nschemes:\n- type: apiKey\n  name: Authorization\n  evidence: 'Auth: either sign in with OAuth (Claude, ChatGPT and other apps that add connectors by URL; see below ), or send the same Authorization:\n    Bearer sk_live_... header as the REST API.'\n  location: header\n  header: Authorization\n  how_to_obtain: Copy the plaintext API key displayed after signing in; the key is prefixed with sk_live_…\n- type: oauth2\n  name: OAuth\n  evidence: 'Auth: either sign in with OAuth (Claude, ChatGPT and other apps that add connectors by URL; see below ), or send the same Authorization:\n    Bearer sk_live_... header as the REST API.'\n  flows:\n  - authorization_code\n  scopes:\n  - mcp\n  - mcp:read\n  how_to_obtain:\
  \ Sign in via the connector app (Claude, ChatGPT, etc.), choose the organisation, and grant Full or Read‑only access.\ndocs: https://sortance.com/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/sortance/authentication/sortance-authentication.yml
summary_line: 2 schemes
tags:
- Email Verification
- Routing
- Data Enrichment
- Software-as-a-Service
---
