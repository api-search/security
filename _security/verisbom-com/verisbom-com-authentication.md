---
anonymous_access: true
api_key_in: []
api_specs:
- filename: verisbom-com-analyze-api-openapi.yml
  format: yaml
  label: VeriSBOM Analyze API
  slug: verisbom-com-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisbom-com/openapi/verisbom-com-analyze-api-openapi.yml
- filename: verisbom-com-badge-api-openapi.yml
  format: yaml
  label: VeriSBOM Badge API
  slug: verisbom-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisbom-com/openapi/verisbom-com-badge-api-openapi.yml
- filename: verisbom-com-check-api-openapi.yml
  format: yaml
  label: VeriSBOM Check API
  slug: verisbom-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisbom-com/openapi/verisbom-com-check-api-openapi.yml
- filename: verisbom-com-passes-api-openapi.yml
  format: yaml
  label: VeriSBOM Passes API
  slug: verisbom-com-passes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verisbom-com/openapi/verisbom-com-passes-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: VeriSBOM Authentication
name_suffix: Authentication
oauth_flows: []
overview: VeriSBOM declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: VeriSBOM
provider_slug: verisbom-com
scheme_count: 1
schemes:
- description: 'Public API is keyless. llms.txt: "Keyless Public API (CORS `*`, Zero Auth Required)" and "run live checks without an API key". The OpenAPI declares no securitySchemes.'
  type: none
slug: verisbom-com-authentication
source_filename: verisbom-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://verisbom.com/llms.txt\ndocs: https://verisbom.com/llms.txt\nschemes:\n- type: none\n  description: 'Public API is keyless. llms.txt: \"Keyless Public API (CORS `*`, Zero Auth Required)\" and \"run live checks without an API key\". The OpenAPI declares no securitySchemes.'\ncors: 'access-control-allow-origin: * (observed on GET /api/check?sample=cra-clean, 2026-12-24)'\nnote: Paid tiers are billed through Polar.sh; no API key or OAuth scheme for paid features is documented.\n"
source_yaml_url: https://artifacts.apis.io/verisbom-com/authentication/verisbom-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- SBOM
- Software Supply Chain Security
- EU Cyber Resilience Act
- Vulnerability Management
- License Compliance
- CycloneDX
- SPDX
- Compliance
---
