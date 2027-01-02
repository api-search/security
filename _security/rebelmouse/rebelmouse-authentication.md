---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rebelmouse-openapi-generated.yml
  format: yaml
  label: RebelMouse API
  slug: rebelmouse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rebelmouse/openapi/_ae-authored/rebelmouse-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: RebelMouse Authentication
name_suffix: Authentication
oauth_flows: []
overview: RebelMouse declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: RebelMouse
provider_slug: rebelmouse
scheme_count: 2
schemes:
- description: 'Authorize a request using a HTTP header named X-RMAuth: <HTTP-METHOD> <domain>/api/<version>/<path> with X-RMAuth: <api_key>.'
  header: X-RMAuth
  location: header
  name: RMAuth
  source: https://apis.rebelmouse.dev/api/reference/authorization.html
  type: apiKey
- description: 'Authorize a request using the api_key query string: <HTTP-METHOD> <domain>/api/<version>/<path>?api_key=<api_key>.'
  header: api_key
  location: query
  name: api_key
  source: https://apis.rebelmouse.dev/api/reference/authorization.html
  type: apiKey
slug: rebelmouse-authentication
source_filename: rebelmouse-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://apis.rebelmouse.dev/api/reference/authorization.html\ndocs: https://apis.rebelmouse.dev/api/reference/authorization.html\nname: RebelMouse API authentication\nsummary:\n  style: api-key\n  key_format: \"64 character string\"\n  key_scope: per-user (each API key is tied to an individual user)\n  issuance: \"Log in on the site's secure domain and open the API Key Settings page at https://<your-secure-domain>/core/dashboard/sites#api_key, then click 'Generate'.\"\n  precedence: \"Query strings take priority over HTTP headers, so if both are used as part of a request the query string will take precedence.\"\n  failure: \"If invalid API keys are sent as part of a request you will receive an HTTP 403 Forbidden status response\"\n  failure_body: {\"status\": {\"code\": null, \"messages\": [\"API key is not valid\"]}, \"data\": null}\n  getting_started: https://apis.rebelmouse.dev/api/getting-started.html\nschemes:\n- name:\
  \ RMAuth\n  type: apiKey\n  location: header\n  header: X-RMAuth\n  description: \"Authorize a request using a HTTP header named X-RMAuth: <HTTP-METHOD> <domain>/api/<version>/<path> with X-RMAuth: <api_key>.\"\n  source: https://apis.rebelmouse.dev/api/reference/authorization.html\n- name: api_key\n  type: apiKey\n  location: query\n  header: api_key\n  description: \"Authorize a request using the api_key query string: <HTTP-METHOD> <domain>/api/<version>/<path>?api_key=<api_key>.\"\n  source: https://apis.rebelmouse.dev/api/reference/authorization.html\nnotes:\n- \"Upload examples on the Images, Documents and DAM Assets reference pages show an 'authorization: Basic <base64 encoded credentials>' header alongside x-rmauth; the Authorization page documents only the API key, so Basic is not recorded as an API authentication scheme.\"\n- \"Requests are made against the customer site's own secure domain (ask the account manager); there is no single shared API host.\"\n"
source_yaml_url: https://artifacts.apis.io/rebelmouse/authentication/rebelmouse-authentication.yml
summary_line: 2 schemes
tags:
- Company
- CMS
- Publishing
- Media
- Content Management
- Digital Publishing
- Websites
---
