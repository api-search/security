---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sedric-ai-communication-compliance-api-openapi.yml
  format: yaml
  label: Sedric AI Communication Compliance API
  slug: sedric-ai-communication-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sedric-ai/openapi/sedric-ai-communication-compliance-api-openapi.yml
- filename: sedric-ai-marketing-compliance-api-openapi.yml
  format: yaml
  label: Sedric AI Marketing Compliance API
  slug: sedric-ai-marketing-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sedric-ai/openapi/sedric-ai-marketing-compliance-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Sedric AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sedric AI declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Sedric AI
provider_slug: sedric-ai
scheme_count: 4
schemes:
- in: query
  name: api_key (body / query)
  note: Sent as a query parameter on the retrieve operations and as a JSON body field on most upload operations (collection text "api_key string Unit api key yes").
  parameter: api_key
  source: openapi/_original/sedric-ai-public-api-postman-collection.json
  type: apiKey
- in: header
  name: x-api-key header
  operations:
  - uploadChatV2
  - postEmailV2
  parameter: x-api-key
  source: openapi/_original/sedric-ai-public-api-postman-collection.json
  type: apiKey
- in: header
  name: Authorization header
  note: The collection example sets the header value to the API key itself; no Bearer prefix is documented.
  operations:
  - updateInteractions
  parameter: Authorization
  source: openapi/_original/sedric-ai-public-api-postman-collection.json
  type: apiKey
- name: Sedric Insights MCP sign-in
  note: Help center describes an interactive per-user sign-in with a consent screen for the MCP connector; flows and scopes are not documented.
  source: https://help.sedric.ai/en/articles/18243541-sedric-insights-mcp
  type: oauth2
slug: sedric-ai-authentication
source_filename: sedric-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developers.sedric.ai/\ndocs: https://developers.sedric.ai/\nsummary: >-\n  The Sedric Public API collection states \"all Sedric API requests require a valid API Key\" and directs developers to\n  contact support@sedric.ai to request access; keys are issued by Sedric, not self-served. The OpenAPI translation declares\n  no securitySchemes. The collection passes the key three different ways depending on the operation: as an api_key field\n  in the JSON body or query string (described as \"Unit api key\"), as an x-api-key header (upload chat v2, Post Email V2),\n  and as an Authorization header carrying the key (Update Interactions). The help center says API keys are managed in the\n  app under External API > API keys, gated by an External API user permission. The separate Sedric Insights MCP server uses\n  per-user sign-in (\"No API keys. You sign in on a Sedric page with your own account\").\nschemes:\n- name: api_key\
  \ (body / query)\n  type: apiKey\n  in: query\n  parameter: api_key\n  note: Sent as a query parameter on the retrieve operations and as a JSON body field on most upload operations (collection text \"api_key string Unit api key yes\").\n  source: openapi/_original/sedric-ai-public-api-postman-collection.json\n- name: x-api-key header\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  operations: [uploadChatV2, postEmailV2]\n  source: openapi/_original/sedric-ai-public-api-postman-collection.json\n- name: Authorization header\n  type: apiKey\n  in: header\n  parameter: Authorization\n  operations: [updateInteractions]\n  note: The collection example sets the header value to the API key itself; no Bearer prefix is documented.\n  source: openapi/_original/sedric-ai-public-api-postman-collection.json\n- name: Sedric Insights MCP sign-in\n  type: oauth2\n  note: Help center describes an interactive per-user sign-in with a consent screen for the MCP connector; flows and scopes are not\
  \ documented.\n  source: https://help.sedric.ai/en/articles/18243541-sedric-insights-mcp\nkey_issuance: Contact support@sedric.ai (collection Getting Started); managed under External API > API keys in the app (https://help.sedric.ai/en/articles/19161905-external-api-logs)\n"
source_yaml_url: https://artifacts.apis.io/sedric-ai/authentication/sedric-ai-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Compliance
- Artificial Intelligence
- Financial Services
- RegTech
- Marketing Compliance
- Communications Monitoring
---
