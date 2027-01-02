---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scaledlegal-io-account-api-openapi.yml
  format: yaml
  label: Atticus by Scaled Legal Account API
  slug: scaledlegal-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledlegal-io/openapi/scaledlegal-io-account-api-openapi.yml
- filename: scaledlegal-io-billing-api-openapi.yml
  format: yaml
  label: Atticus by Scaled Legal Billing API
  slug: scaledlegal-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledlegal-io/openapi/scaledlegal-io-billing-api-openapi.yml
- filename: scaledlegal-io-deadlines-api-openapi.yml
  format: yaml
  label: Atticus by Scaled Legal Deadlines API
  slug: scaledlegal-io-deadlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledlegal-io/openapi/scaledlegal-io-deadlines-api-openapi.yml
- filename: scaledlegal-io-entries-api-openapi.yml
  format: yaml
  label: Atticus by Scaled Legal Entries API
  slug: scaledlegal-io-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledlegal-io/openapi/scaledlegal-io-entries-api-openapi.yml
- filename: scaledlegal-io-feedback-api-openapi.yml
  format: yaml
  label: Atticus by Scaled Legal Feedback API
  slug: scaledlegal-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledlegal-io/openapi/scaledlegal-io-feedback-api-openapi.yml
- filename: scaledlegal-io-litigators-api-openapi.yml
  format: yaml
  label: Atticus by Scaled Legal Litigators API
  slug: scaledlegal-io-litigators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledlegal-io/openapi/scaledlegal-io-litigators-api-openapi.yml
- filename: scaledlegal-io-practitioner-notes-api-openapi.yml
  format: yaml
  label: Atticus by Scaled Legal Practitioner Notes API
  slug: scaledlegal-io-practitioner-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledlegal-io/openapi/scaledlegal-io-practitioner-notes-api-openapi.yml
- filename: scaledlegal-io-search-api-openapi.yml
  format: yaml
  label: Atticus by Scaled Legal Search API
  slug: scaledlegal-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledlegal-io/openapi/scaledlegal-io-search-api-openapi.yml
- filename: scaledlegal-io-watches-api-openapi.yml
  format: yaml
  label: Atticus by Scaled Legal Watches API
  slug: scaledlegal-io-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scaledlegal-io/openapi/scaledlegal-io-watches-api-openapi.yml
auth_types: []
description: Atticus API uses a bearer token obtained via the signup endpoint.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Atticus by Scaled Legal Authentication
name_suffix: Authentication
oauth_flows: []
overview: Atticus by Scaled Legal declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Atticus by Scaled Legal
provider_slug: scaledlegal-io
scheme_count: 1
schemes:
- evidence: 'Auth: header `Authorization: Bearer <key>`'
  header: Authorization
  how_to_obtain: Call POST https://scaledlegal.io/atticus/api/v1/keys with required consent fields; the response includes the key to use as the bearer token.
  location: header
  name: Bearer
  type: http-bearer
slug: scaledlegal-io-authentication
source_filename: scaledlegal-io-authentication.yml
source_heading: Authentication Profile
source_url: https://scaledlegal.io/atticus/agents.md
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://scaledlegal.io/atticus/agents.md\nsources:\n- https://scaledlegal.io/atticus/agents.md\ndescription: Atticus API uses a bearer token obtained via the signup endpoint.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Auth: header `Authorization: Bearer <key>`'\n  location: header\n  header: Authorization\n  how_to_obtain: Call POST https://scaledlegal.io/atticus/api/v1/keys with required consent fields; the response includes the key to use as the\n    bearer token.\ndocs: https://scaledlegal.io/atticus/agents.md\n"
source_yaml_url: https://artifacts.apis.io/scaledlegal-io/authentication/scaledlegal-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
---
