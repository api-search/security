---
anonymous_access: false
api_key_in: []
api_specs:
- filename: flxbl-io-openapi-generated.yml
  format: yaml
  label: FLXBL API
  slug: flxbl-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flxbl-io/openapi/_ae-authored/flxbl-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: FLXBL Authentication
name_suffix: Authentication
oauth_flows: []
overview: FLXBL declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: FLXBL
provider_slug: flxbl-io
scheme_count: 4
schemes:
- description: 'Application tokens are long-lived bearer tokens created by an owner for

    non-interactive CI/CD or headless automation. Created via

    POST /sfp/api/application-tokens with name and expiresIn (days); listed

    via GET /sfp/api/application-tokens; revoked via

    DELETE /sfp/api/application-tokens/{token}. Tokens can be scoped

    (e.g. sfp:read tokens cannot invoke write actions via MCP).

    '
  format: 'Authorization: Bearer <token>'
  header: Authorization
  in: header
  issuance:
    default_expires_in_days: 30
    endpoint: POST /sfp/api/application-tokens
    fields:
    - name
    - expiresIn
    requires_role: owner
  name: application-token
  scheme: bearer
  type: http
- description: 'OAuth 2.1 user authentication used by the sfp CLI, codev web/desktop and

    the MCP endpoint. The CLI''s "sfp auth login --provider github" flow

    starts a local HTTP listener on port 54329, opens a browser to the IdP,

    and stores the resulting Supabase JWT in the OS native credential store

    (macOS Keychain / Windows Credential Manager / Linux Secret Service, key

    "sfp-pro", entry "supabase-token-{email}"). The MCP endpoint at

    /sfp/api/mcp advertises the authorization server via a 401 challenge, so

    an MCP client can be configured with the URL and no credentials and

    acquires its own user-scoped token.

    '
  flows:
    authorizationCode:
      note: OAuth 2.1 with browser-based authorization, delegated to the identity provider configured on the tenant (GitHub, SAML/OIDC).
  name: oauth-user
  providers:
  - github
  - saml
  token_lifetime: approximately 1 hour (refresh via re-login or refresh_token)
  type: oauth2
- description: 'SAML identity providers (Azure AD, Okta, etc.) are registered per-tenant

    on self-hosted deployments. POST /sfp/api/sso/providers accepts a

    metadataUrl and list of domains; GET /sfp/api/sso/providers lists

    registered providers; DELETE /sfp/api/sso/providers/{id} removes one.

    Requires owner role.

    '
  name: saml-sso
  tier: self-hosted only
  type: saml
- description: 'Username/password admin flow for server administrators

    (POST /sfp/api/auth/admin/login). Supports TOTP second-factor via

    totpCode; without a sent totpCode on an admin that has a verified TOTP

    factor the endpoint returns 401 with reason mfa_required and the factor

    id to challenge. The sfp CLI exposes this as

    "sfp auth login --admin --email ...".

    '
  mfa: TOTP (authenticator-app)
  name: admin-login
  scheme: basic
  type: http
slug: flxbl-io-authentication
source_filename: flxbl-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.flxbl.io/sfp/auth-management/authentication\n- https://docs.flxbl.io/sfp/auth-management/server-authentication\n- https://docs.flxbl.io/sfp-server/api-reference/authentication\n- https://docs.flxbl.io/sfp-server/api-reference/application-tokens\n- https://docs.flxbl.io/sfp-server/api-reference/sso-providers-self-hosted-only\ndocs: https://docs.flxbl.io/sfp/auth-management/authentication\ndocs_additional:\n- https://docs.flxbl.io/sfp/auth-management/server-authentication\n- https://docs.flxbl.io/sfp-server/api-reference/authentication\n- https://docs.flxbl.io/sfp-server/api-reference/application-tokens\n- https://docs.flxbl.io/sfp-server/api-reference/sso-providers-self-hosted-only\nsummary: |\n  sfp server uses a two-layer authentication model. Layer 1 authenticates the\n  caller to sfp server itself; Layer 2 is server-mediated access to registered\n  Salesforce orgs — the stored SFDX Auth URL never leaves the\
  \ server and\n  callers receive a short-lived (~2 hour) accessToken. All /sfp/api requests\n  carry \"Authorization: Bearer <token>\" in the HTTP header.\nschemes:\n- type: http\n  scheme: bearer\n  name: application-token\n  in: header\n  header: Authorization\n  format: \"Authorization: Bearer <token>\"\n  description: |\n    Application tokens are long-lived bearer tokens created by an owner for\n    non-interactive CI/CD or headless automation. Created via\n    POST /sfp/api/application-tokens with name and expiresIn (days); listed\n    via GET /sfp/api/application-tokens; revoked via\n    DELETE /sfp/api/application-tokens/{token}. Tokens can be scoped\n    (e.g. sfp:read tokens cannot invoke write actions via MCP).\n  issuance:\n    endpoint: POST /sfp/api/application-tokens\n    requires_role: owner\n    fields:\n    - name\n    - expiresIn\n    default_expires_in_days: 30\n- type: oauth2\n  name: oauth-user\n  description: |\n    OAuth 2.1 user authentication used by the sfp CLI,\
  \ codev web/desktop and\n    the MCP endpoint. The CLI's \"sfp auth login --provider github\" flow\n    starts a local HTTP listener on port 54329, opens a browser to the IdP,\n    and stores the resulting Supabase JWT in the OS native credential store\n    (macOS Keychain / Windows Credential Manager / Linux Secret Service, key\n    \"sfp-pro\", entry \"supabase-token-{email}\"). The MCP endpoint at\n    /sfp/api/mcp advertises the authorization server via a 401 challenge, so\n    an MCP client can be configured with the URL and no credentials and\n    acquires its own user-scoped token.\n  providers:\n  - github\n  - saml\n  flows:\n    authorizationCode:\n      note: OAuth 2.1 with browser-based authorization, delegated to the identity provider configured on the tenant (GitHub, SAML/OIDC).\n  token_lifetime: approximately 1 hour (refresh via re-login or refresh_token)\n- type: saml\n  name: saml-sso\n  tier: self-hosted only\n  description: |\n    SAML identity providers (Azure AD,\
  \ Okta, etc.) are registered per-tenant\n    on self-hosted deployments. POST /sfp/api/sso/providers accepts a\n    metadataUrl and list of domains; GET /sfp/api/sso/providers lists\n    registered providers; DELETE /sfp/api/sso/providers/{id} removes one.\n    Requires owner role.\n- type: http\n  name: admin-login\n  scheme: basic\n  description: |\n    Username/password admin flow for server administrators\n    (POST /sfp/api/auth/admin/login). Supports TOTP second-factor via\n    totpCode; without a sent totpCode on an admin that has a verified TOTP\n    factor the endpoint returns 401 with reason mfa_required and the factor\n    id to challenge. The sfp CLI exposes this as\n    \"sfp auth login --admin --email ...\".\n  mfa: TOTP (authenticator-app)\nroles:\n- role: member\n  can:\n  - list environments\n  - see metadata\n  cannot:\n  - retrieve Salesforce credentials\n  - register orgs\n- role: owner\n  can:\n  - full access\n  - register orgs\n  - retrieve credentials\n  - manage\
  \ SSO providers\n  - manage webhooks\n  - manage application tokens\n- role: application\n  can:\n  - retrieve credentials for automated deployments\n  - invoke API endpoints as scoped by the token\ntoken_storage:\n  cli:\n  - macOS Keychain (service: sfp-pro)\n  - Windows Credential Manager (service: sfp-pro)\n  - Linux Secret Service / libsecret (service: sfp-pro)\n  key_format: supabase-token-{email}\n  config_dir_macos_linux: ~/.sfp/\n  config_dir_windows: '%USERPROFILE%\\.sfp\\'\n  environment_variables:\n  - SFP_SERVER_URL\n  - SFP_SERVER_TOKEN\nnotes:\n- sfp server is self-hosted per tenant; all API hostnames are tenant-specific (base URL template https://{tenant}.flxbl.io/sfp/api or any customer-hosted domain).\n- The MCP endpoint at /sfp/api/mcp supports OAuth 2.1 (user-scoped, interactive) and Application Token bearer (non-interactive / CI).\n- Every sfp server instance is single-tenant; there is no shared data plane across customers.\n"
source_yaml_url: https://artifacts.apis.io/flxbl-io/authentication/flxbl-io-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Salesforce
- DevOps
- CI/CD
- Release Management
- Developer Tools
- Software Delivery
- Collaboration
---
