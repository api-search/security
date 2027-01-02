---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hesiodholdings-com-compliance-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Compliance API
  slug: hesiodholdings-com-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-compliance-api-openapi.yml
- filename: hesiodholdings-com-coverage-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Coverage API
  slug: hesiodholdings-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-coverage-api-openapi.yml
- filename: hesiodholdings-com-datasets-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Datasets API
  slug: hesiodholdings-com-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-datasets-api-openapi.yml
- filename: hesiodholdings-com-documents-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Documents API
  slug: hesiodholdings-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-documents-api-openapi.yml
- filename: hesiodholdings-com-dot-bids-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Dot Bids API
  slug: hesiodholdings-com-dot-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-dot-bids-api-openapi.yml
- filename: hesiodholdings-com-dot-prices-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Dot Prices API
  slug: hesiodholdings-com-dot-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-dot-prices-api-openapi.yml
- filename: hesiodholdings-com-keys-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Keys API
  slug: hesiodholdings-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-keys-api-openapi.yml
- filename: hesiodholdings-com-lookup-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Lookup API
  slug: hesiodholdings-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-lookup-api-openapi.yml
- filename: hesiodholdings-com-nearby-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Nearby API
  slug: hesiodholdings-com-nearby-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-nearby-api-openapi.yml
- filename: hesiodholdings-com-search-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Search API
  slug: hesiodholdings-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-search-api-openapi.yml
- filename: hesiodholdings-com-series-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Series API
  slug: hesiodholdings-com-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-series-api-openapi.yml
- filename: hesiodholdings-com-summary-api-openapi.yml
  format: yaml
  label: Hesiod Holdings Summary API
  slug: hesiodholdings-com-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hesiodholdings-com/openapi/hesiodholdings-com-summary-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Hesiod Holdings Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hesiod Holdings secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Hesiod Holdings
provider_slug: hesiodholdings-com
scheme_count: 1
schemes:
- description: Optional free key from POST /v1/keys
  name: key
  scheme: bearer
  sources:
  - openapi/hesiodholdings-com-openapi.json
  type: http
slug: hesiodholdings-com-authentication
source_filename: hesiodholdings-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-29'\nmethod: derived\nsource: openapi/hesiodholdings-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: key\n  type: http\n  scheme: bearer\n  description: Optional free key from POST /v1/keys\n  sources:\n  - openapi/hesiodholdings-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/hesiodholdings-com/authentication/hesiodholdings-com-authentication.yml
summary_line: http · 1 scheme
tags:
- AI
- Construction
- Engineering
- Infrastructure
- Data
---
