---
anonymous_access: false
api_key_in: []
api_specs:
- filename: earlylore-com-openapi.yml
  format: yaml
  label: EarlyLore Intel REST API
  slug: intel-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/earlylore-com/openapi/earlylore-com-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: EarlyLore Authentication
name_suffix: Authentication
oauth_flows: []
overview: EarlyLore declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: EarlyLore
provider_slug: earlylore-com
scheme_count: 1
schemes:
- applies_to:
  - REST
  - MCP
  bearer_format: el_live_<token>
  key_creation: https://earlylore.com/account
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/earlylore-com-openapi.yml
  type: http
slug: earlylore-com-authentication
source_filename: earlylore-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://earlylore.com/developers\n- https://earlylore.com/api/openapi.json\ndocs: https://earlylore.com/developers\nsummary: One personal key (el_live_...) sent as a Bearer token works for both the REST API and the MCP server. Eight\n  demo domains answer without a key.\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearer_format: el_live_<token>\n  key_creation: https://earlylore.com/account\n  applies_to:\n  - REST\n  - MCP\n  sources:\n  - openapi/earlylore-com-openapi.yml\nanonymous_access:\n  operations:\n  - getIntelDomain\n  - getIntelDesignDna\n  scope: eight curated demo domains only\nkey_handling: Keys are shown once at creation and stored as SHA-256 hashes, per the privacy policy.\n"
source_yaml_url: https://artifacts.apis.io/earlylore-com/authentication/earlylore-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Competitive Intelligence
- Market Research
- Software-as-a-Service
- Data Enrichment
- Pricing
- Design
- MCP
- AI Agents
---
