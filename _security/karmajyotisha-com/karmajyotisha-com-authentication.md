---
anonymous_access: false
api_key_in: []
api_specs:
- filename: karmajyotisha-com-charts-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Charts API
  slug: karmajyotisha-com-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-charts-api-openapi.yml
- filename: karmajyotisha-com-jaimini-kp-and-special-points-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Jaimini, KP and special points API
  slug: karmajyotisha-com-jaimini-kp-and-special-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-jaimini-kp-and-special-points-api-openapi.yml
- filename: karmajyotisha-com-matching-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Matching API
  slug: karmajyotisha-com-matching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-matching-api-openapi.yml
- filename: karmajyotisha-com-panchang-and-muhurta-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Panchang and muhurta API
  slug: karmajyotisha-com-panchang-and-muhurta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-panchang-and-muhurta-api-openapi.yml
- filename: karmajyotisha-com-setup-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Setup API
  slug: karmajyotisha-com-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-setup-api-openapi.yml
- filename: karmajyotisha-com-strength-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Strength API
  slug: karmajyotisha-com-strength-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-strength-api-openapi.yml
- filename: karmajyotisha-com-timing-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Timing API
  slug: karmajyotisha-com-timing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-timing-api-openapi.yml
- filename: karmajyotisha-com-usage-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Usage API
  slug: karmajyotisha-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-usage-api-openapi.yml
- filename: karmajyotisha-com-yogas-and-doshas-api-openapi.yml
  format: yaml
  label: Karma Jyotisha Yogas and doshas API
  slug: karmajyotisha-com-yogas-and-doshas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmajyotisha-com/openapi/karmajyotisha-com-yogas-and-doshas-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Karma Jyotisha Authentication
name_suffix: Authentication
oauth_flows: []
overview: Karma Jyotisha secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Karma Jyotisha
provider_slug: karmajyotisha-com
scheme_count: 2
schemes:
- applies_to: REST API (https://karmajyotisha.com/api/v1) and MCP server
  description: API key sent in the Authorization header as a Bearer token. Keys are created after signing in with an email code (no password); the email must be verified first and each verified email gets one free allowance. A revoked key stops on the next request. All keys on an account share calls and limits.
  header: Authorization
  in: header
  name: key
  scheme: bearer
  sources:
  - openapi/karmajyotisha-com-openapi.yml
  - https://karmajyotisha.com/mcp-and-api-for-vedic-astrology/docs/
  type: http
- applies_to: MCP server https://karmajyotisha.com/mcp and the ChatGPT plugin (sign-in with email)
  description: Advertised by RFC 9728 protected-resource metadata and RFC 8414 authorization-server metadata (both HTTP 200 on 2026-12-24). Dynamic client registration endpoint is advertised. Endpoints recorded from metadata only; not called. The docs say a key turns off the sign-in fallback, and ChatGPT connects by sign-in only.
  flows:
    authorizationCode:
      authorizationUrl: https://karmajyotisha.com/authorize
      client_auth: none
      pkce: S256
      registrationUrl: https://karmajyotisha.com/register
      scopes:
        jyotisha: only scope advertised
      tokenUrl: https://karmajyotisha.com/token
  name: mcp-oauth
  sources:
  - https://karmajyotisha.com/.well-known/oauth-authorization-server
  - https://karmajyotisha.com/mcp-server/
  type: oauth2
slug: karmajyotisha-com-authentication
source_filename: karmajyotisha-com-authentication.yml
source_heading: Authentication Profile
source_url: openapi/karmajyotisha-com-openapi.yml
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://karmajyotisha.com/mcp-and-api-for-vedic-astrology/docs/\ndocs: https://karmajyotisha.com/mcp-and-api-for-vedic-astrology/docs/\nsources:\n- openapi/karmajyotisha-com-openapi.yml\n- https://karmajyotisha.com/mcp-and-api-for-vedic-astrology/docs/\n- https://karmajyotisha.com/mcp-server/\n- https://karmajyotisha.com/.well-known/oauth-protected-resource\n- https://karmajyotisha.com/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: key\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to: REST API (https://karmajyotisha.com/api/v1) and MCP server\n  description: API key sent in the Authorization header as a Bearer token. Keys are created after signing in with an email code (no password); the email must be verified first and each verified email gets one free allowance. A revoked key stops on the next request. All keys on an account share calls\
  \ and limits.\n  sources:\n  - openapi/karmajyotisha-com-openapi.yml\n  - https://karmajyotisha.com/mcp-and-api-for-vedic-astrology/docs/\n- name: mcp-oauth\n  type: oauth2\n  applies_to: MCP server https://karmajyotisha.com/mcp and the ChatGPT plugin (sign-in with email)\n  flows:\n    authorizationCode:\n      authorizationUrl: https://karmajyotisha.com/authorize\n      tokenUrl: https://karmajyotisha.com/token\n      registrationUrl: https://karmajyotisha.com/register\n      pkce: S256\n      client_auth: none\n      scopes:\n        jyotisha: only scope advertised\n  description: Advertised by RFC 9728 protected-resource metadata and RFC 8414 authorization-server metadata (both HTTP 200 on 2026-12-24). Dynamic client registration endpoint is advertised. Endpoints recorded from metadata only; not called. The docs say a key turns off the sign-in fallback, and ChatGPT connects by sign-in only.\n  sources:\n  - https://karmajyotisha.com/.well-known/oauth-authorization-server\n  - https://karmajyotisha.com/mcp-server/\n"
source_yaml_url: https://artifacts.apis.io/karmajyotisha-com/authentication/karmajyotisha-com-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Astrology
- Vedic Astrology
- Kundli
- Panchang
- MCP
- REST API
- OpenAPI
---
