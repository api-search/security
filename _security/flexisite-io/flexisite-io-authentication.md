---
anonymous_access: false
api_key_in: []
api_specs:
- filename: flexisite-io-blocks-api-openapi.yml
  format: yaml
  label: FlexiSite.io Blocks API
  slug: flexisite-io-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-blocks-api-openapi.yml
- filename: flexisite-io-commerce-api-openapi.yml
  format: yaml
  label: FlexiSite.io Commerce API
  slug: flexisite-io-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-commerce-api-openapi.yml
- filename: flexisite-io-drafts-api-openapi.yml
  format: yaml
  label: FlexiSite.io Drafts API
  slug: flexisite-io-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-drafts-api-openapi.yml
- filename: flexisite-io-facts-api-openapi.yml
  format: yaml
  label: FlexiSite.io Facts API
  slug: flexisite-io-facts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-facts-api-openapi.yml
- filename: flexisite-io-me-api-openapi.yml
  format: yaml
  label: FlexiSite.io Me API
  slug: flexisite-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-me-api-openapi.yml
- filename: flexisite-io-media-api-openapi.yml
  format: yaml
  label: FlexiSite.io Media API
  slug: flexisite-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-media-api-openapi.yml
- filename: flexisite-io-quick-build-api-openapi.yml
  format: yaml
  label: FlexiSite.io Quick Build API
  slug: flexisite-io-quick-build-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-quick-build-api-openapi.yml
- filename: flexisite-io-subdomains-api-openapi.yml
  format: yaml
  label: FlexiSite.io Subdomains API
  slug: flexisite-io-subdomains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-subdomains-api-openapi.yml
- filename: flexisite-io-templates-api-openapi.yml
  format: yaml
  label: FlexiSite.io Templates API
  slug: flexisite-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-templates-api-openapi.yml
- filename: flexisite-io-validate-api-openapi.yml
  format: yaml
  label: FlexiSite.io Validate API
  slug: flexisite-io-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexisite-io/openapi/flexisite-io-validate-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: FlexiSite.io Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: FlexiSite.io secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: FlexiSite.io
provider_slug: flexisite-io
scheme_count: 2
schemes:
- description: The editToken returned when the draft was created.
  name: editToken
  scheme: bearer
  sources:
  - openapi/flexisite-io-openapi.yml
  type: http
- description: Optional OAuth 2.1 + PKCE for post-claim owner updates via /me/site.
  flows:
  - authorizationUrl: https://flexisite.io/oauth/authorize
    flow: authorizationCode
    scopes: 6
    tokenUrl: https://flexisite.io/api/oauth/token
  name: oauth2
  sources:
  - openapi/flexisite-io-openapi.yml
  type: oauth2
slug: flexisite-io-authentication
source_filename: flexisite-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/flexisite-io-openapi.yml\n- https://flexisite.io/.well-known/oauth-authorization-server\n- https://flexisite.io/llms-full.txt\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: editToken\n  type: http\n  scheme: bearer\n  description: The editToken returned when the draft was created.\n  sources:\n  - openapi/flexisite-io-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://flexisite.io/oauth/authorize\n    tokenUrl: https://flexisite.io/api/oauth/token\n    scopes: 6\n  description: Optional OAuth 2.1 + PKCE for post-claim owner updates via /me/site.\n  sources:\n  - openapi/flexisite-io-openapi.yml\ndocs: https://flexisite.io/build-with-ai\ndiscovery:\n  oauth_protected_resource: https://flexisite.io/.well-known/oauth-protected-resource\n  oauth_authorization_server: https://flexisite.io/.well-known/oauth-authorization-server\n\
  \  registration_endpoint: https://flexisite.io/api/oauth/register\n  pkce:\n  - S256\n  token_endpoint_auth_methods:\n  - none\nanonymous_lanes: No API key or OAuth is required to build preview websites, check subdomains, pick stock images, or generate verified Stripe Checkout links (per https://flexisite.io/.well-known/mcp.json).\n"
source_yaml_url: https://artifacts.apis.io/flexisite-io/authentication/flexisite-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Website Builder
- Booking
- E-Commerce
- Payments
- MCP
- Small Business
- AI Agents
---
