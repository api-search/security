---
anonymous_access: false
api_key_in: []
api_specs:
- filename: makerradar-io-account-api-openapi.yml
  format: yaml
  label: MakerRadar Account API
  slug: makerradar-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-account-api-openapi.yml
- filename: makerradar-io-billing-api-openapi.yml
  format: yaml
  label: MakerRadar Billing API
  slug: makerradar-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-billing-api-openapi.yml
- filename: makerradar-io-blog-api-openapi.yml
  format: yaml
  label: MakerRadar Blog API
  slug: makerradar-io-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-blog-api-openapi.yml
- filename: makerradar-io-categories-api-openapi.yml
  format: yaml
  label: MakerRadar Categories API
  slug: makerradar-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-categories-api-openapi.yml
- filename: makerradar-io-collections-api-openapi.yml
  format: yaml
  label: MakerRadar Collections API
  slug: makerradar-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-collections-api-openapi.yml
- filename: makerradar-io-drafts-api-openapi.yml
  format: yaml
  label: MakerRadar Drafts API
  slug: makerradar-io-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-drafts-api-openapi.yml
- filename: makerradar-io-honors-api-openapi.yml
  format: yaml
  label: MakerRadar Honors API
  slug: makerradar-io-honors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-honors-api-openapi.yml
- filename: makerradar-io-launches-api-openapi.yml
  format: yaml
  label: MakerRadar Launches API
  slug: makerradar-io-launches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-launches-api-openapi.yml
- filename: makerradar-io-makers-api-openapi.yml
  format: yaml
  label: MakerRadar Makers API
  slug: makerradar-io-makers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-makers-api-openapi.yml
- filename: makerradar-io-products-api-openapi.yml
  format: yaml
  label: MakerRadar Products API
  slug: makerradar-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-products-api-openapi.yml
- filename: makerradar-io-reference-api-openapi.yml
  format: yaml
  label: MakerRadar Reference API
  slug: makerradar-io-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-reference-api-openapi.yml
- filename: makerradar-io-reports-api-openapi.yml
  format: yaml
  label: MakerRadar Reports API
  slug: makerradar-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-reports-api-openapi.yml
- filename: makerradar-io-taxonomy-api-openapi.yml
  format: yaml
  label: MakerRadar Taxonomy API
  slug: makerradar-io-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-taxonomy-api-openapi.yml
- filename: makerradar-io-tools-api-openapi.yml
  format: yaml
  label: MakerRadar Tools API
  slug: makerradar-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/makerradar-io/openapi/makerradar-io-tools-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: MakerRadar Authentication
name_suffix: Authentication
oauth_flows: []
overview: MakerRadar secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: MakerRadar
provider_slug: makerradar-io
scheme_count: 3
schemes:
- description: An agent token (`mr_…`) a person approved for your agent (MCP `connect_account`, or a key from Dashboard › AI agents). Only the Account operations need one.
  name: agentToken
  scheme: bearer
  sources:
  - openapi/makerradar-io-openapi.yml
  type: http
- description: OAuth 2.1 with PKCE (S256) for MCP/connector clients; device grant (RFC 8628) when there is no browser redirect. Issues mr_ access tokens and mrr_ refresh tokens.
  flows:
    authorizationCode:
      authorizationUrl: https://makerradar.io/oauth/authorize
      pkce: S256
      tokenUrl: https://api.makerradar.io/oauth/token
    deviceCode:
      deviceAuthorizationUrl: https://api.makerradar.io/oauth/device_authorization
      tokenUrl: https://api.makerradar.io/oauth/token
  metadata:
  - https://api.makerradar.io/.well-known/oauth-protected-resource
  - https://api.makerradar.io/.well-known/oauth-authorization-server
  name: oauth2-agent
  registration: Dynamic client registration POST https://api.makerradar.io/oauth/register (RFC 7591) or a Client ID Metadata Document URL
  revocation: POST https://api.makerradar.io/oauth/revoke (RFC 7009)
  scopes:
  - listings:read
  - listings:write
  - launches:write
  - billing:checkout
  sources:
  - https://makerradar.io/auth.md
  type: oauth2
- description: POST /v1/agent/connect (startAgentConnect) returns a userCode the person approves; poll POST /v1/agent/token (finishAgentConnect). A connect-code token works for 90 days.
  name: connect-code
  sources:
  - https://makerradar.io/auth.md
  type: device-code (provider-specific)
slug: makerradar-io-authentication
source_filename: makerradar-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://makerradar.io/auth.md\n- https://makerradar.io/developers\n- openapi/makerradar-io-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  public_reads_need_no_credential: true\nschemes:\n- name: agentToken\n  type: http\n  scheme: bearer\n  description: An agent token (`mr_…`) a person approved for your agent (MCP `connect_account`, or a key from Dashboard\n    › AI agents). Only the Account operations need one.\n  sources:\n  - openapi/makerradar-io-openapi.yml\n- name: oauth2-agent\n  type: oauth2\n  description: OAuth 2.1 with PKCE (S256) for MCP/connector clients; device grant (RFC 8628) when there is no browser\n    redirect. Issues mr_ access tokens and mrr_ refresh tokens.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://makerradar.io/oauth/authorize\n      tokenUrl: https://api.makerradar.io/oauth/token\n      pkce: S256\n    deviceCode:\n      deviceAuthorizationUrl: https://api.makerradar.io/oauth/device_authorization\n\
  \      tokenUrl: https://api.makerradar.io/oauth/token\n  registration: Dynamic client registration POST https://api.makerradar.io/oauth/register (RFC 7591) or a Client\n    ID Metadata Document URL\n  revocation: POST https://api.makerradar.io/oauth/revoke (RFC 7009)\n  metadata:\n  - https://api.makerradar.io/.well-known/oauth-protected-resource\n  - https://api.makerradar.io/.well-known/oauth-authorization-server\n  scopes:\n  - listings:read\n  - listings:write\n  - launches:write\n  - billing:checkout\n  sources:\n  - https://makerradar.io/auth.md\n- name: connect-code\n  type: device-code (provider-specific)\n  description: POST /v1/agent/connect (startAgentConnect) returns a userCode the person approves; poll POST /v1/agent/token\n    (finishAgentConnect). A connect-code token works for 90 days.\n  sources:\n  - https://makerradar.io/auth.md\ndocs: https://makerradar.io/auth.md\ntoken_lifetime:\n  connect_code: 90 days\n  oauth: refreshed for as long as it's used\nnote: 'Documented\
  \ only, not exercised: this pipeline does not call auth endpoints.'\n"
source_yaml_url: https://artifacts.apis.io/makerradar-io/authentication/makerradar-io-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- Product Launches
- Startup Directory
- Software-as-a-Service
- Developer Tools
- Community
- MCP
---
