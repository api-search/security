---
anonymous_access: false
api_key_in: []
api_specs:
- filename: phalangeai-com-agent-api-openapi.yml
  format: yaml
  label: Phalange Agent API
  slug: phalangeai-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-agent-api-openapi.yml
- filename: phalangeai-com-catalog-api-openapi.yml
  format: yaml
  label: Phalange Catalog API
  slug: phalangeai-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-catalog-api-openapi.yml
- filename: phalangeai-com-changes-api-openapi.yml
  format: yaml
  label: Phalange Changes API
  slug: phalangeai-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-changes-api-openapi.yml
- filename: phalangeai-com-cities-api-openapi.yml
  format: yaml
  label: Phalange Cities API
  slug: phalangeai-com-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-cities-api-openapi.yml
- filename: phalangeai-com-compliance-api-openapi.yml
  format: yaml
  label: Phalange Compliance API
  slug: phalangeai-com-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-compliance-api-openapi.yml
- filename: phalangeai-com-openapi-json-api-openapi.yml
  format: yaml
  label: Phalange Openapi.json API
  slug: phalangeai-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-openapi-json-api-openapi.yml
- filename: phalangeai-com-paid-api-openapi.yml
  format: yaml
  label: Phalange Paid API
  slug: phalangeai-com-paid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-paid-api-openapi.yml
- filename: phalangeai-com-risk-summary-api-openapi.yml
  format: yaml
  label: Phalange Risk Summary API
  slug: phalangeai-com-risk-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-risk-summary-api-openapi.yml
- filename: phalangeai-com-usage-api-openapi.yml
  format: yaml
  label: Phalange Usage API
  slug: phalangeai-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-usage-api-openapi.yml
- filename: phalangeai-com-venues-api-openapi.yml
  format: yaml
  label: Phalange Venues API
  slug: phalangeai-com-venues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/phalangeai-com/openapi/phalangeai-com-venues-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Phalange Authentication
name_suffix: Authentication
oauth_flows: []
overview: Phalange secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Phalange
provider_slug: phalangeai-com
scheme_count: 1
schemes:
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/phalangeai-com-api-openapi.json
  - openapi/phalangeai-com-eat-openapi.json
  type: http
slug: phalangeai-com-authentication
source_filename: phalangeai-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: derived\nsource: openapi/phalangeai-com-api-openapi.json, openapi/phalangeai-com-eat-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/phalangeai-com-api-openapi.json\n  - openapi/phalangeai-com-eat-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/phalangeai-com/authentication/phalangeai-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Public Records
- AI
- Data Intelligence
- Open Data
---
