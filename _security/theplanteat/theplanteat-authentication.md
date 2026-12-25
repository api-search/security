---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: The PlantEat Authentication
name_suffix: Authentication
oauth_flows: []
overview: The PlantEat declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: The PlantEat
provider_slug: theplanteat
scheme_count: 2
schemes:
- bearer_methods:
  - header
  flows:
    authorizationCode:
      authorizationUrl: https://planteat.cafe24api.com/api/v2/oauth/authorize
      pkce: S256
      refresh: true
      tokenUrl: https://planteat.cafe24api.com/api/v2/oauth/token
  name: cafe24OAuth
  resource: https://planteat.cafe24api.com/api/mcp
  revocation_endpoint: https://planteat.cafe24api.com/api/v2/oauth/revoke
  scopes_supported_by_resource:
  - openid
  - mall.read_customer_order
  - mall.write_customer_order
  token_endpoint_auth_methods:
  - client_secret_basic
  - none
  type: oauth2
- id_token_signing_alg:
  - RS256
  jwks_uri: https://planteat.cafe24api.com/api/v2/.well-known/jwks.json
  name: cafe24OIDC
  note: Endpoints are recorded as advertised and were not called.
  openIdConnectUrl: https://planteat.cafe24api.com/.well-known/openid-configuration
  type: openIdConnect
  userinfo_endpoint: https://planteat.cafe24api.com/api/v2/customers/userinfo
slug: theplanteat-authentication
source_filename: theplanteat-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://www.planteatshop.com/.well-known/oauth-protected-resource\n- https://planteat.cafe24api.com/.well-known/oauth-authorization-server\ndocs: https://developers.cafe24.com/app/front/app/develop/customeraccesstoken\nsummary: The only machine surface is the Cafe24-operated mall MCP server for planteatshop.com (https://planteat.cafe24api.com/api/mcp).\n  Its OAuth 2.0 Protected Resource Metadata (RFC 9728, HTTP 200 on 2026-12-23) names planteat.cafe24api.com as authorization\n  server and bearer tokens in the Authorization header. The authorization server metadata (RFC 8414, HTTP 200) advertises the\n  authorization_code and refresh_token grants with PKCE S256, OpenID Connect id_tokens signed RS256, and token endpoint client\n  auth client_secret_basic or none (public clients). The anonymous tools/list recorded in examples/ succeeded without a token,\n  so the product-search tools appear readable anonymously while order tools\
  \ carry customer-order scopes. Cafe24's MCP docs\n  do not describe the MCP auth flow; its general OAuth docs are client-rendered and were not read in full. No endpoint was\n  called beyond GET of these two discovery documents.\nschemes:\n- name: cafe24OAuth\n  type: oauth2\n  bearer_methods: [header]\n  flows:\n    authorizationCode:\n      authorizationUrl: https://planteat.cafe24api.com/api/v2/oauth/authorize\n      tokenUrl: https://planteat.cafe24api.com/api/v2/oauth/token\n      refresh: true\n      pkce: S256\n  revocation_endpoint: https://planteat.cafe24api.com/api/v2/oauth/revoke\n  token_endpoint_auth_methods: [client_secret_basic, none]\n  resource: https://planteat.cafe24api.com/api/mcp\n  scopes_supported_by_resource: [openid, mall.read_customer_order, mall.write_customer_order]\n- name: cafe24OIDC\n  type: openIdConnect\n  openIdConnectUrl: https://planteat.cafe24api.com/.well-known/openid-configuration\n  id_token_signing_alg: [RS256]\n  jwks_uri: https://planteat.cafe24api.com/api/v2/.well-known/jwks.json\n\
  \  userinfo_endpoint: https://planteat.cafe24api.com/api/v2/customers/userinfo\n  note: Endpoints are recorded as advertised and were not called.\n"
source_yaml_url: https://artifacts.apis.io/theplanteat/authentication/theplanteat-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Food Technology
- Plant-Based Food
- Alternative Protein
- Consumer Goods
- South Korea
---
