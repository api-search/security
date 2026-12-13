---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vladahealth-com-billing-api-openapi.yml
  format: yaml
  label: Vlada Health Billing API
  slug: vladahealth-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-billing-api-openapi.yml
- filename: vladahealth-com-employer-api-openapi.yml
  format: yaml
  label: Vlada Health Employer API
  slug: vladahealth-com-employer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-employer-api-openapi.yml
- filename: vladahealth-com-health-api-openapi.yml
  format: yaml
  label: Vlada Health Health API
  slug: vladahealth-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-health-api-openapi.yml
- filename: vladahealth-com-identity-api-openapi.yml
  format: yaml
  label: Vlada Health Identity API
  slug: vladahealth-com-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-identity-api-openapi.yml
- filename: vladahealth-com-plan-market-api-openapi.yml
  format: yaml
  label: Vlada Health Plan Market API
  slug: vladahealth-com-plan-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-plan-market-api-openapi.yml
- filename: vladahealth-com-plan-record-api-openapi.yml
  format: yaml
  label: Vlada Health Plan Record API
  slug: vladahealth-com-plan-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-plan-record-api-openapi.yml
- filename: vladahealth-com-price-proofs-api-openapi.yml
  format: yaml
  label: Vlada Health Price Proofs API
  slug: vladahealth-com-price-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-price-proofs-api-openapi.yml
- filename: vladahealth-com-proofs-api-openapi.yml
  format: yaml
  label: Vlada Health Proofs API
  slug: vladahealth-com-proofs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-proofs-api-openapi.yml
- filename: vladahealth-com-pulse-api-openapi.yml
  format: yaml
  label: Vlada Health Pulse API
  slug: vladahealth-com-pulse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-pulse-api-openapi.yml
- filename: vladahealth-com-tools-api-openapi.yml
  format: yaml
  label: Vlada Health Tools API
  slug: vladahealth-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-tools-api-openapi.yml
- filename: vladahealth-com-usage-api-openapi.yml
  format: yaml
  label: Vlada Health Usage API
  slug: vladahealth-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vladahealth-com/openapi/vladahealth-com-usage-api-openapi.yml
auth_types: []
description: Authentication schemes for Vlada Health API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vlada Health Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vlada Health declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vlada Health
provider_slug: vladahealth-com
scheme_count: 1
schemes:
- evidence: 'auth: Authorization: Bearer <key>'
  header: Authorization
  how_to_obtain: Get a key
  location: header
  name: Bearer
  type: http-bearer
slug: vladahealth-com-authentication
source_filename: vladahealth-com-authentication.yml
source_heading: Authentication Profile
source_url: https://api.vladahealth.com/v1/tools
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api.vladahealth.com/v1/tools\nsources:\n- https://api.vladahealth.com/v1/tools\n- https://www.vladahealth.com/tools/rest-quickstart\ndescription: Authentication schemes for Vlada Health API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'auth: Authorization: Bearer <key>'\n  location: header\n  header: Authorization\n  how_to_obtain: Get a key\ndocs: https://api.vladahealth.com/v1/tools\n"
source_yaml_url: https://artifacts.apis.io/vladahealth-com/authentication/vladahealth-com-authentication.yml
summary_line: 1 scheme
tags:
- Healthcare
- Data
- Medicare
- Analytics
---
