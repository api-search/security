---
anonymous_access: false
api_key_in: []
api_specs:
- filename: opentools-analytics-api-openapi.yml
  format: yaml
  label: OpenTools Analytics API
  slug: opentools-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentools/openapi/opentools-analytics-api-openapi.yml
- filename: opentools-mcp-api-openapi.yml
  format: yaml
  label: OpenTools MCP API
  slug: opentools-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentools/openapi/opentools-mcp-api-openapi.yml
- filename: opentools-sites-api-openapi.yml
  format: yaml
  label: OpenTools Sites API
  slug: opentools-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentools/openapi/opentools-sites-api-openapi.yml
- filename: opentools-verdicts-api-openapi.yml
  format: yaml
  label: OpenTools Verdicts API
  slug: opentools-verdicts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/opentools/openapi/opentools-verdicts-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: OpenTools Authentication
name_suffix: Authentication
oauth_flows: []
overview: OpenTools secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: OpenTools
provider_slug: opentools
scheme_count: 1
schemes:
- description: A secret key from [opentools.com/account](https://opentools.com/account), such as `ot_sk_…`. Server-side only.
  header: 'Authorization: Bearer'
  issued_at: https://opentools.com/account
  key_prefix: ot_sk_
  name: secretKey
  rotation: create a new key, deploy it, then revoke the old one; a revoked key stops working within a minute
  scheme: bearer
  scope: 'organization: reads visits to any of its sites'
  shown_once: true
  sources:
  - openapi/opentools-openapi.yml
  type: http
slug: opentools-authentication
source_filename: opentools-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- openapi/opentools-openapi.yml\n- https://docs.opentools.com/api\nsummary:\n  types:\n  - http\nschemes:\n- name: secretKey\n  type: http\n  scheme: bearer\n  description: A secret key from [opentools.com/account](https://opentools.com/account), such as `ot_sk_…`. Server-side only.\n  sources:\n  - openapi/opentools-openapi.yml\n  key_prefix: ot_sk_\n  header: 'Authorization: Bearer'\n  issued_at: https://opentools.com/account\n  scope: 'organization: reads visits to any of its sites'\n  rotation: create a new key, deploy it, then revoke the old one; a revoked key stops working within a minute\n  shown_once: true\ndocs: https://docs.opentools.com/api\npublic_identifiers:\n- name: site id\n  prefix: ot-\n  note: public, like an analytics measurement id; set as data-site on the OpenTools.js tag\n"
source_yaml_url: https://artifacts.apis.io/opentools/authentication/opentools-authentication.yml
summary_line: http · 1 scheme
tags:
- AI Agents
- Storefront rating
- Checkout Optimization
- Agentic Commerce
---
