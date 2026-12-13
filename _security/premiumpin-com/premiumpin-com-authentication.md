---
anonymous_access: false
api_key_in: []
api_specs:
- filename: premiumpin-com-keys-api-openapi.yml
  format: yaml
  label: PremiumPin Keys API
  slug: premiumpin-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premiumpin-com/openapi/premiumpin-com-keys-api-openapi.yml
- filename: premiumpin-com-meta-api-openapi.yml
  format: yaml
  label: PremiumPin Meta API
  slug: premiumpin-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premiumpin-com/openapi/premiumpin-com-meta-api-openapi.yml
- filename: premiumpin-com-query-api-openapi.yml
  format: yaml
  label: PremiumPin Query API
  slug: premiumpin-com-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/premiumpin-com/openapi/premiumpin-com-query-api-openapi.yml
auth_types: []
description: Authentication schemes for PremiumPin API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PremiumPin Authentication
name_suffix: Authentication
oauth_flows: []
overview: PremiumPin declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PremiumPin
provider_slug: premiumpin-com
scheme_count: 1
schemes:
- evidence: Create a key after checkout, keep it private, check the county, then send one bounded query as an Authorization Bearer header.
  header: Authorization
  how_to_obtain: Create a key after checkout
  location: header
  name: Bearer
  type: http-bearer
slug: premiumpin-com-authentication
source_filename: premiumpin-com-authentication.yml
source_heading: Authentication Profile
source_url: https://premiumpin.com/developers/quickstart/#main
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://premiumpin.com/developers/quickstart/#main\nsources:\n- https://premiumpin.com/developers/quickstart/#main\n- https://premiumpin.com/developers/quickstart\ndescription: Authentication schemes for PremiumPin API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Create a key after checkout, keep it private, check the county, then send one bounded query as an Authorization Bearer header.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key after checkout\ndocs: https://premiumpin.com/developers/quickstart/#main\n"
source_yaml_url: https://artifacts.apis.io/premiumpin-com/authentication/premiumpin-com-authentication.yml
summary_line: 1 scheme
tags:
- Property Data
- AI Integration
- Real Estate
- Software-as-a-Service
- Government Records
---
