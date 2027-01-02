---
anonymous_access: false
api_key_in: []
api_specs:
- filename: and-open-campaigns-api-openapi.yml
  format: yaml
  label: '&Open Campaigns API'
  slug: and-open-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/and-open/openapi/and-open-campaigns-api-openapi.yml
- filename: and-open-cost-centres-api-openapi.yml
  format: yaml
  label: '&Open Cost centres API'
  slug: and-open-cost-centres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/and-open/openapi/and-open-cost-centres-api-openapi.yml
- filename: and-open-discovery-api-openapi.yml
  format: yaml
  label: '&Open Discovery API'
  slug: and-open-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/and-open/openapi/and-open-discovery-api-openapi.yml
- filename: and-open-gift-requests-api-openapi.yml
  format: yaml
  label: '&Open Gift Requests API'
  slug: and-open-gift-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/and-open/openapi/and-open-gift-requests-api-openapi.yml
- filename: and-open-purchase-orders-api-openapi.yml
  format: yaml
  label: '&Open Purchase orders API'
  slug: and-open-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/and-open/openapi/and-open-purchase-orders-api-openapi.yml
- filename: and-open-themes-api-openapi.yml
  format: yaml
  label: '&Open Themes API'
  slug: and-open-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/and-open/openapi/and-open-themes-api-openapi.yml
- filename: and-open-users-api-openapi.yml
  format: yaml
  label: '&Open Users API'
  slug: and-open-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/and-open/openapi/and-open-users-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: '&Open Authentication'
name_suffix: Authentication
oauth_flows: []
overview: '&Open secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.'
provider_name: '&Open'
provider_slug: and-open
scheme_count: 2
schemes:
- bearerFormat: ao-v1
  description: API authentication via bearer token. Tokens follow the format `ao-v1-{stage}-{secret}`, where `{stage}` is the environment the token was issued for, either `staging` or `live` (production), and `{secret}` is an opaque random string. The token is bound to a single account. A token cannot perform cross-account requests. Include in the `Authorization` header as `Bearer ao-v1-...`.
  environment_binding: A live token works only against production base URLs; a staging token only against https://api.staging.andopen.co. A token is also bound to the region (US/Global or EU) its account was provisioned in.
  expiry: Tokens do not expire on their own; rotate by generating a new token and expiring the old one.
  failure: 401 authentication_error with code unauthorized for a missing, malformed, unknown or wrong-region token; every 401 carries a WWW-Authenticate header pointing at the protected-resource metadata.
  issuance: An admin generates an API key from the API keys & webhooks page under Integrations in the &Open account; it is displayed once and no retrievable copy is kept.
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/and-open-openapi.yml
  - https://developers.andopen.co/docs/authentication
  token_format: ao-v1-{stage}-{secret}
  type: http
- authorizationUrl: https://auth.andopen.co/oauth/authorize
  description: OAuth 2.0 authorization-code flow with PKCE for partner apps that many &Open customers connect (e.g. a CRM integration). Apps are registered by &Open on request; dynamic client registration (POST /oauth/register) creates a client that cannot request gifting:write and should not be used. The customer account must be on the Enterprise tier and switched on for OAuth. Grants are user-level or account-level (account-level requires an admin).
  eu_host: auth.eu.andopen.co
  flow: authorizationCode
  introspectionUrl: https://auth.andopen.co/oauth/introspect
  name: OAuth2 (partner apps)
  pkce: true
  protected_resource_metadata: https://api.andopen.co/.well-known/oauth-protected-resource/2026-05
  resource_indicators:
    eu: https://api.eu.andopen.co/2026-05
    us: https://api.andopen.co/2026-05
  revocationUrl: https://auth.andopen.co/oauth/revoke
  scopes:
  - gifting:write
  sources:
  - https://developers.andopen.co/docs/oauth
  - https://developers.andopen.co/docs/oauth/protected-resource-metadata
  tokenUrl: https://auth.andopen.co/oauth/token
  type: oauth2
slug: and-open-authentication
source_filename: and-open-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://developers.andopen.co/docs/authentication\ndocs: https://developers.andopen.co/docs/authentication\nsummary:\n  types:\n  - http\n  - oauth2\n  note: The OpenAPI declares only the BearerAuth http scheme. The docs additionally document an OAuth 2.0 authorization-code\n    flow with PKCE for partner apps (https://developers.andopen.co/docs/oauth); its access tokens are presented the same way,\n    as a Bearer token in the Authorization header.\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: ao-v1\n  description: API authentication via bearer token. Tokens follow the format `ao-v1-{stage}-{secret}`,\n    where `{stage}` is the environment the token was issued for, either `staging` or `live`\n    (production), and `{secret}` is an opaque random string. The token is bound to a single\n    account. A token cannot perform cross-account requests. Include in the `Authorization` header\n    as `Bearer\
  \ ao-v1-...`.\n  token_format: ao-v1-{stage}-{secret}\n  issuance: An admin generates an API key from the API keys & webhooks page under Integrations in the &Open account; it is\n    displayed once and no retrievable copy is kept.\n  expiry: Tokens do not expire on their own; rotate by generating a new token and expiring the old one.\n  environment_binding: A live token works only against production base URLs; a staging token only against https://api.staging.andopen.co.\n    A token is also bound to the region (US/Global or EU) its account was provisioned in.\n  failure: 401 authentication_error with code unauthorized for a missing, malformed, unknown or wrong-region token; every\n    401 carries a WWW-Authenticate header pointing at the protected-resource metadata.\n  sources:\n  - openapi/and-open-openapi.yml\n  - https://developers.andopen.co/docs/authentication\n- name: OAuth2 (partner apps)\n  type: oauth2\n  flow: authorizationCode\n  pkce: true\n  description: OAuth 2.0 authorization-code\
  \ flow with PKCE for partner apps that many &Open customers connect (e.g. a CRM\n    integration). Apps are registered by &Open on request; dynamic client registration (POST /oauth/register) creates a\n    client that cannot request gifting:write and should not be used. The customer account must be on the Enterprise tier\n    and switched on for OAuth. Grants are user-level or account-level (account-level requires an admin).\n  authorizationUrl: https://auth.andopen.co/oauth/authorize\n  tokenUrl: https://auth.andopen.co/oauth/token\n  revocationUrl: https://auth.andopen.co/oauth/revoke\n  introspectionUrl: https://auth.andopen.co/oauth/introspect\n  eu_host: auth.eu.andopen.co\n  resource_indicators:\n    us: https://api.andopen.co/2026-05\n    eu: https://api.eu.andopen.co/2026-05\n  protected_resource_metadata: https://api.andopen.co/.well-known/oauth-protected-resource/2026-05\n  scopes:\n  - gifting:write\n  sources:\n  - https://developers.andopen.co/docs/oauth\n  - https://developers.andopen.co/docs/oauth/protected-resource-metadata\n"
source_yaml_url: https://artifacts.apis.io/and-open/authentication/and-open-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Gifting
- Corporate Gifting
- Employee Engagement
- Customer Engagement
- Rewards
- REST API
- Webhook
---
