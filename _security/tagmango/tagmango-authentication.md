---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tagmango-openapi-generated.yml
  format: yaml
  label: TagMango External API
  slug: tagmango-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagmango/openapi/_ae-authored/tagmango-openapi-generated.yml
- filename: tagmango-openapi-generated.yml
  format: yaml
  label: TagMango Integration APIs and Webhooks
  slug: tagmango-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tagmango/openapi/_ae-authored/tagmango-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: TagMango Authentication
name_suffix: Authentication
oauth_flows: []
overview: TagMango declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: TagMango
provider_slug: tagmango
scheme_count: 3
schemes:
- applies_to: External API (/api/v1/external/*)
  bearerFormat: JWT
  description: 'All API requests require authentication via a Bearer token (JWT). Header: Authorization: Bearer <your-api-key>.'
  name: bearer
  obtain: The API reference is available for coaches in Ultimate plan only. If you are in Ultimate plan, please contact your account manager to obtain your API key.
  required_headers:
  - description: Your whitelabel dashboard domain (e.g., yourhost.tagmango.com)
    name: x-whitelabel-host
    required: true
  - description: Timezone offset in minutes (e.g., 330 for IST)
    name: x-timezone-offset
    required: false
  scheme: bearer
  type: http
- applies_to: Integration APIs (/integration/action/*) and webhook management (/api/v1/integration/webhook/webhook)
  in: header
  name: x-api-key
  obtain: Your Dashboard > Automation > Platform Integrations
  parameter: x-api-key
  type: apiKey
- applies_to: GET /api/v1/external/auth/verify-token (deprecated) and its v2 successor
  description: TagMango appends the logged-in user's JWT refresh token as a refreshToken query parameter when it redirects to a custom application registered in the dashboard menu; the app exchanges it for user details. Documented as "Public endpoint; no API key is required."
  name: dashboard-refresh-token
  type: query-token
slug: tagmango-authentication
source_filename: tagmango-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.tagmango.com/docs/api-reference/authentication
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.tagmango.com/docs/api-reference/authentication\ndocs: https://docs.tagmango.com/docs/api-reference/authentication\nsources:\n- https://docs.tagmango.com/docs/api-reference/authentication\n- https://docs.tagmango.com/docs/api-reference/api-keys\n- https://docs.tagmango.com/docs/integration-apis\n- https://docs.tagmango.com/docs/webhooks\n- https://docs.tagmango.com/docs/api-reference/authentication/verifyAuthToken\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  applies_to: External API (/api/v1/external/*)\n  description: 'All API requests require authentication via a Bearer token (JWT). Header: Authorization: Bearer <your-api-key>.'\n  required_headers:\n  - name: x-whitelabel-host\n    required: true\n    description: Your whitelabel dashboard domain (e.g., yourhost.tagmango.com)\n  - name: x-timezone-offset\n    required: false\n    description: Timezone offset in minutes (e.g.,\
  \ 330 for IST)\n  obtain: The API reference is available for coaches in Ultimate plan only. If you are in Ultimate plan, please contact\n    your account manager to obtain your API key.\n- name: x-api-key\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  applies_to: Integration APIs (/integration/action/*) and webhook management (/api/v1/integration/webhook/webhook)\n  obtain: Your Dashboard > Automation > Platform Integrations\n- name: dashboard-refresh-token\n  type: query-token\n  applies_to: GET /api/v1/external/auth/verify-token (deprecated) and its v2 successor\n  description: TagMango appends the logged-in user's JWT refresh token as a refreshToken query parameter when it\n    redirects to a custom application registered in the dashboard menu; the app exchanges it for user details.\n    Documented as \"Public endpoint; no API key is required.\"\noauth2: false\nnote: No OAuth 2.0 flow or scopes are documented. API keys are issued per creator by an account manager (External\
  \ API)\n  or from the dashboard (Integration APIs and webhooks).\n"
source_yaml_url: https://artifacts.apis.io/tagmango/authentication/tagmango-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Creator Economy
- Courses
- Community
- Coaching
- Webhook
- Payments
---
