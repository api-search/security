---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Orderli Authentication
name_suffix: Authentication
oauth_flows: []
overview: Orderli declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Orderli
provider_slug: orderli
scheme_count: 3
schemes:
- applies_to: https://mcp.orderli.com/mcp
  authorization_endpoint: https://web.orderli.com/oauth/authorize
  bearer_methods:
  - header
  evidence: https://mcp.orderli.com/.well-known/oauth-protected-resource/mcp
  grant_types:
  - authorization_code
  - refresh_token
  - client_credentials
  issuer: https://web.orderli.com
  name: Orderli OAuth (MCP)
  pkce:
  - S256
  registration_endpoint: https://web.orderli.com/oauth/register
  scopes:
  - dashboard.read
  - dashboard.write
  token_endpoint: https://web.orderli.com/oauth/token
  type: oauth2
- applies_to: Orderli API (beta)
  evidence: https://orderli.com/en/integrations/category/data-and-api
  name: Orderli API tokens
  note: '"API keys with scoped permissions. Documentation comes from us." and "We issue keys and documentation per customer." Header name and format are not published.'
  type: apiKey
- applies_to: Webhook API (outbound to the customer URL)
  evidence: https://orderli.com/en/integrations/webhook-api
  name: Webhook API token
  note: '"Give us a URL or ask for a token" -- the token mechanism is agreed during onboarding and not publicly documented.'
  type: apiKey
slug: orderli-authentication
source_filename: orderli-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://mcp.orderli.com/.well-known/oauth-protected-resource/mcp\n- https://web.orderli.com/.well-known/oauth-authorization-server\n- https://mcp.orderli.com/docs\n- https://orderli.com/en/integrations/category/data-and-api\ndocs: https://mcp.orderli.com/docs\nsummary: The remote MCP server is protected by OAuth 2.0 against the Orderli dashboard authorization server (web.orderli.com),\n  discovered through RFC 9728 protected-resource metadata. The beta Orderli API uses API keys/tokens with scoped\n  permissions issued per customer; its documentation is not public.\nschemes:\n- name: Orderli OAuth (MCP)\n  type: oauth2\n  applies_to: https://mcp.orderli.com/mcp\n  issuer: https://web.orderli.com\n  authorization_endpoint: https://web.orderli.com/oauth/authorize\n  token_endpoint: https://web.orderli.com/oauth/token\n  registration_endpoint: https://web.orderli.com/oauth/register\n  grant_types:\n  - authorization_code\n \
  \ - refresh_token\n  - client_credentials\n  pkce:\n  - S256\n  scopes:\n  - dashboard.read\n  - dashboard.write\n  bearer_methods:\n  - header\n  evidence: https://mcp.orderli.com/.well-known/oauth-protected-resource/mcp\n- name: Orderli API tokens\n  type: apiKey\n  applies_to: Orderli API (beta)\n  note: '\"API keys with scoped permissions. Documentation comes from us.\" and \"We issue keys and documentation per\n    customer.\" Header name and format are not published.'\n  evidence: https://orderli.com/en/integrations/category/data-and-api\n- name: Webhook API token\n  type: apiKey\n  applies_to: Webhook API (outbound to the customer URL)\n  note: '\"Give us a URL or ask for a token\" -- the token mechanism is agreed during onboarding and not publicly\n    documented.'\n  evidence: https://orderli.com/en/integrations/webhook-api\n"
source_yaml_url: https://artifacts.apis.io/orderli/authentication/orderli-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Hospitality
- Restaurant
- QR Ordering
- Payments
- Point-of-Sale
- MCP
- Webhook
---
