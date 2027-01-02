---
anonymous_access: false
api_key_in: []
api_specs:
- filename: coproxy-io-account-api-openapi.yml
  format: yaml
  label: CoProxy Account API
  slug: coproxy-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coproxy-io/openapi/coproxy-io-account-api-openapi.yml
- filename: coproxy-io-browser-extension-api-openapi.yml
  format: yaml
  label: CoProxy Browser extension API
  slug: coproxy-io-browser-extension-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coproxy-io/openapi/coproxy-io-browser-extension-api-openapi.yml
- filename: coproxy-io-invoices-api-openapi.yml
  format: yaml
  label: CoProxy Invoices API
  slug: coproxy-io-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coproxy-io/openapi/coproxy-io-invoices-api-openapi.yml
- filename: coproxy-io-meta-api-openapi.yml
  format: yaml
  label: CoProxy Meta API
  slug: coproxy-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coproxy-io/openapi/coproxy-io-meta-api-openapi.yml
- filename: coproxy-io-notifications-api-openapi.yml
  format: yaml
  label: CoProxy Notifications API
  slug: coproxy-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coproxy-io/openapi/coproxy-io-notifications-api-openapi.yml
- filename: coproxy-io-plans-api-openapi.yml
  format: yaml
  label: CoProxy Plans API
  slug: coproxy-io-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coproxy-io/openapi/coproxy-io-plans-api-openapi.yml
- filename: coproxy-io-proxy-credentials-api-openapi.yml
  format: yaml
  label: CoProxy Proxy credentials API
  slug: coproxy-io-proxy-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coproxy-io/openapi/coproxy-io-proxy-credentials-api-openapi.yml
- filename: coproxy-io-referrals-api-openapi.yml
  format: yaml
  label: CoProxy Referrals API
  slug: coproxy-io-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coproxy-io/openapi/coproxy-io-referrals-api-openapi.yml
- filename: coproxy-io-services-api-openapi.yml
  format: yaml
  label: CoProxy Services API
  slug: coproxy-io-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coproxy-io/openapi/coproxy-io-services-api-openapi.yml
- filename: coproxy-io-wallet-api-openapi.yml
  format: yaml
  label: CoProxy Wallet API
  slug: coproxy-io-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coproxy-io/openapi/coproxy-io-wallet-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: CoProxy Authentication
name_suffix: Authentication
oauth_flows: []
overview: CoProxy secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: CoProxy
provider_slug: coproxy-io
scheme_count: 2
schemes:
- bearerFormat: 32-char hex key
  description: "Your REST API key from Dashboard -> Account -> Integrations, sent as `Authorization: Bearer <key>`.  \nAn AI assistant connected through CoProxy's MCP server sends its own access token the same way. A connection the user allowed as **read only** may only read: anything that changes returns 403 `READ_ONLY_ACCESS`."
  name: ApiKey
  scheme: bearer
  sources:
  - openapi/coproxy-io-openapi.yml
  type: http
- applies_to: https://mcp.coproxy.io/mcp
  flows:
    authorizationCode:
      authorizationUrl: https://eu-api.coproxy.io/oauth/authorize
      dynamic_client_registration: https://eu-api.coproxy.io/oauth/register
      pkce: S256
      tokenUrl: https://eu-api.coproxy.io/oauth/token
  name: MCP OAuth
  scopes:
  - read_only
  - complete
  sources:
  - https://mcp.coproxy.io/.well-known/oauth-protected-resource
  - https://mcp.coproxy.io/.well-known/oauth-authorization-server
  type: oauth2
slug: coproxy-io-authentication
source_filename: coproxy-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://coproxy.io/docs/introduction\n- https://coproxy.io/docs/ai-assistants\n- openapi/coproxy-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: 32-char hex key\n  description: \"Your REST API key from Dashboard -> Account -> Integrations, sent as `Authorization: Bearer <key>`.  \\nAn AI assistant connected through CoProxy's MCP server sends its own access token the\\\n    \\ same way. A connection the user allowed as **read only** may only read: anything that changes returns 403 `READ_ONLY_ACCESS`.\"\n  sources:\n  - openapi/coproxy-io-openapi.yml\n- name: MCP OAuth\n  type: oauth2\n  applies_to: https://mcp.coproxy.io/mcp\n  flows:\n    authorizationCode:\n      authorizationUrl: https://eu-api.coproxy.io/oauth/authorize\n      tokenUrl: https://eu-api.coproxy.io/oauth/token\n      pkce: S256\n      dynamic_client_registration: https://eu-api.coproxy.io/oauth/register\n\
  \  scopes:\n  - read_only\n  - complete\n  sources:\n  - https://mcp.coproxy.io/.well-known/oauth-protected-resource\n  - https://mcp.coproxy.io/.well-known/oauth-authorization-server\ndocs: https://coproxy.io/docs/introduction\nip_allowlist:\n  description: Optional list of up to 100 IPv4 addresses that may use the key; CIDR ranges and IPv6 are not accepted; other addresses get 403 IP_NOT_ALLOWED.\n  source: https://coproxy.io/docs/introduction\nkey_management:\n  issued_at: Dashboard > Account > Integrations\n  format: 32-character hex key\n  rotation: regenerate on the same page; the old key stops working at once\n"
source_yaml_url: https://artifacts.apis.io/coproxy-io/authentication/coproxy-io-authentication.yml
summary_line: http · 2 schemes
tags:
- Proxies
- Residential Proxies
- Datacenter Proxies
- Mobile Proxies
- Web Scraping
- Data Collection
- MCP
---
