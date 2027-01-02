---
anonymous_access: false
api_key_in: []
api_specs:
- filename: delivrie-io-ai-writing-api-openapi.yml
  format: yaml
  label: Delivrie AI writing API
  slug: delivrie-io-ai-writing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-ai-writing-api-openapi.yml
- filename: delivrie-io-api-keys-api-openapi.yml
  format: yaml
  label: Delivrie API keys API
  slug: delivrie-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-api-keys-api-openapi.yml
- filename: delivrie-io-automations-api-openapi.yml
  format: yaml
  label: Delivrie Automations API
  slug: delivrie-io-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-automations-api-openapi.yml
- filename: delivrie-io-broadcasts-api-openapi.yml
  format: yaml
  label: Delivrie Broadcasts API
  slug: delivrie-io-broadcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-broadcasts-api-openapi.yml
- filename: delivrie-io-contacts-api-openapi.yml
  format: yaml
  label: Delivrie Contacts API
  slug: delivrie-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-contacts-api-openapi.yml
- filename: delivrie-io-domains-api-openapi.yml
  format: yaml
  label: Delivrie Domains API
  slug: delivrie-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-domains-api-openapi.yml
- filename: delivrie-io-emails-api-openapi.yml
  format: yaml
  label: Delivrie Emails API
  slug: delivrie-io-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-emails-api-openapi.yml
- filename: delivrie-io-events-api-openapi.yml
  format: yaml
  label: Delivrie Events API
  slug: delivrie-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-events-api-openapi.yml
- filename: delivrie-io-inbox-api-openapi.yml
  format: yaml
  label: Delivrie Inbox API
  slug: delivrie-io-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-inbox-api-openapi.yml
- filename: delivrie-io-metrics-logs-api-openapi.yml
  format: yaml
  label: Delivrie Metrics & logs API
  slug: delivrie-io-metrics-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-metrics-logs-api-openapi.yml
- filename: delivrie-io-pods-api-openapi.yml
  format: yaml
  label: Delivrie Pods API
  slug: delivrie-io-pods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-pods-api-openapi.yml
- filename: delivrie-io-suppressions-api-openapi.yml
  format: yaml
  label: Delivrie Suppressions API
  slug: delivrie-io-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-suppressions-api-openapi.yml
- filename: delivrie-io-templates-api-openapi.yml
  format: yaml
  label: Delivrie Templates API
  slug: delivrie-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-templates-api-openapi.yml
- filename: delivrie-io-webhooks-api-openapi.yml
  format: yaml
  label: Delivrie Webhooks API
  slug: delivrie-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-webhooks-api-openapi.yml
- filename: delivrie-io-subaccounts-api-openapi.yml
  format: yaml
  label: Delivrie Subaccounts API
  slug: delivrie-io-subaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-subaccounts-api-openapi.yml
auth_types: []
description: Authentication schemes for Delivrie API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Delivrie Authentication
name_suffix: Authentication
oauth_flows: []
overview: Delivrie declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Delivrie
provider_slug: delivrie-io
scheme_count: 1
schemes:
- evidence: 'Every API request needs a key in the `Authorization` header:'
  header: Authorization
  location: header
  name: API key
  type: apiKey
slug: delivrie-io-authentication
source_filename: delivrie-io-authentication.yml
source_heading: Authentication Profile
source_url: https://delivrie.io/docs/api-keys.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://delivrie.io/docs/api-keys.md\nsources:\n- https://delivrie.io/docs/api-keys.md\n- https://delivrie.io/docs/api/create-api-key.md\n- https://delivrie.io/docs/api/list-api-keys.md\n- https://delivrie.io/docs/api/delete-api-key.md\ndescription: Authentication schemes for Delivrie API\nschemes:\n- type: apiKey\n  name: API key\n  evidence: 'Every API request needs a key in the `Authorization` header:'\n  location: header\n  header: Authorization\nnote: OAuth sign‑in is mentioned for assistants but no token or authorize URLs, flows, or scopes are provided on the pages.\ndocs: https://delivrie.io/docs/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/delivrie-io/authentication/delivrie-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Email
- Transactional Email
- Email Marketing
- AI Agents
- MCP
- Inbox
- Webhook
- Developer Tools
- SMTP
---
