---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: fly-io-machines-api-openapi.yml
  format: yaml
  label: Fly.io Machines API
  slug: machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-machines-api-openapi.yml
- filename: fly-io-extensions-api-openapi.yml
  format: yaml
  label: Fly.io Extensions API
  slug: extensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-extensions-api-openapi.yml
- filename: fly-io-apps-api-openapi.yml
  format: yaml
  label: fly-io Apps API
  slug: fly-io-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-apps-api-openapi.yml
- filename: fly-io-sso-api-openapi.yml
  format: yaml
  label: fly-io SSO API
  slug: fly-io-sso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-sso-api-openapi.yml
- filename: fly-io-tokens-api-openapi.yml
  format: yaml
  label: fly-io Tokens API
  slug: fly-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-tokens-api-openapi.yml
- filename: fly-io-volumes-api-openapi.yml
  format: yaml
  label: fly-io Volumes API
  slug: fly-io-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-volumes-api-openapi.yml
- filename: fly-io-webhooks-api-openapi.yml
  format: yaml
  label: fly-io Webhooks API
  slug: fly-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-webhooks-api-openapi.yml
- filename: fly-io-oauth-api-openapi.yml
  format: yaml
  label: Fly Io O Auth API
  slug: fly-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-oauth-api-openapi.yml
- filename: fly-io-organizations-api-openapi.yml
  format: yaml
  label: Fly Io Organizations API
  slug: fly-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-organizations-api-openapi.yml
- filename: fly-io-platform-api-openapi.yml
  format: yaml
  label: Fly Io Platform API
  slug: fly-io-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-platform-api-openapi.yml
- filename: fly-io-postgres-clusters-api-openapi.yml
  format: yaml
  label: Fly Io Postgres Clusters API
  slug: fly-io-postgres-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-postgres-clusters-api-openapi.yml
- filename: fly-io-secrets-api-openapi.yml
  format: yaml
  label: Fly Io Secrets API
  slug: fly-io-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-secrets-api-openapi.yml
- filename: fly-io-tls-certificates-api-openapi.yml
  format: yaml
  label: Fly Io TLS Certificates API
  slug: fly-io-tls-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-tls-certificates-api-openapi.yml
- filename: fly-io-mpp-api-openapi.yml
  format: yaml
  label: Fly Io Mpp API
  slug: fly-io-mpp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fly-io/openapi/fly-io-mpp-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Fly Io Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fly Io secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Fly Io
provider_slug: fly-io
scheme_count: 2
schemes:
- description: Shared secret provided by Fly.io to the extension provider. Fly.io includes this secret in an Authorization Bearer header on all requests to the provider's API for verification.
  name: flySharedSecret
  scheme: bearer
  sources:
  - openapi/fly-io-extensions-api-openapi.yml
  - openapi/fly-io-machines-api-openapi.yml
  type: http
- description: HMAC-SHA256 signature of the raw request body, computed using the webhook signing secret. Recipients must verify this signature before processing the payload.
  in: header
  name: webhookHmac
  parameter: X-Fly-Signature
  sources:
  - openapi/fly-io-extensions-api-openapi.yml
  type: apiKey
slug: fly-io-authentication
source_filename: fly-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/fly-io-extensions-api-openapi.yml, openapi/fly-io-machines-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: flySharedSecret\n  type: http\n  scheme: bearer\n  description: Shared secret provided by Fly.io to the extension provider. Fly.io includes this\n    secret in an Authorization Bearer header on all requests to the provider's API for verification.\n  sources:\n  - openapi/fly-io-extensions-api-openapi.yml\n  - openapi/fly-io-machines-api-openapi.yml\n- name: webhookHmac\n  type: apiKey\n  in: header\n  parameter: X-Fly-Signature\n  description: HMAC-SHA256 signature of the raw request body, computed using the webhook signing\n    secret. Recipients must verify this signature before processing the payload.\n  sources:\n  - openapi/fly-io-extensions-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/fly-io/authentication/fly-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Platform
- Infrastructure
- Edge Computing
- Networking
- Hosting
- Deployment
- Serverless
---
