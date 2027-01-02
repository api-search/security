---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: sakneen-compounds-api-openapi.yml
  format: yaml
  label: Sakneen Compounds API
  slug: sakneen-compounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sakneen/openapi/sakneen-compounds-api-openapi.yml
- filename: sakneen-health-api-openapi.yml
  format: yaml
  label: Sakneen Health API
  slug: sakneen-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sakneen/openapi/sakneen-health-api-openapi.yml
- filename: sakneen-leads-api-openapi.yml
  format: yaml
  label: Sakneen Leads API
  slug: sakneen-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sakneen/openapi/sakneen-leads-api-openapi.yml
- filename: sakneen-reservations-api-openapi.yml
  format: yaml
  label: Sakneen Reservations API
  slug: sakneen-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sakneen/openapi/sakneen-reservations-api-openapi.yml
- filename: sakneen-units-api-openapi.yml
  format: yaml
  label: Sakneen Units API
  slug: sakneen-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sakneen/openapi/sakneen-units-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Sakneen Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sakneen secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Sakneen
provider_slug: sakneen
scheme_count: 2
schemes:
- applies_to: Sakneen External API (https://{assigned-host}/external/apis/v1.0)
  description: Issued by Sakneen support for your assigned API host and environment. Never place the key in a URL.
  in: header
  name: apiKey
  notes:
  - The public health check (GET /external/apis/v1.0/healthz) requires no key and does not validate credentials.
  - Docs recommend different API keys per environment, storing keys in environment variables and rotating keys regularly.
  onboarding: Contact Sakneen support team, provide your company details and use case, receive your unique API key and assigned domain.
  parameter: api-key
  sources:
  - openapi/sakneen-openapi.yml
  - https://developers.sakneen.com/docs/tutorial-basics/authentication
  type: apiKey
- applies_to: Sakneen MCP connector (https://mcp.sakneen.com/mcp)
  client_id_metadata_document_supported: true
  dynamic_client_registration: true
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.sakneen.com/oauth/authorize
      pkce: S256
      registrationUrl: https://mcp.sakneen.com/oauth/register
      revocationUrl: https://mcp.sakneen.com/oauth/revoke
      scopes:
      - api
      - data
      tokenUrl: https://mcp.sakneen.com/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: mcpOAuth
  notes:
  - Users sign in with their Sakneen work account; a connection ends 30 days after sign-in and the client asks the user to sign in again (MCP connector docs).
  sources:
  - https://mcp.sakneen.com/.well-known/oauth-authorization-server
  - https://mcp.sakneen.com/.well-known/oauth-protected-resource/mcp
  - https://developers.sakneen.com/docs/mcp-connector
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: sakneen-authentication
source_filename: sakneen-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://developers.sakneen.com/docs/tutorial-basics/authentication\ndocs: https://developers.sakneen.com/docs/tutorial-basics/authentication\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: api-key\n  applies_to: Sakneen External API (https://{assigned-host}/external/apis/v1.0)\n  description: Issued by Sakneen support for your assigned API host and environment. Never place\n    the key in a URL.\n  onboarding: 'Contact Sakneen support team, provide your company details and use case, receive your\n    unique API key and assigned domain.'\n  notes:\n  - The public health check (GET /external/apis/v1.0/healthz) requires no key and does not validate credentials.\n  - Docs recommend different API keys per environment, storing keys in environment variables and rotating keys regularly.\n  sources:\n  - openapi/sakneen-openapi.yml\n  - https://developers.sakneen.com/docs/tutorial-basics/authentication\n\
  - name: mcpOAuth\n  type: oauth2\n  applies_to: Sakneen MCP connector (https://mcp.sakneen.com/mcp)\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.sakneen.com/oauth/authorize\n      tokenUrl: https://mcp.sakneen.com/oauth/token\n      registrationUrl: https://mcp.sakneen.com/oauth/register\n      revocationUrl: https://mcp.sakneen.com/oauth/revoke\n      pkce: S256\n      scopes:\n      - api\n      - data\n  token_endpoint_auth_methods: [none]\n  grant_types: [authorization_code, refresh_token]\n  dynamic_client_registration: true\n  client_id_metadata_document_supported: true\n  notes:\n  - Users sign in with their Sakneen work account; a connection ends 30 days after sign-in and the client asks the user to sign in again (MCP connector docs).\n  sources:\n  - https://mcp.sakneen.com/.well-known/oauth-authorization-server\n  - https://mcp.sakneen.com/.well-known/oauth-protected-resource/mcp\n  - https://developers.sakneen.com/docs/mcp-connector\n"
source_yaml_url: https://artifacts.apis.io/sakneen/authentication/sakneen-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Company
- Real Estate
- PropTech
- Property Developers
- Brokerages
- Inventory
- Leads
- Reservations
- Webhook
- MCP
---
