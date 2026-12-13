---
anonymous_access: false
api_key_in: []
api_specs:
- filename: winnr-app-account-api-openapi.yml
  format: yaml
  label: Winnr Account API
  slug: winnr-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-account-api-openapi.yml
- filename: winnr-app-brand-api-openapi.yml
  format: yaml
  label: Winnr Brand API
  slug: winnr-app-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-brand-api-openapi.yml
- filename: winnr-app-domains-api-openapi.yml
  format: yaml
  label: Winnr Domains API
  slug: winnr-app-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-domains-api-openapi.yml
- filename: winnr-app-email-user-templates-api-openapi.yml
  format: yaml
  label: Winnr Email User Templates API
  slug: winnr-app-email-user-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-email-user-templates-api-openapi.yml
- filename: winnr-app-email-users-api-openapi.yml
  format: yaml
  label: Winnr Email Users API
  slug: winnr-app-email-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-email-users-api-openapi.yml
- filename: winnr-app-export-api-openapi.yml
  format: yaml
  label: Winnr Export API
  slug: winnr-app-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-export-api-openapi.yml
- filename: winnr-app-inbox-api-openapi.yml
  format: yaml
  label: Winnr Inbox API
  slug: winnr-app-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-inbox-api-openapi.yml
- filename: winnr-app-jobs-api-openapi.yml
  format: yaml
  label: Winnr Jobs API
  slug: winnr-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-jobs-api-openapi.yml
- filename: winnr-app-messages-api-openapi.yml
  format: yaml
  label: Winnr Messages API
  slug: winnr-app-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-messages-api-openapi.yml
- filename: winnr-app-onboarding-api-openapi.yml
  format: yaml
  label: Winnr Onboarding API
  slug: winnr-app-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-onboarding-api-openapi.yml
- filename: winnr-app-pre-warmed-marketplace-api-openapi.yml
  format: yaml
  label: Winnr Pre-warmed Marketplace API
  slug: winnr-app-pre-warmed-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-pre-warmed-marketplace-api-openapi.yml
- filename: winnr-app-reseller-api-openapi.yml
  format: yaml
  label: Winnr Reseller API
  slug: winnr-app-reseller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-reseller-api-openapi.yml
- filename: winnr-app-team-users-api-openapi.yml
  format: yaml
  label: Winnr Team Users API
  slug: winnr-app-team-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-team-users-api-openapi.yml
- filename: winnr-app-tokens-api-openapi.yml
  format: yaml
  label: Winnr Tokens API
  slug: winnr-app-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-tokens-api-openapi.yml
- filename: winnr-app-uploads-api-openapi.yml
  format: yaml
  label: Winnr Uploads API
  slug: winnr-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-uploads-api-openapi.yml
- filename: winnr-app-warming-api-openapi.yml
  format: yaml
  label: Winnr Warming API
  slug: winnr-app-warming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-warming-api-openapi.yml
- filename: winnr-app-webhooks-api-openapi.yml
  format: yaml
  label: Winnr Webhooks API
  slug: winnr-app-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/winnr-app/openapi/winnr-app-webhooks-api-openapi.yml
auth_types: []
description: Winnr API uses Bearer token authentication.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Winnr Authentication
name_suffix: Authentication
oauth_flows: []
overview: Winnr declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Winnr
provider_slug: winnr-app
scheme_count: 1
schemes:
- evidence: 'Send it as "Authorization: Bearer wnr_..." on API requests.'
  header: Authorization
  how_to_obtain: Create a token in the app sidebar under API → Create Token, copy the token shown once, and store it securely.
  location: header
  name: Bearer token
  type: http-bearer
slug: winnr-app-authentication
source_filename: winnr-app-authentication.yml
source_heading: Authentication Profile
source_url: https://winnr.app/help/troubleshooting/mailbox-auth-failing.html
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://winnr.app/help/troubleshooting/mailbox-auth-failing.html\nsources:\n- https://winnr.app/help/troubleshooting/mailbox-auth-failing.html\n- https://winnr.app/help/mailboxes/export-credentials.html\n- https://winnr.app/help/api-mcp/api-tokens.html\n- https://winnr.app/blog/cold-email-dns-setup-checklist.html\ndescription: Winnr API uses Bearer token authentication.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Send it as \"Authorization: Bearer wnr_...\" on API requests.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a token in the app sidebar under API → Create Token, copy the token shown once, and store it securely.\ndocs: https://winnr.app/help/troubleshooting/mailbox-auth-failing.html\n"
source_yaml_url: https://artifacts.apis.io/winnr-app/authentication/winnr-app-authentication.yml
summary_line: 1 scheme
tags:
- Cold Email
- SMTP
- Software-as-a-Service
- Marketing
---
