---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ipwho-org-openapi.yml
  format: yaml
  label: IPWho.org API
  slug: ipwho-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ipwho-org/openapi/ipwho-org-openapi.yml
auth_types: []
description: Every request must carry an API key (free key available). The key can be sent three ways, all returning the same response - Authorization Bearer header (recommended), X-API-Key header, or the apiKey query parameter. Headers are preferred because they keep the key out of URLs, logs and browser history.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: IPWho.org Authentication
name_suffix: Authentication
oauth_flows: []
overview: IPWho.org declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: IPWho.org
provider_slug: ipwho-org
scheme_count: 3
schemes:
- evidence: 'Send your API key as a Bearer token: `Authorization: Bearer <API key>`. Keeps the key out of request URLs.'
  format: 'Authorization: Bearer <API key>'
  id: bearerAuth
  location: header
  name: Authorization
  recommended: true
  scheme: bearer
  type: http
- evidence: Send your API key in the `X-API-Key` header.
  id: apiKeyHeader
  location: header
  name: X-API-Key
  type: apiKey
- evidence: 'Also supported: the `apiKey` query parameter. A header (`X-API-Key` or `Authorization: Bearer`) keeps the key out of URLs, logs and browser history.'
  id: apiKeyQuery
  location: query
  name: apiKey
  type: apiKey
slug: ipwho-org-authentication
source_filename: ipwho-org-authentication.yml
source_heading: Authentication Profile
source_url: https://www.ipwho.org/openapi.yaml
source_yaml: "name: IPWho.org authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://www.ipwho.org/openapi.yaml\nsources:\n- https://www.ipwho.org/openapi.yaml\n- https://www.ipwho.org/docs/gettingstarted/authentication\ndocs: https://www.ipwho.org/docs/gettingstarted/authentication\ndescription: Every request must carry an API key (free key available). The key can be sent three ways, all returning the same response - Authorization Bearer header (recommended), X-API-Key header, or the apiKey query parameter. Headers are preferred because they keep the key out of URLs, logs and browser history.\nx-correction: api-search/security#1 (2026-12-22), verified 2026-12-23 against components.securitySchemes in https://www.ipwho.org/openapi.yaml\nschemes:\n- id: bearerAuth\n  type: http\n  scheme: bearer\n  location: header\n  name: Authorization\n  format: 'Authorization: Bearer <API key>'\n  recommended: true\n  evidence: 'Send your API key as a Bearer token: `Authorization: Bearer\
  \ <API key>`. Keeps the key out of request URLs.'\n- id: apiKeyHeader\n  type: apiKey\n  location: header\n  name: X-API-Key\n  evidence: Send your API key in the `X-API-Key` header.\n- id: apiKeyQuery\n  type: apiKey\n  location: query\n  name: apiKey\n  evidence: 'Also supported: the `apiKey` query parameter. A header (`X-API-Key` or `Authorization: Bearer`) keeps the key out of URLs, logs and browser history.'\nsecurity_requirement: any one of bearerAuth, apiKeyHeader, apiKeyQuery (top-level security, alternatives)\n"
source_yaml_url: https://artifacts.apis.io/ipwho-org/authentication/ipwho-org-authentication.yml
summary_line: 3 schemes
tags:
- Company
- IP Geolocation
- Free Tier
---
