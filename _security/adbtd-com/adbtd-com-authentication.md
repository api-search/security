---
anonymous_access: false
api_key_in: []
api_specs:
- filename: adbtd-com-account-api-openapi.yml
  format: yaml
  label: adbtd Account API
  slug: adbtd-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-account-api-openapi.yml
- filename: adbtd-com-check-api-openapi.yml
  format: yaml
  label: adbtd Check API
  slug: adbtd-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-check-api-openapi.yml
- filename: adbtd-com-deliverability-api-openapi.yml
  format: yaml
  label: adbtd Deliverability API
  slug: adbtd-com-deliverability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-deliverability-api-openapi.yml
- filename: adbtd-com-domains-api-openapi.yml
  format: yaml
  label: adbtd Domains API
  slug: adbtd-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-domains-api-openapi.yml
- filename: adbtd-com-ips-api-openapi.yml
  format: yaml
  label: adbtd Ips API
  slug: adbtd-com-ips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-ips-api-openapi.yml
- filename: adbtd-com-mailboxes-api-openapi.yml
  format: yaml
  label: adbtd Mailboxes API
  slug: adbtd-com-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-mailboxes-api-openapi.yml
- filename: adbtd-com-me-api-openapi.yml
  format: yaml
  label: adbtd Me API
  slug: adbtd-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-me-api-openapi.yml
- filename: adbtd-com-messages-api-openapi.yml
  format: yaml
  label: adbtd Messages API
  slug: adbtd-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-messages-api-openapi.yml
auth_types: []
description: Authentication methods published on the adbtd MCP pages
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: adbtd Authentication
name_suffix: Authentication
oauth_flows: []
overview: adbtd declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: adbtd
provider_slug: adbtd-com
scheme_count: 1
schemes:
- authorize_url: https://adbtd.com/oauth/authorize
  evidence: The server speaks OAuth 2.1 with Dynamic Client Registration — your agent will discover the auth server from the standard /.well-known/oauth-protected-resource metadata.
  flows:
  - authorization_code
  header: Authorization
  how_to_obtain: On first connect, your browser opens to adbtd.com/oauth/authorize — you approve, and we mint an API key under your account.
  location: header
  name: OAuth 2.1
  type: oauth2
slug: adbtd-com-authentication
source_filename: adbtd-com-authentication.yml
source_heading: Authentication Profile
source_url: https://adbtd.com/blog/cold-email-infrastructure-setup-2026
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://adbtd.com/blog/cold-email-infrastructure-setup-2026\nsources:\n- https://adbtd.com/blog/cold-email-infrastructure-setup-2026\n- https://adbtd.com/mcp\ndescription: Authentication methods published on the adbtd MCP pages\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: The server speaks OAuth 2.1 with Dynamic Client Registration — your agent will discover the auth server from the standard /.well-known/oauth-protected-resource\n    metadata.\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  authorize_url: https://adbtd.com/oauth/authorize\n  how_to_obtain: On first connect, your browser opens to adbtd.com/oauth/authorize — you approve, and we mint an API key under your account.\ndocs: https://adbtd.com/blog/cold-email-infrastructure-setup-2026\n"
source_yaml_url: https://artifacts.apis.io/adbtd-com/authentication/adbtd-com-authentication.yml
summary_line: 1 scheme
tags:
- Email Infrastructure
- SMTP
- IMAP
- Dedicated IP
- Deliverability
- Webhook
- MCP
---
