---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: peppolstatus-com-access-points-api-openapi.yml
  format: yaml
  label: PeppolStatus Access Points API
  slug: peppolstatus-com-access-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppolstatus-com/openapi/peppolstatus-com-access-points-api-openapi.yml
- filename: peppolstatus-com-adoption-api-openapi.yml
  format: yaml
  label: PeppolStatus Adoption API
  slug: peppolstatus-com-adoption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppolstatus-com/openapi/peppolstatus-com-adoption-api-openapi.yml
- filename: peppolstatus-com-anomalies-api-openapi.yml
  format: yaml
  label: PeppolStatus Anomalies API
  slug: peppolstatus-com-anomalies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppolstatus-com/openapi/peppolstatus-com-anomalies-api-openapi.yml
- filename: peppolstatus-com-compliance-api-openapi.yml
  format: yaml
  label: PeppolStatus Compliance API
  slug: peppolstatus-com-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppolstatus-com/openapi/peppolstatus-com-compliance-api-openapi.yml
- filename: peppolstatus-com-doctypes-api-openapi.yml
  format: yaml
  label: PeppolStatus Doctypes API
  slug: peppolstatus-com-doctypes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppolstatus-com/openapi/peppolstatus-com-doctypes-api-openapi.yml
- filename: peppolstatus-com-events-api-openapi.yml
  format: yaml
  label: PeppolStatus Events API
  slug: peppolstatus-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppolstatus-com/openapi/peppolstatus-com-events-api-openapi.yml
- filename: peppolstatus-com-hosts-api-openapi.yml
  format: yaml
  label: PeppolStatus Hosts API
  slug: peppolstatus-com-hosts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppolstatus-com/openapi/peppolstatus-com-hosts-api-openapi.yml
- filename: peppolstatus-com-id-quality-api-openapi.yml
  format: yaml
  label: PeppolStatus ID Quality API
  slug: peppolstatus-com-id-quality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppolstatus-com/openapi/peppolstatus-com-id-quality-api-openapi.yml
- filename: peppolstatus-com-incidents-api-openapi.yml
  format: yaml
  label: PeppolStatus Incidents API
  slug: peppolstatus-com-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppolstatus-com/openapi/peppolstatus-com-incidents-api-openapi.yml
- filename: peppolstatus-com-meta-api-openapi.yml
  format: yaml
  label: PeppolStatus Meta API
  slug: peppolstatus-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppolstatus-com/openapi/peppolstatus-com-meta-api-openapi.yml
- filename: peppolstatus-com-network-api-openapi.yml
  format: yaml
  label: PeppolStatus Network API
  slug: peppolstatus-com-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppolstatus-com/openapi/peppolstatus-com-network-api-openapi.yml
- filename: peppolstatus-com-participants-api-openapi.yml
  format: yaml
  label: PeppolStatus Participants API
  slug: peppolstatus-com-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppolstatus-com/openapi/peppolstatus-com-participants-api-openapi.yml
- filename: peppolstatus-com-providers-api-openapi.yml
  format: yaml
  label: PeppolStatus Providers API
  slug: peppolstatus-com-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppolstatus-com/openapi/peppolstatus-com-providers-api-openapi.yml
- filename: peppolstatus-com-seats-api-openapi.yml
  format: yaml
  label: PeppolStatus Seats API
  slug: peppolstatus-com-seats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppolstatus-com/openapi/peppolstatus-com-seats-api-openapi.yml
- filename: peppolstatus-com-sml-api-openapi.yml
  format: yaml
  label: PeppolStatus SML API
  slug: peppolstatus-com-sml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppolstatus-com/openapi/peppolstatus-com-sml-api-openapi.yml
- filename: peppolstatus-com-smps-api-openapi.yml
  format: yaml
  label: PeppolStatus SMPs API
  slug: peppolstatus-com-smps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppolstatus-com/openapi/peppolstatus-com-smps-api-openapi.yml
- filename: peppolstatus-com-software-api-openapi.yml
  format: yaml
  label: PeppolStatus Software API
  slug: peppolstatus-com-software-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peppolstatus-com/openapi/peppolstatus-com-software-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: PeppolStatus Authentication
name_suffix: Authentication
oauth_flows: []
overview: PeppolStatus secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: PeppolStatus
provider_slug: peppolstatus-com
scheme_count: 2
schemes:
- description: 'Console-issued API key (pps_…), sent as `Authorization: Bearer <key>`.'
  name: bearerApiKey
  scheme: bearer
  sources:
  - openapi/peppolstatus-com-openapi.json
  type: http
- description: Console-issued API key (pps_…), sent as the `X-API-Key` header.
  in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/peppolstatus-com-openapi.json
  type: apiKey
slug: peppolstatus-com-authentication
source_filename: peppolstatus-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: derived\nsource: openapi/peppolstatus-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  description: 'Console-issued API key (pps_…), sent as `Authorization: Bearer <key>`.'\n  sources:\n  - openapi/peppolstatus-com-openapi.json\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Console-issued API key (pps_…), sent as the `X-API-Key` header.\n  sources:\n  - openapi/peppolstatus-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/peppolstatus-com/authentication/peppolstatus-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Peppol
- E-Invoicing
- Market Intelligence
- Europe
---
