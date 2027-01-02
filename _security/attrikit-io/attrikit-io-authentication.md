---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: attrikit-io-api-keys-api-openapi.yml
  format: yaml
  label: AttriKit API keys API
  slug: attrikit-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-api-keys-api-openapi.yml
- filename: attrikit-io-apps-api-openapi.yml
  format: yaml
  label: AttriKit Apps API
  slug: attrikit-io-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-apps-api-openapi.yml
- filename: attrikit-io-decisions-api-openapi.yml
  format: yaml
  label: AttriKit Decisions API
  slug: attrikit-io-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-decisions-api-openapi.yml
- filename: attrikit-io-discovery-api-openapi.yml
  format: yaml
  label: AttriKit Discovery API
  slug: attrikit-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-discovery-api-openapi.yml
- filename: attrikit-io-exports-api-openapi.yml
  format: yaml
  label: AttriKit Exports API
  slug: attrikit-io-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-exports-api-openapi.yml
- filename: attrikit-io-identity-api-openapi.yml
  format: yaml
  label: AttriKit Identity API
  slug: attrikit-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-identity-api-openapi.yml
- filename: attrikit-io-integrations-api-openapi.yml
  format: yaml
  label: AttriKit Integrations API
  slug: attrikit-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-integrations-api-openapi.yml
- filename: attrikit-io-links-api-openapi.yml
  format: yaml
  label: AttriKit Links API
  slug: attrikit-io-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-links-api-openapi.yml
- filename: attrikit-io-reporting-api-openapi.yml
  format: yaml
  label: AttriKit Reporting API
  slug: attrikit-io-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-reporting-api-openapi.yml
- filename: attrikit-io-server-events-api-openapi.yml
  format: yaml
  label: AttriKit Server events API
  slug: attrikit-io-server-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-server-events-api-openapi.yml
- filename: attrikit-io-spend-api-openapi.yml
  format: yaml
  label: AttriKit Spend API
  slug: attrikit-io-spend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-spend-api-openapi.yml
- filename: attrikit-io-webhooks-api-openapi.yml
  format: yaml
  label: AttriKit Webhooks API
  slug: attrikit-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-webhooks-api-openapi.yml
- filename: attrikit-io-workspace-api-openapi.yml
  format: yaml
  label: AttriKit Workspace API
  slug: attrikit-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/attrikit-io/openapi/attrikit-io-workspace-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AttriKit Authentication
name_suffix: Authentication
oauth_flows: []
overview: AttriKit secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: AttriKit
provider_slug: attrikit-io
scheme_count: 2
schemes:
- bootstrap: The first workspace management key is created in Dashboard > Settings > API keys & MCP; later keys can be created with createManagementKey.
  description: 'Use `Authorization: AttriKit-Management sk_...`. Management keys are secrets and belong only in trusted server or local agent environments.'
  header_format: 'Authorization: AttriKit-Management sk_...'
  in: header
  key_scope:
  - workspace
  - app
  name: ManagementKey
  parameter: Authorization
  prefix: sk_
  scopes:
  - read
  - write
  sources:
  - openapi/attrikit-io-openapi.yml
  type: apiKey
- api: Ingest API
  description: SDK publishable key for the Ingest API and the install attribution API (legacy AttrKit-Publishable also accepted).
  header_format: 'Authorization: AttriKit-Publishable pk_...'
  in: header
  name: PublishableKey
  parameter: Authorization
  prefix: pk_
  sources:
  - https://attrikit.io/en/docs/ingest-api
  type: apiKey
slug: attrikit-io-authentication
source_filename: attrikit-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://attrikit.io/en/docs/management-api; openapi/attrikit-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ManagementKey\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: 'Use `Authorization: AttriKit-Management sk_...`. Management keys are secrets and belong only in trusted server or local agent environments.'\n  sources:\n  - openapi/attrikit-io-openapi.yml\n  prefix: sk_\n  header_format: 'Authorization: AttriKit-Management sk_...'\n  scopes:\n  - read\n  - write\n  key_scope:\n  - workspace\n  - app\n  bootstrap: The first workspace management key is created in Dashboard > Settings > API keys & MCP; later keys can be created with createManagementKey.\n- name: PublishableKey\n  type: apiKey\n  in: header\n  parameter: Authorization\n  prefix: pk_\n  header_format: 'Authorization: AttriKit-Publishable pk_...'\n  description: SDK publishable key for the\
  \ Ingest API and the install attribution API (legacy AttrKit-Publishable also accepted).\n  api: Ingest API\n  sources:\n  - https://attrikit.io/en/docs/ingest-api\ndocs: https://attrikit.io/en/docs/management-api\n"
source_yaml_url: https://artifacts.apis.io/attrikit-io/authentication/attrikit-io-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Mobile Attribution
- Marketing Analytics
- Advertising
- iOS
- Android
- MCP
- Webhook
---
