---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sending-dev-attachments-api-openapi.yml
  format: yaml
  label: Sending Attachments API
  slug: sending-dev-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-attachments-api-openapi.yml
- filename: sending-dev-automations-api-openapi.yml
  format: yaml
  label: Sending Automations API
  slug: sending-dev-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-automations-api-openapi.yml
- filename: sending-dev-campaigns-api-openapi.yml
  format: yaml
  label: Sending Campaigns API
  slug: sending-dev-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-campaigns-api-openapi.yml
- filename: sending-dev-commerce-api-openapi.yml
  format: yaml
  label: Sending Commerce API
  slug: sending-dev-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-commerce-api-openapi.yml
- filename: sending-dev-contacts-api-openapi.yml
  format: yaml
  label: Sending Contacts API
  slug: sending-dev-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-contacts-api-openapi.yml
- filename: sending-dev-custom-fields-api-openapi.yml
  format: yaml
  label: Sending Custom Fields API
  slug: sending-dev-custom-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-custom-fields-api-openapi.yml
- filename: sending-dev-domains-api-openapi.yml
  format: yaml
  label: Sending Domains API
  slug: sending-dev-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-domains-api-openapi.yml
- filename: sending-dev-email-rules-api-openapi.yml
  format: yaml
  label: Sending Email Rules API
  slug: sending-dev-email-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-email-rules-api-openapi.yml
- filename: sending-dev-emails-api-openapi.yml
  format: yaml
  label: Sending Emails API
  slug: sending-dev-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-emails-api-openapi.yml
- filename: sending-dev-events-api-openapi.yml
  format: yaml
  label: Sending Events API
  slug: sending-dev-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-events-api-openapi.yml
- filename: sending-dev-images-api-openapi.yml
  format: yaml
  label: Sending Images API
  slug: sending-dev-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-images-api-openapi.yml
- filename: sending-dev-imports-api-openapi.yml
  format: yaml
  label: Sending Imports API
  slug: sending-dev-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-imports-api-openapi.yml
- filename: sending-dev-inboxes-api-openapi.yml
  format: yaml
  label: Sending Inboxes API
  slug: sending-dev-inboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-inboxes-api-openapi.yml
- filename: sending-dev-integrations-api-openapi.yml
  format: yaml
  label: Sending Integrations API
  slug: sending-dev-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-integrations-api-openapi.yml
- filename: sending-dev-lists-api-openapi.yml
  format: yaml
  label: Sending Lists API
  slug: sending-dev-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-lists-api-openapi.yml
- filename: sending-dev-messages-api-openapi.yml
  format: yaml
  label: Sending Messages API
  slug: sending-dev-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-messages-api-openapi.yml
- filename: sending-dev-segments-api-openapi.yml
  format: yaml
  label: Sending Segments API
  slug: sending-dev-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-segments-api-openapi.yml
- filename: sending-dev-tags-api-openapi.yml
  format: yaml
  label: Sending Tags API
  slug: sending-dev-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-tags-api-openapi.yml
- filename: sending-dev-templates-api-openapi.yml
  format: yaml
  label: Sending Templates API
  slug: sending-dev-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-templates-api-openapi.yml
- filename: sending-dev-usage-api-openapi.yml
  format: yaml
  label: Sending Usage API
  slug: sending-dev-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-usage-api-openapi.yml
- filename: sending-dev-utm-api-openapi.yml
  format: yaml
  label: Sending UTM API
  slug: sending-dev-utm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-utm-api-openapi.yml
- filename: sending-dev-webhooks-api-openapi.yml
  format: yaml
  label: Sending Webhooks API
  slug: sending-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sending-dev/openapi/sending-dev-webhooks-api-openapi.yml
auth_types: []
description: Authentication methods for Sending API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Sending Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sending declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Sending
provider_slug: sending-dev
scheme_count: 2
schemes:
- evidence: 'Every request carries an API key in the Authorization header:

    Authorization: Bearer sk_...'
  header: Authorization
  how_to_obtain: Create an API key in the dashboard under Settings → API Keys; the plaintext token is shown only once at creation.
  location: header
  name: API Key
  type: http-bearer
- authorize_url: https://sending.dev/api/auth/mcp/authorize
  evidence: 'Grant: `authorization_code` con PKCE `S256`, piu'' `refresh_token`

    Il token va nell''header: `Authorization: Bearer <access_token>` (`bearer_methods_supported: ["header"]`)'
  flows:
  - authorization_code
  how_to_obtain: Register an OAuth client dynamically at `https://sending.dev/api/auth/mcp/register` (RFC 7591). Use the authorization endpoint to obtain an authorization code with PKCE, then exchange it for an access token at the token endpoint.
  name: OAuth 2.1
  type: oauth2
slug: sending-dev-authentication
source_filename: sending-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://sending.dev/docs/authentication.md
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sending.dev/docs/authentication.md\nsources:\n- https://sending.dev/docs/authentication.md\n- https://sending.dev/docs/authentication\n- https://sending.dev/auth.md\n- https://sending.dev/docs/quickstart.md\ndescription: Authentication methods for Sending API\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Every request carries an API key in the Authorization header:\n\n    Authorization: Bearer sk_...'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the dashboard under Settings → API Keys; the plaintext token is shown only once at creation.\n- type: oauth2\n  name: OAuth 2.1\n  evidence: 'Grant: `authorization_code` con PKCE `S256`, piu'' `refresh_token`\n\n    Il token va nell''header: `Authorization: Bearer <access_token>` (`bearer_methods_supported: [\"header\"]`)'\n  flows:\n  - authorization_code\n  authorize_url: https://sending.dev/api/auth/mcp/authorize\n\
  \  how_to_obtain: Register an OAuth client dynamically at `https://sending.dev/api/auth/mcp/register` (RFC 7591). Use the authorization endpoint\n    to obtain an authorization code with PKCE, then exchange it for an access token at the token endpoint.\ndocs: https://sending.dev/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/sending-dev/authentication/sending-dev-authentication.yml
summary_line: 2 schemes
tags:
- Email
- Messaging
- AI Agents
- Automation
---
