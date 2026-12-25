---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mus-io-guide-api-openapi.yml
  format: yaml
  label: MUS.IO Guide API
  slug: mus-io-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-guide-api-openapi.yml
- filename: mus-io-instruments-api-openapi.yml
  format: yaml
  label: MUS.IO Instruments API
  slug: mus-io-instruments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-instruments-api-openapi.yml
- filename: mus-io-jobs-api-openapi.yml
  format: yaml
  label: MUS.IO Jobs API
  slug: mus-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-jobs-api-openapi.yml
- filename: mus-io-oauth-api-openapi.yml
  format: yaml
  label: MUS.IO OAuth API
  slug: mus-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-oauth-api-openapi.yml
- filename: mus-io-status-api-openapi.yml
  format: yaml
  label: MUS.IO Status API
  slug: mus-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-status-api-openapi.yml
- filename: mus-io-usage-api-openapi.yml
  format: yaml
  label: MUS.IO Usage API
  slug: mus-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mus-io/openapi/mus-io-usage-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: MUS.IO Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
- x-deviceAuthorization
overview: MUS.IO secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode and x-deviceAuthorization flow(s).
provider_name: MUS.IO
provider_slug: mus-io
scheme_count: 2
schemes:
- description: Sign in as the person, render scope only. Agents without a browser use the device code (x-deviceAuthorization; client_id musio-device, no registration). MCP clients discover all of it from https://mus.io/.well-known/oauth-authorization-server.
  flows:
  - authorizationUrl: https://mus.io/oauth/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://mus.io/oauth/token
  - flow: x-deviceAuthorization
    scopes: 1
    tokenUrl: https://mus.io/oauth/token
  name: musioOAuth
  sources:
  - openapi/mus-io-openapi.yml
  type: oauth2
- bearerFormat: mk_ agent key
  description: An agent key the person made (mk_...), for an agent with nobody at a browser. Not for web pages.
  name: agentKey
  scheme: bearer
  sources:
  - openapi/mus-io-openapi.yml
  type: http
slug: mus-io-authentication
source_filename: mus-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mus.io/agents.md\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\n  - x-deviceAuthorization\nschemes:\n- name: musioOAuth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mus.io/oauth/authorize\n    tokenUrl: https://mus.io/oauth/token\n    scopes: 1\n  - flow: x-deviceAuthorization\n    tokenUrl: https://mus.io/oauth/token\n    scopes: 1\n  description: Sign in as the person, render scope only. Agents without a browser use the device code\n    (x-deviceAuthorization; client_id musio-device, no registration). MCP clients discover all of it from\n    https://mus.io/.well-known/oauth-authorization-server.\n  sources:\n  - openapi/mus-io-openapi.yml\n- name: agentKey\n  type: http\n  scheme: bearer\n  bearerFormat: mk_ agent key\n  description: An agent key the person made (mk_...), for an agent with nobody at a browser. Not for web\n    pages.\n  sources:\n\
  \  - openapi/mus-io-openapi.yml\ndocs: https://mus.io/agents.md#3-sign-in-with-a-device-code-no-mcp\nderived_from: openapi/mus-io-openapi.yml\ntoken_lifetimes:\n  access_token: '`access_token` (`mat_...`, lasts 60 minutes)'\n  refresh_token: '`refresh_token` (`mrt_...`, 30 days)'\n  rotation: 'Each refresh gives a new refresh token: save it and drop the old one. Using a refresh token\n    twice ends the connection, in case it leaked.'\nprefixes:\n  mk_: 'agent key, sent as Authorization: Bearer mk_...'\n  mat_: OAuth access token\n  mrt_: OAuth refresh token\ndevice_flow:\n  device_authorization_url: https://mus.io/oauth/device\n  client_id: musio-device\n  scope: render\n  standard: RFC 8628\nmcp_discovery: https://mus.io/.well-known/oauth-authorization-server\nnote: Read from agents.md sections 3-4; auth endpoints were not called (probe-safety rule).\n"
source_yaml_url: https://artifacts.apis.io/mus-io/authentication/mus-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Music
- Audio
- Sampled Instruments
- Music Notation
- AI Agents
- MCP
- Rendering
---
