---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rawquotes-io-insights-api-openapi.yml
  format: yaml
  label: RawQuotes Insights API
  slug: rawquotes-io-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawquotes-io/openapi/rawquotes-io-insights-api-openapi.yml
- filename: rawquotes-io-plan-api-openapi.yml
  format: yaml
  label: RawQuotes Plan API
  slug: rawquotes-io-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawquotes-io/openapi/rawquotes-io-plan-api-openapi.yml
- filename: rawquotes-io-projects-api-openapi.yml
  format: yaml
  label: RawQuotes Projects API
  slug: rawquotes-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawquotes-io/openapi/rawquotes-io-projects-api-openapi.yml
- filename: rawquotes-io-responses-api-openapi.yml
  format: yaml
  label: RawQuotes Responses API
  slug: rawquotes-io-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawquotes-io/openapi/rawquotes-io-responses-api-openapi.yml
- filename: rawquotes-io-sources-api-openapi.yml
  format: yaml
  label: RawQuotes Sources API
  slug: rawquotes-io-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawquotes-io/openapi/rawquotes-io-sources-api-openapi.yml
- filename: rawquotes-io-surveys-api-openapi.yml
  format: yaml
  label: RawQuotes Surveys API
  slug: rawquotes-io-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawquotes-io/openapi/rawquotes-io-surveys-api-openapi.yml
- filename: rawquotes-io-tracked-insights-api-openapi.yml
  format: yaml
  label: RawQuotes Tracked Insights API
  slug: rawquotes-io-tracked-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rawquotes-io/openapi/rawquotes-io-tracked-insights-api-openapi.yml
auth_types: []
description: RawQuotes uses API keys as Bearer tokens in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: RawQuotes Authentication
name_suffix: Authentication
oauth_flows: []
overview: RawQuotes declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: RawQuotes
provider_slug: rawquotes-io
scheme_count: 1
schemes:
- evidence: Put the key in the `Authorization` header as a Bearer token.
  header: Authorization
  how_to_obtain: Generate a key in Settings → API keys; copy the Secret that starts with `rq_live_`.
  location: header
  name: Bearer
  type: http-bearer
slug: rawquotes-io-authentication
source_filename: rawquotes-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.rawquotes.io/raw/getting-started/api-keys.md
source_yaml: "generated: '2026-12-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.rawquotes.io/raw/getting-started/api-keys.md\nsources:\n- https://docs.rawquotes.io/raw/getting-started/api-keys.md\n- https://docs.rawquotes.io/raw/getting-started.md\n- https://docs.rawquotes.io/raw/getting-started/projects.md\ndescription: RawQuotes uses API keys as Bearer tokens in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Put the key in the `Authorization` header as a Bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a key in Settings → API keys; copy the Secret that starts with `rq_live_`.\ndocs: https://docs.rawquotes.io/raw/getting-started/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/rawquotes-io/authentication/rawquotes-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Feedback
- SaaS
- Analytics
- CustomerInsights
---
