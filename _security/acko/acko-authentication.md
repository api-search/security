---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: acko-apis-api-openapi.yml
  format: yaml
  label: Acko APIs API
  slug: acko-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-apis-api-openapi.yml
- filename: acko-authentication-api-openapi.yml
  format: yaml
  label: Acko Authentication API
  slug: acko-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-authentication-api-openapi.yml
- filename: acko-create-claims-api-openapi.yml
  format: yaml
  label: Acko Create Claims API
  slug: acko-create-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-create-claims-api-openapi.yml
- filename: acko-credit-life-api-openapi.yml
  format: yaml
  label: Acko Credit Life API
  slug: acko-credit-life-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-credit-life-api-openapi.yml
- filename: acko-credit-life-proposal-api-openapi.yml
  format: yaml
  label: Acko Credit Life Proposal API
  slug: acko-credit-life-proposal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-credit-life-proposal-api-openapi.yml
- filename: acko-cyber-protection-api-openapi.yml
  format: yaml
  label: Acko Cyber Protection API
  slug: acko-cyber-protection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-cyber-protection-api-openapi.yml
- filename: acko-electronics-api-openapi.yml
  format: yaml
  label: Acko Electronics API
  slug: acko-electronics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-electronics-api-openapi.yml
- filename: acko-financial-api-openapi.yml
  format: yaml
  label: Acko Financial API
  slug: acko-financial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-financial-api-openapi.yml
- filename: acko-fire-api-openapi.yml
  format: yaml
  label: Acko Fire API
  slug: acko-fire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-fire-api-openapi.yml
- filename: acko-get-claims-api-openapi.yml
  format: yaml
  label: Acko Get Claims API
  slug: acko-get-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-get-claims-api-openapi.yml
- filename: acko-gig-api-openapi.yml
  format: yaml
  label: Acko GIG API
  slug: acko-gig-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-gig-api-openapi.yml
- filename: acko-health-api-openapi.yml
  format: yaml
  label: Acko Health API
  slug: acko-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-health-api-openapi.yml
- filename: acko-house-api-openapi.yml
  format: yaml
  label: Acko House API
  slug: acko-house-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-house-api-openapi.yml
- filename: acko-loan-shield-api-openapi.yml
  format: yaml
  label: Acko Loan Shield API
  slug: acko-loan-shield-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-loan-shield-api-openapi.yml
- filename: acko-non-financial-api-openapi.yml
  format: yaml
  label: Acko Non Financial API
  slug: acko-non-financial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-non-financial-api-openapi.yml
- filename: acko-policy-retrieval-api-openapi.yml
  format: yaml
  label: Acko Policy Retrieval API
  slug: acko-policy-retrieval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-policy-retrieval-api-openapi.yml
- filename: acko-trip-api-openapi.yml
  format: yaml
  label: Acko Trip API
  slug: acko-trip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acko/openapi/acko-trip-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Acko Authentication
name_suffix: Authentication
oauth_flows: []
overview: Acko secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Acko
provider_slug: acko
scheme_count: 2
schemes:
- in: header
  name: apiKey
  parameter: X-APISETU-APIKEY
  sources:
  - openapi/acko-apisetu-openapi-original.json
  type: apiKey
- in: header
  name: clientId
  parameter: X-APISETU-CLIENTID
  sources:
  - openapi/acko-apisetu-openapi-original.json
  type: apiKey
slug: acko-authentication
source_filename: acko-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-18'\nmethod: derived\nsource: openapi/acko-apisetu-openapi-original.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-APISETU-APIKEY\n  sources:\n  - openapi/acko-apisetu-openapi-original.json\n- name: clientId\n  type: apiKey\n  in: header\n  parameter: X-APISETU-CLIENTID\n  sources:\n  - openapi/acko-apisetu-openapi-original.json\n"
source_yaml_url: https://artifacts.apis.io/acko/authentication/acko-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Consumer
- Insurance
- Insurtech
- Financial Services
- Digital Insurance
- India
- Embedded Insurance
---
