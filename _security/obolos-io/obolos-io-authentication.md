---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: obolos Authentication
name_suffix: Authentication
oauth_flows: []
overview: obolos declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: obolos
provider_slug: obolos-io
scheme_count: 2
schemes:
- applies_to: https://api.obolos.io/mcp
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
    authorizationCode:
      authorizationUrl: https://app.obolos.io/oauth/authorize
      pkce: S256
      revocationUrl: https://api.obolos.io/oauth/revoke
      scopes:
      - read
      - incorporate
      - messages
      - issuances
      - firm
      - documents
      - offline_access
      tokenUrl: https://api.obolos.io/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://api.obolos.io
  name: obolos OAuth (MCP connector)
  type: oauth2
- applies_to: obolos CLI
  description: '`obolos login` connects the terminal as one of the user''s agent wallets; `obolos login --key` or OBOLOS_PRIVATE_KEY supplies a dedicated key. A session lasts 3 days.'
  name: obolos CLI agent wallet
  type: wallet-signature
slug: obolos-io-authentication
source_filename: obolos-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://api.obolos.io/.well-known/oauth-authorization-server\n- https://api.obolos.io/.well-known/oauth-protected-resource\n- https://obolos.io/docs/connect-an-assistant.md\n- https://github.com/equitylayer/obolos-equity/blob/master/plugins/obolos/skills/obolos/SKILL.md\ndocs: https://obolos.io/docs/connect-an-assistant.md\nsummary: The MCP connector uses OAuth 2.0 authorization code with PKCE (S256), public clients (token_endpoint_auth_methods\n  none) and client ID metadata documents; bearer tokens in the Authorization header. The CLI signs in as an agent\n  wallet (obolos login) or with a configured private key.\nschemes:\n- name: obolos OAuth (MCP connector)\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://app.obolos.io/oauth/authorize\n      tokenUrl: https://api.obolos.io/oauth/token\n      revocationUrl: https://api.obolos.io/oauth/revoke\n      pkce: S256\n      scopes:\n      -\
  \ read\n      - incorporate\n      - messages\n      - issuances\n      - firm\n      - documents\n      - offline_access\n  grant_types:\n  - authorization_code\n  - refresh_token\n  issuer: https://api.obolos.io\n  bearer_methods:\n  - header\n  client_id_metadata_document_supported: true\n  applies_to: https://api.obolos.io/mcp\n- name: obolos CLI agent wallet\n  type: wallet-signature\n  description: '`obolos login` connects the terminal as one of the user''s agent wallets; `obolos login --key` or\n    OBOLOS_PRIVATE_KEY supplies a dedicated key. A session lasts 3 days.'\n  applies_to: obolos CLI\n"
source_yaml_url: https://artifacts.apis.io/obolos-io/authentication/obolos-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Equity Management
- Cap Table
- Incorporation
- Fundraising
- SPV
- Compliance
- MCP
- Agents
- Fintech
---
