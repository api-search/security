---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Pillar Security Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pillar Security declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pillar Security
provider_slug: pillar-security
scheme_count: 1
schemes:
- description: 'The official Python SDK sends "Authorization: Bearer {api_key}" to https://api.pillar.security (endpoint /api/v1/protect).'
  in: header
  name: Authorization
  scheme: bearer
  type: http
slug: pillar-security-authentication
source_filename: pillar-security-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Pillar Security authentication\ngenerated: '2026-12-09'\nmethod: derived\nsource: https://pypi.org/project/pillar-security/ (pillar_security-1.1.5 wheel, pillar/client.py)\nschemes:\n- type: http\n  scheme: bearer\n  name: Authorization\n  in: header\n  description: 'The official Python SDK sends \"Authorization: Bearer {api_key}\" to https://api.pillar.security (endpoint /api/v1/protect).'\nnote: The docs auth page at docs.pillar.security is behind a customer login and could not be read.\n"
source_yaml_url: https://artifacts.apis.io/pillar-security/authentication/pillar-security-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Security
- Artificial Intelligence
- Security
- Guardrails
- Red Teaming
- LLM Security
- Agents
---
