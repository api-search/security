---
anonymous_access: false
api_key_in: []
api_specs:
- filename: acerdp-io-account-api-openapi.yml
  format: yaml
  label: AceRDP Account API
  slug: acerdp-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-account-api-openapi.yml
- filename: acerdp-io-add-ons-api-openapi.yml
  format: yaml
  label: AceRDP Add Ons API
  slug: acerdp-io-add-ons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-add-ons-api-openapi.yml
- filename: acerdp-io-billing-api-openapi.yml
  format: yaml
  label: AceRDP Billing API
  slug: acerdp-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-billing-api-openapi.yml
- filename: acerdp-io-catalog-api-openapi.yml
  format: yaml
  label: AceRDP Catalog API
  slug: acerdp-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-catalog-api-openapi.yml
- filename: acerdp-io-diagnostics-api-openapi.yml
  format: yaml
  label: AceRDP Diagnostics API
  slug: acerdp-io-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-diagnostics-api-openapi.yml
- filename: acerdp-io-events-api-openapi.yml
  format: yaml
  label: AceRDP Events API
  slug: acerdp-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-events-api-openapi.yml
- filename: acerdp-io-extra-ip-addresses-api-openapi.yml
  format: yaml
  label: AceRDP Extra IP addresses API
  slug: acerdp-io-extra-ip-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-extra-ip-addresses-api-openapi.yml
- filename: acerdp-io-location-api-openapi.yml
  format: yaml
  label: AceRDP Location API
  slug: acerdp-io-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-location-api-openapi.yml
- filename: acerdp-io-monitoring-api-openapi.yml
  format: yaml
  label: AceRDP Monitoring API
  slug: acerdp-io-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-monitoring-api-openapi.yml
- filename: acerdp-io-new-ip-address-api-openapi.yml
  format: yaml
  label: AceRDP New IP address API
  slug: acerdp-io-new-ip-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-new-ip-address-api-openapi.yml
- filename: acerdp-io-notifications-api-openapi.yml
  format: yaml
  label: AceRDP Notifications API
  slug: acerdp-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-notifications-api-openapi.yml
- filename: acerdp-io-power-api-openapi.yml
  format: yaml
  label: AceRDP Power API
  slug: acerdp-io-power-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-power-api-openapi.yml
- filename: acerdp-io-recovery-api-openapi.yml
  format: yaml
  label: AceRDP Recovery API
  slug: acerdp-io-recovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-recovery-api-openapi.yml
- filename: acerdp-io-security-api-openapi.yml
  format: yaml
  label: AceRDP Security API
  slug: acerdp-io-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-security-api-openapi.yml
- filename: acerdp-io-servers-api-openapi.yml
  format: yaml
  label: AceRDP Servers API
  slug: acerdp-io-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-servers-api-openapi.yml
- filename: acerdp-io-ssh-keys-api-openapi.yml
  format: yaml
  label: AceRDP SSH keys API
  slug: acerdp-io-ssh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-ssh-keys-api-openapi.yml
- filename: acerdp-io-support-api-openapi.yml
  format: yaml
  label: AceRDP Support API
  slug: acerdp-io-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-support-api-openapi.yml
- filename: acerdp-io-webhooks-api-openapi.yml
  format: yaml
  label: AceRDP Webhooks API
  slug: acerdp-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acerdp-io/openapi/acerdp-io-webhooks-api-openapi.yml
auth_types: []
description: Authentication methods for AceRDP API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: AceRDP Authentication
name_suffix: Authentication
oauth_flows: []
overview: AceRDP declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: AceRDP
provider_slug: acerdp-io
scheme_count: 2
schemes:
- evidence: 'MCP clients (Claude, ChatGPT, Cursor) need none of the above: add https://acerdp.io/mcp as a connector. They register through `registration_endpoint` (RFC 7591), send the customer to `authorization_endpoint` (authorization code with PKCE), and the customer approves on that page.'
  flows:
  - authorization_code
  how_to_obtain: Register the client via the registration endpoint and obtain an authorization code from the authorization endpoint, then exchange it for an access token at the token endpoint.
  name: OAuth2
  token_url: https://acerdp.io/oauth/token
  type: oauth2
- evidence: 'Send the access token or the key as a bearer token on every API and MCP request:'
  header: Authorization
  how_to_obtain: Customer creates an API key in Settings → API and provides it to the agent.
  location: header
  name: API Key
  type: apiKey
slug: acerdp-io-authentication
source_filename: acerdp-io-authentication.yml
source_heading: Authentication Profile
source_url: https://acerdp.io/auth.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://acerdp.io/auth.md\nsources:\n- https://acerdp.io/auth.md\ndescription: Authentication methods for AceRDP API\nschemes:\n- type: oauth2\n  name: OAuth2\n  evidence: 'MCP clients (Claude, ChatGPT, Cursor) need none of the above: add https://acerdp.io/mcp as a connector. They register through `registration_endpoint`\n    (RFC 7591), send the customer to `authorization_endpoint` (authorization code with PKCE), and the customer approves on that page.'\n  flows:\n  - authorization_code\n  token_url: https://acerdp.io/oauth/token\n  how_to_obtain: Register the client via the registration endpoint and obtain an authorization code from the authorization endpoint, then exchange\n    it for an access token at the token endpoint.\n- type: apiKey\n  name: API Key\n  evidence: 'Send the access token or the key as a bearer token on every API and MCP request:'\n  location: header\n  header:\
  \ Authorization\n  how_to_obtain: Customer creates an API key in Settings → API and provides it to the agent.\ndocs: https://acerdp.io/auth.md\n"
source_yaml_url: https://artifacts.apis.io/acerdp-io/authentication/acerdp-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Cloud Hosting
- VPS
- Windows RDP
- Virtual Machines
- Infrastructure
- MCP
- Webhook
---
