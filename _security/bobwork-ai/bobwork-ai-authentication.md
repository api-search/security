---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: bobwork-ai-account-api-openapi.yml
  format: yaml
  label: BobWork Account API
  slug: bobwork-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-account-api-openapi.yml
- filename: bobwork-ai-api-information-api-openapi.yml
  format: yaml
  label: BobWork API information API
  slug: bobwork-ai-api-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-api-information-api-openapi.yml
- filename: bobwork-ai-brands-api-openapi.yml
  format: yaml
  label: BobWork Brands API
  slug: bobwork-ai-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-brands-api-openapi.yml
- filename: bobwork-ai-channels-api-openapi.yml
  format: yaml
  label: BobWork Channels API
  slug: bobwork-ai-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-channels-api-openapi.yml
- filename: bobwork-ai-contacts-api-openapi.yml
  format: yaml
  label: BobWork Contacts API
  slug: bobwork-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-contacts-api-openapi.yml
- filename: bobwork-ai-content-api-openapi.yml
  format: yaml
  label: BobWork Content API
  slug: bobwork-ai-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-content-api-openapi.yml
- filename: bobwork-ai-me-api-openapi.yml
  format: yaml
  label: BobWork Me API
  slug: bobwork-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-me-api-openapi.yml
- filename: bobwork-ai-messages-api-openapi.yml
  format: yaml
  label: BobWork Messages API
  slug: bobwork-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-messages-api-openapi.yml
- filename: bobwork-ai-numbers-api-openapi.yml
  format: yaml
  label: BobWork Numbers API
  slug: bobwork-ai-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-numbers-api-openapi.yml
- filename: bobwork-ai-reels-api-openapi.yml
  format: yaml
  label: BobWork Reels API
  slug: bobwork-ai-reels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-reels-api-openapi.yml
- filename: bobwork-ai-sandbox-tools-api-openapi.yml
  format: yaml
  label: BobWork Sandbox tools API
  slug: bobwork-ai-sandbox-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-sandbox-tools-api-openapi.yml
- filename: bobwork-ai-schedule-api-openapi.yml
  format: yaml
  label: BobWork Schedule API
  slug: bobwork-ai-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-schedule-api-openapi.yml
- filename: bobwork-ai-templates-api-openapi.yml
  format: yaml
  label: BobWork Templates API
  slug: bobwork-ai-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-templates-api-openapi.yml
- filename: bobwork-ai-uploads-api-openapi.yml
  format: yaml
  label: BobWork Uploads API
  slug: bobwork-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-uploads-api-openapi.yml
- filename: bobwork-ai-webhook-settings-api-openapi.yml
  format: yaml
  label: BobWork Webhook settings API
  slug: bobwork-ai-webhook-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bobwork-ai/openapi/bobwork-ai-webhook-settings-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: BobWork Authentication
name_suffix: Authentication
oauth_flows: []
overview: BobWork secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: BobWork
provider_slug: bobwork-ai
scheme_count: 2
schemes:
- description: sk_live_… (production) or sk_test_… (sandbox)
  name: bearer
  scheme: bearer
  sources:
  - openapi/bobwork-ai-sendra-openapi.yml
  - openapi/bobwork-ai-studio-openapi.yml
  type: http
- in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/bobwork-ai-sendra-openapi.yml
  type: apiKey
slug: bobwork-ai-authentication
source_filename: bobwork-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://bobwork.ai/sendra/llms.txt\n- https://studio.bobwork.ai/developers\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: sk_live_… (production) or sk_test_… (sandbox)\n  sources:\n  - openapi/bobwork-ai-sendra-openapi.yml\n  - openapi/bobwork-ai-studio-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/bobwork-ai-sendra-openapi.yml\nderived_from: openapi/bobwork-ai-sendra-openapi.yml, openapi/bobwork-ai-studio-openapi.yml\ndocs: https://bobwork.ai/sendra/llms.txt\nkey_formats:\n- api: Sendra API\n  prefix: sk_live_\n  environment: production\n- api: Sendra API\n  prefix: sk_test_\n  environment: sandbox\n- api: Studio by BobWork API\n  prefix: stu_\n  environment: production\ndetail: 'Sendra: every request sends Authorization: Bearer sk_live_... (production) or sk_test_...\
  \ (sandbox), or\n  the X-API-Key header; a person makes keys in the dashboard and the API cannot create them. Studio: create a key\n  under Settings, API & MCP (workspace owners and admins); it starts with stu_, is shown once, can be revoked, works\n  only in its workspace and stops working if its creator leaves.'\noauth: false\ndocs_additional:\n- https://studio.bobwork.ai/developers\n"
source_yaml_url: https://artifacts.apis.io/bobwork-ai/authentication/bobwork-ai-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- WhatsApp
- Messaging
- Conversational AI
- AI Agents
- MCP
- Webhook
- Social Media
- Content Generation
---
