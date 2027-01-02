---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vast-data-openapi-generated.yml
  format: yaml
  label: VAST Data API
  slug: vast-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vast-data/openapi/_ae-authored/vast-data-openapi-generated.yml
auth_types: []
description: Authentication schemes for VAST API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: VAST Data Authentication
name_suffix: Authentication
oauth_flows: []
overview: VAST Data declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: VAST Data
provider_slug: vast-data
scheme_count: 2
schemes:
- evidence: '"security": [ { "basicAuth": [] }, { "ApiToken": [] } ]'
  header: Authorization
  location: header
  name: basicAuth
  type: http-basic
- evidence: API tokens are tokens created by VMS that enable VMS users to securely authenticate REST API requests.
  name: ApiToken
  type: apiKey
slug: vast-data-authentication
source_filename: vast-data-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.vastdata.com/docs/vast-security-authentication-cve.md
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.vastdata.com/docs/vast-security-authentication-cve.md\nsources:\n- https://docs.vastdata.com/docs/vast-security-authentication-cve.md\n- https://docs.vastdata.com/docs/authentication-kb.md\n- https://docs.vastdata.com/api-5-5/apidocs/block-authentication-providers.md\n- https://docs.vastdata.com/api-5-5/apidocs/create-tls-ca-certificate-configuration-for-mtls-authentication.md\ndescription: Authentication schemes for VAST API\nschemes:\n- type: http-basic\n  name: basicAuth\n  evidence: '\"security\": [ { \"basicAuth\": [] }, { \"ApiToken\": [] } ]'\n  location: header\n  header: Authorization\n- type: apiKey\n  name: ApiToken\n  evidence: API tokens are tokens created by VMS that enable VMS users to securely authenticate REST API requests.\ndocs: https://docs.vastdata.com/docs/vast-security-authentication-cve.md\n"
source_yaml_url: https://artifacts.apis.io/vast-data/authentication/vast-data-authentication.yml
summary_line: 2 schemes
tags:
- AI Operating System
- Data Storage
- Database
- Cloud
- Enterprise AI
- High Performance Computing
- Developer Platform
---
