---
anonymous_access: false
api_key_in: []
api_specs:
- filename: truepic-ai-item-types-api-openapi.yml
  format: yaml
  label: Truepic AI Item Types API
  slug: truepic-ai-item-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-ai-item-types-api-openapi.yml
- filename: truepic-captures-api-openapi.yml
  format: yaml
  label: Truepic Captures API
  slug: truepic-captures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-captures-api-openapi.yml
- filename: truepic-enrollments-api-openapi.yml
  format: yaml
  label: Truepic Enrollments API
  slug: truepic-enrollments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-enrollments-api-openapi.yml
- filename: truepic-general-api-openapi.yml
  format: yaml
  label: Truepic General API
  slug: truepic-general-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-general-api-openapi.yml
- filename: truepic-inspection-types-api-openapi.yml
  format: yaml
  label: Truepic Inspection Types API
  slug: truepic-inspection-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-inspection-types-api-openapi.yml
- filename: truepic-inspections-api-openapi.yml
  format: yaml
  label: Truepic Inspections API
  slug: truepic-inspections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-inspections-api-openapi.yml
- filename: truepic-landing-pages-api-openapi.yml
  format: yaml
  label: Truepic Landing Pages API
  slug: truepic-landing-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-landing-pages-api-openapi.yml
- filename: truepic-lists-api-openapi.yml
  format: yaml
  label: Truepic Lists API
  slug: truepic-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-lists-api-openapi.yml
- filename: truepic-message-template-sets-api-openapi.yml
  format: yaml
  label: Truepic Message Template Sets API
  slug: truepic-message-template-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-message-template-sets-api-openapi.yml
- filename: truepic-operations-api-openapi.yml
  format: yaml
  label: Truepic Operations API
  slug: truepic-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-operations-api-openapi.yml
- filename: truepic-teams-api-openapi.yml
  format: yaml
  label: Truepic Teams API
  slug: truepic-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-teams-api-openapi.yml
- filename: truepic-text-api-openapi.yml
  format: yaml
  label: Truepic Text API
  slug: truepic-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-text-api-openapi.yml
- filename: truepic-users-api-openapi.yml
  format: yaml
  label: Truepic Users API
  slug: truepic-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-users-api-openapi.yml
- filename: truepic-webhooks-api-openapi.yml
  format: yaml
  label: Truepic Webhooks API
  slug: truepic-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-webhooks-api-openapi.yml
- filename: truepic-website-forms-api-openapi.yml
  format: yaml
  label: Truepic Website Forms API
  slug: truepic-website-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-website-forms-api-openapi.yml
- filename: truepic-open-api-api-openapi.yml
  format: yaml
  label: Truepic Open API
  slug: truepic-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truepic/openapi/truepic-open-api-api-openapi.yml
auth_types: []
description: Vision API v3 uses OAuth 2.0 client credentials (JWT bearer access tokens, valid 72 hours); the Lens API uses Truepic-issued API keys sent as Bearer tokens.
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: Truepic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Truepic declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: Truepic
provider_slug: truepic
scheme_count: 5
schemes:
- api: Truepic Vision API
  audience: https://vision-api.truepic.com
  evidence: The spec's AccessToken scheme states "Each access token is valid for 72 hours" and tokens are requested from the authorization service's token endpoint.
  flows:
  - client_credentials
  how_to_obtain: Generate API credentials (client_id and client_secret) in the Vision Dashboard under Settings > API Integration > Generate API Credentials. Credentials are per organization and not separated by environment.
  name: OAuth2ClientCredentials
  scopes: none declared
  token_url: https://vision-auth.truepic.com/oauth/token
  type: oauth2
- api: Truepic Vision API
  bearer_format: JWT
  header: Authorization
  name: AccessToken
  type: http-bearer
- api: Truepic Lens API
  bearer_format: API Key
  docs: https://vision.truepic.dev/docs/lens-api-getting-started#authenticate
  header: Authorization
  how_to_obtain: '"At this time, API keys are managed internally by the Truepic team." Each org unit can have one or more API keys, each scoped to specific permissions.'
  name: apiKey
  type: http-bearer
- description: Outbound webhooks are signed (t=timestamp, s=Base64-encoded HMAC SHA-256 digest with a shared secret).
  docs: https://vision.truepic.dev/docs/webhook-setup
  header: truepic-signature
  name: Webhook signature
  type: hmac-signature
- description: Dashboard sign-in via Okta SSO (not API authentication).
  docs: https://vision.truepic.dev/docs/okta-sso
  name: Okta SSO
  type: sso
slug: truepic-authentication
source_filename: truepic-authentication.yml
source_heading: Authentication Profile
source_url: https://vision.truepic.dev/docs/get-api-access
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://vision.truepic.dev/docs/get-api-access\nsources:\n- https://vision.truepic.dev/docs/get-api-access\n- https://vision.truepic.dev/docs/lens-api-getting-started\n- openapi/truepic-vision-api-v3-api-openapi.yml\n- openapi/truepic-lens-api-v1-api-openapi.yml\ndocs: https://vision.truepic.dev/docs/get-api-access\ndescription: Vision API v3 uses OAuth 2.0 client credentials (JWT bearer access tokens, valid 72 hours); the Lens API uses Truepic-issued API keys sent as Bearer tokens.\nschemes:\n- type: oauth2\n  name: OAuth2ClientCredentials\n  api: Truepic Vision API\n  flows:\n  - client_credentials\n  token_url: https://vision-auth.truepic.com/oauth/token\n  audience: https://vision-api.truepic.com\n  scopes: none declared\n  how_to_obtain: Generate API credentials (client_id and client_secret) in the Vision Dashboard under Settings > API Integration > Generate API Credentials. Credentials are per organization and not separated\
  \ by environment.\n  evidence: The spec's AccessToken scheme states \"Each access token is valid for 72 hours\" and tokens are requested from the authorization service's token endpoint.\n- type: http-bearer\n  name: AccessToken\n  api: Truepic Vision API\n  header: Authorization\n  bearer_format: JWT\n- type: http-bearer\n  name: apiKey\n  api: Truepic Lens API\n  header: Authorization\n  bearer_format: API Key\n  how_to_obtain: '\"At this time, API keys are managed internally by the Truepic team.\" Each org unit can have one or more API keys, each scoped to specific permissions.'\n  docs: https://vision.truepic.dev/docs/lens-api-getting-started#authenticate\n- type: hmac-signature\n  name: Webhook signature\n  header: truepic-signature\n  description: Outbound webhooks are signed (t=timestamp, s=Base64-encoded HMAC SHA-256 digest with a shared secret).\n  docs: https://vision.truepic.dev/docs/webhook-setup\n- type: sso\n  name: Okta SSO\n  description: Dashboard sign-in via Okta SSO (not\
  \ API authentication).\n  docs: https://vision.truepic.dev/docs/okta-sso\n"
source_yaml_url: https://artifacts.apis.io/truepic/authentication/truepic-authentication.yml
summary_line: 5 schemes
tags:
- Company
- Photo Authentication
- Video Authentication
- Virtual Inspections
- Fraud Prevention
- Content Provenance
- Insurance
- Lending
---
