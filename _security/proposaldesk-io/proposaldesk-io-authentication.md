---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ProposalDesk Authentication
name_suffix: Authentication
oauth_flows: []
overview: ProposalDesk declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ProposalDesk
provider_slug: proposaldesk-io
scheme_count: 1
schemes:
- applies_to: https://app.proposaldesk.io/mcp
  bearer_methods:
  - header
  flows:
    authorizationCode:
      authorizationUrl: https://app.proposaldesk.io/oauth/authorize
      scopes:
        proposaldesk:read: Look things up (read-only)
        proposaldesk:write: Work in the account (edit, send and money levels as granted)
      tokenUrl: https://app.proposaldesk.io/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  registration_endpoint: https://app.proposaldesk.io/oauth/register
  revocation_endpoint: https://app.proposaldesk.io/oauth/revoke
  type: oauth2
slug: proposaldesk-io-authentication
source_filename: proposaldesk-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://app.proposaldesk.io/.well-known/oauth-authorization-server\n- https://app.proposaldesk.io/.well-known/oauth-protected-resource\n- https://proposaldesk.io/connect-ai\ndocs: https://proposaldesk.io/connect-ai\nsummary: 'The only public programmatic surface is the remote MCP server at https://app.proposaldesk.io/mcp, protected by OAuth 2.0 authorization code with PKCE (S256), public clients (token_endpoint_auth_methods_supported: none) and dynamic client registration. Bearer tokens are sent in the Authorization header. The user signs in with ProposalDesk e-mail and password on the consent screen and chooses read-only or read-and-write access plus per-app levels.'\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.proposaldesk.io/oauth/authorize\n      tokenUrl: https://app.proposaldesk.io/oauth/token\n      scopes:\n        proposaldesk:read: Look things\
  \ up (read-only)\n        proposaldesk:write: Work in the account (edit, send and money levels as granted)\n  pkce: S256\n  registration_endpoint: https://app.proposaldesk.io/oauth/register\n  revocation_endpoint: https://app.proposaldesk.io/oauth/revoke\n  grant_types:\n  - authorization_code\n  - refresh_token\n  bearer_methods:\n  - header\n  applies_to: https://app.proposaldesk.io/mcp\ntoken_lifetime_notes: Token stops working on disconnect (Settings > Connected apps), on password change or reset, if the account or user is deleted, or if the authorisation goes unused for 90 days (privacy policy 4.5).\n"
source_yaml_url: https://artifacts.apis.io/proposaldesk-io/authentication/proposaldesk-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Proposals
- Contracts
- Invoicing
- Freelancers
- Agencies
- MCP
- AI Connectors
---
