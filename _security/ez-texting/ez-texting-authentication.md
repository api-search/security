---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ez-texting-blocks-api-openapi.yml
  format: yaml
  label: EZ Texting Blocks API
  slug: ez-texting-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-blocks-api-openapi.yml
- filename: ez-texting-contact-fields-api-openapi.yml
  format: yaml
  label: EZ Texting Contact Fields API
  slug: ez-texting-contact-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-contact-fields-api-openapi.yml
- filename: ez-texting-contact-groups-api-openapi.yml
  format: yaml
  label: EZ Texting Contact Groups API
  slug: ez-texting-contact-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-contact-groups-api-openapi.yml
- filename: ez-texting-contacts-api-openapi.yml
  format: yaml
  label: EZ Texting Contacts API
  slug: ez-texting-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-contacts-api-openapi.yml
- filename: ez-texting-conversations-api-openapi.yml
  format: yaml
  label: EZ Texting Conversations API
  slug: ez-texting-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-conversations-api-openapi.yml
- filename: ez-texting-credits-api-openapi.yml
  format: yaml
  label: EZ Texting Credits API
  slug: ez-texting-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-credits-api-openapi.yml
- filename: ez-texting-keywords-api-openapi.yml
  format: yaml
  label: EZ Texting Keywords API
  slug: ez-texting-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-keywords-api-openapi.yml
- filename: ez-texting-media-files-api-openapi.yml
  format: yaml
  label: EZ Texting Media Files API
  slug: ez-texting-media-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-media-files-api-openapi.yml
- filename: ez-texting-message-reports-api-openapi.yml
  format: yaml
  label: EZ Texting Message Reports API
  slug: ez-texting-message-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-message-reports-api-openapi.yml
- filename: ez-texting-message-templates-api-openapi.yml
  format: yaml
  label: EZ Texting Message Templates API
  slug: ez-texting-message-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-message-templates-api-openapi.yml
- filename: ez-texting-messages-api-openapi.yml
  format: yaml
  label: EZ Texting Messages API
  slug: ez-texting-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-messages-api-openapi.yml
- filename: ez-texting-tokens-api-openapi.yml
  format: yaml
  label: EZ Texting Tokens API
  slug: ez-texting-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-tokens-api-openapi.yml
- filename: ez-texting-webhooks-api-openapi.yml
  format: yaml
  label: EZ Texting Webhooks API
  slug: ez-texting-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ez-texting/openapi/ez-texting-webhooks-api-openapi.yml
auth_types: []
description: Authentication with Basic Auth or OAuth 2.0 tokens.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: EZ Texting Authentication
name_suffix: Authentication
oauth_flows: []
overview: EZ Texting declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: EZ Texting
provider_slug: ez-texting
scheme_count: 2
schemes:
- evidence: Authenticate with Basic Auth or OAuth 2.0 tokens.
  header: Authorization
  how_to_obtain: Your username and password are the same ones you use to log in to the EZ Texting web app.
  location: header
  name: Basic Auth
  type: http-basic
- evidence: OAuth 2.0 bearer token
  header: Authorization
  how_to_obtain: POST https://a.eztexting.com/v1/tokens/create with JSON body containing appKey and appSecret.
  location: header
  name: OAuth 2.0 bearer token
  scopes:
  - read
  - write
  token_url: http://nova-app.stg0.cf.wtf/oauth_token/generate/swagger
  type: oauth2
slug: ez-texting-authentication
source_filename: ez-texting-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.eztexting.com/docs/authentication.md
source_yaml: "generated: '2026-12-01'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.eztexting.com/docs/authentication.md\nsources:\n- https://developers.eztexting.com/docs/authentication.md\n- https://developers.eztexting.com/reference/create_5-1.md\n- https://developers.eztexting.com/reference/refresh-1.md\n- https://developers.eztexting.com/reference/revoke-1.md\ndescription: Authentication with Basic Auth or OAuth 2.0 tokens.\nschemes:\n- type: http-basic\n  name: Basic Auth\n  evidence: Authenticate with Basic Auth or OAuth 2.0 tokens.\n  location: header\n  header: Authorization\n  how_to_obtain: Your username and password are the same ones you use to log in to the EZ Texting web app.\n- type: oauth2\n  name: OAuth 2.0 bearer token\n  evidence: OAuth 2.0 bearer token\n  location: header\n  header: Authorization\n  token_url: http://nova-app.stg0.cf.wtf/oauth_token/generate/swagger\n  scopes:\n  - read\n  - write\n  how_to_obtain: POST https://a.eztexting.com/v1/tokens/create\
  \ with JSON body containing appKey and appSecret.\ndocs: https://developers.eztexting.com/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/ez-texting/authentication/ez-texting-authentication.yml
summary_line: 2 schemes
tags:
- SMS
- Marketing
- Communications
- Automation
---
