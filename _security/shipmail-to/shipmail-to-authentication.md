---
anonymous_access: false
api_key_in: []
api_specs:
- filename: shipmail-to-audiences-api-openapi.yml
  format: yaml
  label: Shipmail Audiences API
  slug: shipmail-to-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-audiences-api-openapi.yml
- filename: shipmail-to-automations-api-openapi.yml
  format: yaml
  label: Shipmail Automations API
  slug: shipmail-to-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-automations-api-openapi.yml
- filename: shipmail-to-booking-links-api-openapi.yml
  format: yaml
  label: Shipmail Booking Links API
  slug: shipmail-to-booking-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-booking-links-api-openapi.yml
- filename: shipmail-to-booking-pages-api-openapi.yml
  format: yaml
  label: Shipmail Booking Pages API
  slug: shipmail-to-booking-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-booking-pages-api-openapi.yml
- filename: shipmail-to-calendar-api-openapi.yml
  format: yaml
  label: Shipmail Calendar API
  slug: shipmail-to-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-calendar-api-openapi.yml
- filename: shipmail-to-capabilities-api-openapi.yml
  format: yaml
  label: Shipmail Capabilities API
  slug: shipmail-to-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-capabilities-api-openapi.yml
- filename: shipmail-to-customers-api-openapi.yml
  format: yaml
  label: Shipmail Customers API
  slug: shipmail-to-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-customers-api-openapi.yml
- filename: shipmail-to-domains-api-openapi.yml
  format: yaml
  label: Shipmail Domains API
  slug: shipmail-to-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-domains-api-openapi.yml
- filename: shipmail-to-event-queues-api-openapi.yml
  format: yaml
  label: Shipmail Event Queues API
  slug: shipmail-to-event-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-event-queues-api-openapi.yml
- filename: shipmail-to-mailboxes-api-openapi.yml
  format: yaml
  label: Shipmail Mailboxes API
  slug: shipmail-to-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-mailboxes-api-openapi.yml
- filename: shipmail-to-members-api-openapi.yml
  format: yaml
  label: Shipmail Members API
  slug: shipmail-to-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-members-api-openapi.yml
- filename: shipmail-to-messages-api-openapi.yml
  format: yaml
  label: Shipmail Messages API
  slug: shipmail-to-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-messages-api-openapi.yml
- filename: shipmail-to-newsletters-api-openapi.yml
  format: yaml
  label: Shipmail Newsletters API
  slug: shipmail-to-newsletters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-newsletters-api-openapi.yml
- filename: shipmail-to-organization-api-openapi.yml
  format: yaml
  label: Shipmail Organization API
  slug: shipmail-to-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-organization-api-openapi.yml
- filename: shipmail-to-smtp-credentials-api-openapi.yml
  format: yaml
  label: Shipmail SMTP Credentials API
  slug: shipmail-to-smtp-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-smtp-credentials-api-openapi.yml
- filename: shipmail-to-status-api-openapi.yml
  format: yaml
  label: Shipmail Status API
  slug: shipmail-to-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-status-api-openapi.yml
- filename: shipmail-to-suppressions-api-openapi.yml
  format: yaml
  label: Shipmail Suppressions API
  slug: shipmail-to-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-suppressions-api-openapi.yml
- filename: shipmail-to-templates-api-openapi.yml
  format: yaml
  label: Shipmail Templates API
  slug: shipmail-to-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-templates-api-openapi.yml
- filename: shipmail-to-threads-api-openapi.yml
  format: yaml
  label: Shipmail Threads API
  slug: shipmail-to-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-threads-api-openapi.yml
- filename: shipmail-to-transactional-email-api-openapi.yml
  format: yaml
  label: Shipmail Transactional Email API
  slug: shipmail-to-transactional-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-transactional-email-api-openapi.yml
- filename: shipmail-to-webhooks-api-openapi.yml
  format: yaml
  label: Shipmail Webhooks API
  slug: shipmail-to-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-webhooks-api-openapi.yml
auth_types: []
description: Authentication methods for Shipmail
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Shipmail Authentication
name_suffix: Authentication
oauth_flows: []
overview: Shipmail declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Shipmail
provider_slug: shipmail-to
scheme_count: 3
schemes:
- evidence: Every API request needs a Bearer token in the Authorization header.
  header: Authorization
  how_to_obtain: Create API keys from Developer > API keys in the Shipmail dashboard.
  location: header
  name: API key
  type: apiKey
- evidence: Agents and command-line tools can call the API without an API key. They sign in with OAuth and send the access token as the Bearer token.
  header: Authorization
  how_to_obtain: Dynamic client registration, then authorization code flow with PKCE (S256) as described in the auth.md and API documentation.
  location: header
  name: Shipmail OAuth
  token_url: https://shipmail.to/api/auth/oauth2/token
  type: oauth2
- evidence: grant_type=urn:workos:agent-auth:grant-type:claim&claim_token=clm_...
  header: Authorization
  how_to_obtain: Obtain a claim token via the agent registration flow (POST /api/agent/identity) and poll the token endpoint with grant_type urn:workos:agent-auth:grant-type:claim.
  location: header
  name: Agent claim grant
  token_url: https://shipmail.to/api/auth/oauth2/token
  type: oauth2
slug: shipmail-to-authentication
source_filename: shipmail-to-authentication.yml
source_heading: Authentication Profile
source_url: https://shipmail.to/auth.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://shipmail.to/auth.md\nsources:\n- https://shipmail.to/auth.md\n- https://shipmail.to/docs/guides/email-authentication\n- https://shipmail.to/docs/api/authentication\n- https://shipmail.to/docs/guides/send-sign-in-emails\ndescription: Authentication methods for Shipmail\nschemes:\n- type: apiKey\n  name: API key\n  evidence: Every API request needs a Bearer token in the Authorization header.\n  location: header\n  header: Authorization\n  how_to_obtain: Create API keys from Developer > API keys in the Shipmail dashboard.\n- type: oauth2\n  name: Shipmail OAuth\n  evidence: Agents and command-line tools can call the API without an API key. They sign in with OAuth and send the access token as the Bearer\n    token.\n  location: header\n  header: Authorization\n  token_url: https://shipmail.to/api/auth/oauth2/token\n  how_to_obtain: Dynamic client registration, then authorization\
  \ code flow with PKCE (S256) as described in the auth.md and API documentation.\n- type: oauth2\n  name: Agent claim grant\n  evidence: grant_type=urn:workos:agent-auth:grant-type:claim&claim_token=clm_...\n  location: header\n  header: Authorization\n  token_url: https://shipmail.to/api/auth/oauth2/token\n  how_to_obtain: Obtain a claim token via the agent registration flow (POST /api/agent/identity) and poll the token endpoint with grant_type urn:workos:agent-auth:grant-type:claim.\ndocs: https://shipmail.to/auth.md\n"
source_yaml_url: https://artifacts.apis.io/shipmail-to/authentication/shipmail-to-authentication.yml
summary_line: 3 schemes
tags:
- Email
- Business
- Artificial Intelligence
- Collaboration
---
