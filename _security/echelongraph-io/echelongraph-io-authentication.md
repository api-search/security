---
anonymous_access: true
api_key_in: []
api_specs:
- filename: echelongraph-io-openapi.yml
  format: yaml
  label: EchelonGraph public CVE API
  slug: echelongraph-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echelongraph-io/openapi/echelongraph-io-openapi.yml
auth_types: []
description: 'The public CVE API (app.echelongraph.io/api/v1/public) is keyless: the contract declares no securitySchemes and states "No account, no key, no token: no request needs authentication". The hosted MCP server also answered initialize and tools/list with no credentials (2026-12-07).'
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: EchelonGraph Authentication
name_suffix: Authentication
oauth_flows: []
overview: EchelonGraph declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: EchelonGraph
provider_slug: echelongraph-io
scheme_count: 1
schemes:
- applies_to: EchelonGraph public CVE API
  evidence: 'No account, no key, no token: no request needs authentication, and no operation here declares a security requirement.'
  name: Keyless
  type: none
slug: echelongraph-io-authentication
source_filename: echelongraph-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: searched\nsource: https://app.echelongraph.io/api/v1/public/openapi.json\nname: EchelonGraph authentication\ndescription: 'The public CVE API (app.echelongraph.io/api/v1/public) is keyless: the contract declares no securitySchemes and states \"No account, no key, no token: no request needs authentication\". The hosted MCP server also answered initialize and tools/list with no credentials (2026-12-07).'\nschemes:\n- type: none\n  name: Keyless\n  evidence: 'No account, no key, no token: no request needs authentication, and no operation here declares a security requirement.'\n  applies_to: EchelonGraph public CVE API\nnote: An earlier pass recorded a bearer-token scheme read from echelongraph.io/docs/api-reference; that page describes the logged-in EchelonGraph platform, not this public API, and it is not part of the published contract.\n"
source_yaml_url: https://artifacts.apis.io/echelongraph-io/authentication/echelongraph-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Cloud
- Security
- Compliance
- Monitoring
---
