---
anonymous_access: false
api_key_in: []
api_specs:
- filename: qorpiq-com-account-api-openapi.yml
  format: yaml
  label: QorpIQ Account API
  slug: qorpiq-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qorpiq-com/openapi/qorpiq-com-account-api-openapi.yml
- filename: qorpiq-com-bulk-api-openapi.yml
  format: yaml
  label: QorpIQ Bulk API
  slug: qorpiq-com-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qorpiq-com/openapi/qorpiq-com-bulk-api-openapi.yml
- filename: qorpiq-com-directors-api-openapi.yml
  format: yaml
  label: QorpIQ Directors API
  slug: qorpiq-com-directors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qorpiq-com/openapi/qorpiq-com-directors-api-openapi.yml
- filename: qorpiq-com-due-diligence-api-openapi.yml
  format: yaml
  label: QorpIQ Due Diligence API
  slug: qorpiq-com-due-diligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qorpiq-com/openapi/qorpiq-com-due-diligence-api-openapi.yml
- filename: qorpiq-com-filings-api-openapi.yml
  format: yaml
  label: QorpIQ Filings API
  slug: qorpiq-com-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qorpiq-com/openapi/qorpiq-com-filings-api-openapi.yml
- filename: qorpiq-com-lookup-api-openapi.yml
  format: yaml
  label: QorpIQ Lookup API
  slug: qorpiq-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qorpiq-com/openapi/qorpiq-com-lookup-api-openapi.yml
- filename: qorpiq-com-more-api-openapi.yml
  format: yaml
  label: QorpIQ More API
  slug: qorpiq-com-more-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qorpiq-com/openapi/qorpiq-com-more-api-openapi.yml
- filename: qorpiq-com-tax-ids-api-openapi.yml
  format: yaml
  label: QorpIQ Tax IDs API
  slug: qorpiq-com-tax-ids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qorpiq-com/openapi/qorpiq-com-tax-ids-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: QorpIQ Authentication
name_suffix: Authentication
oauth_flows: []
overview: QorpIQ declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: QorpIQ
provider_slug: qorpiq-com
scheme_count: 1
schemes:
- evidence: Every request needs your API key in the x-api-key header.
  header: x-api-key
  how_to_obtain: Email sales@qorpiq.com with your company name and what you want to check. Keys look like qpk_live_... and are shown once.
  location: header
  name: API Key
  type: apiKey
slug: qorpiq-com-authentication
source_filename: qorpiq-com-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.qorpiq.com/docs/authentication/
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.qorpiq.com/docs/authentication/\nsources:\n- https://developers.qorpiq.com/docs/authentication/\n- https://developers.qorpiq.com/docs/getting-started/\ndescription: Authentication\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Every request needs your API key in the x-api-key header.\n  location: header\n  header: x-api-key\n  how_to_obtain: Email sales@qorpiq.com with your company name and what you want to check. Keys look like qpk_live_... and are shown once.\nnote: No other authentication schemes (OAuth, HTTP, etc.) are documented.\ndocs: https://developers.qorpiq.com/docs/authentication/\n"
source_yaml_url: https://artifacts.apis.io/qorpiq-com/authentication/qorpiq-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
---
