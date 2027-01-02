---
anonymous_access: false
api_key_in: []
api_specs:
- filename: project-account-api-openapi.yml
  format: yaml
  label: Project Ø Account API
  slug: project-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-account-api-openapi.yml
- filename: project-activity-api-openapi.yml
  format: yaml
  label: Project Ø Activity API
  slug: project-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-activity-api-openapi.yml
- filename: project-banks-api-openapi.yml
  format: yaml
  label: Project Ø Banks API
  slug: project-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-banks-api-openapi.yml
- filename: project-get-started-api-openapi.yml
  format: yaml
  label: Project Ø Get Started API
  slug: project-get-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-get-started-api-openapi.yml
- filename: project-health-api-openapi.yml
  format: yaml
  label: Project Ø Health API
  slug: project-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-health-api-openapi.yml
- filename: project-history-api-openapi.yml
  format: yaml
  label: Project Ø History API
  slug: project-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-history-api-openapi.yml
- filename: project-notifications-api-openapi.yml
  format: yaml
  label: Project Ø Notifications API
  slug: project-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-notifications-api-openapi.yml
- filename: project-strategies-api-openapi.yml
  format: yaml
  label: Project Ø Strategies API
  slug: project-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-strategies-api-openapi.yml
- filename: project-summary-api-openapi.yml
  format: yaml
  label: Project Ø Summary API
  slug: project-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-summary-api-openapi.yml
- filename: project-tx-api-openapi.yml
  format: yaml
  label: Project Ø Tx API
  slug: project-tx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-tx-api-openapi.yml
- filename: project-vaults-api-openapi.yml
  format: yaml
  label: Project Ø Vaults API
  slug: project-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-vaults-api-openapi.yml
- filename: project-wallet-api-openapi.yml
  format: yaml
  label: Project Ø Wallet API
  slug: project-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/project/openapi/project-wallet-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Project Ø Authentication
name_suffix: Authentication
oauth_flows: []
overview: Project Ø secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Project Ø
provider_slug: project
scheme_count: 1
schemes:
- description: 'The session code POST /v1/notifications/session returned ("n1.…"), as Authorization: Bearer <session> — never in a URL. Reads work 7 days after sign-in, changes 24 hours.'
  name: notificationsSession
  scheme: bearer
  sources:
  - openapi/project-agent-api-openapi.yml
  type: http
slug: project-authentication
source_filename: project-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/project-agent-api-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: notificationsSession\n  type: http\n  scheme: bearer\n  description: 'The session code POST /v1/notifications/session returned (\"n1.…\"), as Authorization:\n    Bearer <session> — never in a URL. Reads work 7 days after sign-in, changes 24 hours.'\n  sources:\n  - openapi/project-agent-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/project/authentication/project-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- DeFi
- Solana
- Lending
- Borrowing
- Prime Brokerage
- Cryptocurrency
- MCP
- x402
- Agents
---
