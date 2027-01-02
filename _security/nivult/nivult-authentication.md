---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nivult-openapi.yml
  format: yaml
  label: Nivult Job Postings & Company Intelligence API
  slug: nivult-job-postings-company-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nivult/openapi/nivult-openapi.yml
auth_types: []
description: Direct clients authenticate every request with X-Api-Key . Revoked keys stop working immediately.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Nivult Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nivult declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Nivult
provider_slug: nivult
scheme_count: 1
schemes:
- evidence: Direct clients authenticate every request with X-Api-Key .
  header: X-Api-Key
  how_to_obtain: Create an API key in the API Keys section of the account and store it in the NIVULT_API_KEY environment variable.
  location: header
  name: X-Api-Key
  type: apiKey
slug: nivult-authentication
source_filename: nivult-authentication.yml
source_heading: Authentication Profile
source_url: https://nivult.com/account
source_yaml: "generated: '2026-12-14'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://nivult.com/account\nsources:\n- https://nivult.com/account\ndescription: Direct clients authenticate every request with X-Api-Key . Revoked keys stop working immediately.\nschemes:\n- type: apiKey\n  name: X-Api-Key\n  evidence: Direct clients authenticate every request with X-Api-Key .\n  location: header\n  header: X-Api-Key\n  how_to_obtain: Create an API key in the API Keys section of the account and store it in the NIVULT_API_KEY environment variable.\ndocs: https://nivult.com/account\n"
source_yaml_url: https://artifacts.apis.io/nivult/authentication/nivult-authentication.yml
summary_line: 1 scheme
tags:
- B2B
- Software-as-a-Service
- Hiring Data
- Company Data
---
