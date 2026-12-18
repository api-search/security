---
anonymous_access: false
api_key_in: []
api_specs:
- filename: haplotype-labs-billing-api-openapi.yml
  format: yaml
  label: Haplotype Labs Billing API
  slug: haplotype-labs-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-billing-api-openapi.yml
- filename: haplotype-labs-biobank-api-openapi.yml
  format: yaml
  label: Haplotype Labs Biobank API
  slug: haplotype-labs-biobank-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-biobank-api-openapi.yml
- filename: haplotype-labs-chat-api-openapi.yml
  format: yaml
  label: Haplotype Labs Chat API
  slug: haplotype-labs-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-chat-api-openapi.yml
- filename: haplotype-labs-connect-api-openapi.yml
  format: yaml
  label: Haplotype Labs Connect API
  slug: haplotype-labs-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-connect-api-openapi.yml
- filename: haplotype-labs-feature-api-openapi.yml
  format: yaml
  label: Haplotype Labs Feature API
  slug: haplotype-labs-feature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-feature-api-openapi.yml
- filename: haplotype-labs-file-api-openapi.yml
  format: yaml
  label: Haplotype Labs File API
  slug: haplotype-labs-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-file-api-openapi.yml
- filename: haplotype-labs-member-api-openapi.yml
  format: yaml
  label: Haplotype Labs Member API
  slug: haplotype-labs-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-member-api-openapi.yml
- filename: haplotype-labs-meta-api-openapi.yml
  format: yaml
  label: Haplotype Labs Meta API
  slug: haplotype-labs-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-meta-api-openapi.yml
- filename: haplotype-labs-pgs-api-openapi.yml
  format: yaml
  label: Haplotype Labs Pgs API
  slug: haplotype-labs-pgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-pgs-api-openapi.yml
- filename: haplotype-labs-report-api-openapi.yml
  format: yaml
  label: Haplotype Labs Report API
  slug: haplotype-labs-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-report-api-openapi.yml
- filename: haplotype-labs-sample-api-openapi.yml
  format: yaml
  label: Haplotype Labs Sample API
  slug: haplotype-labs-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-sample-api-openapi.yml
- filename: haplotype-labs-support-api-openapi.yml
  format: yaml
  label: Haplotype Labs Support API
  slug: haplotype-labs-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-support-api-openapi.yml
- filename: haplotype-labs-upload-api-openapi.yml
  format: yaml
  label: Haplotype Labs Upload API
  slug: haplotype-labs-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-upload-api-openapi.yml
- filename: haplotype-labs-user-api-openapi.yml
  format: yaml
  label: Haplotype Labs User API
  slug: haplotype-labs-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/haplotype-labs/openapi/haplotype-labs-user-api-openapi.yml
auth_types:
- http
- oauth2
- openIdConnect
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Haplotype Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Haplotype Labs secures its APIs with http, oauth2, and openIdConnect across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Haplotype Labs
provider_slug: haplotype-labs
scheme_count: 3
schemes:
- applies_to: REST API at https://api.haplotype.ai (as declared in the OpenAPI)
  name: HTTPBearer
  scheme: bearer
  sources:
  - openapi/haplotype-labs-openapi.yml
  type: http
- access_token_lifetime_seconds: 900
  applies_to: https://api.haplotype.ai/mcp
  client_types:
  - detail: Server-side apps get a client ID and secret from Haplotype ("We set up each app ourselves. There is no self-serve signup."); PKCE is used in addition to the client secret.
    type: confidential
  - detail: connect.js apps get a client ID and no secret; scopes limited to samples:read and variants:read.
    type: public (browser)
  - detail: MCP clients may register via dynamic client registration (RFC 7591); a public client sends token_endpoint_auth_method none.
    type: dynamic
  failure: Missing, expired or wrong-audience token gets 401 with a WWW-Authenticate Bearer header whose resource_metadata points at the protected-resource metadata document.
  flows:
    authorizationCode:
      authorizationUrl: https://authkit.haplotype.ai/oauth2/authorize
      pkce: S256
      tokenUrl: https://authkit.haplotype.ai/oauth2/token
  issuer: https://authkit.haplotype.ai
  name: MCP OAuth (authorization code + PKCE)
  openid_configuration: https://authkit.haplotype.ai/.well-known/openid-configuration
  protected_resource_metadata: https://api.haplotype.ai/.well-known/oauth-protected-resource/mcp
  refresh: Add offline_access to get a refresh token; server-side apps only (connect.js public clients get none).
  resource_indicator: https://api.haplotype.ai/mcp
  resource_required_on:
  - authorize
  - token
  - refresh
  scopes_ref: scopes/haplotype-labs-scopes.yml
  sources:
  - https://www.haplotype.ai/developers/connect-wallet/
  - https://www.haplotype.ai/developers/calling-a-tool/
  type: oauth2
- detail: Request scope openid (plus email for the email claim); the token response includes an id_token.
  name: OpenID Connect
  openIdConnectUrl: https://authkit.haplotype.ai/.well-known/openid-configuration
  sources:
  - https://www.haplotype.ai/developers/connect-wallet/
  type: openIdConnect
slug: haplotype-labs-authentication
source_filename: haplotype-labs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://www.haplotype.ai/developers/connect-wallet/\ndocs: https://www.haplotype.ai/developers/connect-wallet/\nrelated_docs:\n- https://www.haplotype.ai/developers/calling-a-tool/\n- https://www.haplotype.ai/developers/connect-js/\n- https://www.haplotype.ai/developers/errors/\nsummary:\n  types:\n  - http\n  - oauth2\n  - openIdConnect\n  note: The REST spec (openapi/haplotype-labs-openapi.yml) declares only HTTPBearer. The documented third-party\n    path is the MCP endpoint, an OAuth 2.1 resource server; the docs state \"There are no API keys\" and \"The\n    access token works only for the MCP endpoint. There is no separate REST API.\"\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  applies_to: REST API at https://api.haplotype.ai (as declared in the OpenAPI)\n  sources:\n  - openapi/haplotype-labs-openapi.yml\n- name: MCP OAuth (authorization code + PKCE)\n  type: oauth2\n  applies_to: https://api.haplotype.ai/mcp\n\
  \  flows:\n    authorizationCode:\n      authorizationUrl: https://authkit.haplotype.ai/oauth2/authorize\n      tokenUrl: https://authkit.haplotype.ai/oauth2/token\n      pkce: S256\n  issuer: https://authkit.haplotype.ai\n  openid_configuration: https://authkit.haplotype.ai/.well-known/openid-configuration\n  protected_resource_metadata: https://api.haplotype.ai/.well-known/oauth-protected-resource/mcp\n  resource_indicator: https://api.haplotype.ai/mcp\n  resource_required_on: [authorize, token, refresh]\n  access_token_lifetime_seconds: 900\n  refresh: Add offline_access to get a refresh token; server-side apps only (connect.js public clients get none).\n  client_types:\n  - type: confidential\n    detail: Server-side apps get a client ID and secret from Haplotype (\"We set up each app ourselves. There\n      is no self-serve signup.\"); PKCE is used in addition to the client secret.\n  - type: public (browser)\n    detail: connect.js apps get a client ID and no secret; scopes limited\
  \ to samples:read and variants:read.\n  - type: dynamic\n    detail: MCP clients may register via dynamic client registration (RFC 7591); a public client sends\n      token_endpoint_auth_method none.\n  scopes_ref: scopes/haplotype-labs-scopes.yml\n  failure: Missing, expired or wrong-audience token gets 401 with a WWW-Authenticate Bearer header whose\n    resource_metadata points at the protected-resource metadata document.\n  sources:\n  - https://www.haplotype.ai/developers/connect-wallet/\n  - https://www.haplotype.ai/developers/calling-a-tool/\n- name: OpenID Connect\n  type: openIdConnect\n  openIdConnectUrl: https://authkit.haplotype.ai/.well-known/openid-configuration\n  detail: Request scope openid (plus email for the email claim); the token response includes an id_token.\n  sources:\n  - https://www.haplotype.ai/developers/connect-wallet/\n"
source_yaml_url: https://artifacts.apis.io/haplotype-labs/authentication/haplotype-labs-authentication.yml
summary_line: http/oauth2/openIdConnect · 3 schemes
tags:
- Company
- Genetics
- Genomics
- Population Genetics
- Polygenic Risk Scores
- Healthcare
- Bioinformatics
- Y Combinator
---
