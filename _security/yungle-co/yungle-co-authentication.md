---
anonymous_access: false
api_key_in: []
api_specs:
- filename: yungle-co-account-api-openapi.yml
  format: yaml
  label: Yungle Account API
  slug: yungle-co-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yungle-co/openapi/yungle-co-account-api-openapi.yml
- filename: yungle-co-collections-api-openapi.yml
  format: yaml
  label: Yungle Collections API
  slug: yungle-co-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yungle-co/openapi/yungle-co-collections-api-openapi.yml
- filename: yungle-co-contacts-api-openapi.yml
  format: yaml
  label: Yungle Contacts API
  slug: yungle-co-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yungle-co/openapi/yungle-co-contacts-api-openapi.yml
- filename: yungle-co-downloads-api-openapi.yml
  format: yaml
  label: Yungle Downloads API
  slug: yungle-co-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yungle-co/openapi/yungle-co-downloads-api-openapi.yml
- filename: yungle-co-transfers-api-openapi.yml
  format: yaml
  label: Yungle Transfers API
  slug: yungle-co-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yungle-co/openapi/yungle-co-transfers-api-openapi.yml
- filename: yungle-co-upload-requests-api-openapi.yml
  format: yaml
  label: Yungle Upload requests API
  slug: yungle-co-upload-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yungle-co/openapi/yungle-co-upload-requests-api-openapi.yml
- filename: yungle-co-webhooks-api-openapi.yml
  format: yaml
  label: Yungle Webhooks API
  slug: yungle-co-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yungle-co/openapi/yungle-co-webhooks-api-openapi.yml
auth_types: []
description: Authentication schemes for Yungle API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Yungle Authentication
name_suffix: Authentication
oauth_flows: []
overview: Yungle declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Yungle
provider_slug: yungle-co
scheme_count: 1
schemes:
- evidence: 'Pass the key in the `Authorization` header on every request:'
  header: Authorization
  how_to_obtain: Create keys in Settings → API keys
  location: header
  name: Authorization
  type: apiKey
slug: yungle-co-authentication
source_filename: yungle-co-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.yungle.co/authentication.md
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.yungle.co/authentication.md\nsources:\n- https://docs.yungle.co/authentication.md\n- https://docs.yungle.co/api-reference/webhooks/replace-the-signing-secret.md\n- https://docs.yungle.co/quickstart.md\ndescription: Authentication schemes for Yungle API\nschemes:\n- type: apiKey\n  name: Authorization\n  evidence: 'Pass the key in the `Authorization` header on every request:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create keys in Settings → API keys\nnote: OAuth is mentioned for AI assistants but no concrete flow details are provided on the pages.\ndocs: https://docs.yungle.co/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/yungle-co/authentication/yungle-co-authentication.yml
summary_line: 1 scheme
tags:
- File Transfer
- End-to-End Encryption
- Sustainability
- Developer Tools
---
