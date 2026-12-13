---
anonymous_access: false
api_key_in: []
api_specs:
- filename: life-sciences-stats-api-openapi.yml
  format: yaml
  label: Life Sciences Stats API
  slug: life-sciences-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/life-sciences/openapi/life-sciences-stats-api-openapi.yml
- filename: life-sciences-studies-api-openapi.yml
  format: yaml
  label: Life Sciences Studies API
  slug: life-sciences-studies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/life-sciences/openapi/life-sciences-studies-api-openapi.yml
- filename: life-sciences-version-api-openapi.yml
  format: yaml
  label: Life Sciences Version API
  slug: life-sciences-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/life-sciences/openapi/life-sciences-version-api-openapi.yml
auth_types: []
description: Authentication schemes extracted from the provided documentation pages.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Life Sciences Authentication
name_suffix: Authentication
oauth_flows: []
overview: Life Sciences declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Life Sciences
provider_slug: life-sciences
scheme_count: 2
schemes:
- evidence: 'You can pass the JWT that you create as header in your API requests by doing either of the following: * A custom header: `ts-auth-token`'
  header: ts-auth-token
  how_to_obtain: Use the personal token from your My Account page (configurable up to 24 hours) or generate a Service User token.
  location: header
  name: ts-auth-token
  type: apiKey
- evidence: A standard `Authorization` header, as a bearer token (for example, `Authorization Bearer [token]`)
  header: Authorization
  how_to_obtain: Use the personal token from your My Account page (configurable up to 24 hours) or generate a Service User token.
  location: header
  name: Authorization
  type: http-bearer
slug: life-sciences-authentication
source_filename: life-sciences-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.tetrascience.com/reference/authentication.md
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.tetrascience.com/reference/authentication.md\nsources:\n- https://developers.tetrascience.com/reference/authentication.md\n- https://docs.benchling.com/docs/api/benchling-api/authentication/get-token\n- https://developers.tetrascience.com/docs/rotate-service-user-and-sql-jwt-tokens.md\n- https://developers.tetrascience.com/docs/rotate-data-app-credentials.md\ndescription: Authentication schemes extracted from the provided documentation pages.\nschemes:\n- type: apiKey\n  name: ts-auth-token\n  evidence: 'You can pass the JWT that you create as header in your API requests by doing either of the following: * A custom header: `ts-auth-token`'\n  location: header\n  header: ts-auth-token\n  how_to_obtain: Use the personal token from your My Account page (configurable up to 24 hours) or generate a Service User token.\n- type: http-bearer\n  name: Authorization\n  evidence:\
  \ A standard `Authorization` header, as a bearer token (for example, `Authorization Bearer [token]`)\n  location: header\n  header: Authorization\n  how_to_obtain: Use the personal token from your My Account page (configurable up to 24 hours) or generate a Service User token.\ndocs: https://developers.tetrascience.com/reference/authentication.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/life-sciences/authentication/life-sciences-authentication.yml
summary_line: 2 schemes
tags:
- Life Sciences
- Biotechnology
- Pharma
- Healthcare
- Clinical Trials
- Drug Information
- Genomics
- Bioinformatics
- Electronic Health Records
- FHIR
- Lab Informatics
---
