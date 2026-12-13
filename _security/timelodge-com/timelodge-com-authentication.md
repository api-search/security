---
anonymous_access: false
api_key_in: []
api_specs:
- filename: timelodge-com-approvals-api-openapi.yml
  format: yaml
  label: TimeLodge Approvals API
  slug: timelodge-com-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-approvals-api-openapi.yml
- filename: timelodge-com-clients-api-openapi.yml
  format: yaml
  label: TimeLodge Clients API
  slug: timelodge-com-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-clients-api-openapi.yml
- filename: timelodge-com-estimates-api-openapi.yml
  format: yaml
  label: TimeLodge Estimates API
  slug: timelodge-com-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-estimates-api-openapi.yml
- filename: timelodge-com-expenses-api-openapi.yml
  format: yaml
  label: TimeLodge Expenses API
  slug: timelodge-com-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-expenses-api-openapi.yml
- filename: timelodge-com-getting-started-api-openapi.yml
  format: yaml
  label: TimeLodge Getting started API
  slug: timelodge-com-getting-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-getting-started-api-openapi.yml
- filename: timelodge-com-invoices-api-openapi.yml
  format: yaml
  label: TimeLodge Invoices API
  slug: timelodge-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-invoices-api-openapi.yml
- filename: timelodge-com-payments-api-openapi.yml
  format: yaml
  label: TimeLodge Payments API
  slug: timelodge-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-payments-api-openapi.yml
- filename: timelodge-com-people-api-openapi.yml
  format: yaml
  label: TimeLodge People API
  slug: timelodge-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-people-api-openapi.yml
- filename: timelodge-com-projects-api-openapi.yml
  format: yaml
  label: TimeLodge Projects API
  slug: timelodge-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-projects-api-openapi.yml
- filename: timelodge-com-tasks-api-openapi.yml
  format: yaml
  label: TimeLodge Tasks API
  slug: timelodge-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-tasks-api-openapi.yml
- filename: timelodge-com-time-entries-api-openapi.yml
  format: yaml
  label: TimeLodge Time Entries API
  slug: timelodge-com-time-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/timelodge-com/openapi/timelodge-com-time-entries-api-openapi.yml
auth_types: []
description: TimeLodge uses service tokens as bearer tokens sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TimeLodge Authentication
name_suffix: Authentication
oauth_flows: []
overview: TimeLodge declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TimeLodge
provider_slug: timelodge-com
scheme_count: 1
schemes:
- evidence: 'The API returns 401: Check revocation, expiry, and bearer-token formatting.'
  header: Authorization
  how_to_obtain: Create a service token in the Account menu under API & webhooks, copy the secret once, and store it securely.
  location: header
  name: Service token
  type: http-bearer
slug: timelodge-com-authentication
source_filename: timelodge-com-authentication.yml
source_heading: Authentication Profile
source_url: https://timelodge.com/help/integrations/create-api-token
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://timelodge.com/help/integrations/create-api-token\nsources:\n- https://timelodge.com/help/integrations/create-api-token\n- https://timelodge.com/help/getting-started/create-account-and-workspace\ndescription: TimeLodge uses service tokens as bearer tokens sent in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Service token\n  evidence: 'The API returns 401: Check revocation, expiry, and bearer-token formatting.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a service token in the Account menu under API & webhooks, copy the secret once, and store it securely.\nnote: No other authentication schemes (apiKey, oauth2, http-basic, etc.) are documented on the provided pages.\ndocs: https://timelodge.com/help/integrations/create-api-token\n"
source_yaml_url: https://artifacts.apis.io/timelodge-com/authentication/timelodge-com-authentication.yml
summary_line: 1 scheme
tags:
- Time Tracking
- Invoicing
- Payments
- Freelancers
- Small Business
---
