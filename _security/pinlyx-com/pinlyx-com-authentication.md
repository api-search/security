---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pinlyx-com-accounts-api-openapi.yml
  format: yaml
  label: Pinlyx Accounts API
  slug: pinlyx-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinlyx-com/openapi/pinlyx-com-accounts-api-openapi.yml
- filename: pinlyx-com-analytics-api-openapi.yml
  format: yaml
  label: Pinlyx Analytics API
  slug: pinlyx-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinlyx-com/openapi/pinlyx-com-analytics-api-openapi.yml
- filename: pinlyx-com-contacts-api-openapi.yml
  format: yaml
  label: Pinlyx Contacts API
  slug: pinlyx-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinlyx-com/openapi/pinlyx-com-contacts-api-openapi.yml
- filename: pinlyx-com-conversations-api-openapi.yml
  format: yaml
  label: Pinlyx Conversations API
  slug: pinlyx-com-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinlyx-com/openapi/pinlyx-com-conversations-api-openapi.yml
- filename: pinlyx-com-deals-api-openapi.yml
  format: yaml
  label: Pinlyx Deals API
  slug: pinlyx-com-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinlyx-com/openapi/pinlyx-com-deals-api-openapi.yml
- filename: pinlyx-com-email-api-openapi.yml
  format: yaml
  label: Pinlyx Email API
  slug: pinlyx-com-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinlyx-com/openapi/pinlyx-com-email-api-openapi.yml
- filename: pinlyx-com-finance-api-openapi.yml
  format: yaml
  label: Pinlyx Finance API
  slug: pinlyx-com-finance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinlyx-com/openapi/pinlyx-com-finance-api-openapi.yml
- filename: pinlyx-com-jobs-api-openapi.yml
  format: yaml
  label: Pinlyx Jobs API
  slug: pinlyx-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinlyx-com/openapi/pinlyx-com-jobs-api-openapi.yml
- filename: pinlyx-com-me-api-openapi.yml
  format: yaml
  label: Pinlyx Me API
  slug: pinlyx-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinlyx-com/openapi/pinlyx-com-me-api-openapi.yml
- filename: pinlyx-com-pipelines-api-openapi.yml
  format: yaml
  label: Pinlyx Pipelines API
  slug: pinlyx-com-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinlyx-com/openapi/pinlyx-com-pipelines-api-openapi.yml
- filename: pinlyx-com-sequences-api-openapi.yml
  format: yaml
  label: Pinlyx Sequences API
  slug: pinlyx-com-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinlyx-com/openapi/pinlyx-com-sequences-api-openapi.yml
- filename: pinlyx-com-social-api-openapi.yml
  format: yaml
  label: Pinlyx Social API
  slug: pinlyx-com-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinlyx-com/openapi/pinlyx-com-social-api-openapi.yml
- filename: pinlyx-com-tasks-api-openapi.yml
  format: yaml
  label: Pinlyx Tasks API
  slug: pinlyx-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinlyx-com/openapi/pinlyx-com-tasks-api-openapi.yml
- filename: pinlyx-com-telegrammessages-api-openapi.yml
  format: yaml
  label: Pinlyx Telegram Messages API
  slug: pinlyx-com-telegrammessages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinlyx-com/openapi/pinlyx-com-telegrammessages-api-openapi.yml
- filename: pinlyx-com-twittermessages-api-openapi.yml
  format: yaml
  label: Pinlyx Twitter Messages API
  slug: pinlyx-com-twittermessages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinlyx-com/openapi/pinlyx-com-twittermessages-api-openapi.yml
- filename: pinlyx-com-webhooks-api-openapi.yml
  format: yaml
  label: Pinlyx Webhooks API
  slug: pinlyx-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinlyx-com/openapi/pinlyx-com-webhooks-api-openapi.yml
- filename: pinlyx-com-ai-agents-api-openapi.yml
  format: yaml
  label: Pinlyx AI Agents API
  slug: pinlyx-com-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinlyx-com/openapi/pinlyx-com-ai-agents-api-openapi.yml
- filename: pinlyx-com-api-keys-api-openapi.yml
  format: yaml
  label: Pinlyx API Keys API
  slug: pinlyx-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinlyx-com/openapi/pinlyx-com-api-keys-api-openapi.yml
- filename: pinlyx-com-social-media-api-openapi.yml
  format: yaml
  label: Pinlyx Social Media API
  slug: pinlyx-com-social-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinlyx-com/openapi/pinlyx-com-social-media-api-openapi.yml
- filename: pinlyx-com-social-posts-api-openapi.yml
  format: yaml
  label: Pinlyx Social Posts API
  slug: pinlyx-com-social-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinlyx-com/openapi/pinlyx-com-social-posts-api-openapi.yml
auth_types: []
description: Authentication schemes for Pinlyx API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pinlyx Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pinlyx declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Pinlyx
provider_slug: pinlyx-com
scheme_count: 2
schemes:
- evidence: Every request to the Pinlyx API is authenticated with an API key sent as a bearer token.
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
- evidence: For those, the same key is also accepted in an X-Api-Key header, with the same scopes and rate limit.
  header: X-Api-Key
  location: header
  name: X-Api-Key
  type: apiKey
slug: pinlyx-com-authentication
source_filename: pinlyx-com-authentication.yml
source_heading: Authentication Profile
source_url: https://pinlyx.com/glossary/dkim
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pinlyx.com/glossary/dkim\nsources:\n- https://pinlyx.com/glossary/dkim\n- https://pinlyx.com/glossary/api-scope\n- https://docs.pinlyx.com/developers/authentication/\n- https://pinlyx.com/glossary/session-string\ndescription: Authentication schemes for Pinlyx API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Every request to the Pinlyx API is authenticated with an API key sent as a bearer token.\n  location: header\n  header: Authorization\n- type: apiKey\n  name: X-Api-Key\n  evidence: For those, the same key is also accepted in an X-Api-Key header, with the same scopes and rate limit.\n  location: header\n  header: X-Api-Key\nnote: No OAuth2 or other authentication methods are documented on the provided pages.\ndocs: https://pinlyx.com/glossary/dkim\n"
source_yaml_url: https://artifacts.apis.io/pinlyx-com/authentication/pinlyx-com-authentication.yml
summary_line: 2 schemes
tags:
- CRM
- Artificial Intelligence
- Messaging
- Small Business
- Omnichannel
---
