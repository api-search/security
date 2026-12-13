---
anonymous_access: false
api_key_in: []
api_specs:
- filename: verifyref-com-account-api-openapi.yml
  format: yaml
  label: Verify Ref Account API
  slug: verifyref-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyref-com/openapi/verifyref-com-account-api-openapi.yml
- filename: verifyref-com-checks-api-openapi.yml
  format: yaml
  label: Verify Ref Checks API
  slug: verifyref-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyref-com/openapi/verifyref-com-checks-api-openapi.yml
- filename: verifyref-com-credits-api-openapi.yml
  format: yaml
  label: Verify Ref Credits API
  slug: verifyref-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyref-com/openapi/verifyref-com-credits-api-openapi.yml
- filename: verifyref-com-jobs-api-openapi.yml
  format: yaml
  label: Verify Ref Jobs API
  slug: verifyref-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyref-com/openapi/verifyref-com-jobs-api-openapi.yml
- filename: verifyref-com-surveys-api-openapi.yml
  format: yaml
  label: Verify Ref Surveys API
  slug: verifyref-com-surveys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyref-com/openapi/verifyref-com-surveys-api-openapi.yml
- filename: verifyref-com-talent-pool-api-openapi.yml
  format: yaml
  label: Verify Ref Talent pool API
  slug: verifyref-com-talent-pool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyref-com/openapi/verifyref-com-talent-pool-api-openapi.yml
- filename: verifyref-com-templates-api-openapi.yml
  format: yaml
  label: Verify Ref Templates API
  slug: verifyref-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyref-com/openapi/verifyref-com-templates-api-openapi.yml
- filename: verifyref-com-video-interviews-api-openapi.yml
  format: yaml
  label: Verify Ref Video interviews API
  slug: verifyref-com-video-interviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyref-com/openapi/verifyref-com-video-interviews-api-openapi.yml
- filename: verifyref-com-webhooks-api-openapi.yml
  format: yaml
  label: Verify Ref Webhooks API
  slug: verifyref-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifyref-com/openapi/verifyref-com-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Verify Ref Authentication
name_suffix: Authentication
oauth_flows: []
overview: Verify Ref secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Verify Ref
provider_slug: verifyref-com
scheme_count: 1
schemes:
- description: API key (rc_live_ or rc_test_). Create in Dashboard → Developer settings. No key CRUD API.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/verifyref-com-openapi.yml
  type: http
slug: verifyref-com-authentication
source_filename: verifyref-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/verifyref-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: API key (rc_live_ or rc_test_). Create in Dashboard → Developer settings. No\n    key CRUD API.\n  sources:\n  - openapi/verifyref-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/verifyref-com/authentication/verifyref-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Reference Checking
- Talent Pool
- AI Video Interviews
- Employee Surveys
- HR Software
- Recruitment Agencies
---
