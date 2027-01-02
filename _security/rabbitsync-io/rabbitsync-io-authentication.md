---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rabbitsync-io-appservice-api-openapi.yml
  format: yaml
  label: RabbitSync App Service API
  slug: rabbitsync-io-appservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitsync-io/openapi/rabbitsync-io-appservice-api-openapi.yml
- filename: rabbitsync-io-callerservice-api-openapi.yml
  format: yaml
  label: RabbitSync Caller Service API
  slug: rabbitsync-io-callerservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitsync-io/openapi/rabbitsync-io-callerservice-api-openapi.yml
- filename: rabbitsync-io-issueservice-api-openapi.yml
  format: yaml
  label: RabbitSync Issue Service API
  slug: rabbitsync-io-issueservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitsync-io/openapi/rabbitsync-io-issueservice-api-openapi.yml
- filename: rabbitsync-io-runservice-api-openapi.yml
  format: yaml
  label: RabbitSync Run Service API
  slug: rabbitsync-io-runservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitsync-io/openapi/rabbitsync-io-runservice-api-openapi.yml
- filename: rabbitsync-io-syncservice-api-openapi.yml
  format: yaml
  label: RabbitSync Sync Service API
  slug: rabbitsync-io-syncservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rabbitsync-io/openapi/rabbitsync-io-syncservice-api-openapi.yml
auth_types: []
description: Authentication schemes for RabbitSync API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: RabbitSync Authentication
name_suffix: Authentication
oauth_flows: []
overview: RabbitSync declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: RabbitSync
provider_slug: rabbitsync-io
scheme_count: 1
schemes:
- evidence: 'Every call to the API carries an API key, in the `Authorization` header:'
  header: Authorization
  how_to_obtain: Create a key in the console under Settings → API keys.
  location: header
  name: API key
  type: apiKey
slug: rabbitsync-io-authentication
source_filename: rabbitsync-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.rabbitsync.io/api/authentication.md
source_yaml: "generated: '2026-12-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.rabbitsync.io/api/authentication.md\nsources:\n- https://docs.rabbitsync.io/api/authentication.md\n- https://docs.rabbitsync.io/api/errors/invalid-api-key.md\n- https://docs.rabbitsync.io/getting-started/how-it-works.md\n- https://docs.rabbitsync.io/getting-started/quickstart.md\ndescription: Authentication schemes for RabbitSync API\nschemes:\n- type: apiKey\n  name: API key\n  evidence: 'Every call to the API carries an API key, in the `Authorization` header:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the console under Settings → API keys.\nnote: RabbitSync uses only API key authentication; no OAuth2 or other schemes are documented.\ndocs: https://docs.rabbitsync.io/api/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/rabbitsync-io/authentication/rabbitsync-io-authentication.yml
summary_line: 1 scheme
tags:
- Data Sync
- AI Mapping
- Two‑Way Sync
---
