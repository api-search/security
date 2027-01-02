---
anonymous_access: false
api_key_in: []
api_specs:
- filename: checkdomainrating-com-v1-openapi.json
  format: json
  label: checkdomainrating.com data API V1 API
  slug: checkdomainrating-com-data-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkdomainrating-com/openapi/_original/checkdomainrating-com-v1-openapi.json
auth_types: []
description: Authentication is performed by generating an API key on the account page and sending it as a bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: CheckDomainRating.com Authentication
name_suffix: Authentication
oauth_flows: []
overview: CheckDomainRating.com declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: CheckDomainRating.com
provider_slug: checkdomainrating-com
scheme_count: 1
schemes:
- evidence: Generate a key on your account page and send it as a bearer token.
  header: Authorization
  how_to_obtain: Create a free API key on the account page; the key is shown once after creation.
  location: header
  name: Bearer token
  type: http-bearer
slug: checkdomainrating-com-authentication
source_filename: checkdomainrating-com-authentication.yml
source_heading: Authentication Profile
source_url: https://checkdomainrating.com/en/domain-rating-api
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://checkdomainrating.com/en/domain-rating-api\nsources:\n- https://checkdomainrating.com/en/domain-rating-api\ndescription: Authentication is performed by generating an API key on the account page and sending it as a bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: Generate a key on your account page and send it as a bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a free API key on the account page; the key is shown once after creation.\ndocs: https://checkdomainrating.com/en/domain-rating-api\n"
source_yaml_url: https://artifacts.apis.io/checkdomainrating-com/authentication/checkdomainrating-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- SEO
- Domain Rating
- Data
---
