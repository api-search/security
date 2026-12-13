---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sendora-se-broadcasts-api-openapi.yml
  format: yaml
  label: Sendora Broadcasts API
  slug: sendora-se-broadcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-broadcasts-api-openapi.yml
- filename: sendora-se-domains-api-openapi.yml
  format: yaml
  label: Sendora Domains API
  slug: sendora-se-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-domains-api-openapi.yml
- filename: sendora-se-erasures-api-openapi.yml
  format: yaml
  label: Sendora Erasures API
  slug: sendora-se-erasures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-erasures-api-openapi.yml
- filename: sendora-se-inbound-api-openapi.yml
  format: yaml
  label: Sendora Inbound API
  slug: sendora-se-inbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-inbound-api-openapi.yml
- filename: sendora-se-keys-api-openapi.yml
  format: yaml
  label: Sendora Keys API
  slug: sendora-se-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-keys-api-openapi.yml
- filename: sendora-se-message-events-api-openapi.yml
  format: yaml
  label: Sendora Message events API
  slug: sendora-se-message-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-message-events-api-openapi.yml
- filename: sendora-se-messages-api-openapi.yml
  format: yaml
  label: Sendora Messages API
  slug: sendora-se-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-messages-api-openapi.yml
- filename: sendora-se-not-tracked-list-api-openapi.yml
  format: yaml
  label: Sendora Not-tracked list API
  slug: sendora-se-not-tracked-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-not-tracked-list-api-openapi.yml
- filename: sendora-se-received-mail-api-openapi.yml
  format: yaml
  label: Sendora Received mail API
  slug: sendora-se-received-mail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-received-mail-api-openapi.yml
- filename: sendora-se-sending-api-openapi.yml
  format: yaml
  label: Sendora Sending API
  slug: sendora-se-sending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-sending-api-openapi.yml
- filename: sendora-se-servers-api-openapi.yml
  format: yaml
  label: Sendora Servers API
  slug: sendora-se-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-servers-api-openapi.yml
- filename: sendora-se-streams-api-openapi.yml
  format: yaml
  label: Sendora Streams API
  slug: sendora-se-streams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-streams-api-openapi.yml
- filename: sendora-se-suppressions-api-openapi.yml
  format: yaml
  label: Sendora Suppressions API
  slug: sendora-se-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-suppressions-api-openapi.yml
- filename: sendora-se-the-monthly-cap-api-openapi.yml
  format: yaml
  label: Sendora The monthly cap API
  slug: sendora-se-the-monthly-cap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-the-monthly-cap-api-openapi.yml
- filename: sendora-se-tracking-domains-api-openapi.yml
  format: yaml
  label: Sendora Tracking domains API
  slug: sendora-se-tracking-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-tracking-domains-api-openapi.yml
- filename: sendora-se-webhooks-api-openapi.yml
  format: yaml
  label: Sendora Webhooks API
  slug: sendora-se-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendora-se/openapi/sendora-se-webhooks-api-openapi.yml
auth_types: []
description: Sendora API uses an account key (ak_…) as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Sendora Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sendora declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Sendora
provider_slug: sendora-se
scheme_count: 1
schemes:
- evidence: Takes an account key (`ak_…`) as a bearer token.
  header: Authorization
  location: header
  name: Account key
  type: http-bearer
slug: sendora-se-authentication
source_filename: sendora-se-authentication.yml
source_heading: Authentication Profile
source_url: https://sendora.se/docs/api/get-v1-servers-id-tokens.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sendora.se/docs/api/get-v1-servers-id-tokens.md\nsources:\n- https://sendora.se/docs/api/get-v1-servers-id-tokens.md\n- https://sendora.se/docs/api/post-v1-servers-id-tokens.md\n- https://sendora.se/docs/api/get-v1-servers-id-tokens-tokenid.md\n- https://sendora.se/docs/api/delete-v1-servers-id-tokens-tokenid.md\ndescription: Sendora API uses an account key (ak_…) as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Account key\n  evidence: Takes an account key (`ak_…`) as a bearer token.\n  location: header\n  header: Authorization\nnote: No OAuth2, API key, or other authentication schemes are documented on the provided pages.\ndocs: https://sendora.se/docs/api/get-v1-servers-id-tokens.md\n"
source_yaml_url: https://artifacts.apis.io/sendora-se/authentication/sendora-se-authentication.yml
summary_line: 1 scheme
tags:
- Email
- Transactional
- Sweden
- Software-as-a-Service
---
