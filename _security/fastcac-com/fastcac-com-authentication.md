---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fastcac-com-account-api-openapi.yml
  format: yaml
  label: FastCAC Account API
  slug: fastcac-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-account-api-openapi.yml
- filename: fastcac-com-balance-api-openapi.yml
  format: yaml
  label: FastCAC Balance API
  slug: fastcac-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-balance-api-openapi.yml
- filename: fastcac-com-identities-api-openapi.yml
  format: yaml
  label: FastCAC Identities API
  slug: fastcac-com-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-identities-api-openapi.yml
- filename: fastcac-com-lookup-api-openapi.yml
  format: yaml
  label: FastCAC Lookup API
  slug: fastcac-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-lookup-api-openapi.yml
- filename: fastcac-com-monitoring-api-openapi.yml
  format: yaml
  label: FastCAC Monitoring API
  slug: fastcac-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-monitoring-api-openapi.yml
- filename: fastcac-com-names-api-openapi.yml
  format: yaml
  label: FastCAC Names API
  slug: fastcac-com-names-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-names-api-openapi.yml
- filename: fastcac-com-post-incorporation-api-openapi.yml
  format: yaml
  label: FastCAC Post Incorporation API
  slug: fastcac-com-post-incorporation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-post-incorporation-api-openapi.yml
- filename: fastcac-com-registrations-api-openapi.yml
  format: yaml
  label: FastCAC Registrations API
  slug: fastcac-com-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-registrations-api-openapi.yml
- filename: fastcac-com-test-helpers-api-openapi.yml
  format: yaml
  label: FastCAC Test helpers API
  slug: fastcac-com-test-helpers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-test-helpers-api-openapi.yml
- filename: fastcac-com-verification-api-openapi.yml
  format: yaml
  label: FastCAC Verification API
  slug: fastcac-com-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-verification-api-openapi.yml
- filename: fastcac-com-webhook-events-api-openapi.yml
  format: yaml
  label: FastCAC Webhook events API
  slug: fastcac-com-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-webhook-events-api-openapi.yml
- filename: fastcac-com-webhooks-api-openapi.yml
  format: yaml
  label: FastCAC Webhooks API
  slug: fastcac-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fastcac-com/openapi/fastcac-com-webhooks-api-openapi.yml
auth_types: []
description: FastCAC uses a bearer token sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: FastCAC Authentication
name_suffix: Authentication
oauth_flows: []
overview: FastCAC declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: FastCAC
provider_slug: fastcac-com
scheme_count: 1
schemes:
- evidence: 'Send your secret key as a bearer token on every request except `GET /v1/health` and `GET /v1/openapi.json`:'
  header: Authorization
  how_to_obtain: Create, roll and revoke keys on the dashboard's API keys page.
  location: header
  name: apiKey
  type: http-bearer
slug: fastcac-com-authentication
source_filename: fastcac-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.fastcac.com/authentication.md
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.fastcac.com/authentication.md\nsources:\n- https://docs.fastcac.com/authentication.md\n- https://docs.fastcac.com/api-reference/account/check-your-api-key.md\n- https://docs.fastcac.com/api-reference/webhooks/the-signing-secret.md\n- https://docs.fastcac.com/api-reference/webhooks/rotate-the-signing-secret.md\ndescription: FastCAC uses a bearer token sent in the Authorization header.\nschemes:\n- type: http-bearer\n  name: apiKey\n  evidence: 'Send your secret key as a bearer token on every request except `GET /v1/health` and `GET /v1/openapi.json`:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create, roll and revoke keys on the dashboard's API keys page.\nnote: No OAuth2, API key in query/body, or other authentication methods are documented.\ndocs: https://docs.fastcac.com/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/fastcac-com/authentication/fastcac-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Business Registration
- Nigeria
- FinTech
- AI Assistant
---
