---
anonymous_access: false
api_key_in: []
api_specs:
- filename: 1lookup-io-account-api-openapi.yml
  format: yaml
  label: 1Lookup Account API
  slug: 1lookup-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-account-api-openapi.yml
- filename: 1lookup-io-bulk-api-openapi.yml
  format: yaml
  label: 1Lookup Bulk API
  slug: 1lookup-io-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-bulk-api-openapi.yml
- filename: 1lookup-io-business-api-openapi.yml
  format: yaml
  label: 1Lookup Business API
  slug: 1lookup-io-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-business-api-openapi.yml
- filename: 1lookup-io-content-api-openapi.yml
  format: yaml
  label: 1Lookup Content API
  slug: 1lookup-io-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-content-api-openapi.yml
- filename: 1lookup-io-email-api-openapi.yml
  format: yaml
  label: 1Lookup Email API
  slug: 1lookup-io-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-email-api-openapi.yml
- filename: 1lookup-io-enrichment-api-openapi.yml
  format: yaml
  label: 1Lookup Enrichment API
  slug: 1lookup-io-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-enrichment-api-openapi.yml
- filename: 1lookup-io-ip-api-openapi.yml
  format: yaml
  label: 1Lookup IP API
  slug: 1lookup-io-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-ip-api-openapi.yml
- filename: 1lookup-io-monitoring-api-openapi.yml
  format: yaml
  label: 1Lookup Monitoring API
  slug: 1lookup-io-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-monitoring-api-openapi.yml
- filename: 1lookup-io-phone-api-openapi.yml
  format: yaml
  label: 1Lookup Phone API
  slug: 1lookup-io-phone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-phone-api-openapi.yml
- filename: 1lookup-io-seo-api-openapi.yml
  format: yaml
  label: 1Lookup SEO API
  slug: 1lookup-io-seo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-seo-api-openapi.yml
- filename: 1lookup-io-social-api-openapi.yml
  format: yaml
  label: 1Lookup Social API
  slug: 1lookup-io-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-social-api-openapi.yml
- filename: 1lookup-io-web-api-openapi.yml
  format: yaml
  label: 1Lookup Web API
  slug: 1lookup-io-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1lookup-io/openapi/1lookup-io-web-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: 1Lookup Authentication
name_suffix: Authentication
oauth_flows: []
overview: 1Lookup secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: 1Lookup
provider_slug: 1lookup-io
scheme_count: 2
schemes:
- description: 'API key as a bearer token: `Authorization: Bearer sk_live_...`. Create keys at https://app.1lookup.io/api-keys. Test key `REDACTED_STRIPE_KEY` answers the sample requests on https://app.1lookup.io/api with their sample answers, at no cost.'
  key_prefixes:
    live: sk_live_
    test: REDACTED_STRIPE_KEY
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/1lookup-io-openapi.yml
  surface: REST API https://app.1lookup.io/api/v1
  type: http
- discovery:
    authorization_server: https://app.1lookup.io/.well-known/oauth-authorization-server
    protected_resource: https://app.1lookup.io/.well-known/oauth-protected-resource
  flow: authorizationCode with PKCE (S256 required), dynamic client registration (RFC 7591) at /api/mcp/oauth/register, public clients (no client secret)
  name: mcpOAuth
  note: The docs state the MCP server also accepts a 1Lookup API key as the bearer token. Calls signed with an MCP sign-in can only reach a subset of REST paths and otherwise receive 403 INSUFFICIENT_SCOPE (per the OpenAPI); bulk jobs need a direct API key (403 UNSUPPORTED_AUTH_CONTEXT).
  scopes:
  - lookup
  sources:
  - https://www.1lookup.io/mcp/oauth
  surface: MCP server https://app.1lookup.io/api/mcp (not declared in the REST OpenAPI)
  token_lifetimes:
    access_token: 1 hour, audience-bound to https://app.1lookup.io/api/mcp
    authorization_code: 60 seconds, single use
    refresh_token: 30 days, rotates on every use
    registered_client: 90 days
  type: oauth2
slug: 1lookup-io-authentication
source_filename: 1lookup-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.1lookup.io/mcp/oauth\ndocs: https://app.1lookup.io/api\nsee_also:\n- https://www.1lookup.io/mcp/oauth\n- https://app.1lookup.io/llms.txt\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  surface: REST API https://app.1lookup.io/api/v1\n  description: 'API key as a bearer token: `Authorization: Bearer sk_live_...`. Create keys at https://app.1lookup.io/api-keys. Test key `REDACTED_STRIPE_KEY` answers the sample requests on https://app.1lookup.io/api with their sample answers, at no cost.'\n  key_prefixes:\n    live: sk_live_\n    test: REDACTED_STRIPE_KEY\n  sources:\n  - openapi/1lookup-io-openapi.yml\n- name: mcpOAuth\n  type: oauth2\n  surface: MCP server https://app.1lookup.io/api/mcp (not declared in the REST OpenAPI)\n  flow: authorizationCode with PKCE (S256 required), dynamic client registration (RFC 7591) at /api/mcp/oauth/register, public clients\
  \ (no client secret)\n  scopes:\n  - lookup\n  discovery:\n    protected_resource: https://app.1lookup.io/.well-known/oauth-protected-resource\n    authorization_server: https://app.1lookup.io/.well-known/oauth-authorization-server\n  token_lifetimes:\n    authorization_code: 60 seconds, single use\n    access_token: 1 hour, audience-bound to https://app.1lookup.io/api/mcp\n    refresh_token: 30 days, rotates on every use\n    registered_client: 90 days\n  note: The docs state the MCP server also accepts a 1Lookup API key as the bearer token. Calls signed with an MCP sign-in can only reach a subset of REST paths and otherwise receive 403 INSUFFICIENT_SCOPE (per the OpenAPI); bulk jobs need a direct API key (403 UNSUPPORTED_AUTH_CONTEXT).\n  sources:\n  - https://www.1lookup.io/mcp/oauth\n"
source_yaml_url: https://artifacts.apis.io/1lookup-io/authentication/1lookup-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Phone Validation
- Email Verification
- IP Geolocation
- Data Enrichment
- HLR Lookup
- Fraud Prevention
- MCP
---
