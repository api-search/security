---
anonymous_access: false
api_key_in: []
api_specs:
- filename: soraban-advisors-api-openapi.yml
  format: yaml
  label: Soraban Advisors API
  slug: soraban-advisors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-advisors-api-openapi.yml
- filename: soraban-clients-api-openapi.yml
  format: yaml
  label: Soraban Clients API
  slug: soraban-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-clients-api-openapi.yml
- filename: soraban-documents-api-openapi.yml
  format: yaml
  label: Soraban Documents API
  slug: soraban-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-documents-api-openapi.yml
- filename: soraban-entities-api-openapi.yml
  format: yaml
  label: Soraban Entities API
  slug: soraban-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-entities-api-openapi.yml
- filename: soraban-entity-firm-roles-api-openapi.yml
  format: yaml
  label: Soraban Entity firm roles API
  slug: soraban-entity-firm-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-entity-firm-roles-api-openapi.yml
- filename: soraban-entity-tags-api-openapi.yml
  format: yaml
  label: Soraban Entity tags API
  slug: soraban-entity-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-entity-tags-api-openapi.yml
- filename: soraban-entity-users-api-openapi.yml
  format: yaml
  label: Soraban Entity users API
  slug: soraban-entity-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-entity-users-api-openapi.yml
- filename: soraban-firm-roles-api-openapi.yml
  format: yaml
  label: Soraban Firm roles API
  slug: soraban-firm-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-firm-roles-api-openapi.yml
- filename: soraban-questionnaires-api-openapi.yml
  format: yaml
  label: Soraban Questionnaires API
  slug: soraban-questionnaires-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-questionnaires-api-openapi.yml
- filename: soraban-tax-returns-api-openapi.yml
  format: yaml
  label: Soraban Tax returns API
  slug: soraban-tax-returns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-tax-returns-api-openapi.yml
- filename: soraban-webhooks-api-openapi.yml
  format: yaml
  label: Soraban Webhooks API
  slug: soraban-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soraban/openapi/soraban-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Soraban Authentication
name_suffix: Authentication
oauth_flows: []
overview: Soraban secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Soraban
provider_slug: soraban
scheme_count: 1
schemes:
- description: 'A firm API key, created under Settings -> API keys. Send it as `Authorization: Bearer sk_...`.'
  header: 'Authorization: Bearer sk_your_key_here'
  key_prefix: sk_
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/soraban-api-openapi.yml
  - openapi/soraban-private-api-openapi.yml
  - https://docs.soraban.com/reference/introduction
  type: http
slug: soraban-authentication
source_filename: soraban-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.soraban.com/reference/introduction\ndocs: https://docs.soraban.com/reference/introduction\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'A firm API key, created under Settings -> API keys. Send it as `Authorization:\n    Bearer sk_...`.'\n  key_prefix: sk_\n  header: 'Authorization: Bearer sk_your_key_here'\n  sources:\n  - openapi/soraban-api-openapi.yml\n  - openapi/soraban-private-api-openapi.yml\n  - https://docs.soraban.com/reference/introduction\nkey_management:\n  self_serve: true\n  where: Settings -> API keys (firm admins)\n  multiple_keys: true\n  shown_once: true\n  note: The full key is shown only once, when you create or rotate it; afterwards only the last four characters are displayed and a lost key must be rotated rather than recovered. last_used_at shows whether a key is still in service.\nkey_scopes:\n- scope: read_only\n  description:\
  \ Read endpoints, plus most writes\n- scope: write_enhanced\n  description: Everything, including the destructive operations\n  required_by:\n  - DELETE /clients/{id}\n  - POST /questionnaires/answer_question_public\n  - POST /tax_returns\n  - DELETE /tax_returns/{id}\nlegacy_keys:\n  description: Integrations built before self-serve keys authenticate with a single firm secret key. Those still work on most endpoints and are not scope-checked; the tax return endpoints only accept sk_ keys and a legacy key receives 401 there.\nunauthenticated_status: 403\nnote: An unauthenticated request returns 403, not 401. 401 appears only on the tax return endpoints when authenticating with a legacy firm secret key. Key scopes are API-key scopes, not OAuth scopes; the API documents no OAuth flow.\n"
source_yaml_url: https://artifacts.apis.io/soraban/authentication/soraban-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Tax
- Accounting
- Tax Preparation
- Workflow Automation
- Webhook
- Artificial Intelligence
- Document Management
- Fintech
---
