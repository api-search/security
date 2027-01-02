---
anonymous_access: false
api_key_in: []
api_specs:
- filename: genesiscomputing-io-core-openapi-generated.yml
  format: yaml
  label: Genesis Core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genesiscomputing-io/openapi/_ae-authored/genesiscomputing-io-core-openapi-generated.yml
- filename: genesiscomputing-io-genesis-openapi-generated.yml
  format: yaml
  label: Genesis Platform API
  slug: genesis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genesiscomputing-io/openapi/_ae-authored/genesiscomputing-io-genesis-openapi-generated.yml
- filename: genesiscomputing-io-genesis-prover-openapi-generated.yml
  format: yaml
  label: Genesis Prover API
  slug: genesis-prover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genesiscomputing-io/openapi/_ae-authored/genesiscomputing-io-genesis-prover-openapi-generated.yml
- filename: genesiscomputing-io-setup-openapi-generated.yml
  format: yaml
  label: Genesis Setup API
  slug: setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genesiscomputing-io/openapi/_ae-authored/genesiscomputing-io-setup-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Genesis Computing Authentication
name_suffix: Authentication
oauth_flows: []
overview: Genesis Computing declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Genesis Computing
provider_slug: genesiscomputing-io
scheme_count: 4
schemes:
- description: A long-lived, person-owned bearer token created under API Keys (profile menu); expiry windows of 30, 90 or 365 days. A token scoped to hosted MCP only (mcp) does not expire.
  docs: https://docs.genesiscomputing.com/docs/User-Guide/Personal-Access-Tokens.md
  header: 'Authorization: Bearer <token>'
  name: Personal Access Token
  scheme: bearer
  token_prefix: gp_
  type: http
- description: Interactive users sign in through the deployment's configured OAuth/OIDC identity provider.
  docs: https://docs.genesiscomputing.com/docs/Setup/OAuth-Providers.md
  name: Browser sign-in via identity provider (OIDC/OAuth)
  type: openIdConnect
- description: Inbound SCIM 2.0 provisioning uses SCIM bearer tokens managed through the SCIM Admin API; an invalid, revoked or other-tenant token returns 403.
  docs: https://docs.genesiscomputing.com/docs/Setup/SCIM-Admin-API.md
  name: SCIM bearer token
  scheme: bearer
  type: http
- authorization_server: https://mcp.genesiscomputing.io
  docs: https://mcp.genesiscomputing.io/.well-known/oauth-protected-resource
  flows:
  - authorization_code
  - refresh_token
  name: Hosted MCP gateway OAuth
  scopes:
  - openid
  - email
  - offline_access
  - tryme:mcp
  type: oauth2
slug: genesiscomputing-io-authentication
source_filename: genesiscomputing-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Genesis Computing authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://docs.genesiscomputing.com/docs/User-Guide/Personal-Access-Tokens.md\ndocs: https://docs.genesiscomputing.com/docs/User-Guide/Personal-Access-Tokens.md\nschemes:\n- name: Personal Access Token\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <token>'\n  token_prefix: gp_\n  description: A long-lived, person-owned bearer token created under API Keys (profile menu); expiry windows of 30, 90 or\n    365 days. A token scoped to hosted MCP only (mcp) does not expire.\n  docs: https://docs.genesiscomputing.com/docs/User-Guide/Personal-Access-Tokens.md\n- name: Browser sign-in via identity provider (OIDC/OAuth)\n  type: openIdConnect\n  description: Interactive users sign in through the deployment's configured OAuth/OIDC identity provider.\n  docs: https://docs.genesiscomputing.com/docs/Setup/OAuth-Providers.md\n- name: SCIM bearer token\n  type: http\n  scheme: bearer\n\
  \  description: Inbound SCIM 2.0 provisioning uses SCIM bearer tokens managed through the SCIM Admin API; an invalid, revoked\n    or other-tenant token returns 403.\n  docs: https://docs.genesiscomputing.com/docs/Setup/SCIM-Admin-API.md\n- name: Hosted MCP gateway OAuth\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  authorization_server: https://mcp.genesiscomputing.io\n  scopes:\n  - openid\n  - email\n  - offline_access\n  - tryme:mcp\n  docs: https://mcp.genesiscomputing.io/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/genesiscomputing-io/authentication/genesiscomputing-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Data Engineering
- Data Management
- MCP
- Snowflake
- Databricks
- SCIM
---
