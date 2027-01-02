---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: blackdome-ai-blackdome-api-openapi.yml
  format: yaml
  label: BlackDome Blackdome API
  slug: blackdome-ai-blackdome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackdome-ai/openapi/blackdome-ai-blackdome-api-openapi.yml
- filename: blackdome-ai-blackdome-tenants-api-openapi.yml
  format: yaml
  label: BlackDome Blackdome Tenants API
  slug: blackdome-ai-blackdome-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackdome-ai/openapi/blackdome-ai-blackdome-tenants-api-openapi.yml
- filename: blackdome-ai-credentials-api-openapi.yml
  format: yaml
  label: BlackDome Credentials API
  slug: blackdome-ai-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackdome-ai/openapi/blackdome-ai-credentials-api-openapi.yml
- filename: blackdome-ai-customer-threat-intelligence-api-openapi.yml
  format: yaml
  label: BlackDome Customer Threat Intelligence API
  slug: blackdome-ai-customer-threat-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackdome-ai/openapi/blackdome-ai-customer-threat-intelligence-api-openapi.yml
- filename: blackdome-ai-threat-intel-api-openapi.yml
  format: yaml
  label: BlackDome Threat Intel API
  slug: blackdome-ai-threat-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blackdome-ai/openapi/blackdome-ai-threat-intel-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: BlackDome Authentication
name_suffix: Authentication
oauth_flows: []
overview: BlackDome secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: BlackDome
provider_slug: blackdome-ai
scheme_count: 3
schemes:
- description: 'Legacy BlackDome API key header. Prefer `Authorization: Bearer <key>` for new integrations.'
  in: header
  name: BlackDomeApiKey
  parameter: X-API-Key
  sources:
  - openapi/blackdome-ai-openapi.yml
  type: apiKey
- description: BlackDome API key bearer token. Get your key at https://blackdome.ai/pricing.
  name: BlackDomeBearerAuth
  scheme: bearer
  sources:
  - openapi/blackdome-ai-openapi.yml
  type: http
- description: The attacker blocklist also accepts HTTP Basic with the API key as the password (for firewalls such as OPNsense aliases). Documented in https://blackdome.ai/llms.txt and /docs/integrations; not declared in the OpenAPI.
  name: BlackDomeBlocklistBasic
  scheme: basic
  sources:
  - https://blackdome.ai/docs/integrations
  type: http
slug: blackdome-ai-authentication
source_filename: blackdome-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/blackdome-ai-openapi.yml\n- https://blackdome.ai/docs/mcp\n- https://blackdome.ai/docs/threat-intel\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: BlackDomeApiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'Legacy BlackDome API key header. Prefer `Authorization: Bearer <key>` for new integrations.'\n  sources:\n  - openapi/blackdome-ai-openapi.yml\n- name: BlackDomeBearerAuth\n  type: http\n  scheme: bearer\n  description: BlackDome API key bearer token. Get your key at https://blackdome.ai/pricing.\n  sources:\n  - openapi/blackdome-ai-openapi.yml\n- name: BlackDomeBlocklistBasic\n  type: http\n  scheme: basic\n  description: The attacker blocklist also accepts HTTP Basic with the API key as the password (for firewalls such as OPNsense aliases). Documented in https://blackdome.ai/llms.txt and /docs/integrations; not declared in the OpenAPI.\n  sources:\n\
  \  - https://blackdome.ai/docs/integrations\ndocs: https://blackdome.ai/docs/mcp\nkey_lifecycle:\n  prefix: bd_\n  issuance: Dashboard API keys page (https://blackdome.ai/dashboard/api-keys) after signing in with Google, GitHub or an email link\n  shown_once: true\n  revocation: Revoke on the same page and create another\n  keys_in_url: refused (blocklist docs)\n  env_var: BLACKDOME_API_KEY (MCP package)\nerrors:\n  '401': 'missing, wrong or revoked key; carries WWW-Authenticate: Bearer'\n  '403': expired key, suspended account, or plan does not include the operation\n"
source_yaml_url: https://artifacts.apis.io/blackdome-ai/authentication/blackdome-ai-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Threat Intelligence
- Cybersecurity
- Honeypots
- Indicators of Compromise
- STIX
- Phishing
- MCP
---
