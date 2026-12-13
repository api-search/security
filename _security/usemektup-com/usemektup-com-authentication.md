---
anonymous_access: false
api_key_in: []
api_specs:
- filename: usemektup-com-account-api-openapi.yml
  format: yaml
  label: Mektup Account API
  slug: usemektup-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-account-api-openapi.yml
- filename: usemektup-com-billing-api-openapi.yml
  format: yaml
  label: Mektup Billing API
  slug: usemektup-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-billing-api-openapi.yml
- filename: usemektup-com-contacts-api-openapi.yml
  format: yaml
  label: Mektup Contacts API
  slug: usemektup-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-contacts-api-openapi.yml
- filename: usemektup-com-domains-api-openapi.yml
  format: yaml
  label: Mektup Domains API
  slug: usemektup-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-domains-api-openapi.yml
- filename: usemektup-com-drafts-api-openapi.yml
  format: yaml
  label: Mektup Drafts API
  slug: usemektup-com-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-drafts-api-openapi.yml
- filename: usemektup-com-folders-api-openapi.yml
  format: yaml
  label: Mektup Folders API
  slug: usemektup-com-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-folders-api-openapi.yml
- filename: usemektup-com-forwarding-api-openapi.yml
  format: yaml
  label: Mektup Forwarding API
  slug: usemektup-com-forwarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-forwarding-api-openapi.yml
- filename: usemektup-com-identity-api-openapi.yml
  format: yaml
  label: Mektup Identity API
  slug: usemektup-com-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-identity-api-openapi.yml
- filename: usemektup-com-mailboxes-api-openapi.yml
  format: yaml
  label: Mektup Mailboxes API
  slug: usemektup-com-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-mailboxes-api-openapi.yml
- filename: usemektup-com-messages-api-openapi.yml
  format: yaml
  label: Mektup Messages API
  slug: usemektup-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-messages-api-openapi.yml
- filename: usemektup-com-sending-api-openapi.yml
  format: yaml
  label: Mektup Sending API
  slug: usemektup-com-sending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-sending-api-openapi.yml
- filename: usemektup-com-vacation-api-openapi.yml
  format: yaml
  label: Mektup Vacation API
  slug: usemektup-com-vacation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-vacation-api-openapi.yml
- filename: usemektup-com-webhooks-api-openapi.yml
  format: yaml
  label: Mektup Webhooks API
  slug: usemektup-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-webhooks-api-openapi.yml
- filename: usemektup-com-api-keys-api-openapi.yml
  format: yaml
  label: Mektup API Keys API
  slug: usemektup-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usemektup-com/openapi/usemektup-com-api-keys-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Mektup Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mektup secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Mektup
provider_slug: usemektup-com
scheme_count: 1
schemes:
- bearerFormat: mek_live_...
  description: Bearer token API key, minted per-account. Shown once at creation, only a SHA-256 hash is stored server-side. Dashboard requests may alternatively authenticate via a Clerk session, not relevant for programmatic/agent integration.
  name: ApiKeyAuth
  scheme: bearer
  sources:
  - openapi/usemektup-com-openapi.yaml
  type: http
slug: usemektup-com-authentication
source_filename: usemektup-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/usemektup-com-openapi.yaml\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKeyAuth\n  type: http\n  scheme: bearer\n  bearerFormat: mek_live_...\n  description: Bearer token API key, minted per-account. Shown once at creation, only a SHA-256\n    hash is stored server-side. Dashboard requests may alternatively authenticate via a Clerk\n    session, not relevant for programmatic/agent integration.\n  sources:\n  - openapi/usemektup-com-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/usemektup-com/authentication/usemektup-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Email
- AI Agents
- Software-as-a-Service
- Programmable
---
