---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: soh-cz-openapi.yml
  format: yaml
  label: SOH Rental API
  slug: soh-rental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soh-cz/openapi/soh-cz-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: derived
name: SOH Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
- clientCredentials
overview: SOH secures its APIs with apiKey, http, and oauth2 across 4 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode and clientCredentials flow(s).
provider_name: SOH
provider_slug: soh-cz
scheme_count: 4
schemes:
- description: Secret proxy quota credential issued only to an approved service. Does not grant inquiry scopes.
  in: header
  name: serviceQuota
  parameter: X-SOH-Service-Key
  sources:
  - openapi/soh-cz-openapi.yml
  type: apiKey
- description: Explicitly provisioned server clients only. HTTP Basic client authentication, X-SOH-Service-Key and exact resource required. Ten-minute tokens; no refresh.
  flows:
  - flow: clientCredentials
    scopes: 3
    tokenUrl: https://www.soh.cz/mcp/oauth/token
  name: serviceOAuth
  sources:
  - openapi/soh-cz-openapi.yml
  type: oauth2
- description: Optional pre-issued SOH reader token for a separate quota. Does not grant private draft access. MCP customer OAuth tokens are not valid REST credentials.
  name: readerBearer
  scheme: bearer
  sources:
  - openapi/soh-cz-openapi.yml
  type: http
- description: Verified customer authorization. PKCE S256 and the exact REST resource are required. No client secret for public clients.
  flows:
  - authorizationUrl: https://www.soh.cz/mcp/oauth/authorize
    flow: authorizationCode
    scopes: 3
    tokenUrl: https://www.soh.cz/mcp/oauth/token
  name: customerOAuth
  sources:
  - openapi/soh-cz-openapi.yml
  type: oauth2
slug: soh-cz-authentication
source_filename: soh-cz-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: derived\nsource: openapi/soh-cz-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\n  - clientCredentials\nschemes:\n- name: serviceQuota\n  type: apiKey\n  in: header\n  parameter: X-SOH-Service-Key\n  description: Secret proxy quota credential issued only to an approved service. Does not grant\n    inquiry scopes.\n  sources:\n  - openapi/soh-cz-openapi.yml\n- name: serviceOAuth\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://www.soh.cz/mcp/oauth/token\n    scopes: 3\n  description: Explicitly provisioned server clients only. HTTP Basic client authentication,\n    X-SOH-Service-Key and exact resource required. Ten-minute tokens; no refresh.\n  sources:\n  - openapi/soh-cz-openapi.yml\n- name: readerBearer\n  type: http\n  scheme: bearer\n  description: Optional pre-issued SOH reader token for a separate quota. Does not grant private\n\
  \    draft access. MCP customer OAuth tokens are not valid REST credentials.\n  sources:\n  - openapi/soh-cz-openapi.yml\n- name: customerOAuth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.soh.cz/mcp/oauth/authorize\n    tokenUrl: https://www.soh.cz/mcp/oauth/token\n    scopes: 3\n  description: Verified customer authorization. PKCE S256 and the exact REST resource are required.\n    No client secret for public clients.\n  sources:\n  - openapi/soh-cz-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/soh-cz/authentication/soh-cz-authentication.yml
summary_line: apiKey/http/oauth2 · 4 schemes
tags:
- Company
- Equipment Rental
- Audio
- Lighting
- Event
- MCP
- Czech Republic
---
