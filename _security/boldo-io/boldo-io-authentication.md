---
anonymous_access: false
api_key_in: []
api_specs:
- filename: boldo-io-access-domains-api-openapi.yml
  format: yaml
  label: Boldo Access Domains API
  slug: boldo-io-access-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-access-domains-api-openapi.yml
- filename: boldo-io-analytics-api-openapi.yml
  format: yaml
  label: Boldo Analytics API
  slug: boldo-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-analytics-api-openapi.yml
- filename: boldo-io-api-keys-api-openapi.yml
  format: yaml
  label: Boldo API Keys API
  slug: boldo-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-api-keys-api-openapi.yml
- filename: boldo-io-assets-api-openapi.yml
  format: yaml
  label: Boldo Assets API
  slug: boldo-io-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-assets-api-openapi.yml
- filename: boldo-io-bulk-operations-api-openapi.yml
  format: yaml
  label: Boldo Bulk Operations API
  slug: boldo-io-bulk-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-bulk-operations-api-openapi.yml
- filename: boldo-io-meta-api-openapi.yml
  format: yaml
  label: Boldo Meta API
  slug: boldo-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-meta-api-openapi.yml
- filename: boldo-io-metamodel-api-openapi.yml
  format: yaml
  label: Boldo Metamodel API
  slug: boldo-io-metamodel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-metamodel-api-openapi.yml
- filename: boldo-io-relationships-api-openapi.yml
  format: yaml
  label: Boldo Relationships API
  slug: boldo-io-relationships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-relationships-api-openapi.yml
- filename: boldo-io-roles-api-openapi.yml
  format: yaml
  label: Boldo Roles API
  slug: boldo-io-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-roles-api-openapi.yml
- filename: boldo-io-scenarios-api-openapi.yml
  format: yaml
  label: Boldo Scenarios API
  slug: boldo-io-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-scenarios-api-openapi.yml
- filename: boldo-io-users-api-openapi.yml
  format: yaml
  label: Boldo Users API
  slug: boldo-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boldo-io/openapi/boldo-io-users-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Boldo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Boldo secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Boldo
provider_slug: boldo-io
scheme_count: 2
schemes:
- bearerFormat: API Key
  description: 'API Key authentication. Use your API key with format: `Bearer sk_live_...`'
  name: bearerAuth
  notes:
  - An API key belongs to one organization and carries its own delegated type and roles.
  - The full key is displayed only at creation and after a regeneration.
  - POST /api-keys/{id}/rotate replaces a secret with no grace period.
  - API calls also check organization status, API availability and allowed IP addresses.
  scheme: bearer
  sources:
  - openapi/boldo-io-openapi.yml
  - https://docs.boldo.io/integrate/api-keys
  type: http
- applies_to: https://app.boldo.io/api/mcp
  dynamic_registration: https://auth.boldo.io/api/auth/oauth2/register
  flows:
    authorizationCode:
      authorizationUrl: https://auth.boldo.io/api/auth/oauth2/authorize
      tokenUrl: https://auth.boldo.io/api/auth/oauth2/token
  name: mcpOAuth
  notes:
  - MCP requires OAuth consent and does not accept v1 API keys.
  sources:
  - https://app.boldo.io/.well-known/oauth-authorization-server
  - https://docs.boldo.io/integrate/mcp
  type: oauth2
slug: boldo-io-authentication
source_filename: boldo-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/boldo-io-openapi.yml\ndocs: https://docs.boldo.io/integrate/api-keys\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  description: 'API Key authentication. Use your API key with format: `Bearer sk_live_...`'\n  sources:\n  - openapi/boldo-io-openapi.yml\n  - https://docs.boldo.io/integrate/api-keys\n  notes:\n  - An API key belongs to one organization and carries its own delegated type and roles.\n  - The full key is displayed only at creation and after a regeneration.\n  - POST /api-keys/{id}/rotate replaces a secret with no grace period.\n  - API calls also check organization status, API availability and allowed IP addresses.\n- name: mcpOAuth\n  type: oauth2\n  applies_to: https://app.boldo.io/api/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://auth.boldo.io/api/auth/oauth2/authorize\n      tokenUrl: https://auth.boldo.io/api/auth/oauth2/token\n\
  \  dynamic_registration: https://auth.boldo.io/api/auth/oauth2/register\n  sources:\n  - https://app.boldo.io/.well-known/oauth-authorization-server\n  - https://docs.boldo.io/integrate/mcp\n  notes:\n  - MCP requires OAuth consent and does not accept v1 API keys.\n"
source_yaml_url: https://artifacts.apis.io/boldo-io/authentication/boldo-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Enterprise Architecture
- IT Mapping
- Application Portfolio Management
- CMDB
- MCP
- Software-as-a-Service
- France
---
