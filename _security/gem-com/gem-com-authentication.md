---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: gem-com-candidate-events-api-openapi.yml
  format: yaml
  label: Gem Candidate Events API
  slug: gem-com-candidate-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-candidate-events-api-openapi.yml
- filename: gem-com-candidate-notes-api-openapi.yml
  format: yaml
  label: Gem Candidate Notes API
  slug: gem-com-candidate-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-candidate-notes-api-openapi.yml
- filename: gem-com-candidate-uploaded-resumes-api-openapi.yml
  format: yaml
  label: Gem Candidate Uploaded Resumes API
  slug: gem-com-candidate-uploaded-resumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-candidate-uploaded-resumes-api-openapi.yml
- filename: gem-com-candidates-api-openapi.yml
  format: yaml
  label: Gem Candidates API
  slug: gem-com-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-candidates-api-openapi.yml
- filename: gem-com-custom-field-options-api-openapi.yml
  format: yaml
  label: Gem Custom Field Options API
  slug: gem-com-custom-field-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-custom-field-options-api-openapi.yml
- filename: gem-com-custom-fields-api-openapi.yml
  format: yaml
  label: Gem Custom Fields API
  slug: gem-com-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-custom-fields-api-openapi.yml
- filename: gem-com-data-export-api-openapi.yml
  format: yaml
  label: Gem Data Export API
  slug: gem-com-data-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-data-export-api-openapi.yml
- filename: gem-com-notes-api-openapi.yml
  format: yaml
  label: Gem Notes API
  slug: gem-com-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-notes-api-openapi.yml
- filename: gem-com-project-and-candidates-membership-api-openapi.yml
  format: yaml
  label: Gem Project and Candidates Membership API
  slug: gem-com-project-and-candidates-membership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-project-and-candidates-membership-api-openapi.yml
- filename: gem-com-project-field-options-api-openapi.yml
  format: yaml
  label: Gem Project Field Options API
  slug: gem-com-project-field-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-project-field-options-api-openapi.yml
- filename: gem-com-project-field-options-associations-api-openapi.yml
  format: yaml
  label: Gem Project Field Options Associations API
  slug: gem-com-project-field-options-associations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-project-field-options-associations-api-openapi.yml
- filename: gem-com-project-fields-api-openapi.yml
  format: yaml
  label: Gem Project Fields API
  slug: gem-com-project-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-project-fields-api-openapi.yml
- filename: gem-com-projects-api-openapi.yml
  format: yaml
  label: Gem Projects API
  slug: gem-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-projects-api-openapi.yml
- filename: gem-com-sequences-api-openapi.yml
  format: yaml
  label: Gem Sequences API
  slug: gem-com-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-sequences-api-openapi.yml
- filename: gem-com-users-api-openapi.yml
  format: yaml
  label: Gem Users API
  slug: gem-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gem-com/openapi/gem-com-users-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Gem Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gem secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Gem
provider_slug: gem-com
scheme_count: 1
schemes:
- in: header
  name: API Key
  parameter: X-API-Key
  sources:
  - openapi/gem-com-openapi.json
  type: apiKey
slug: gem-com-authentication
source_filename: gem-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: derived\nsource: openapi/gem-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: API Key\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/gem-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/gem-com/authentication/gem-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Recruiting CRM
- Applicant Tracking
- Sourcing
- Talent Marketing
- AI Agents
- Human Resources
- Recruiting
---
