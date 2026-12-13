---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Aragorn AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Aragorn AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Aragorn AI
provider_slug: aragorn-ai
scheme_count: 2
schemes:
- description: Project API key generated in the Aragorn platform (Projects -> View project API -> Generate a key).
  header: x-aragorn-api-key
  in: header
  name: aragornApiKey
  type: apiKey
- description: Organization id copied from Projects -> View project API; sent alongside the API key on every request.
  header: x-aragorn-org-id
  in: header
  name: aragornOrgId
  type: apiKey
slug: aragorn-ai-authentication
source_filename: aragorn-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://help.aragorn.ai/en/articles/16994919-projects-api\ndocs: https://help.aragorn.ai/en/articles/16994919-projects-api\nsummary: The Partner API authenticates and authorizes every request with two HTTP headers, x-aragorn-api-key and x-aragorn-org-id. The org id is shown in Projects -> View project API inside the Aragorn platform, and the key is created there with the Generate a key button. HTTPS is required.\nschemes:\n- name: aragornApiKey\n  type: apiKey\n  in: header\n  header: x-aragorn-api-key\n  description: Project API key generated in the Aragorn platform (Projects -> View project API -> Generate a key).\n- name: aragornOrgId\n  type: apiKey\n  in: header\n  header: x-aragorn-org-id\n  description: Organization id copied from Projects -> View project API; sent alongside the API key on every request.\nissuance: self-serve in the Aragorn platform for signed-in customers\ntransport: HTTPS required\n"
source_yaml_url: https://artifacts.apis.io/aragorn-ai/authentication/aragorn-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Human Resources
- HRIS
- Integration
- People Analytics
- Employee Data
- Workforce
- AI Agents
---
