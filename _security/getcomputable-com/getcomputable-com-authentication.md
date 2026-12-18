---
anonymous_access: true
api_key_in: []
api_specs:
- filename: getcomputable-com-index-api-openapi.yml
  format: yaml
  label: Computable Index API
  slug: getcomputable-com-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcomputable-com/openapi/getcomputable-com-index-api-openapi.yml
- filename: getcomputable-com-methodology-api-openapi.yml
  format: yaml
  label: Computable Methodology API
  slug: getcomputable-com-methodology-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcomputable-com/openapi/getcomputable-com-methodology-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Computable Authentication
name_suffix: Authentication
oauth_flows: []
overview: Computable declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Computable
provider_slug: getcomputable-com
scheme_count: 2
schemes:
- applies_to:
  - https://api.getcomputable.com
  - https://mcp.getcomputable.com/mcp
  evidence: '"Access is anonymous and read-only: no account or API key is required." (quickstart); "Leave every credential field empty — this server takes no authentication." (mcp-server)'
  name: anonymous
  type: none
- applies_to:
  - https://api.back.channel/mcp
  client_secret: false
  client_type: public
  evidence: '"OAuth uses PKCE S256 with a public client and no client secret."'
  flow: authorizationCode
  name: backchannel-oauth
  notes: Cursor may prompt for a client ID, and the docs say to enter `cursor`. Legacy non-OAuth agents need a matching connecting grant (read_account / set_solver_grant tool descriptions). Authorization and token endpoint URLs are not documented in the docs, and they were not probed.
  pkce: S256
  type: oauth2
slug: getcomputable-com-authentication
source_filename: getcomputable-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.getcomputable.com/backchannel/connect\ndocs: https://docs.getcomputable.com/backchannel/connect\nrelated_docs:\n- https://docs.getcomputable.com/quickstart\n- https://docs.getcomputable.com/mcp-server\nsummary: The Computable GPU Index REST API (api.getcomputable.com) and MCP server (mcp.getcomputable.com/mcp) are anonymous and read-only, with no API key and no registration. The OpenAPI declares no securitySchemes. The Backchannel MCP server (api.back.channel/mcp) signs in through the browser with OAuth, using PKCE S256 and a public client with no client secret. Accounts are created at app.back.channel with an email sign-in link and no password.\nschemes:\n- name: anonymous\n  type: none\n  applies_to:\n  - https://api.getcomputable.com\n  - https://mcp.getcomputable.com/mcp\n  evidence: '\"Access is anonymous and read-only: no account or API key is required.\" (quickstart); \"Leave every credential field empty\
  \ — this server takes no authentication.\" (mcp-server)'\n- name: backchannel-oauth\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  client_type: public\n  client_secret: false\n  applies_to:\n  - https://api.back.channel/mcp\n  evidence: '\"OAuth uses PKCE S256 with a public client and no client secret.\"'\n  notes: Cursor may prompt for a client ID, and the docs say to enter `cursor`. Legacy non-OAuth agents need a matching connecting grant (read_account / set_solver_grant tool descriptions). Authorization and token endpoint URLs are not documented in the docs, and they were not probed.\n"
source_yaml_url: https://artifacts.apis.io/getcomputable-com/authentication/getcomputable-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- GPU Compute
- Price Index
- Marketplace
- AI Agents
- MCP
- Market Data
- Infrastructure
---
