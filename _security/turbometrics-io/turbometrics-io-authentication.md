---
anonymous_access: false
api_key_in: []
api_specs:
- filename: turbometrics-io-account-api-openapi.yml
  format: yaml
  label: Turbometrics Account API
  slug: turbometrics-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-account-api-openapi.yml
- filename: turbometrics-io-alerts-api-openapi.yml
  format: yaml
  label: Turbometrics Alerts API
  slug: turbometrics-io-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-alerts-api-openapi.yml
- filename: turbometrics-io-changes-api-openapi.yml
  format: yaml
  label: Turbometrics Changes API
  slug: turbometrics-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-changes-api-openapi.yml
- filename: turbometrics-io-domains-api-openapi.yml
  format: yaml
  label: Turbometrics Domains API
  slug: turbometrics-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-domains-api-openapi.yml
- filename: turbometrics-io-live-data-rum-api-openapi.yml
  format: yaml
  label: Turbometrics Live data (RUM) API
  slug: turbometrics-io-live-data-rum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-live-data-rum-api-openapi.yml
- filename: turbometrics-io-scans-api-openapi.yml
  format: yaml
  label: Turbometrics Scans API
  slug: turbometrics-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turbometrics-io/openapi/turbometrics-io-scans-api-openapi.yml
auth_types: []
description: Scan authentication for protected pages
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Turbometrics Authentication
name_suffix: Authentication
oauth_flows: []
overview: Turbometrics declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Turbometrics
provider_slug: turbometrics-io
scheme_count: 2
schemes:
- evidence: 'turbometrics sends this data as an Authorization: Basic … header with every scan request.'
  header: Authorization
  how_to_obtain: Provide username and password in the scan configuration or in the auth object of the REST API.
  location: header
  name: HTTP basic auth
  type: http-basic
- evidence: The header is transmitted exactly as you specify it.
  how_to_obtain: Specify the header name and value in the scan configuration or in the auth object of the REST API.
  location: header
  name: Custom HTTP header
  type: other
slug: turbometrics-io-authentication
source_filename: turbometrics-io-authentication.yml
source_heading: Authentication Profile
source_url: https://turbometrics.io/docs/scan-auth
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://turbometrics.io/docs/scan-auth\nsources:\n- https://turbometrics.io/docs/scan-auth\n- https://turbometrics.io/docs/api\n- https://turbometrics.io/docs/getting-started\n- https://turbometrics.io/docs/live-data-setup\ndescription: Scan authentication for protected pages\nschemes:\n- type: http-basic\n  name: HTTP basic auth\n  evidence: 'turbometrics sends this data as an Authorization: Basic … header with every scan request.'\n  location: header\n  header: Authorization\n  how_to_obtain: Provide username and password in the scan configuration or in the auth object of the REST API.\n- type: other\n  name: Custom HTTP header\n  evidence: The header is transmitted exactly as you specify it.\n  location: header\n  how_to_obtain: Specify the header name and value in the scan configuration or in the auth object of the REST API.\nnote: Only one authentication method per scan is\
  \ supported.\ndocs: https://turbometrics.io/docs/scan-auth\n"
source_yaml_url: https://artifacts.apis.io/turbometrics-io/authentication/turbometrics-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Performance
- Monitoring
- GDPR
- Analytics
---
