---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Design Details Authentication
name_suffix: Authentication
oauth_flows: []
overview: Design Details declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Design Details
provider_slug: designdetails-io
scheme_count: 2
schemes:
- applies_to: https://designdetails.io/api/mcp
  description: 'Free key from https://designdetails.io/account sent as `Authorization: Bearer <key>`.'
  name: bearerKey
  scheme: bearer
  type: http
- applies_to: https://designdetails.io/api/mcp
  description: The same key sent as `?key=<key>` (used for connector links such as Claude custom connectors). The /mcp page warns anyone with a link holding the key can use up its calls.
  in: query
  name: queryKey
  parameter: key
  type: apiKey
slug: designdetails-io-authentication
source_filename: designdetails-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://designdetails.io/llms.txt\ndocs: https://designdetails.io/mcp\nnote: No OpenAPI is published; the auth profile is read from llms.txt, the /mcp page and the design-details-mcp README. Keys are made on the account page after signing in (Google, GitHub or an emailed link per the README). Keys are revocable on the account page.\nschemes:\n- name: bearerKey\n  type: http\n  scheme: bearer\n  description: 'Free key from https://designdetails.io/account sent as `Authorization: Bearer <key>`.'\n  applies_to: https://designdetails.io/api/mcp\n- name: queryKey\n  type: apiKey\n  in: query\n  parameter: key\n  description: The same key sent as `?key=<key>` (used for connector links such as Claude custom connectors). The /mcp page warns anyone with a link holding the key can use up its calls.\n  applies_to: https://designdetails.io/api/mcp\nanonymous_access:\n  description: A plain GET of https://designdetails.io/api/mcp returns\
  \ usage and the tool list without a key; tools need a key.\n"
source_yaml_url: https://artifacts.apis.io/designdetails-io/authentication/designdetails-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Web Design
- Design Inspiration
- Typography
- UI Components
- MCP
- Artificial Intelligence
---
