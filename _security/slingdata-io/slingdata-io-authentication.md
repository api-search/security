---
anonymous_access: false
api_key_in: []
api_specs:
- filename: slingdata-io-openapi-generated.yml
  format: yaml
  label: Sling API
  slug: slingdata-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slingdata-io/openapi/_ae-authored/slingdata-io-openapi-generated.yml
auth_types: []
description: Authentication methods supported by Sling API specifications
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Sling Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sling declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Sling
provider_slug: slingdata-io
scheme_count: 2
schemes:
- evidence: 'For APIs that require headers for authentication (e.g., API keys, bearer tokens): ```yaml authentication: type: "static" headers: Authorization: "Bearer {secrets.api_token}" ```'
  header: Authorization
  location: header
  name: static
  type: apiKey
- evidence: 'Basic Auth ```yaml authentication: type: "basic" username: "{secrets.username}" password: "{secrets.password}" ```'
  header: Authorization
  location: header
  name: basic
  type: http-basic
slug: slingdata-io-authentication
source_filename: slingdata-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.slingdata.io/concepts/api-specs/authentication.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.slingdata.io/concepts/api-specs/authentication.md\nsources:\n- https://docs.slingdata.io/concepts/api-specs/authentication.md\n- https://docs.slingdata.io/sling-cli/getting-started.md\ndescription: Authentication methods supported by Sling API specifications\nschemes:\n- type: apiKey\n  name: static\n  evidence: 'For APIs that require headers for authentication (e.g., API keys, bearer tokens): ```yaml authentication: type: \"static\" headers:\n    Authorization: \"Bearer {secrets.api_token}\" ```'\n  location: header\n  header: Authorization\n- type: http-basic\n  name: basic\n  evidence: 'Basic Auth ```yaml authentication: type: \"basic\" username: \"{secrets.username}\" password: \"{secrets.password}\" ```'\n  location: header\n  header: Authorization\ndocs: https://docs.slingdata.io/concepts/api-specs/authentication.md\nnote: 4 extracted row(s) were dropped because\
  \ their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/slingdata-io/authentication/slingdata-io-authentication.yml
summary_line: 2 schemes
tags:
- Data Integration
- ELT
- Data Replication
- Data Pipeline
- Cloud Storage
- API Extraction
---
