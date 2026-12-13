---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: flowmingo-approvals-api-openapi.yml
  format: yaml
  label: Flowmingo Approvals API
  slug: flowmingo-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowmingo/openapi/flowmingo-approvals-api-openapi.yml
- filename: flowmingo-ask-our-data-api-openapi.yml
  format: yaml
  label: Flowmingo Ask our data API
  slug: flowmingo-ask-our-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowmingo/openapi/flowmingo-ask-our-data-api-openapi.yml
- filename: flowmingo-assessments-api-openapi.yml
  format: yaml
  label: Flowmingo Assessments API
  slug: flowmingo-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowmingo/openapi/flowmingo-assessments-api-openapi.yml
- filename: flowmingo-ats-greenhouse-api-openapi.yml
  format: yaml
  label: 'Flowmingo ATS: Greenhouse API'
  slug: flowmingo-ats-greenhouse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowmingo/openapi/flowmingo-ats-greenhouse-api-openapi.yml
- filename: flowmingo-ats-recruitee-api-openapi.yml
  format: yaml
  label: 'Flowmingo ATS: Recruitee API'
  slug: flowmingo-ats-recruitee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowmingo/openapi/flowmingo-ats-recruitee-api-openapi.yml
- filename: flowmingo-ats-zoho-recruit-api-openapi.yml
  format: yaml
  label: 'Flowmingo ATS: Zoho Recruit API'
  slug: flowmingo-ats-zoho-recruit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowmingo/openapi/flowmingo-ats-zoho-recruit-api-openapi.yml
- filename: flowmingo-candidate-reviews-api-openapi.yml
  format: yaml
  label: Flowmingo Candidate reviews API
  slug: flowmingo-candidate-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowmingo/openapi/flowmingo-candidate-reviews-api-openapi.yml
- filename: flowmingo-cv-re-evaluation-api-openapi.yml
  format: yaml
  label: Flowmingo CV re-evaluation API
  slug: flowmingo-cv-re-evaluation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowmingo/openapi/flowmingo-cv-re-evaluation-api-openapi.yml
- filename: flowmingo-email-sequences-api-openapi.yml
  format: yaml
  label: Flowmingo Email sequences API
  slug: flowmingo-email-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowmingo/openapi/flowmingo-email-sequences-api-openapi.yml
- filename: flowmingo-events-api-openapi.yml
  format: yaml
  label: Flowmingo Events API
  slug: flowmingo-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowmingo/openapi/flowmingo-events-api-openapi.yml
- filename: flowmingo-hiring-data-api-openapi.yml
  format: yaml
  label: Flowmingo Hiring data API
  slug: flowmingo-hiring-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowmingo/openapi/flowmingo-hiring-data-api-openapi.yml
- filename: flowmingo-hiring-projects-api-openapi.yml
  format: yaml
  label: Flowmingo Hiring projects API
  slug: flowmingo-hiring-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowmingo/openapi/flowmingo-hiring-projects-api-openapi.yml
- filename: flowmingo-interview-recordings-api-openapi.yml
  format: yaml
  label: Flowmingo Interview recordings API
  slug: flowmingo-interview-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowmingo/openapi/flowmingo-interview-recordings-api-openapi.yml
- filename: flowmingo-interview-sets-api-openapi.yml
  format: yaml
  label: Flowmingo Interview sets API
  slug: flowmingo-interview-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowmingo/openapi/flowmingo-interview-sets-api-openapi.yml
- filename: flowmingo-invitations-api-openapi.yml
  format: yaml
  label: Flowmingo Invitations API
  slug: flowmingo-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowmingo/openapi/flowmingo-invitations-api-openapi.yml
- filename: flowmingo-pipeline-api-openapi.yml
  format: yaml
  label: Flowmingo Pipeline API
  slug: flowmingo-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowmingo/openapi/flowmingo-pipeline-api-openapi.yml
- filename: flowmingo-tracking-links-api-openapi.yml
  format: yaml
  label: Flowmingo Tracking links API
  slug: flowmingo-tracking-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowmingo/openapi/flowmingo-tracking-links-api-openapi.yml
- filename: flowmingo-account-api-openapi.yml
  format: yaml
  label: Flowmingo Account API
  slug: flowmingo-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowmingo/openapi/flowmingo-account-api-openapi.yml
- filename: flowmingo-flowmingo-api-api-openapi.yml
  format: yaml
  label: Flowmingo Flowmingo API
  slug: flowmingo-flowmingo-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowmingo/openapi/flowmingo-flowmingo-api-api-openapi.yml
- filename: flowmingo-scheduler-api-openapi.yml
  format: yaml
  label: Flowmingo Scheduler API
  slug: flowmingo-scheduler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flowmingo/openapi/flowmingo-scheduler-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Flowmingo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Flowmingo secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Flowmingo
provider_slug: flowmingo
scheme_count: 1
schemes:
- description: Your Flowmingo API key (it starts with fl_), sent in the x-api-key header. Create one under Settings, API keys. A key carries scopes (read_hiring, read_candidates, write_pipeline, invite_candidates, create_set, create_project, create_assessment, submit_recordings, manage_tracking_links, read_sequences, read_integrity, reevaluate_cvs); each route lists the scope it needs. A key also acts with the p
  in: header
  name: x-api-key
  parameter: x-api-key
  sources:
  - openapi/flowmingo-account-api-openapi.yml
  - openapi/flowmingo-approvals-api-openapi.yml
  - openapi/flowmingo-ask-our-data-api-openapi.yml
  - openapi/flowmingo-assessments-api-openapi.yml
  - openapi/flowmingo-ats-greenhouse-api-openapi.yml
  - openapi/flowmingo-ats-recruitee-api-openapi.yml
  - openapi/flowmingo-ats-zoho-recruit-api-openapi.yml
  - openapi/flowmingo-candidate-reviews-api-openapi.yml
  - openapi/flowmingo-cv-re-evaluation-api-openapi.yml
  - openapi/flowmingo-email-sequences-api-openapi.yml
  - openapi/flowmingo-events-api-openapi.yml
  - openapi/flowmingo-hiring-data-api-openapi.yml
  - openapi/flowmingo-hiring-projects-api-openapi.yml
  - openapi/flowmingo-interview-recordings-api-openapi.yml
  - openapi/flowmingo-interview-sets-api-openapi.yml
  - openapi/flowmingo-invitations-api-openapi.yml
  - openapi/flowmingo-pipeline-api-openapi.yml
  - openapi/flowmingo-public-openapi.json
  - openapi/flowmingo-tracking-links-api-openapi.yml
  type: apiKey
slug: flowmingo-authentication
source_filename: flowmingo-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: derived\nsource: openapi/flowmingo-account-api-openapi.yml, openapi/flowmingo-approvals-api-openapi.yml,\n  openapi/flowmingo-ask-our-data-api-openapi.yml, openapi/flowmingo-assessments-api-openapi.yml,\n  openapi/flowmingo-ats-greenhouse-api-openapi.yml, openapi/flowmingo-ats-recruitee-api-openapi.yml,\n  openapi/flowmingo-ats-zoho-recruit-api-openapi.yml, openapi/flowmingo-candidate-reviews-api-openapi.yml,\n  openapi/flowmingo-cv-re-evaluation-api-openapi.yml, openapi/flowmingo-email-sequences-api-openapi.yml,\n  openapi/flowmingo-events-api-openapi.yml, openapi/flowmingo-hiring-data-api-openapi.yml ...\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: x-api-key\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Your Flowmingo API key (it starts with fl_), sent in the x-api-key header. Create\n    one under Settings, API keys. A key carries scopes (read_hiring, read_candidates, write_pipeline,\n\
  \    invite_candidates, create_set, create_project, create_assessment, submit_recordings, manage_tracking_links,\n    read_sequences, read_integrity, reevaluate_cvs); each route lists the scope it needs. A\n    key also acts with the p\n  sources:\n  - openapi/flowmingo-account-api-openapi.yml\n  - openapi/flowmingo-approvals-api-openapi.yml\n  - openapi/flowmingo-ask-our-data-api-openapi.yml\n  - openapi/flowmingo-assessments-api-openapi.yml\n  - openapi/flowmingo-ats-greenhouse-api-openapi.yml\n  - openapi/flowmingo-ats-recruitee-api-openapi.yml\n  - openapi/flowmingo-ats-zoho-recruit-api-openapi.yml\n  - openapi/flowmingo-candidate-reviews-api-openapi.yml\n  - openapi/flowmingo-cv-re-evaluation-api-openapi.yml\n  - openapi/flowmingo-email-sequences-api-openapi.yml\n  - openapi/flowmingo-events-api-openapi.yml\n  - openapi/flowmingo-hiring-data-api-openapi.yml\n  - openapi/flowmingo-hiring-projects-api-openapi.yml\n  - openapi/flowmingo-interview-recordings-api-openapi.yml\n  - openapi/flowmingo-interview-sets-api-openapi.yml\n\
  \  - openapi/flowmingo-invitations-api-openapi.yml\n  - openapi/flowmingo-pipeline-api-openapi.yml\n  - openapi/flowmingo-public-openapi.json\n  - openapi/flowmingo-tracking-links-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/flowmingo/authentication/flowmingo-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Artificial Intelligence
- Recruiting
- Hiring
- Interviewer
- Company
---
