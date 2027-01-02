---
anonymous_access: false
api_key_in: []
api_specs:
- filename: subimage-analysis-api-openapi.yml
  format: yaml
  label: Subimage Analysis API
  slug: subimage-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-analysis-api-openapi.yml
- filename: subimage-api-keys-api-openapi.yml
  format: yaml
  label: Subimage API Keys API
  slug: subimage-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-api-keys-api-openapi.yml
- filename: subimage-attack-path-api-openapi.yml
  format: yaml
  label: Subimage Attack Path API
  slug: subimage-attack-path-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-attack-path-api-openapi.yml
- filename: subimage-audit-api-openapi.yml
  format: yaml
  label: Subimage Audit API
  slug: subimage-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-audit-api-openapi.yml
- filename: subimage-configurations-api-openapi.yml
  format: yaml
  label: Subimage Configurations API
  slug: subimage-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-configurations-api-openapi.yml
- filename: subimage-credentials-api-openapi.yml
  format: yaml
  label: Subimage Credentials API
  slug: subimage-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-credentials-api-openapi.yml
- filename: subimage-destinations-api-openapi.yml
  format: yaml
  label: Subimage Destinations API
  slug: subimage-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-destinations-api-openapi.yml
- filename: subimage-findings-api-openapi.yml
  format: yaml
  label: Subimage Findings API
  slug: subimage-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-findings-api-openapi.yml
- filename: subimage-inventory-api-openapi.yml
  format: yaml
  label: Subimage Inventory API
  slug: subimage-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-inventory-api-openapi.yml
- filename: subimage-issues-api-openapi.yml
  format: yaml
  label: Subimage Issues API
  slug: subimage-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-issues-api-openapi.yml
- filename: subimage-ontology-api-openapi.yml
  format: yaml
  label: Subimage Ontology API
  slug: subimage-ontology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-ontology-api-openapi.yml
- filename: subimage-outposts-api-openapi.yml
  format: yaml
  label: Subimage Outposts API
  slug: subimage-outposts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-outposts-api-openapi.yml
- filename: subimage-ownership-api-openapi.yml
  format: yaml
  label: Subimage Ownership API
  slug: subimage-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-ownership-api-openapi.yml
- filename: subimage-query-api-openapi.yml
  format: yaml
  label: Subimage Query API
  slug: subimage-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-query-api-openapi.yml
- filename: subimage-scopes-api-openapi.yml
  format: yaml
  label: Subimage Scopes API
  slug: subimage-scopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-scopes-api-openapi.yml
- filename: subimage-search-api-openapi.yml
  format: yaml
  label: Subimage Search API
  slug: subimage-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-search-api-openapi.yml
- filename: subimage-tenant-api-openapi.yml
  format: yaml
  label: Subimage Tenant API
  slug: subimage-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-tenant-api-openapi.yml
- filename: subimage-vulnerabilities-api-openapi.yml
  format: yaml
  label: Subimage Vulnerabilities API
  slug: subimage-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subimage/openapi/subimage-vulnerabilities-api-openapi.yml
auth_types: []
description: Subimage uses OAuth2 client credentials flow for Machine‑to‑Machine authentication.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Subimage Authentication
name_suffix: Authentication
oauth_flows: []
overview: Subimage declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Subimage
provider_slug: subimage
scheme_count: 3
schemes:
- evidence: Request Access Token - Exchange client credentials for an access token
  flows:
  - client_credentials
  how_to_obtain: Create an M2M application in Settings → Subimage API and copy the displayed client_id and client_secret.
  name: OAuth2 Client Credentials
  openapi_scheme: oauth2_m2m
  token_url: https://auth.subimage.io/oauth2/token
  token_url_note: Docs show <AUTH_URL>/oauth2/token; the OpenAPI oauth2_m2m scheme names https://auth.subimage.io/oauth2/token.
  type: oauth2
- evidence: WorkOS AuthKit sealed session cookie used by the SubImage UI. Alternative to oauth2_m2m.
  in: cookie
  name: WorkOS session cookie
  openapi_scheme: cookie_session
  parameter: wos_session
  type: apiKey
- device_authorization_endpoint: https://auth.subimage.io/oauth2/device_authorization
  docs: https://docs.subimage.io/docs/agents/connect_via_mcp
  evidence: Subimage supports OAuth 2.0 device authorization ([RFC 8628](https://datatracker.ietf.org/doc/html/rfc8628)), so agents and CLIs that run where no browser can open
  flows:
  - device_code
  - refresh_token
  name: OAuth 2.0 device authorization (MCP and CLIs)
  registration_endpoint: https://auth.subimage.io/oauth2/register
  token_lifetime: It's valid for 12 hours.
  token_url: https://auth.subimage.io/oauth2/token
  type: oauth2
slug: subimage-authentication
source_filename: subimage-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.subimage.io/docs/m2m_auth.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.subimage.io/docs/m2m_auth.md\nsources:\n- https://docs.subimage.io/docs/m2m_auth.md\n- https://docs.subimage.io/docs/neo4j_api_keys.md\n- https://docs.subimage.io/docs/two_factor.md\n- https://docs.subimage.io/docs/m2m_auth\n- https://docs.subimage.io/docs/agents/connect_via_mcp\n- https://docs.subimage.io/api/openapi-public.json\n- https://auth.subimage.io/.well-known/oauth-authorization-server\ndescription: Subimage uses OAuth2 client credentials flow for Machine‑to‑Machine authentication.\nschemes:\n- type: oauth2\n  name: OAuth2 Client Credentials\n  evidence: Request Access Token - Exchange client credentials for an access token\n  flows:\n  - client_credentials\n  token_url: https://auth.subimage.io/oauth2/token\n  how_to_obtain: Create an M2M application in Settings → Subimage API and copy the displayed client_id and client_secret.\n  token_url_note: Docs show\
  \ <AUTH_URL>/oauth2/token; the OpenAPI oauth2_m2m scheme names https://auth.subimage.io/oauth2/token.\n  openapi_scheme: oauth2_m2m\n- type: apiKey\n  name: WorkOS session cookie\n  openapi_scheme: cookie_session\n  in: cookie\n  parameter: wos_session\n  evidence: WorkOS AuthKit sealed session cookie used by the SubImage UI. Alternative to oauth2_m2m.\n- type: oauth2\n  name: OAuth 2.0 device authorization (MCP and CLIs)\n  flows:\n  - device_code\n  - refresh_token\n  registration_endpoint: https://auth.subimage.io/oauth2/register\n  device_authorization_endpoint: https://auth.subimage.io/oauth2/device_authorization\n  token_url: https://auth.subimage.io/oauth2/token\n  evidence: Subimage supports OAuth 2.0 device authorization ([RFC 8628](https://datatracker.ietf.org/doc/html/rfc8628)), so agents and CLIs that run where no browser can open\n  token_lifetime: It's valid for 12 hours.\n  docs: https://docs.subimage.io/docs/agents/connect_via_mcp\ndocs: https://docs.subimage.io/docs/m2m_auth.md\n\
  authorization: Role capability (verb:domain) by member/operator/admin role, not OAuth scopes.\n"
source_yaml_url: https://artifacts.apis.io/subimage/authentication/subimage-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Cloud Security
- Security Graph
- Attack Path Analysis
- Vulnerability Management
- CSPM
- Identity Security
- MCP
- Agent Skills
- Neo4j
---
