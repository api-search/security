---
anonymous_access: false
api_key_in: []
api_specs:
- filename: seminara-online-agent-api-openapi.yml
  format: yaml
  label: Seminara Agent API
  slug: seminara-online-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-agent-api-openapi.yml
- filename: seminara-online-ask-api-openapi.yml
  format: yaml
  label: Seminara Ask API
  slug: seminara-online-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-ask-api-openapi.yml
- filename: seminara-online-auth-api-openapi.yml
  format: yaml
  label: Seminara Auth API
  slug: seminara-online-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-auth-api-openapi.yml
- filename: seminara-online-jobs-api-openapi.yml
  format: yaml
  label: Seminara Jobs API
  slug: seminara-online-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-jobs-api-openapi.yml
- filename: seminara-online-pap-api-openapi.yml
  format: yaml
  label: Seminara Pap API
  slug: seminara-online-pap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-pap-api-openapi.yml
- filename: seminara-online-pricing-api-openapi.yml
  format: yaml
  label: Seminara Pricing API
  slug: seminara-online-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-pricing-api-openapi.yml
- filename: seminara-online-sandbox-api-openapi.yml
  format: yaml
  label: Seminara Sandbox API
  slug: seminara-online-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-sandbox-api-openapi.yml
- filename: seminara-online-webhooks-api-openapi.yml
  format: yaml
  label: Seminara Webhooks API
  slug: seminara-online-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seminara-online/openapi/seminara-online-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Seminara Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
- clientCredentials
- device
overview: Seminara secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode, clientCredentials, and device flow(s).
provider_name: Seminara
provider_slug: seminara-online
scheme_count: 2
schemes:
- description: 'Host Bearer API Key. Format: Bearer sk_live_...'
  name: ApiKeyAuth
  scheme: bearer
  sources:
  - openapi/seminara-online-openapi.json
  type: http
- description: OAuth 2.0 Authorization for autonomous agents and CLI clients.
  flows:
  - authorizationUrl: https://seminara.online/activate
    flow: authorizationCode
    scopes: 8
    tokenUrl: https://seminara.online/api/v1/oauth/token
  - flow: clientCredentials
    scopes: 8
    tokenUrl: https://seminara.online/api/v1/oauth/token
  - flow: device
    scopes: 8
    tokenUrl: https://seminara.online/api/v1/oauth/device/token
  name: OAuth2
  sources:
  - openapi/seminara-online-openapi.json
  type: oauth2
slug: seminara-online-authentication
source_filename: seminara-online-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/seminara-online-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\n  - clientCredentials\n  - device\nschemes:\n- name: ApiKeyAuth\n  type: http\n  scheme: bearer\n  description: 'Host Bearer API Key. Format: Bearer sk_live_...'\n  sources:\n  - openapi/seminara-online-openapi.json\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://seminara.online/activate\n    tokenUrl: https://seminara.online/api/v1/oauth/token\n    scopes: 8\n  - flow: clientCredentials\n    tokenUrl: https://seminara.online/api/v1/oauth/token\n    scopes: 8\n  - flow: device\n    tokenUrl: https://seminara.online/api/v1/oauth/device/token\n    scopes: 8\n  description: OAuth 2.0 Authorization for autonomous agents and CLI clients.\n  sources:\n  - openapi/seminara-online-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/seminara-online/authentication/seminara-online-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Artificial Intelligence
- Live Briefing
- B2B
- Software-as-a-Service
---
