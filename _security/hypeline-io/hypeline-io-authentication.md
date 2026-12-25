---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Hypeline Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hypeline declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Hypeline
provider_slug: hypeline-io
scheme_count: 1
schemes:
- evidence: '"Sign up at hypeline.io and create a `hype_` API key under **Settings > API keys**." ... "The key is sent as an `Authorization: Bearer` header on every request." (n8n node README); generated SDK sets headerParameters["Authorization"] = `Bearer ${tokenString}` from the "BearerAuth" security scheme.'
  header: Authorization
  in: header
  key_prefix: hype_
  name: BearerAuth
  scheme: bearer
  type: http
slug: hypeline-io-authentication
source_filename: hypeline-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Hypeline authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource:\n- https://registry.npmjs.org/@hypeline-io/n8n-nodes-hypeline\n- https://registry.npmjs.org/@hypeline-io/sdk/-/sdk-0.4.0.tgz\ndocs: https://docs.hypeline.io\ndocs_status: dns-nxdomain (CNAME hypeline-docs-ghobj.ondigitalocean.app does not resolve, 2026-12-25)\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  key_prefix: hype_\n  evidence: '\"Sign up at hypeline.io and create a `hype_` API key under **Settings > API keys**.\" ... \"The key is sent as an `Authorization: Bearer` header on every request.\" (n8n node README); generated SDK sets headerParameters[\"Authorization\"] = `Bearer ${tokenString}` from the \"BearerAuth\" security scheme.'\nkey_management: API keys are created in the Hypeline dashboard under Settings > API keys.\nkey_scoping:\n- 'A key scoped to a specific source set lists only those sources; a source id outside the set returns\
  \ 403 on GET /v1/sources/{id}. (generated SDK, listSources)'\n- 'Requires the history:export scope (Team+). (generated SDK, exportEvents)'\noauth2: false\nnote: No OAuth flow is documented. API keys carry permission scopes (alerts:read/write, destinations:read/write, history:read/export, render:write) named in the generated SDK operation descriptions; see scopes/hypeline-io-scopes.yml.\n"
source_yaml_url: https://artifacts.apis.io/hypeline-io/authentication/hypeline-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- AI Agents
- Web Monitoring
- Change Detection
- Feeds
- Events
---
