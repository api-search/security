---
anonymous_access: false
api_key_in: []
api_specs:
- filename: serasystems-appointments-api-openapi.yml
  format: yaml
  label: Sera Systems Appointments API
  slug: serasystems-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-appointments-api-openapi.yml
- filename: serasystems-availability-api-openapi.yml
  format: yaml
  label: Sera Systems Availability API
  slug: serasystems-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-availability-api-openapi.yml
- filename: serasystems-calls-api-openapi.yml
  format: yaml
  label: Sera Systems Calls API
  slug: serasystems-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-calls-api-openapi.yml
- filename: serasystems-crew-members-api-openapi.yml
  format: yaml
  label: Sera Systems Crew members API
  slug: serasystems-crew-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-crew-members-api-openapi.yml
- filename: serasystems-customers-api-openapi.yml
  format: yaml
  label: Sera Systems Customers API
  slug: serasystems-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-customers-api-openapi.yml
- filename: serasystems-deletions-api-openapi.yml
  format: yaml
  label: Sera Systems Deletions API
  slug: serasystems-deletions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-deletions-api-openapi.yml
- filename: serasystems-departments-api-openapi.yml
  format: yaml
  label: Sera Systems Departments API
  slug: serasystems-departments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-departments-api-openapi.yml
- filename: serasystems-invoices-api-openapi.yml
  format: yaml
  label: Sera Systems Invoices API
  slug: serasystems-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-invoices-api-openapi.yml
- filename: serasystems-jobs-api-openapi.yml
  format: yaml
  label: Sera Systems Jobs API
  slug: serasystems-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-jobs-api-openapi.yml
- filename: serasystems-leads-api-openapi.yml
  format: yaml
  label: Sera Systems Leads API
  slug: serasystems-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-leads-api-openapi.yml
- filename: serasystems-membership-benefits-api-openapi.yml
  format: yaml
  label: Sera Systems Membership benefits API
  slug: serasystems-membership-benefits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-membership-benefits-api-openapi.yml
- filename: serasystems-membership-plans-api-openapi.yml
  format: yaml
  label: Sera Systems Membership plans API
  slug: serasystems-membership-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-membership-plans-api-openapi.yml
- filename: serasystems-memberships-api-openapi.yml
  format: yaml
  label: Sera Systems Memberships API
  slug: serasystems-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-memberships-api-openapi.yml
- filename: serasystems-opportunities-api-openapi.yml
  format: yaml
  label: Sera Systems Opportunities API
  slug: serasystems-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-opportunities-api-openapi.yml
- filename: serasystems-payments-api-openapi.yml
  format: yaml
  label: Sera Systems Payments API
  slug: serasystems-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-payments-api-openapi.yml
- filename: serasystems-quotes-api-openapi.yml
  format: yaml
  label: Sera Systems Quotes API
  slug: serasystems-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-quotes-api-openapi.yml
- filename: serasystems-service-categories-api-openapi.yml
  format: yaml
  label: Sera Systems Service categories API
  slug: serasystems-service-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-service-categories-api-openapi.yml
- filename: serasystems-tasks-api-openapi.yml
  format: yaml
  label: Sera Systems Tasks API
  slug: serasystems-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-tasks-api-openapi.yml
- filename: serasystems-technicians-api-openapi.yml
  format: yaml
  label: Sera Systems Technicians API
  slug: serasystems-technicians-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-technicians-api-openapi.yml
- filename: serasystems-warranty-plans-api-openapi.yml
  format: yaml
  label: Sera Systems Warranty plans API
  slug: serasystems-warranty-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/serasystems/openapi/serasystems-warranty-plans-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Sera Systems Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sera Systems secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Sera Systems
provider_slug: serasystems
scheme_count: 1
schemes:
- bearerFormat: sera_ik_
  description: 'An API key created on the API access page in Sera, sent as

    `Authorization: Bearer sera_ik_…`. Each endpoint needs the scope

    named in its description, or `all.read` for a read and `all.write`

    for a write, chosen when the key is created. Creating and updating

    technicians needs `staff.write`, which `work.write` doesn''t

    include.'
  header: 'Authorization: Bearer sera_ik_…'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/serasystems-openapi.yml
  - https://api.sera.tech/developers/authentication
  type: http
slug: serasystems-authentication
source_filename: serasystems-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.sera.tech/developers/authentication\ndocs: https://api.sera.tech/developers/authentication\nsummary:\n  types:\n  - http\n  style: Bearer API key (sera_ik_ prefix), per-key scopes\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: sera_ik_\n  header: 'Authorization: Bearer sera_ik_…'\n  description: |-\n    An API key created on the API access page in Sera, sent as\n    `Authorization: Bearer sera_ik_…`. Each endpoint needs the scope\n    named in its description, or `all.read` for a read and `all.write`\n    for a write, chosen when the key is created. Creating and updating\n    technicians needs `staff.write`, which `work.write` doesn't\n    include.\n  sources:\n  - openapi/serasystems-openapi.yml\n  - https://api.sera.tech/developers/authentication\nkey_management:\n  created_by: An admin of your company creates keys on the API access page in Sera (Marketplace › API access).\n  shown_once:\
  \ true\n  max_active_keys: 10\n  rotation: Roll next to the key on the API access page; the old key keeps working until you revoke it.\n  revocation: Revoking a key cuts it off at once. A revoked key gets 401 invalid_key and can’t be brought back.\n  scope_change: Change access next to the key; the key itself stays the same.\n  delegation_limit: An admin can give a key only access their own role in Sera already has. Super admins can grant any scope.\n  account_inactive: When the company's Sera account is suspended, trial ends, cancelled or moves to data access only, every key is revoked (401 invalid_key); requests in the moments before get 403 account_inactive.\n  zapier_keys: The Sera app on Zapier connects with its own key created under Marketplace › Zapier › Manage API Key (sera_ik_ prefix, work.read, sales.read, customer_data.write).\noauth: none documented\nerrors:\n- {status: 401, code: missing_key}\n- {status: 401, code: invalid_key}\n- {status: 403, code: insufficient_scope, note:\
  \ required_scope field names the narrowest scope that would allow the request}\n- {status: 403, code: account_inactive}\n"
source_yaml_url: https://artifacts.apis.io/serasystems/authentication/serasystems-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Field Service Management
- Contractors
- HVAC
- Plumbing
- Electrical
- Scheduling
- Home Services
- Software-as-a-Service
---
