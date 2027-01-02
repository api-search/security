---
anonymous_access: false
api_key_in: []
api_specs:
- filename: jobpostingsapi-com-companies-api-openapi.yml
  format: yaml
  label: JobPostings API Companies API
  slug: jobpostingsapi-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobpostingsapi-com/openapi/jobpostingsapi-com-companies-api-openapi.yml
- filename: jobpostingsapi-com-feeds-api-openapi.yml
  format: yaml
  label: JobPostings API Feeds API
  slug: jobpostingsapi-com-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobpostingsapi-com/openapi/jobpostingsapi-com-feeds-api-openapi.yml
- filename: jobpostingsapi-com-health-api-openapi.yml
  format: yaml
  label: JobPostings API Health API
  slug: jobpostingsapi-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobpostingsapi-com/openapi/jobpostingsapi-com-health-api-openapi.yml
- filename: jobpostingsapi-com-jobs-api-openapi.yml
  format: yaml
  label: JobPostings API Jobs API
  slug: jobpostingsapi-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobpostingsapi-com/openapi/jobpostingsapi-com-jobs-api-openapi.yml
- filename: jobpostingsapi-com-sources-api-openapi.yml
  format: yaml
  label: JobPostings API Sources API
  slug: jobpostingsapi-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobpostingsapi-com/openapi/jobpostingsapi-com-sources-api-openapi.yml
- filename: jobpostingsapi-com-taxonomy-api-openapi.yml
  format: yaml
  label: JobPostings API Taxonomy API
  slug: jobpostingsapi-com-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobpostingsapi-com/openapi/jobpostingsapi-com-taxonomy-api-openapi.yml
- filename: jobpostingsapi-com-tools-api-openapi.yml
  format: yaml
  label: JobPostings API Tools API
  slug: jobpostingsapi-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobpostingsapi-com/openapi/jobpostingsapi-com-tools-api-openapi.yml
auth_types: []
description: Authentication methods for JobPostings API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: JobPostings API Authentication
name_suffix: Authentication
oauth_flows: []
overview: JobPostings API declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: JobPostings API
provider_slug: jobpostingsapi-com
scheme_count: 2
schemes:
- evidence: 'Copy curl "https://api.jobpostingsapi.com/v1/tools/ats-detector?domain=stripe.com" -H "x-api-key: jp_your_api_key"'
  header: x-api-key
  how_to_obtain: Generate an API key in the JobPostings API dashboard
  location: header
  name: x-api-key
  type: apiKey
- evidence: 'Pass your key in the x-api-key request header or Authorization: Bearer jp_... .'
  header: Authorization
  how_to_obtain: Generate an API key in the JobPostings API dashboard and use it as a Bearer token
  location: header
  name: Authorization
  type: http-bearer
slug: jobpostingsapi-com-authentication
source_filename: jobpostingsapi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://jobpostingsapi.com/docs/detectcompanyats
source_yaml: "generated: '2026-12-13'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://jobpostingsapi.com/docs/detectcompanyats\nsources:\n- https://jobpostingsapi.com/docs/detectcompanyats\n- https://jobpostingsapi.com/docs\ndescription: Authentication methods for JobPostings API\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: 'Copy curl \"https://api.jobpostingsapi.com/v1/tools/ats-detector?domain=stripe.com\" -H \"x-api-key: jp_your_api_key\"'\n  location: header\n  header: x-api-key\n  how_to_obtain: Generate an API key in the JobPostings API dashboard\n- type: http-bearer\n  name: Authorization\n  evidence: 'Pass your key in the x-api-key request header or Authorization: Bearer jp_... .'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate an API key in the JobPostings API dashboard and use it as a Bearer token\ndocs: https://jobpostingsapi.com/docs/detectcompanyats\n"
source_yaml_url: https://artifacts.apis.io/jobpostingsapi-com/authentication/jobpostingsapi-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Job Postings
- Applicant Tracking
- Recruiting
- Data API
---
