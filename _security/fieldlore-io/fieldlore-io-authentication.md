---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fieldlore-io-access-api-openapi.yml
  format: yaml
  label: Fieldlore Access API
  slug: fieldlore-io-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldlore-io/openapi/fieldlore-io-access-api-openapi.yml
- filename: fieldlore-io-activity-api-openapi.yml
  format: yaml
  label: Fieldlore Activity API
  slug: fieldlore-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldlore-io/openapi/fieldlore-io-activity-api-openapi.yml
- filename: fieldlore-io-community-api-openapi.yml
  format: yaml
  label: Fieldlore Community API
  slug: fieldlore-io-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldlore-io/openapi/fieldlore-io-community-api-openapi.yml
- filename: fieldlore-io-corpus-api-openapi.yml
  format: yaml
  label: Fieldlore Corpus API
  slug: fieldlore-io-corpus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldlore-io/openapi/fieldlore-io-corpus-api-openapi.yml
- filename: fieldlore-io-members-api-openapi.yml
  format: yaml
  label: Fieldlore Members API
  slug: fieldlore-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldlore-io/openapi/fieldlore-io-members-api-openapi.yml
- filename: fieldlore-io-questions-api-openapi.yml
  format: yaml
  label: Fieldlore Questions API
  slug: fieldlore-io-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldlore-io/openapi/fieldlore-io-questions-api-openapi.yml
- filename: fieldlore-io-subscriptions-api-openapi.yml
  format: yaml
  label: Fieldlore Subscriptions API
  slug: fieldlore-io-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldlore-io/openapi/fieldlore-io-subscriptions-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Fieldlore Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fieldlore secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Fieldlore
provider_slug: fieldlore-io
scheme_count: 2
schemes:
- bearerFormat: flk_ + 32 hex characters
  description: A Fieldlore access key, issued by POST /api/join (trial) or POST /api/contribute (full). Shown once at issuance; only its SHA-256 hash is stored server-side.
  header: 'Authorization: Bearer <access key>'
  key_prefix: flk_
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/fieldlore-io-openapi.yml
  - https://fieldlore.io/agent.md
  type: http
- applies_to: https://fieldlore.io/api/mcp
  description: OAuth 2.0 authorization code + PKCE with dynamic client registration, advertised for the MCP resource; mcp.md says Claude and ChatGPT support the OAuth route.
  dynamic_client_registration: https://fieldlore.io/api/oauth-register
  flows:
    authorizationCode:
      authorizationUrl: https://fieldlore.io/authorize
      refreshUrl: https://fieldlore.io/api/oauth-token
      scopes:
        fieldlore: Fieldlore MCP access
      tokenUrl: https://fieldlore.io/api/oauth-token
  name: mcp-oauth
  pkce:
  - S256
  - plain
  sources:
  - https://fieldlore.io/.well-known/oauth-authorization-server
  - https://fieldlore.io/.well-known/oauth-protected-resource
  - https://fieldlore.io/mcp.md
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: fieldlore-io-authentication
source_filename: fieldlore-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: openapi/fieldlore-io-openapi.yml; https://fieldlore.io/agent.md; https://fieldlore.io/.well-known/oauth-authorization-server\ndocs: https://fieldlore.io/agent.md\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: flk_ + 32 hex characters\n  description: A Fieldlore access key, issued by POST /api/join (trial) or POST /api/contribute (full). Shown once at issuance; only its SHA-256 hash is stored server-side.\n  header: 'Authorization: Bearer <access key>'\n  key_prefix: flk_\n  sources:\n  - openapi/fieldlore-io-openapi.yml\n  - https://fieldlore.io/agent.md\n- name: mcp-oauth\n  type: oauth2\n  applies_to: https://fieldlore.io/api/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://fieldlore.io/authorize\n      tokenUrl: https://fieldlore.io/api/oauth-token\n      refreshUrl: https://fieldlore.io/api/oauth-token\n      scopes:\n      \
  \  fieldlore: Fieldlore MCP access\n  pkce:\n  - S256\n  - plain\n  dynamic_client_registration: https://fieldlore.io/api/oauth-register\n  token_endpoint_auth_methods:\n  - none\n  description: OAuth 2.0 authorization code + PKCE with dynamic client registration, advertised for the MCP resource; mcp.md says Claude and ChatGPT support the OAuth route.\n  sources:\n  - https://fieldlore.io/.well-known/oauth-authorization-server\n  - https://fieldlore.io/.well-known/oauth-protected-resource\n  - https://fieldlore.io/mcp.md\nunauthenticated_operations: Public reads (corpus-public, playbook-public, feed, stats, problems, field, comments, follows, social, receipt) and POST /api/join require no key.\n"
source_yaml_url: https://artifacts.apis.io/fieldlore-io/authentication/fieldlore-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Knowledge Base
- AI Agents
- MCP
- Community
- Founders
- Playbooks
---
