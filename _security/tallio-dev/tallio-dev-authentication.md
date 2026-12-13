---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tallio-dev-connections-api-openapi.yml
  format: yaml
  label: Tallio Connections API
  slug: tallio-dev-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-connections-api-openapi.yml
- filename: tallio-dev-documents-api-openapi.yml
  format: yaml
  label: Tallio Documents API
  slug: tallio-dev-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-documents-api-openapi.yml
- filename: tallio-dev-events-api-openapi.yml
  format: yaml
  label: Tallio Events API
  slug: tallio-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-events-api-openapi.yml
- filename: tallio-dev-keys-api-openapi.yml
  format: yaml
  label: Tallio Keys API
  slug: tallio-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-keys-api-openapi.yml
- filename: tallio-dev-logs-api-openapi.yml
  format: yaml
  label: Tallio Logs API
  slug: tallio-dev-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-logs-api-openapi.yml
- filename: tallio-dev-lookups-api-openapi.yml
  format: yaml
  label: Tallio Lookups API
  slug: tallio-dev-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-lookups-api-openapi.yml
- filename: tallio-dev-merchants-api-openapi.yml
  format: yaml
  label: Tallio Merchants API
  slug: tallio-dev-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-merchants-api-openapi.yml
- filename: tallio-dev-meta-api-openapi.yml
  format: yaml
  label: Tallio Meta API
  slug: tallio-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-meta-api-openapi.yml
- filename: tallio-dev-privacy-api-openapi.yml
  format: yaml
  label: Tallio Privacy API
  slug: tallio-dev-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-privacy-api-openapi.yml
- filename: tallio-dev-stores-api-openapi.yml
  format: yaml
  label: Tallio Stores API
  slug: tallio-dev-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-stores-api-openapi.yml
- filename: tallio-dev-webhooks-api-openapi.yml
  format: yaml
  label: Tallio Webhooks API
  slug: tallio-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tallio-dev/openapi/tallio-dev-webhooks-api-openapi.yml
auth_types: []
description: Authentication uses an API key sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Tallio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tallio declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Tallio
provider_slug: tallio-dev
scheme_count: 1
schemes:
- evidence: 'The bearer challenge: send a vendor secret key as Authorization: Bearer <key> .'
  header: Authorization
  how_to_obtain: 'Obtain an API key from Tallio and include it as `Authorization: Bearer <key>` in each request.'
  location: header
  name: Bearer
  type: http-bearer
slug: tallio-dev-authentication
source_filename: tallio-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://tallio.dev/docs/api/keys
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://tallio.dev/docs/api/keys\nsources:\n- https://tallio.dev/docs/api/keys\n- https://tallio.dev/el/docs/api/keys\n- https://tallio.dev/fr/docs/api/keys\ndescription: Authentication uses an API key sent as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'The bearer challenge: send a vendor secret key as Authorization: Bearer <key> .'\n  location: header\n  header: Authorization\n  how_to_obtain: 'Obtain an API key from Tallio and include it as `Authorization: Bearer <key>` in each request.'\ndocs: https://tallio.dev/docs/api/keys\n"
source_yaml_url: https://artifacts.apis.io/tallio-dev/authentication/tallio-dev-authentication.yml
summary_line: 1 scheme
tags:
- E-Invoicing
- Greece
- France
- tax authority
- Software Integration
- Sandbox
---
