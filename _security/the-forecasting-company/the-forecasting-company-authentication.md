---
anonymous_access: false
api_key_in: []
api_specs:
- filename: the-forecasting-company-api-reference-api-openapi.yml
  format: yaml
  label: The Forecasting Company API Reference API
  slug: the-forecasting-company-api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-forecasting-company/openapi/the-forecasting-company-api-reference-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: The Forecasting Company Authentication
name_suffix: Authentication
oauth_flows: []
overview: The Forecasting Company secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: The Forecasting Company
provider_slug: the-forecasting-company
scheme_count: 2
schemes:
- description: 'Send your API key as `Authorization: Bearer <your-api-key>`. Keys are opaque strings issued via the developer portal.'
  key_issuance: Signing up creates a key; copy it from the API Keys page (https://docs.retrocast.com/settings/api-keys).
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/the-forecasting-company-forecasting-api-openapi.yml
  type: http
- applies_to: https://mcp.retrocast.com/mcp
  authorization_server: https://clerk.retrocast.com
  metadata: https://mcp.retrocast.com/.well-known/oauth-protected-resource/mcp
  name: retrocast-mcp-oauth
  scopes:
  - openid
  - profile
  - email
  - user:org:read
  - offline_access
  sources:
  - https://docs.retrocast.com/mcp
  type: oauth2
slug: the-forecasting-company-authentication
source_filename: the-forecasting-company-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.retrocast.com/api-v1/contents/overview#authentication\n- openapi/the-forecasting-company-forecasting-api-openapi.yml\n- https://docs.retrocast.com/mcp\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Send your API key as `Authorization: Bearer <your-api-key>`. Keys are opaque strings issued via the developer portal.'\n  sources:\n  - openapi/the-forecasting-company-forecasting-api-openapi.yml\n  key_issuance: Signing up creates a key; copy it from the API Keys page (https://docs.retrocast.com/settings/api-keys).\n- name: retrocast-mcp-oauth\n  type: oauth2\n  applies_to: https://mcp.retrocast.com/mcp\n  authorization_server: https://clerk.retrocast.com\n  metadata: https://mcp.retrocast.com/.well-known/oauth-protected-resource/mcp\n  scopes:\n  - openid\n  - profile\n  - email\n  - user:org:read\n  - offline_access\n  sources:\n  - https://docs.retrocast.com/mcp\n\
  docs: https://docs.retrocast.com/api-v1/contents/overview#authentication\n"
source_yaml_url: https://artifacts.apis.io/the-forecasting-company/authentication/the-forecasting-company-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Forecasting
- Time Series
- Machine Learning
- Foundation Models
- Artificial Intelligence
- MCP
---
