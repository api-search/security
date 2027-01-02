---
anonymous_access: false
api_key_in: []
api_specs:
- filename: one-click-contractor-openapi-generated.yml
  format: yaml
  label: One Click Contractor Zapier API
  slug: one-click-contractor-zapier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-click-contractor/openapi/_ae-authored/one-click-contractor-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: One Click Contractor Authentication
name_suffix: Authentication
oauth_flows: []
overview: One Click Contractor declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: One Click Contractor
provider_slug: one-click-contractor
scheme_count: 3
schemes:
- applies_to: Zapier API trigger endpoints (estimate_sample_data, job_sample_data, org_sample_data)
  docs: https://occ.readme.io/reference/zapier-api-documentation
  header: X-AUTH-TOKEN
  in: header
  name: X-AUTH-TOKEN
  obtained_by: GET /integrations/zapier/auth with the OCC user email and password returns authorized, user and auth_token; POST /integrations/zapier/validate checks a token.
  type: apiKey
- applies_to: POST /integrations/zapier/subscribe and /unsubscribe carry auth_token in the JSON payload
  docs: https://occ.readme.io/reference/zapier-api-documentation
  in: body
  name: auth_token (body)
  type: apiKey
- applies_to: OCC webhook deliveries to the customer endpoint; "No Authentication" is the other option
  direction: outbound
  docs: https://occ.readme.io/reference/webhook-documentation
  name: Webhook Basic authentication
  scheme: basic
  type: http
slug: one-click-contractor-authentication
source_filename: one-click-contractor-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://occ.readme.io/reference/zapier-api-documentation\n- https://occ.readme.io/reference/webhook-documentation\ndocs: https://occ.readme.io/reference/zapier-api-documentation\nschemes:\n- name: X-AUTH-TOKEN\n  type: apiKey\n  in: header\n  header: X-AUTH-TOKEN\n  applies_to: Zapier API trigger endpoints (estimate_sample_data, job_sample_data, org_sample_data)\n  obtained_by: GET /integrations/zapier/auth with the OCC user email and password returns authorized, user and auth_token; POST /integrations/zapier/validate checks a token.\n  docs: https://occ.readme.io/reference/zapier-api-documentation\n- name: auth_token (body)\n  type: apiKey\n  in: body\n  applies_to: POST /integrations/zapier/subscribe and /unsubscribe carry auth_token in the JSON payload\n  docs: https://occ.readme.io/reference/zapier-api-documentation\n- name: Webhook Basic authentication\n  type: http\n  scheme: basic\n  direction: outbound\n  applies_to:\
  \ OCC webhook deliveries to the customer endpoint; \"No Authentication\" is the other option\n  docs: https://occ.readme.io/reference/webhook-documentation\nnote: Credentials are an OCC user account (Org Admin per the Zapier help article); there is no public developer signup or OAuth flow documented.\n"
source_yaml_url: https://artifacts.apis.io/one-click-contractor/authentication/one-click-contractor-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Construction
- Home Improvement
- Estimating
- Contractors
- Webhook
- Financing
- Proposals
---
