---
anonymous_access: false
api_key_in: []
api_specs:
- filename: securitytrails-assets-api-openapi.yml
  format: yaml
  label: SecurityTrails Assets API
  slug: securitytrails-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-assets-api-openapi.yml
- filename: securitytrails-company-api-openapi.yml
  format: yaml
  label: SecurityTrails Company API
  slug: securitytrails-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-company-api-openapi.yml
- filename: securitytrails-downloads-api-openapi.yml
  format: yaml
  label: SecurityTrails Downloads API
  slug: securitytrails-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-downloads-api-openapi.yml
- filename: securitytrails-exposures-api-openapi.yml
  format: yaml
  label: SecurityTrails Exposures API
  slug: securitytrails-exposures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-exposures-api-openapi.yml
- filename: securitytrails-project-api-openapi.yml
  format: yaml
  label: SecurityTrails Project API
  slug: securitytrails-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-project-api-openapi.yml
- filename: securitytrails-reports-api-openapi.yml
  format: yaml
  label: SecurityTrails Reports API
  slug: securitytrails-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-reports-api-openapi.yml
- filename: securitytrails-reports-async-api-openapi.yml
  format: yaml
  label: SecurityTrails Reports Async API
  slug: securitytrails-reports-async-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-reports-async-api-openapi.yml
- filename: securitytrails-rules-api-openapi.yml
  format: yaml
  label: SecurityTrails Rules API
  slug: securitytrails-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-rules-api-openapi.yml
- filename: securitytrails-signatures-api-openapi.yml
  format: yaml
  label: SecurityTrails Signatures API
  slug: securitytrails-signatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-signatures-api-openapi.yml
- filename: securitytrails-tagging-api-openapi.yml
  format: yaml
  label: SecurityTrails Tagging API
  slug: securitytrails-tagging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/securitytrails/openapi/securitytrails-tagging-api-openapi.yml
auth_types: []
description: Authentication schemes for SecurityTrails API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SecurityTrails Authentication
name_suffix: Authentication
oauth_flows: []
overview: SecurityTrails declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SecurityTrails
provider_slug: securitytrails
scheme_count: 2
schemes:
- evidence: To authenticate requests to the SecurityTrails API you will need to include the API key in an HTTP header named APIKEY.
  header: APIKEY
  how_to_obtain: You can find your API key in the SecurityTrails control panel.
  location: header
  name: APIKEY
  type: apiKey
- evidence: If for some reason you cannot include HTTP headers in the request you can also provide the API key as a query parameter.
  how_to_obtain: You can find your API key in the SecurityTrails control panel.
  location: query
  name: apikey
  type: apiKey
slug: securitytrails-authentication
source_filename: securitytrails-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.securitytrails.com/docs/authentication
source_yaml: "generated: '2026-12-19'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.securitytrails.com/docs/authentication\nsources:\n- https://docs.securitytrails.com/docs/authentication\n- https://docs.securitytrails.com/docs/re-generate-your-api-key\ndescription: Authentication schemes for SecurityTrails API\nschemes:\n- type: apiKey\n  name: APIKEY\n  evidence: To authenticate requests to the SecurityTrails API you will need to include the API key in an HTTP header named APIKEY.\n  location: header\n  header: APIKEY\n  how_to_obtain: You can find your API key in the SecurityTrails control panel.\n- type: apiKey\n  name: apikey\n  evidence: If for some reason you cannot include HTTP headers in the request you can also provide the API key as a query parameter.\n  location: query\n  how_to_obtain: You can find your API key in the SecurityTrails control panel.\ndocs: https://docs.securitytrails.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/securitytrails/authentication/securitytrails-authentication.yml
summary_line: 2 schemes
tags:
- Security
- Public APIs
- API
- Cyber Threat Intelligence
- Security Data
- Attack Surface Intelligence
- DNS
- WHOIS - Security - Public APIs
---
