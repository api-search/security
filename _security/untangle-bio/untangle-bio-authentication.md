---
anonymous_access: false
api_key_in: []
api_specs:
- filename: untangle-bio-analyze-monte-carlo-api-openapi.yml
  format: yaml
  label: untangle.bio Analyze Monte Carlo API
  slug: untangle-bio-analyze-monte-carlo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-analyze-monte-carlo-api-openapi.yml
- filename: untangle-bio-analyze-sensitivity-api-openapi.yml
  format: yaml
  label: untangle.bio Analyze Sensitivity API
  slug: untangle-bio-analyze-sensitivity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-analyze-sensitivity-api-openapi.yml
- filename: untangle-bio-engine-version-api-openapi.yml
  format: yaml
  label: untangle.bio Engine Version API
  slug: untangle-bio-engine-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-engine-version-api-openapi.yml
- filename: untangle-bio-generate-processes-evolutionary-api-openapi.yml
  format: yaml
  label: untangle.bio Generate Processes Evolutionary API
  slug: untangle-bio-generate-processes-evolutionary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-generate-processes-evolutionary-api-openapi.yml
- filename: untangle-bio-goal-preflight-api-openapi.yml
  format: yaml
  label: untangle.bio Goal Preflight API
  slug: untangle-bio-goal-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-goal-preflight-api-openapi.yml
- filename: untangle-bio-goal-seek-api-openapi.yml
  format: yaml
  label: untangle.bio Goal Seek API
  slug: untangle-bio-goal-seek-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-goal-seek-api-openapi.yml
- filename: untangle-bio-mixtures-api-openapi.yml
  format: yaml
  label: untangle.bio Mixtures API
  slug: untangle-bio-mixtures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-mixtures-api-openapi.yml
- filename: untangle-bio-molecules-api-openapi.yml
  format: yaml
  label: untangle.bio Molecules API
  slug: untangle-bio-molecules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-molecules-api-openapi.yml
- filename: untangle-bio-optimization-objectives-api-openapi.yml
  format: yaml
  label: untangle.bio Optimization Objectives API
  slug: untangle-bio-optimization-objectives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-optimization-objectives-api-openapi.yml
- filename: untangle-bio-optimize-flowsheet-api-openapi.yml
  format: yaml
  label: untangle.bio Optimize Flowsheet API
  slug: untangle-bio-optimize-flowsheet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-optimize-flowsheet-api-openapi.yml
- filename: untangle-bio-organisms-api-openapi.yml
  format: yaml
  label: untangle.bio Organisms API
  slug: untangle-bio-organisms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-organisms-api-openapi.yml
- filename: untangle-bio-reaction-templates-api-openapi.yml
  format: yaml
  label: untangle.bio Reaction Templates API
  slug: untangle-bio-reaction-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-reaction-templates-api-openapi.yml
- filename: untangle-bio-simulate-fermentation-api-openapi.yml
  format: yaml
  label: untangle.bio Simulate Fermentation API
  slug: untangle-bio-simulate-fermentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-simulate-fermentation-api-openapi.yml
- filename: untangle-bio-simulate-separation-api-openapi.yml
  format: yaml
  label: untangle.bio Simulate Separation API
  slug: untangle-bio-simulate-separation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-simulate-separation-api-openapi.yml
- filename: untangle-bio-tea-api-openapi.yml
  format: yaml
  label: untangle.bio Tea API
  slug: untangle-bio-tea-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-tea-api-openapi.yml
- filename: untangle-bio-unit-operations-api-openapi.yml
  format: yaml
  label: untangle.bio Unit Operations API
  slug: untangle-bio-unit-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untangle-bio/openapi/untangle-bio-unit-operations-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: untangle.bio Authentication
name_suffix: Authentication
oauth_flows: []
overview: untangle.bio secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: untangle.bio
provider_slug: untangle-bio
scheme_count: 1
schemes:
- bearerFormat: JWT
  description: Supabase-issued access token for an untangle.bio account.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/untangle-bio-openapi.json
  type: http
slug: untangle-bio-authentication
source_filename: untangle-bio-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/untangle-bio-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Supabase-issued access token for an untangle.bio account.\n  sources:\n  - openapi/untangle-bio-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/untangle-bio/authentication/untangle-bio-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
---
