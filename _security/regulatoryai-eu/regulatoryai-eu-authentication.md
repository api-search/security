---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: regulatoryai-eu-annex-api-openapi.yml
  format: yaml
  label: Regulatory AI Annex API
  slug: regulatoryai-eu-annex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-annex-api-openapi.yml
- filename: regulatoryai-eu-annex-iv-api-openapi.yml
  format: yaml
  label: Regulatory AI Annex Iv API
  slug: regulatoryai-eu-annex-iv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-annex-iv-api-openapi.yml
- filename: regulatoryai-eu-article-api-openapi.yml
  format: yaml
  label: Regulatory AI Article API
  slug: regulatoryai-eu-article-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-article-api-openapi.yml
- filename: regulatoryai-eu-article-search-api-openapi.yml
  format: yaml
  label: Regulatory AI Article Search API
  slug: regulatoryai-eu-article-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-article-search-api-openapi.yml
- filename: regulatoryai-eu-classify-api-openapi.yml
  format: yaml
  label: Regulatory AI Classify API
  slug: regulatoryai-eu-classify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-classify-api-openapi.yml
- filename: regulatoryai-eu-compliance-api-openapi.yml
  format: yaml
  label: Regulatory AI Compliance API
  slug: regulatoryai-eu-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-compliance-api-openapi.yml
- filename: regulatoryai-eu-estate-api-openapi.yml
  format: yaml
  label: Regulatory AI Estate API
  slug: regulatoryai-eu-estate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-estate-api-openapi.yml
- filename: regulatoryai-eu-health-api-openapi.yml
  format: yaml
  label: Regulatory AI Health API
  slug: regulatoryai-eu-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-health-api-openapi.yml
- filename: regulatoryai-eu-lead-api-openapi.yml
  format: yaml
  label: Regulatory AI Lead API
  slug: regulatoryai-eu-lead-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-lead-api-openapi.yml
- filename: regulatoryai-eu-me-api-openapi.yml
  format: yaml
  label: Regulatory AI Me API
  slug: regulatoryai-eu-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-me-api-openapi.yml
- filename: regulatoryai-eu-recital-api-openapi.yml
  format: yaml
  label: Regulatory AI Recital API
  slug: regulatoryai-eu-recital-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-recital-api-openapi.yml
- filename: regulatoryai-eu-review-api-openapi.yml
  format: yaml
  label: Regulatory AI Review API
  slug: regulatoryai-eu-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-review-api-openapi.yml
- filename: regulatoryai-eu-verdict-card-api-openapi.yml
  format: yaml
  label: Regulatory AI Verdict Card API
  slug: regulatoryai-eu-verdict-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-verdict-card-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Regulatory AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Regulatory AI secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Regulatory AI
provider_slug: regulatoryai-eu
scheme_count: 2
schemes:
- in: header
  name: SessionId
  parameter: X-Session-Id
  sources:
  - openapi/regulatoryai-eu-openapi.yml
  type: apiKey
- bearerFormat: JWT
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/regulatoryai-eu-openapi.yml
  type: http
slug: regulatoryai-eu-authentication
source_filename: regulatoryai-eu-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/regulatoryai-eu-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: SessionId\n  type: apiKey\n  in: header\n  parameter: X-Session-Id\n  sources:\n  - openapi/regulatoryai-eu-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/regulatoryai-eu-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/regulatoryai-eu/authentication/regulatoryai-eu-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Artificial Intelligence
- Regulations
- Europe
- Open Source
- Compliance
---
