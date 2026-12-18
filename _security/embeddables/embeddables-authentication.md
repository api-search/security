---
anonymous_access: false
api_key_in: []
api_specs:
- filename: embeddables-embeddables-api-openapi.yml
  format: yaml
  label: Embeddables Embeddables API
  slug: embeddables-embeddables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embeddables/openapi/embeddables-embeddables-api-openapi.yml
- filename: embeddables-entries-api-openapi.yml
  format: yaml
  label: Embeddables Entries API
  slug: embeddables-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embeddables/openapi/embeddables-entries-api-openapi.yml
- filename: embeddables-entriespageviews-api-openapi.yml
  format: yaml
  label: Embeddables Entries Page Views API
  slug: embeddables-entriespageviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embeddables/openapi/embeddables-entriespageviews-api-openapi.yml
- filename: embeddables-events-api-openapi.yml
  format: yaml
  label: Embeddables Events API
  slug: embeddables-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embeddables/openapi/embeddables-events-api-openapi.yml
- filename: embeddables-experiments-api-openapi.yml
  format: yaml
  label: Embeddables Experiments API
  slug: embeddables-experiments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embeddables/openapi/embeddables-experiments-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Embeddables Authentication
name_suffix: Authentication
oauth_flows: []
overview: Embeddables declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Embeddables
provider_slug: embeddables
scheme_count: 1
schemes:
- description: All private API endpoints are authenticated using API Keys. Each API Key gives full access to a particular Project. Create one under Settings > Credentials and Endpoints in the Embeddables Dashboard.
  in: header
  issuance: self-serve in dashboard after API access is granted (access is on request — contact the Embeddables team)
  name: X-Api-Key
  parameter: X-Api-Key
  scope: project (full access)
  type: apiKey
slug: embeddables-authentication
source_filename: embeddables-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://docs.embeddables.com/api-reference/introduction\ndocs: https://docs.embeddables.com/api-reference/introduction\nschemes:\n- name: X-Api-Key\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: All private API endpoints are authenticated using API Keys. Each API Key gives full access to a particular Project. Create one under Settings > Credentials and Endpoints in the Embeddables Dashboard.\n  scope: project (full access)\n  issuance: self-serve in dashboard after API access is granted (access is on request — contact the Embeddables team)\nnote: The OpenAPI declares X-Api-Key as a header parameter on each operation rather than as a components.securitySchemes entry. No OAuth, scopes or key rotation policy is documented.\n"
source_yaml_url: https://artifacts.apis.io/embeddables/authentication/embeddables-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Forms
- Quizzes
- Customer Onboarding
- No-Code
- Split Testing
- Analytics
---
