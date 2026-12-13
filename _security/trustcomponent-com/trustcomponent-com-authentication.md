---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trustcomponent-com-vat-openapi-generated.yml
  format: yaml
  label: Trust VAT Checker API
  slug: vat-checker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustcomponent-com/openapi/_ae-authored/trustcomponent-com-vat-openapi-generated.yml
- filename: trustcomponent-com-monitoring-openapi-generated.yml
  format: yaml
  label: TrustComponent Monitoring API
  slug: trustmonitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustcomponent-com/openapi/_ae-authored/trustcomponent-com-monitoring-openapi-generated.yml
- filename: trustcomponent-com-analytics-openapi-generated.yml
  format: yaml
  label: TrustAnalytics API
  slug: trustanalytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trustcomponent-com/openapi/_ae-authored/trustcomponent-com-analytics-openapi-generated.yml
auth_types: []
description: Authentication is performed by providing an API key as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TrustComponent Authentication
name_suffix: Authentication
oauth_flows: []
overview: TrustComponent declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TrustComponent
provider_slug: trustcomponent-com
scheme_count: 1
schemes:
- evidence: 'Authorization: Bearer <your_api_key>'
  header: Authorization
  how_to_obtain: Generate an API key in the TrustComponent dashboard and use it as the Bearer token.
  location: header
  name: Bearer API Key
  type: http-bearer
slug: trustcomponent-com-authentication
source_filename: trustcomponent-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.trustcomponent.com/api/overview/
source_yaml: "generated: '2026-12-06'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.trustcomponent.com/api/overview/\nsources:\n- https://docs.trustcomponent.com/api/overview/\ndescription: Authentication is performed by providing an API key as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer API Key\n  evidence: 'Authorization: Bearer <your_api_key>'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API key in the TrustComponent dashboard and use it as the Bearer token.\nnote: No OAuth2, apiKey (in query), http-basic, jwt, hmac, mtls, or other authentication schemes are documented on the page.\ndocs: https://docs.trustcomponent.com/api/overview/\n"
source_yaml_url: https://artifacts.apis.io/trustcomponent-com/authentication/trustcomponent-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- VAT
- Validation
- EU
- CAPTCHA
- Monitoring
- Analytics
---
