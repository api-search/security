---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: upflow-actions-api-openapi.yml
  format: yaml
  label: Upflow Actions API
  slug: upflow-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-actions-api-openapi.yml
- filename: upflow-assigned-users-api-openapi.yml
  format: yaml
  label: Upflow Assigned Users API
  slug: upflow-assigned-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-assigned-users-api-openapi.yml
- filename: upflow-bank-accounts-api-openapi.yml
  format: yaml
  label: Upflow Bank Accounts API
  slug: upflow-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-bank-accounts-api-openapi.yml
- filename: upflow-contacts-api-openapi.yml
  format: yaml
  label: Upflow Contacts API
  slug: upflow-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-contacts-api-openapi.yml
- filename: upflow-credit-notes-api-openapi.yml
  format: yaml
  label: Upflow Credit Notes API
  slug: upflow-credit-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-credit-notes-api-openapi.yml
- filename: upflow-custom-fields-api-openapi.yml
  format: yaml
  label: Upflow Custom Fields API
  slug: upflow-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-custom-fields-api-openapi.yml
- filename: upflow-customers-api-openapi.yml
  format: yaml
  label: Upflow Customers API
  slug: upflow-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-customers-api-openapi.yml
- filename: upflow-dunning-plans-api-openapi.yml
  format: yaml
  label: Upflow Dunning Plans API
  slug: upflow-dunning-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-dunning-plans-api-openapi.yml
- filename: upflow-invoices-api-openapi.yml
  format: yaml
  label: Upflow Invoices API
  slug: upflow-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-invoices-api-openapi.yml
- filename: upflow-notes-api-openapi.yml
  format: yaml
  label: Upflow Notes API
  slug: upflow-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-notes-api-openapi.yml
- filename: upflow-operations-api-openapi.yml
  format: yaml
  label: Upflow Operations API
  slug: upflow-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-operations-api-openapi.yml
- filename: upflow-payments-api-openapi.yml
  format: yaml
  label: Upflow Payments API
  slug: upflow-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-payments-api-openapi.yml
- filename: upflow-refunds-api-openapi.yml
  format: yaml
  label: Upflow Refunds API
  slug: upflow-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-refunds-api-openapi.yml
- filename: upflow-users-api-openapi.yml
  format: yaml
  label: Upflow Users API
  slug: upflow-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/upflow/openapi/upflow-users-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Upflow Authentication
name_suffix: Authentication
oauth_flows: []
overview: Upflow secures its APIs with apiKey across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Upflow
provider_slug: upflow
scheme_count: 3
schemes:
- in: header
  name: ApiKey
  parameter: X-Api-Key
  sources:
  - openapi/upflow-openapi.yml
  type: apiKey
- in: header
  name: ApiSecret
  parameter: X-Api-Secret
  sources:
  - openapi/upflow-openapi.yml
  type: apiKey
- applies_to: https://api.upflow.io/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://api.upflow.io/oidc/auth
      scopes:
        mcp:read: Read-only MCP access
      tokenUrl: https://api.upflow.io/oidc/token
  name: MCP OAuth
  pkce: S256
  sources:
  - https://api.upflow.io/.well-known/oauth-authorization-server
  type: oauth2
slug: upflow-authentication
source_filename: upflow-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.upflow.io/en-us/technical-documentation/api/integrating-with-the-upflow-api\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  sources:\n  - openapi/upflow-openapi.yml\n- name: ApiSecret\n  type: apiKey\n  in: header\n  parameter: X-Api-Secret\n  sources:\n  - openapi/upflow-openapi.yml\n- name: MCP OAuth\n  type: oauth2\n  applies_to: https://api.upflow.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://api.upflow.io/oidc/auth\n      tokenUrl: https://api.upflow.io/oidc/token\n      scopes:\n        mcp:read: Read-only MCP access\n  pkce: S256\n  sources:\n  - https://api.upflow.io/.well-known/oauth-authorization-server\ndocs: https://docs.upflow.io/en-us/technical-documentation/api/integrating-with-the-upflow-api\nderived_from: openapi/upflow-openapi.yml\nnotes:\n- All REST requests must include both\
  \ the X-Api-Key and X-Api-Secret headers; keys\n  are obtained from Settings Menu > API by project administrators.\n- 'Keys are per organization: integrators working with multiple Upflow organizations\n  must generate a key set for each one.'\n- The MCP server (https://api.upflow.io/mcp) uses OAuth 2.0 authorization code with\n  PKCE S256 and scope mcp:read, discovered via https://api.upflow.io/.well-known/oauth-protected-resource/mcp.\n"
source_yaml_url: https://artifacts.apis.io/upflow/authentication/upflow-authentication.yml
summary_line: apiKey · 3 schemes
tags:
- Company
- Accounts Receivable
- Collection
- Invoicing
- Payments
- Finance
- Cash Application
- MCP
---
