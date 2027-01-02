---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tgcombine-com-accounts-api-openapi.yml
  format: yaml
  label: TGCombine Accounts API
  slug: tgcombine-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgcombine-com/openapi/tgcombine-com-accounts-api-openapi.yml
- filename: tgcombine-com-agent-api-openapi.yml
  format: yaml
  label: TGCombine Agent API
  slug: tgcombine-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgcombine-com/openapi/tgcombine-com-agent-api-openapi.yml
- filename: tgcombine-com-billing-api-openapi.yml
  format: yaml
  label: TGCombine Billing API
  slug: tgcombine-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgcombine-com/openapi/tgcombine-com-billing-api-openapi.yml
- filename: tgcombine-com-comment-blacklist-api-openapi.yml
  format: yaml
  label: TGCombine Comment Blacklist API
  slug: tgcombine-com-comment-blacklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgcombine-com/openapi/tgcombine-com-comment-blacklist-api-openapi.yml
- filename: tgcombine-com-library-api-openapi.yml
  format: yaml
  label: TGCombine Library API
  slug: tgcombine-com-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgcombine-com/openapi/tgcombine-com-library-api-openapi.yml
- filename: tgcombine-com-market-api-openapi.yml
  format: yaml
  label: TGCombine Market API
  slug: tgcombine-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgcombine-com/openapi/tgcombine-com-market-api-openapi.yml
- filename: tgcombine-com-notifications-api-openapi.yml
  format: yaml
  label: TGCombine Notifications API
  slug: tgcombine-com-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgcombine-com/openapi/tgcombine-com-notifications-api-openapi.yml
- filename: tgcombine-com-proxies-api-openapi.yml
  format: yaml
  label: TGCombine Proxies API
  slug: tgcombine-com-proxies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgcombine-com/openapi/tgcombine-com-proxies-api-openapi.yml
- filename: tgcombine-com-stats-api-openapi.yml
  format: yaml
  label: TGCombine Stats API
  slug: tgcombine-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgcombine-com/openapi/tgcombine-com-stats-api-openapi.yml
- filename: tgcombine-com-tasks-api-openapi.yml
  format: yaml
  label: TGCombine Tasks API
  slug: tgcombine-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgcombine-com/openapi/tgcombine-com-tasks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TGCombine Authentication
name_suffix: Authentication
oauth_flows: []
overview: TGCombine secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TGCombine
provider_slug: tgcombine-com
scheme_count: 1
schemes:
- description: Личный API-ключ tgc_… из «Настройки → API и агенты»
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/tgcombine-com-openapi.json
  type: http
slug: tgcombine-com-authentication
source_filename: tgcombine-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: derived\nsource: openapi/tgcombine-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Личный API-ключ tgc_… из «Настройки → API и агенты»\n  sources:\n  - openapi/tgcombine-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tgcombine-com/authentication/tgcombine-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Telegram
- Automation
- Cloud
- Messaging
---
