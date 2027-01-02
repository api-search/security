---
anonymous_access: false
api_key_in: []
api_specs:
- filename: smarthelio-admin-api-openapi.yml
  format: yaml
  label: SmartHelio Admin API
  slug: smarthelio-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthelio/openapi/smarthelio-admin-api-openapi.yml
- filename: smarthelio-getagentcontext-api-openapi.yml
  format: yaml
  label: SmartHelio Get Agent Context API
  slug: smarthelio-getagentcontext-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthelio/openapi/smarthelio-getagentcontext-api-openapi.yml
- filename: smarthelio-health-api-openapi.yml
  format: yaml
  label: SmartHelio Health API
  slug: smarthelio-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthelio/openapi/smarthelio-health-api-openapi.yml
- filename: smarthelio-llm-chat-api-openapi.yml
  format: yaml
  label: SmartHelio Llm Chat API
  slug: smarthelio-llm-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthelio/openapi/smarthelio-llm-chat-api-openapi.yml
- filename: smarthelio-threads-api-openapi.yml
  format: yaml
  label: SmartHelio Threads API
  slug: smarthelio-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthelio/openapi/smarthelio-threads-api-openapi.yml
- filename: smarthelio-updateagentcontext-api-openapi.yml
  format: yaml
  label: SmartHelio Update Agent Context API
  slug: smarthelio-updateagentcontext-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthelio/openapi/smarthelio-updateagentcontext-api-openapi.yml
- filename: smarthelio-usage-api-openapi.yml
  format: yaml
  label: SmartHelio Usage API
  slug: smarthelio-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smarthelio/openapi/smarthelio-usage-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SmartHelio Authentication
name_suffix: Authentication
oauth_flows: []
overview: SmartHelio declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SmartHelio
provider_slug: smarthelio
scheme_count: 1
schemes:
- description: The GAIA Lens extension policy lists "Your configured backend URL and optional API key (or similar header value you provide)" among stored settings. The OpenAPI document declares no securitySchemes, and the header name is not published.
  in: header
  name: null
  source: https://github.com/SmartHelio/public_legal/blob/main/GAIA_EXTENSION_PRIVACY_POLICY.md
  type: apiKey
slug: smarthelio-authentication
source_filename: smarthelio-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: SmartHelio authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://github.com/SmartHelio/public_legal/blob/main/GAIA_EXTENSION_PRIVACY_POLICY.md\ndocs: https://github.com/SmartHelio/public_legal/blob/main/GAIA_EXTENSION_PRIVACY_POLICY.md\nschemes:\n- type: apiKey\n  in: header\n  name: null\n  description: The GAIA Lens extension policy lists \"Your configured backend URL and optional API key (or similar header value you provide)\" among stored settings. The OpenAPI document declares no securitySchemes, and the header name is not published.\n  source: https://github.com/SmartHelio/public_legal/blob/main/GAIA_EXTENSION_PRIVACY_POLICY.md\nnote: The contract at https://gaia-agent.smarthelio.earth/openapi.json declares no security; admin operations take credentials in request bodies (AdminAuthRequest). No endpoint was called.\n"
source_yaml_url: https://artifacts.apis.io/smarthelio/authentication/smarthelio-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Solar
- Energy
- Battery Storage
- Predictive Maintenance
- Artificial Intelligence
- Analytics
- Renewable Energy
---
