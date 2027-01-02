---
anonymous_access: false
api_key_in: []
api_specs:
- filename: signapi-dev-balance-api-openapi.yml
  format: yaml
  label: Sign API Balance API
  slug: signapi-dev-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-balance-api-openapi.yml
- filename: signapi-dev-bulk-sends-api-openapi.yml
  format: yaml
  label: Sign API Bulk Sends API
  slug: signapi-dev-bulk-sends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-bulk-sends-api-openapi.yml
- filename: signapi-dev-deliverables-api-openapi.yml
  format: yaml
  label: Sign API Deliverables API
  slug: signapi-dev-deliverables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-deliverables-api-openapi.yml
- filename: signapi-dev-envelopes-api-openapi.yml
  format: yaml
  label: Sign API Envelopes API
  slug: signapi-dev-envelopes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-envelopes-api-openapi.yml
- filename: signapi-dev-events-api-openapi.yml
  format: yaml
  label: Sign API Events API
  slug: signapi-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-events-api-openapi.yml
- filename: signapi-dev-recipients-api-openapi.yml
  format: yaml
  label: Sign API Recipients API
  slug: signapi-dev-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-recipients-api-openapi.yml
- filename: signapi-dev-senders-api-openapi.yml
  format: yaml
  label: Sign API Senders API
  slug: signapi-dev-senders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-senders-api-openapi.yml
- filename: signapi-dev-signing-groups-api-openapi.yml
  format: yaml
  label: Sign API Signing Groups API
  slug: signapi-dev-signing-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-signing-groups-api-openapi.yml
- filename: signapi-dev-templates-api-openapi.yml
  format: yaml
  label: Sign API Templates API
  slug: signapi-dev-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-templates-api-openapi.yml
- filename: signapi-dev-uploads-api-openapi.yml
  format: yaml
  label: Sign API Uploads API
  slug: signapi-dev-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-uploads-api-openapi.yml
- filename: signapi-dev-webhooks-api-openapi.yml
  format: yaml
  label: Sign API Webhooks API
  slug: signapi-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signapi-dev/openapi/signapi-dev-webhooks-api-openapi.yml
auth_types: []
description: Authentication for Sign API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Sign API Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sign API declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Sign API
provider_slug: signapi-dev
scheme_count: 1
schemes:
- evidence: Check that the request sends an active API key in the `X-API-Key` header, for the mode you want.
  location: header
  name: X-API-Key
  type: apiKey
slug: signapi-dev-authentication
source_filename: signapi-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://signapi.dev/docs/authentication.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://signapi.dev/docs/authentication.md\nsources:\n- https://signapi.dev/docs/authentication.md\n- https://signapi.dev/docs/errors/api_key_invalid.md\n- https://signapi.dev/docs/authentication\n- https://signapi.dev/docs/migrate\ndescription: Authentication for Sign API\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: Check that the request sends an active API key in the `X-API-Key` header, for the mode you want.\n  location: header\ndocs: https://signapi.dev/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/signapi-dev/authentication/signapi-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- E-Signature
- Documents
- PDF
- Webhook
- Embedded Signing
---
