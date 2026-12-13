---
anonymous_access: false
api_key_in: []
api_specs:
- filename: descriptorapi-com-reference-api-openapi.yml
  format: yaml
  label: DescriptorAPI Reference API
  slug: descriptorapi-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descriptorapi-com/openapi/descriptorapi-com-reference-api-openapi.yml
- filename: descriptorapi-com-enrichment-api-openapi.yml
  format: yaml
  label: DescriptorAPI Enrichment API
  slug: descriptorapi-com-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/descriptorapi-com/openapi/descriptorapi-com-enrichment-api-openapi.yml
auth_types: []
description: Authentication schemes for DescriptorAPI
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: DescriptorAPI Authentication
name_suffix: Authentication
oauth_flows: []
overview: DescriptorAPI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: DescriptorAPI
provider_slug: descriptorapi-com
scheme_count: 2
schemes:
- evidence: 'Send it in the Authorization header as a bearer token: Copy Authorization: Bearer dk_live_…'
  header: Authorization
  how_to_obtain: Create a free account and copy your key from the dashboard. Keys start with dk_live_ and are shown once.
  location: header
  name: Authorization
  type: http-bearer
- evidence: 'If your HTTP client makes custom authorization headers awkward, the X-API-Key header works too: Copy X-API-Key: dk_live_…'
  header: X-API-Key
  how_to_obtain: Create a free account and copy your key from the dashboard. Keys start with dk_live_ and are shown once.
  location: header
  name: X-API-Key
  type: apiKey
slug: descriptorapi-com-authentication
source_filename: descriptorapi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://descriptorapi.com/docs/authentication
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://descriptorapi.com/docs/authentication\nsources:\n- https://descriptorapi.com/docs/authentication\n- https://descriptorapi.com/docs\ndescription: Authentication schemes for DescriptorAPI\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'Send it in the Authorization header as a bearer token: Copy Authorization: Bearer dk_live_…'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a free account and copy your key from the dashboard. Keys start with dk_live_ and are shown once.\n- type: apiKey\n  name: X-API-Key\n  evidence: 'If your HTTP client makes custom authorization headers awkward, the X-API-Key header works too: Copy X-API-Key: dk_live_…'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create a free account and copy your key from the dashboard. Keys start with dk_live_ and are shown once.\ndocs: https://descriptorapi.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/descriptorapi-com/authentication/descriptorapi-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Merchant Enrichment
- Payments
- Data Enrichment
- Financial Services
---
