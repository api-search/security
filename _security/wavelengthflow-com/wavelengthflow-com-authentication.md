---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wavelengthflow-com-account-api-openapi.yml
  format: yaml
  label: Wavelength Account API
  slug: wavelengthflow-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-account-api-openapi.yml
- filename: wavelengthflow-com-ai-api-openapi.yml
  format: yaml
  label: Wavelength AI API
  slug: wavelengthflow-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-ai-api-openapi.yml
- filename: wavelengthflow-com-flows-api-openapi.yml
  format: yaml
  label: Wavelength Flows API
  slug: wavelengthflow-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-flows-api-openapi.yml
- filename: wavelengthflow-com-mpp-api-openapi.yml
  format: yaml
  label: Wavelength Mpp API
  slug: wavelengthflow-com-mpp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-mpp-api-openapi.yml
- filename: wavelengthflow-com-organization-api-openapi.yml
  format: yaml
  label: Wavelength Organization API
  slug: wavelengthflow-com-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-organization-api-openapi.yml
- filename: wavelengthflow-com-sharing-api-openapi.yml
  format: yaml
  label: Wavelength Sharing API
  slug: wavelengthflow-com-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-sharing-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Wavelength Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Wavelength secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Wavelength
provider_slug: wavelengthflow-com
scheme_count: 2
schemes:
- bearerFormat: wlk_ API key
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/wavelengthflow-com-openapi.json
  type: http
- description: Wavelength account sign-in for agents (OAuth or auth.md registration).
  flows:
  - authorizationUrl: https://mcp.wavelengthflow.com/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://mcp.wavelengthflow.com/token
  name: agentOAuth
  sources:
  - openapi/wavelengthflow-com-openapi.json
  type: oauth2
slug: wavelengthflow-com-authentication
source_filename: wavelengthflow-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/wavelengthflow-com-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: wlk_ API key\n  sources:\n  - openapi/wavelengthflow-com-openapi.json\n- name: agentOAuth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.wavelengthflow.com/authorize\n    tokenUrl: https://mcp.wavelengthflow.com/token\n    scopes: 1\n  description: Wavelength account sign-in for agents (OAuth or auth.md registration).\n  sources:\n  - openapi/wavelengthflow-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/wavelengthflow-com/authentication/wavelengthflow-com-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Voice to Diagram
- Process Mapping
- Sales Engineering
- solution architecture
- Integration
- Workflow Automation
---
